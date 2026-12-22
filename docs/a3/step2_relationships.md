# Step 2. Entities and Relationships

## 2.1 Entities

The domain has eight entities: Hotel, RoomType, Room, Guest, Booking, Payment, Review and Availability. Their main attributes and all relationships with their cardinalities are shown in the conceptual Entity–Relationship Diagram (Figure 1).

![Figure 1. Conceptual Entity–Relationship Diagram](ERD.drawio.png)

*Figure 1. Conceptual Entity–Relationship Diagram*

## 2.2 Relationships and decisions

Each paragraph answers the three questions: is the related data read together with the parent, is it queried on its own, and does it change independently.

**Hotel — RoomType (1 : 3–6) → EMBED.** Room types are read with the hotel on every hotel page (operation 2) and in search results for the starting price (operation 1). They are never queried without their hotel, change rarely and only together with it, and the list is small and bounded. **Decision: embed room types as an array in the hotel.**

**Hotel — Room (1 : 20–80) → REFERENCE.** Guests choose a room type, so individual rooms are not shown on the hotel page. Rooms are queried by their own fields (a manager looks for rooms with status "cleaning"), and the status changes several times a day; embedding would rewrite the large hotel document read three times per second. **Decision: a rooms collection with a hotelId reference.**

**RoomType — Availability (1 : 365/year, unbounded) → REFERENCE + Bucket.** Availability is read on every search, but only for the requested dates. It is queried by city, date and free rooms, and changes with every booking and cancellation. One document per room type per night would mean about 175,000 documents per year (120 hotels × 4 types × 365 nights). **Decision: an availability collection with one document per room type per month holding up to 31 days (Bucket), with a copy of the hotel name and city for search.**

**Guest — Booking (1 : 0–20) → REFERENCE.** Bookings are read on a separate "My bookings" page (operation 5), are also queried by hotel and date (operations 7, 10), change on their own (paid, cancelled, completed) and grow with every trip. **Decision: a bookings collection referencing the guest, with a copy of the guest name (Extended Reference) for the arrivals list.**

**Hotel — Booking (1 : 1000+/year, unbounded) → REFERENCE.** Embedding would put an unbounded array into the most frequently read document; bookings are queried by date and status and change independently of the hotel. Lists of bookings must still show the hotel name and city. **Decision: reference the hotel and copy {name, city} into the booking (Extended Reference); the room is stored the same way as {_id, number, roomTypeName}.**

**Booking — Payment (1 : 0–3) → EMBED.** A payment is always shown with its booking and never queried alone. A pending booking has no payment, a paid one usually one, sometimes a second after a change or refund. Payment and booking status must change atomically. **Decision: embed payments as an array in the booking, at most 3 items.**

**Hotel — Review (1 : 0–500, unbounded) → REFERENCE + Subset + Computed.** The hotel page needs only the rating, the number of reviews and the five newest reviews, while the full history grows to hundreds and is read on a separate page. **Decision: a reviews collection (hotelId, guestId, bookingId); the five newest reviews are copied into the hotel (Subset) together with ratingAvg and reviewCount (Computed).**

**Guest — Hotel (M : N) → array of references.** Stays are already covered by bookings. As favorites, a guest saves up to about 50 hotels, while a hotel can be saved by thousands of guests, so the array belongs on the guest side. **Decision: favoriteHotelIds in the guest, at most 50 items.**

**RoomType — Room (1 : 5–30) → REFERENCE by code.** A room is read and updated on its own, and its type is needed only to find a free room of the booked type (operation 3). **Decision: each room stores roomTypeCode, the code of an embedded room type of its hotel.**

**Room — Booking (1 : 0–150/year, unbounded) → REFERENCE + Extended Reference.** Bookings of a room grow every year and are never read from the room. Lists of bookings need only the room number and type name, which rarely change. **Decision: the booking stores room {_id, number, roomTypeName}.**

**Guest — Review (1 : 0–20) and Booking — Review (1 : 0..1) → REFERENCE.** Reviews are read per hotel, not per guest or booking, and a guest's reviews grow over time. One review per completed stay must be guaranteed. **Decision: the review stores guestId and bookingId; a unique index on bookingId allows at most one review per booking.**

## 2.3 Collection Relationship Diagram

The final MongoDB design is shown in the Collection Relationship Diagram (Figure 2). Unlike the ERD, it has six collections instead of eight entities: RoomType and Payment are embedded, and Availability is stored as monthly buckets.


![Figure 2. Collection Relationship Diagram](CRD.drawio.png)

*Figure 2. Collection Relationship Diagram (MongoDB)*
