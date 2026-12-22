# AI Usage

**Tools and purpose.** Claude (Anthropic) was used as an assistant: to explain the assignment and criteria, plan and split the work, set up the GitHub repository, draft the English text of Steps 1–5 from our decisions, and generate first versions of the ERD, CRD and the six sample documents. Gemini (Google) was used once to review the drafts against the criteria.

**What we decided and changed ourselves.**

- We chose the topic and replaced the first AI draft (300 hotels, 630 bookings per day) with a new platform that starts in Astana and Almaty; all estimates and frequencies were recalculated for it.
- We edited both diagrams by hand in draw.io: removed captions and extra words, kept only the cardinalities, shortened labels and rearranged boxes.
- Reviewing the drafts, we found and fixed inconsistencies between the steps (document counts without the Bucket pattern, the `$slice` for latest reviews, payments per booking) and changed the Booking–Payment cardinality in the ERD to 1 : 0–3.
- Each of us studied the other member's parts, so both can defend any part of the model.
