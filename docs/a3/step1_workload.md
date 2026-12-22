# Step 1. Application Workload

## 1.1 Scenario

The system is a new hotel booking platform that launches in Astana and Almaty and plans to add Shymkent and Turkistan during its first year. Guests search for hotels by city and travel dates, compare prices and ratings, book and pay online and leave a review. Hotel managers maintain room types, prices and availability and track their bookings. As a young platform, the business depends on a fast and pleasant search that turns visitors into customers, and on reliable booking: a room must never be sold twice for the same night, and a confirmed booking or payment must never be lost. The model is designed for the size expected after one year.

## 1.2 Data size estimates

| Entity | At launch | After 1 year | Size of one document | Reasoning |
|---|---|---|---|---|
| hotels | 40 | 120 | ~5 KB | 20 partner hotels in each of 2 cities at launch; 4 cities with ~30 hotels each after a year. Includes embedded room types and the 5 latest reviews |
| rooms | 1,400 | 4,200 | ~0.5 KB | ~35 rooms per hotel on average |
| guests | 3,000 | 25,000 | ~1 KB | early users from marketing, then ~60 registrations per day |
| bookings | 2,000 | 35,000 | ~1.5 KB | grows from ~30 to ~150 bookings per day during the year, ~90 per day on average × 365 |
| reviews | 600 | 10,500 | ~0.8 KB | ~30 % of completed bookings get a review |
| availability | 1,900 | 6,000 | ~2 KB | one document per room type per month (Bucket): hotels × ~4 room types × 12 months open for sale |

## 1.3 Operations (ranked, frequencies for the end of the first year)

At ~150 bookings per day and ~2 % conversion there are ~7,500 visits per day with ~3 searches each, so about 22,500 searches per day: ~0.3 per second on average and ~2 per second at the evening peak.

| # | Operation | Type | Frequency | Requirement |
|---|---|---|---|---|
| 1 | Search hotels with free rooms in a city for given dates | read | ~2/s at peak | under 200 ms; availability must be fresh |
| 2 | Show a hotel page with room types, rating and the latest reviews | read | ~3/s at peak | under 100 ms |
| 3 | Create a booking and reserve the room | write | ~150/day | durable (write concern majority); atomic, no double booking |
| 4 | Pay for a booking | write | ~140/day | durable, must never be lost |
| 5 | Show a guest's list of bookings | read | ~500/day | under 200 ms |
| 6 | Cancel a booking and release the room | write | ~15/day | durable, atomic |
| 7 | Show a manager today's arrivals for the hotel | read | ~300/day | fresh data |
| 8 | Leave a review and update the hotel rating | write | ~45/day | durable |
| 9 | Update prices or availability of a room type | write | ~100/day | durable |
| 10 | Monthly occupancy and revenue report for a hotel | read | ~120/month | under 3 s |

Search is ranked first because it runs far more often than any write and decides whether a visitor becomes a customer; booking and payment come next because they are the operations whose failure costs money and trust.
