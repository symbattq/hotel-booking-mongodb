# Step 3. Finalizing Each Collection

Sample documents use MongoDB Extended JSON (`$oid`, `$date`), so they are valid JSON and can be loaded with `mongoimport` without changes. Prices are in Kazakhstani tenge (KZT). One sample per collection is stored in `data/samples/`.

## 3.1 hotels

| Field | BSON type | Required | Allowed values / range |
|---|---|---|---|
| _id | objectId | yes | — |
| name | string | yes | 3–100 characters |
| city | string | yes | Astana, Almaty, Shymkent, Turkistan |
| stars | int | yes | 1–5 |
| address | object | yes | street (string, required), district (string), location {lat, lng} (double) |
| amenities | array of string | no | at most 20 items |
| managerEmail | string | yes | valid e-mail |
| roomTypes | array of object | yes | 1–6 items; each: code (STD, DLX, STE, FAM, ECO, PRS), name, capacity 1–6, basePrice > 0, bedType, amenities[] |
| ratingAvg | double | yes | 0–5 (Computed) |
| reviewCount | int | yes | ≥ 0 (Computed) |
| latestReviews | array of object | yes | at most 5 items; reviewId, guestName, rating 1–5, text, createdAt (Subset) |
| createdAt | date | yes | — |

**Sample document**
```json
{
  "_id": {
    "$oid": "6650a1f0c1a2b3c4d5e6f001"
  },
  "name": "Saryarka Grand Hotel",
  "city": "Astana",
  "stars": 4,
  "address": {
    "street": "Kabanbay Batyr Ave 15",
    "district": "Yesil",
    "location": {
      "lat": 51.1283,
      "lng": 71.4305
    }
  },
  "amenities": [
    "wifi",
    "breakfast",
    "parking",
    "gym",
    "airport-shuttle"
  ],
  "managerEmail": "manager@saryarkagrand.kz",
  "roomTypes": [
    {
      "code": "STD",
      "name": "Standard",
      "capacity": 2,
      "basePrice": 28000,
      "bedType": "queen",
      "amenities": [
        "wifi",
        "tv"
      ]
    },
    {
      "code": "DLX",
      "name": "Deluxe",
      "capacity": 2,
      "basePrice": 42000,
      "bedType": "king",
      "amenities": [
        "wifi",
        "tv",
        "minibar",
        "city-view"
      ]
    },
    {
      "code": "STE",
      "name": "Suite",
      "capacity": 4,
      "basePrice": 75000,
      "bedType": "king",
      "amenities": [
        "wifi",
        "tv",
        "minibar",
        "bathtub",
        "living-room"
      ]
    }
  ],
  "ratingAvg": 4.6,
  "reviewCount": 128,
  "latestReviews": [
    {
      "reviewId": {
        "$oid": "6650a5f0c1a2b3c4d5e6f401"
      },
      "guestName": "Aruzhan Bekova",
      "rating": 5,
      "text": "Spacious Deluxe room with a great view of the Baiterek. Fast check-in.",
      "createdAt": {
        "$date": "2027-03-18T09:12:00Z"
      }
    },
    {
      "reviewId": {
        "$oid": "6650a5f0c1a2b3c4d5e6f3f7"
      },
      "guestName": "Daniyar Seitkali",
      "rating": 4,
      "text": "Good breakfast, but the parking was full in the evening.",
      "createdAt": {
        "$date": "2027-03-15T20:40:00Z"
      }
    },
    {
      "reviewId": {
        "$oid": "6650a5f0c1a2b3c4d5e6f3e2"
      },
      "guestName": "Elena Kim",
      "rating": 5,
      "text": "Quiet room and very helpful staff at the reception.",
      "createdAt": {
        "$date": "2027-03-11T08:05:00Z"
      }
    }
  ],
  "createdAt": {
    "$date": "2026-09-01T10:00:00Z"
  }
}
```

**Operations:** 1 (search shows name, stars, rating and starting price), 2 (hotel page, one read), 8 (new review updates ratingAvg, reviewCount, latestReviews).

**Planned indexes**
- `{ city: 1, ratingAvg: -1 }` — operation 1: hotels of a city sorted by rating.
- `_id` (default) — operation 2: open one hotel page.

**Growth check:** every array is bounded. `roomTypes` has at most 6 items and `amenities` at most 20, both enforced by the validator. `latestReviews` is kept at 5 items with `$push` + `$each` + `$slice: -5`, so each new review replaces the oldest one. The document stays around 5 KB for the whole life of the hotel.

## 3.2 rooms

| Field | BSON type | Required | Allowed values / range |
|---|---|---|---|
| _id | objectId | yes | — |
| hotelId | objectId | yes | reference to hotels |
| number | string | yes | unique within a hotel, e.g. "305" |
| floor | int | yes | 0–60 |
| roomTypeCode | string | yes | one of the hotel's roomTypes codes |
| status | string | yes | available, cleaning, maintenance |

**Sample document**
```json
{
  "_id": {
    "$oid": "6650a2f0c1a2b3c4d5e6f101"
  },
  "hotelId": {
    "$oid": "6650a1f0c1a2b3c4d5e6f001"
  },
  "number": "305",
  "floor": 3,
  "roomTypeCode": "DLX",
  "status": "available"
}
```

**Operations:** 3 (a free room of the booked type is assigned to the booking).

**Planned indexes**
- `{ hotelId: 1, number: 1 }` unique — no two rooms with the same number in one hotel.
- `{ hotelId: 1, roomTypeCode: 1, status: 1 }` — operation 3: find an available room of the booked type.

**Growth check:** no arrays. The collection grows only when hotels join, by 20–80 small documents per hotel.

## 3.3 guests

| Field | BSON type | Required | Allowed values / range |
|---|---|---|---|
| _id | objectId | yes | — |
| fullName | string | yes | 2–100 characters |
| email | string | yes | valid e-mail, unique |
| phone | string | no | international format, e.g. +7701… |
| country | string | yes | — |
| registeredAt | date | yes | — |
| favoriteHotelIds | array of objectId | no | at most 50 items, references to hotels |

**Sample document**
```json
{
  "_id": {
    "$oid": "6650a3f0c1a2b3c4d5e6f201"
  },
  "fullName": "Aruzhan Bekova",
  "email": "aruzhan.bekova@mail.kz",
  "phone": "+77015553412",
  "country": "Kazakhstan",
  "registeredAt": {
    "$date": "2026-11-20T16:25:00Z"
  },
  "favoriteHotelIds": [
    {
      "$oid": "6650a1f0c1a2b3c4d5e6f001"
    },
    {
      "$oid": "6650a1f0c1a2b3c4d5e6f014"
    }
  ]
}
```

**Operations:** 3 (the guest is identified before booking), 5 (the guest's bookings are found by guest id).

**Planned indexes**
- `{ email: 1 }` unique — a guest signs in by e-mail before operations 3 and 5; one account per e-mail.

**Growth check:** `favoriteHotelIds` is limited to 50 items by the validator (`maxItems: 50`); the application adds a hotel with `$addToSet` only while the array has fewer than 50 items.

## 3.4 bookings

| Field | BSON type | Required | Allowed values / range |
|---|---|---|---|
| _id | objectId | yes | — |
| guest | object | yes | _id (objectId), fullName (string) — Extended Reference |
| hotel | object | yes | _id (objectId), name, city — Extended Reference |
| room | object | yes | _id (objectId), number, roomTypeName — Extended Reference |
| checkIn | date | yes | — |
| checkOut | date | yes | after checkIn |
| nights | int | yes | 1–30 |
| guestsCount | int | yes | 1–6 |
| totalPrice | double | yes | > 0 |
| status | string | yes | pending, confirmed, cancelled, completed |
| payments | array of object | yes | 0–3 items; amount > 0, method (card, kaspi, cash), status (paid, refunded, failed), paidAt |
| createdAt | date | yes | — |

**Sample document**
```json
{
  "_id": {
    "$oid": "6650a4f0c1a2b3c4d5e6f301"
  },
  "guest": {
    "_id": {
      "$oid": "6650a3f0c1a2b3c4d5e6f201"
    },
    "fullName": "Aruzhan Bekova"
  },
  "hotel": {
    "_id": {
      "$oid": "6650a1f0c1a2b3c4d5e6f001"
    },
    "name": "Saryarka Grand Hotel",
    "city": "Astana"
  },
  "room": {
    "_id": {
      "$oid": "6650a2f0c1a2b3c4d5e6f101"
    },
    "number": "305",
    "roomTypeName": "Deluxe"
  },
  "checkIn": {
    "$date": "2027-03-14T14:00:00Z"
  },
  "checkOut": {
    "$date": "2027-03-17T12:00:00Z"
  },
  "nights": 3,
  "guestsCount": 2,
  "totalPrice": 126000,
  "status": "completed",
  "payments": [
    {
      "amount": 126000,
      "method": "kaspi",
      "status": "paid",
      "paidAt": {
        "$date": "2027-02-28T11:47:00Z"
      }
    }
  ],
  "createdAt": {
    "$date": "2027-02-28T11:45:00Z"
  }
}
```

**Operations:** 3 (create), 4 (add a payment and confirm), 5 (guest's bookings), 6 (cancel), 7 (today's arrivals), 10 (monthly report).

**Planned indexes**
- `{ "guest._id": 1, checkIn: -1 }` — operation 5: a guest's bookings, newest first.
- `{ "hotel._id": 1, checkIn: 1, status: 1 }` — operations 7 and 10: bookings of one hotel for a date or a month.

**Growth check:** `payments` holds at most 3 items (payment, change, refund), enforced by `maxItems: 3`. The collection itself grows by about 150 documents per day, which is why bookings are a separate collection and not an array inside hotels or guests.

## 3.5 reviews

| Field | BSON type | Required | Allowed values / range |
|---|---|---|---|
| _id | objectId | yes | — |
| hotelId | objectId | yes | reference to hotels |
| guestId | objectId | yes | reference to guests |
| bookingId | objectId | yes | reference to bookings, unique |
| rating | int | yes | 1–5 |
| text | string | no | at most 2000 characters |
| createdAt | date | yes | — |

**Sample document**
```json
{
  "_id": {
    "$oid": "6650a5f0c1a2b3c4d5e6f401"
  },
  "hotelId": {
    "$oid": "6650a1f0c1a2b3c4d5e6f001"
  },
  "guestId": {
    "$oid": "6650a3f0c1a2b3c4d5e6f201"
  },
  "bookingId": {
    "$oid": "6650a4f0c1a2b3c4d5e6f301"
  },
  "rating": 5,
  "text": "Spacious Deluxe room with a great view of the Baiterek. Fast check-in.",
  "createdAt": {
    "$date": "2027-03-18T09:12:00Z"
  }
}
```

**Operations:** 8 (leave a review), 2 (the "all reviews" link on the hotel page).

**Planned indexes**
- `{ bookingId: 1 }` unique — operation 8: one review per completed booking.
- `{ hotelId: 1, createdAt: -1 }` — the full list of a hotel's reviews, newest first.

**Growth check:** no arrays. The collection grows by ~45 reviews per day; only the newest five are copied into the hotel.

## 3.6 availability

| Field | BSON type | Required | Allowed values / range |
|---|---|---|---|
| _id | objectId | yes | — |
| hotel | object | yes | _id (objectId), name, city — Extended Reference |
| roomTypeCode | string | yes | STD, DLX, STE, FAM, ECO, PRS |
| month | string | yes | format "YYYY-MM" |
| days | array of object | yes | 28–31 items; date, roomsAvailable ≥ 0, price > 0 (Bucket) |

**Sample document** (in the report `days` is shortened to 3 of 31 elements; the full document is in `data/samples/availability.json`)
```json
{
  "_id": {
    "$oid": "6650a6f0c1a2b3c4d5e6f501"
  },
  "hotel": {
    "_id": {
      "$oid": "6650a1f0c1a2b3c4d5e6f001"
    },
    "name": "Saryarka Grand Hotel",
    "city": "Astana"
  },
  "roomTypeCode": "DLX",
  "month": "2027-03",
  "days": [
    {
      "date": {
        "$date": "2027-03-07T00:00:00Z"
      },
      "roomsAvailable": 6,
      "price": 42000
    },
    {
      "date": {
        "$date": "2027-03-08T00:00:00Z"
      },
      "roomsAvailable": 1,
      "price": 49000
    },
    {
      "date": {
        "$date": "2027-03-09T00:00:00Z"
      },
      "roomsAvailable": 6,
      "price": 42000
    }
  ]
}
```

**Operations:** 1 (search: free rooms in a city for given dates), 3 and 6 (booking decreases and cancellation increases `roomsAvailable`), 9 (manager changes prices or availability).

**Planned indexes**
- `{ "hotel.city": 1, month: 1, roomTypeCode: 1 }` — operation 1: all buckets of one city and month.
- `{ "hotel._id": 1, roomTypeCode: 1, month: 1 }` unique — operations 3, 6, 9: exactly one bucket per room type per month.

**Growth check:** this is the Bucket pattern. Instead of one document per room type per night (~1.5 million documents per year after one year), one document holds one month, so `days` never has more than 31 items (`maxItems: 31`) and each document stays around 2 KB. New months get new documents. Buckets older than 12 months are not needed for search and can be moved to an `availability_archive` collection.
