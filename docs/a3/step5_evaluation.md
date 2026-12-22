# Step 5. Evaluating the Model

## 5.1 Queries for the three most important operations

The queries match the samples in `data/samples/`: a guest looks for a room in Astana for the nights of 7–9 March.

### Operation 1. Search hotels with free rooms in a city for given dates

Step 1 finds room types with a free room on every night (Bucket + copied `hotel.city`):

```js
db.availability.find(
  {
    "hotel.city": "Astana",
    month: "2027-03",
    days: { $all: [
      { $elemMatch: { date: ISODate("2027-03-07T00:00:00Z"), roomsAvailable: { $gt: 0 } } },
      { $elemMatch: { date: ISODate("2027-03-08T00:00:00Z"), roomsAvailable: { $gt: 0 } } },
      { $elemMatch: { date: ISODate("2027-03-09T00:00:00Z"), roomsAvailable: { $gt: 0 } } }
    ] }
  },
  { _id: 0, "hotel._id": 1, "hotel.name": 1, roomTypeCode: 1 }
);
```

Step 2 loads the hotel cards, best rated first (Computed rating):

```js
db.hotels.find(
  { _id: { $in: [ ObjectId("6650a1f0c1a2b3c4d5e6f001") ] } },
  { name: 1, stars: 1, ratingAvg: 1, reviewCount: 1, "roomTypes.code": 1, "roomTypes.name": 1, "roomTypes.basePrice": 1 }
).sort({ ratingAvg: -1 });
```

Two queries on two collections, both on indexes; no `$lookup` across three collections.

### Operation 2. Show a hotel page with room types, rating and the latest reviews

One query on one collection (embedded room types, Computed rating, Subset of reviews):

```js
db.hotels.findOne(
  { _id: ObjectId("6650a1f0c1a2b3c4d5e6f001") },
  { name: 1, city: 1, stars: 1, address: 1, amenities: 1,
    roomTypes: 1, ratingAvg: 1, reviewCount: 1, latestReviews: 1 }
);
```

### Operation 3. Create a booking and reserve the room

Step 1 reserves all three nights with one atomic update; it matches only if every night still has a free room, so the last room cannot be sold twice:

```js
const res = db.availability.updateOne(
  {
    "hotel._id": ObjectId("6650a1f0c1a2b3c4d5e6f001"),
    roomTypeCode: "DLX",
    month: "2027-03",
    days: { $all: [
      { $elemMatch: { date: ISODate("2027-03-07T00:00:00Z"), roomsAvailable: { $gt: 0 } } },
      { $elemMatch: { date: ISODate("2027-03-08T00:00:00Z"), roomsAvailable: { $gt: 0 } } },
      { $elemMatch: { date: ISODate("2027-03-09T00:00:00Z"), roomsAvailable: { $gt: 0 } } }
    ] }
  },
  { $inc: { "days.$[d].roomsAvailable": -1 } },
  { arrayFilters: [ { "d.date": { $gte: ISODate("2027-03-07T00:00:00Z"), $lt: ISODate("2027-03-10T00:00:00Z") } } ],
    writeConcern: { w: "majority" } }
);
// res.modifiedCount === 0  ->  no free room, the booking is refused
```

Step 2 creates the booking with the copied hotel, room and guest (Extended Reference):

```js
db.bookings.insertOne(
  {
    guest: { _id: ObjectId("6650a3f0c1a2b3c4d5e6f201"), fullName: "Aruzhan Bekova" },
    hotel: { _id: ObjectId("6650a1f0c1a2b3c4d5e6f001"), name: "Saryarka Grand Hotel", city: "Astana" },
    room:  { _id: ObjectId("6650a2f0c1a2b3c4d5e6f101"), number: "305", roomTypeName: "Deluxe" },
    checkIn: ISODate("2027-03-07T14:00:00Z"),
    checkOut: ISODate("2027-03-10T12:00:00Z"),
    nights: 3,
    guestsCount: 2,
    totalPrice: 133000,
    status: "pending",
    payments: [],
    createdAt: new Date()
  },
  { writeConcern: { w: "majority" } }
);
```

The price (42,000 + 49,000 + 42,000 KZT) comes from the bucket. On Atlas (a replica set) both steps run in a transaction; on a standalone server, a failed insert is compensated with `$inc: +1`.

## 5.2 Critical evaluation

**Relational design.** A normalized relational model would have nine tables: hotels, room_types, rooms, guests, favorites (join table for M : N), bookings, payments, reviews and availability with one row per room type per night. Nothing would be duplicated, but every frequent read would pay for it: the hotel page joins three tables and computes `AVG(rating)`, the booking list joins bookings with hotels and rooms, and search groups one row per night.

**From ERD to CRD.** Eight entities became six collections: RoomType and Payment were embedded because they are small, bounded and always read with their parent; the favorites join table became a bounded array in guests; Availability became monthly buckets; the large or independently changing entities stayed collections.

**Advantages gained**

- single-document reads for the most frequent pages: the hotel page is one `findOne`, the booking and arrival lists need no `$lookup`;
- atomic reservation of all nights in one document, which prevents double booking without a transaction;
- fewer documents to read in search and a flexible structure for hotels with different amenities and room types.


**Costs accepted**

- duplicated data: hotel name and city in bookings and availability, guest name in bookings, the newest reviews and the rating in hotels;
- harder updates of copies: renaming a hotel needs `updateMany` on two collections, and a review updates two collections;
- weaker consistency across collections: booking and availability, or review and hotel, are two writes that need a transaction or a compensating update;
- more complex queries on bucket arrays and an extra document for stays that cross a month.

**Chosen approach: "a bit of both".** The two most frequent reads, search and the hotel page, are optimized with patterns, while everything else stays a simple referenced design and copies only rarely changing fields. The most performant model (copying prices, photos and ratings into every bucket to make search one query) is not justified for ~120 hotels and ~150 bookings a day; the simplest model would make the hotel page three queries and leave double booking to the application. Growth is handled with indexes and later sharding by city.
