# Step 4. Design Patterns

## 4.1 Computed — hotels.ratingAvg, hotels.reviewCount

**Problem.** Search (operation 1) and the hotel page (operation 2) show the rating, about 5 times per second at peak. Without stored values every read aggregates up to 500 reviews.

**Before:** the rating is calculated on every read.
```js
db.reviews.aggregate([ { $match: { hotelId: ObjectId("6650a1f0c1a2b3c4d5e6f001") } },
  { $group: { _id: "$hotelId", ratingAvg: { $avg: "$rating" }, reviewCount: { $sum: 1 } } } ]);
```
**After:** the values are stored in the hotel.
```json
{
  "_id": {"$oid": "6650a1f0c1a2b3c4d5e6f001"}, "name": "Saryarka Grand Hotel", "city": "Astana",
  "stars": 4, "ratingAvg": 4.6, "reviewCount": 128
}
```
**Faster:** operations 1 and 2 read the rating with the hotel, and search sorts by the index `{ city: 1, ratingAvg: -1 }`.
**Price:** every new review (operation 8, ~45/day) also updates the hotel: `newAvg = (ratingAvg × reviewCount + rating) / (reviewCount + 1)`. A rare write pays for a frequent read; a nightly aggregation can repair the values if they ever diverge.

## 4.2 Subset — hotels.latestReviews

**Problem.** The hotel page (operation 2) shows the five newest reviews, while a hotel collects hundreds. Embedding all of them makes the document unbounded; keeping them only in reviews adds a second query to the most frequent page.

**Before:** the page runs a second query.
```js
db.reviews.find({ hotelId: ObjectId("6650a1f0c1a2b3c4d5e6f001") }).sort({ createdAt: -1 }).limit(5);
```
**After:** the five newest reviews are copied into the hotel.
```json
{
  "_id": {"$oid": "6650a1f0c1a2b3c4d5e6f001"}, "name": "Saryarka Grand Hotel", "ratingAvg": 4.6,
  "reviewCount": 128,
  "latestReviews": [
    {
      "reviewId": {"$oid": "6650a5f0c1a2b3c4d5e6f401"}, "guestName": "Aruzhan Bekova", "rating": 5,
      "text": "Spacious Deluxe room...", "createdAt": {"$date": "2027-03-18T09:12:00Z"}
    }
  ]
}
```
**Faster:** operation 2 is one `findOne` by `_id`.
**Price:** each review is stored twice. A new review is added with `$push: { latestReviews: { $each: [review], $position: 0, $slice: 5 } }`, so the array never exceeds 5 items; an edited or deleted review must also be changed in the hotel.

## 4.3 Extended Reference — bookings.hotel, bookings.room, bookings.guest

**Problem.** The guest's bookings (operation 5) show the hotel name and city; today's arrivals (operation 7) show the guest name and room number. With plain ids both lists need `$lookup`.

**Before**
```json
{
  "_id": {"$oid": "6650a4f0c1a2b3c4d5e6f301"}, "guestId": {"$oid": "6650a3f0c1a2b3c4d5e6f201"},
  "hotelId": {"$oid": "6650a1f0c1a2b3c4d5e6f001"}, "roomId": {"$oid": "6650a2f0c1a2b3c4d5e6f101"},
  "status": "completed"
}
```
**After**
```json
{
  "_id": {"$oid": "6650a4f0c1a2b3c4d5e6f301"},
  "guest": {"_id": {"$oid": "6650a3f0c1a2b3c4d5e6f201"}, "fullName": "Aruzhan Bekova"},
  "hotel": {"_id": {"$oid": "6650a1f0c1a2b3c4d5e6f001"}, "name": "Saryarka Grand Hotel", "city": "Astana"},
  "room": {"_id": {"$oid": "6650a2f0c1a2b3c4d5e6f101"}, "number": "305", "roomTypeName": "Deluxe"},
  "status": "completed"
}
```
**Simpler:** operations 5 and 7 are single `find()` queries on bookings. The same copy `hotel: {_id, name, city}` in availability lets search filter by city without reading hotels.
**Price:** renaming a hotel needs `updateMany({ "hotel._id": id }, { $set: { "hotel.name": newName } })` on bookings and availability. Only fields that almost never change are copied; for completed stays the old name is even correct, as on a receipt.

## 4.4 Bucket — availability

**Problem.** Search (operation 1) needs the number of free rooms of each type for every night of the stay. One document per room type per night means 120 × 4 × 365 ≈ 175,000 new documents per year, and a 3-night search reads 3 documents per room type.

**Before:** one document per night.
```json
{
  "hotelId": {"$oid": "6650a1f0c1a2b3c4d5e6f001"}, "roomTypeCode": "DLX",
  "date": {"$date": "2027-03-08T00:00:00Z"}, "roomsAvailable": 1, "price": 49000
}
```
**After:** one document per room type per month.
```json
{
  "hotel": {"_id": {"$oid": "6650a1f0c1a2b3c4d5e6f001"}, "name": "Saryarka Grand Hotel", "city": "Astana"},
  "roomTypeCode": "DLX", "month": "2027-03",
  "days": [
    {"date": {"$date": "2027-03-07T00:00:00Z"}, "roomsAvailable": 6, "price": 42000},
    {"date": {"$date": "2027-03-08T00:00:00Z"}, "roomsAvailable": 1, "price": 49000}
  ]
}
```
**Faster:** operation 1 reads one document per room type for the whole stay (1 instead of 3 for three nights, 1 instead of 31 for a month calendar). Operations 3 and 6 change all nights of a stay with one atomic update of one document, which prevents double booking (query in 5.1).
**Price:** queries work on array elements (`$elemMatch`, `arrayFilters`) and are harder to write; a stay that crosses the end of a month touches two documents and needs a transaction; buckets must be created in advance for every month open for sale.
