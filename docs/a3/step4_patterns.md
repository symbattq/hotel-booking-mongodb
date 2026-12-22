# Step 4. Design Patterns

The model uses four schema design patterns. Each one was added because of a specific operation from Step 1, and each one has a price, usually data that is stored twice and must be kept consistent. "Before" shows the document as it would look with plain references only; "after" shows the final model. Long values are shortened with `...`.

## 4.1 Computed pattern — hotels.ratingAvg and hotels.reviewCount

**Problem.** Operation 1 (search) shows the rating of every hotel in the result list, and operation 2 (hotel page) shows the rating and the number of reviews. Without stored values, both would have to aggregate all reviews of a hotel on every read: about 2 searches and 3 hotel pages per second at peak, each scanning up to 500 reviews.

**Before**
```json
{
  "_id": { "$oid": "6650a1f0c1a2b3c4d5e6f001" },
  "name": "Saryarka Grand Hotel",
  "city": "Astana",
  "stars": 4
}
```
The rating is calculated on every read:
```js
db.reviews.aggregate([
  { $match: { hotelId: ObjectId("6650a1f0c1a2b3c4d5e6f001") } },
  { $group: { _id: "$hotelId", ratingAvg: { $avg: "$rating" }, reviewCount: { $sum: 1 } } }
]);
```

**After**
```json
{
  "_id": { "$oid": "6650a1f0c1a2b3c4d5e6f001" },
  "name": "Saryarka Grand Hotel",
  "city": "Astana",
  "stars": 4,
  "ratingAvg": 4.6,
  "reviewCount": 128
}
```

**Operation that becomes faster:** 1 and 2. The rating is read together with the hotel in one query, and search can sort by `ratingAvg` using the index `{ city: 1, ratingAvg: -1 }`.

**Price:** every new review (operation 8, ~45 per day) must also update the hotel. The new average is calculated from the old one: `newAvg = (ratingAvg × reviewCount + rating) / (reviewCount + 1)`. The write is rare, the read is frequent, so the trade-off is worth it. If the two updates ever diverge, a nightly aggregation can recalculate the values from the reviews collection.

## 4.2 Subset pattern — hotels.latestReviews

**Problem.** The hotel page (operation 2) shows the five newest reviews. Over time a hotel collects hundreds of reviews. Embedding all of them would make the hotel document grow without limit; keeping them only in the reviews collection would add a second query to the most frequently read page.

**Before** (reviews only in their own collection)
```json
{
  "_id": { "$oid": "6650a1f0c1a2b3c4d5e6f001" },
  "name": "Saryarka Grand Hotel",
  "ratingAvg": 4.6,
  "reviewCount": 128
}
```
The page needs a second query:
```js
db.reviews.find({ hotelId: ObjectId("6650a1f0c1a2b3c4d5e6f001") })
  .sort({ createdAt: -1 }).limit(5);
```

**After**
```json
{
  "_id": { "$oid": "6650a1f0c1a2b3c4d5e6f001" },
  "name": "Saryarka Grand Hotel",
  "ratingAvg": 4.6,
  "reviewCount": 128,
  "latestReviews": [
    { "reviewId": { "$oid": "6650a5f0c1a2b3c4d5e6f401" }, "guestName": "Aruzhan Bekova", "rating": 5,
      "text": "Spacious Deluxe room with a great view of the Baiterek...", "createdAt": { "$date": "2027-03-18T09:12:00Z" } },
    { "reviewId": { "$oid": "6650a5f0c1a2b3c4d5e6f3f7" }, "guestName": "Daniyar Seitkali", "rating": 4,
      "text": "Good breakfast, but the parking was full...", "createdAt": { "$date": "2027-03-15T20:40:00Z" } }
  ]
}
```

**Operation that becomes faster:** 2. The whole hotel page is one `findOne` by `_id`, with no second query.

**Price:** each review is stored twice, in reviews and in the hotel. A new review is pushed with `$push: { latestReviews: { $each: [review], $position: 0, $slice: 5 } }`, so the array never exceeds 5 items. If a guest edits or deletes a review, the copy in the hotel must be updated too. This is rare.

## 4.3 Extended Reference pattern — bookings.hotel, bookings.room, bookings.guest

**Problem.** The guest's list of bookings (operation 5) shows the hotel name and city for each booking, and the manager's arrivals list (operation 7) shows the guest's name and the room number. With plain references, each of these lists needs a `$lookup` into hotels, guests or rooms.

**Before**
```json
{
  "_id": { "$oid": "6650a4f0c1a2b3c4d5e6f301" },
  "guestId": { "$oid": "6650a3f0c1a2b3c4d5e6f201" },
  "hotelId": { "$oid": "6650a1f0c1a2b3c4d5e6f001" },
  "roomId": { "$oid": "6650a2f0c1a2b3c4d5e6f101" },
  "checkIn": { "$date": "2027-03-14T14:00:00Z" },
  "status": "completed"
}
```

**After**
```json
{
  "_id": { "$oid": "6650a4f0c1a2b3c4d5e6f301" },
  "guest": { "_id": { "$oid": "6650a3f0c1a2b3c4d5e6f201" }, "fullName": "Aruzhan Bekova" },
  "hotel": { "_id": { "$oid": "6650a1f0c1a2b3c4d5e6f001" }, "name": "Saryarka Grand Hotel", "city": "Astana" },
  "room": { "_id": { "$oid": "6650a2f0c1a2b3c4d5e6f101" }, "number": "305", "roomTypeName": "Deluxe" },
  "checkIn": { "$date": "2027-03-14T14:00:00Z" },
  "status": "completed"
}
```

**Operations that become simpler:** 5 and 7 are single `find()` queries on bookings, with no `$lookup`. The same pattern is used in availability (`hotel: {_id, name, city}`), so search (operation 1) can filter by city without reading hotels first.

**Price:** the hotel name and city, the guest name and the room number are copied into every booking. If a hotel is renamed, all its bookings must be updated with `updateMany({ "hotel._id": ... }, { $set: { "hotel.name": ... } })`. We copy only fields that almost never change. For old completed bookings, keeping the name that was valid at the time of the stay is even correct, as on a receipt.

## 4.4 Bucket pattern — availability

**Problem.** Search (operation 1) must know how many rooms of each type are free on each night of the requested stay. One document per room type per night would mean 120 hotels × 4 room types × 365 nights ≈ 175,000 new documents per year, and a 3-night search would read 3 documents for every room type of every hotel in the city.

**Before** (one document per night)
```json
{ "hotelId": { "$oid": "6650a1f0c1a2b3c4d5e6f001" }, "roomTypeCode": "DLX", "date": { "$date": "2027-03-07T00:00:00Z" }, "roomsAvailable": 6, "price": 42000 }
{ "hotelId": { "$oid": "6650a1f0c1a2b3c4d5e6f001" }, "roomTypeCode": "DLX", "date": { "$date": "2027-03-08T00:00:00Z" }, "roomsAvailable": 1, "price": 49000 }
{ "hotelId": { "$oid": "6650a1f0c1a2b3c4d5e6f001" }, "roomTypeCode": "DLX", "date": { "$date": "2027-03-09T00:00:00Z" }, "roomsAvailable": 6, "price": 42000 }
```

**After** (one document per room type per month)
```json
{
  "_id": { "$oid": "6650a6f0c1a2b3c4d5e6f501" },
  "hotel": { "_id": { "$oid": "6650a1f0c1a2b3c4d5e6f001" }, "name": "Saryarka Grand Hotel", "city": "Astana" },
  "roomTypeCode": "DLX",
  "month": "2027-03",
  "days": [
    { "date": { "$date": "2027-03-07T00:00:00Z" }, "roomsAvailable": 6, "price": 42000 },
    { "date": { "$date": "2027-03-08T00:00:00Z" }, "roomsAvailable": 1, "price": 49000 },
    { "date": { "$date": "2027-03-09T00:00:00Z" }, "roomsAvailable": 6, "price": 42000 }
  ]
}
```

**Operations that become faster:** 1 reads one document per room type for the whole stay, about 30 times fewer documents. 3 and 6 reserve or release a night with one atomic update of one document, which also prevents double booking:
```js
db.availability.updateOne(
  { "hotel._id": ObjectId("6650a1f0c1a2b3c4d5e6f001"), roomTypeCode: "DLX", month: "2027-03",
    days: { $elemMatch: { date: ISODate("2027-03-08T00:00:00Z"), roomsAvailable: { $gt: 0 } } } },
  { $inc: { "days.$.roomsAvailable": -1 } }
);
```
If no room is left, the filter matches nothing, `modifiedCount` is 0 and the booking is refused.

**Price:** queries and updates must work with array elements (`$elemMatch`, the positional operator `$`) instead of plain fields, which makes them harder to write. A stay that crosses the end of a month touches two documents, so its update needs a transaction. New bucket documents must be created in advance for every month that is open for sale.
