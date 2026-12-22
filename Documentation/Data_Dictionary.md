# Data Dictionary

| Field | Description | Example / Type |
|---|---|---|
| Session_ID | Unique identifier for each website session | S00001 |
| Customer_ID | Synthetic unique customer identifier | C00001 |
| Session_Date | Date of the website session | Date |
| Channel | Acquisition channel | Organic Search, Paid Search, Social Media, Email, Referral |
| Campaign | Campaign attributed to the session | Text |
| Device | Device used | Mobile, Desktop, Tablet |
| Region | Geographic market | City |
| Landing_Page | First page visited | URL path |
| Session_Duration_Min | Session duration in minutes | Integer |
| Pages_Viewed | Number of pages viewed | Integer |
| Visited | Visit indicator; every row is a visit | 1 |
| Signed_Up | Signup event indicator | 1 or 0 |
| Purchased | Purchase event indicator | 1 or 0 |
| Revenue_INR | Revenue attributed to the session | INR; zero without purchase |

**Grain:** One row per website session. The sample contains 10,000 sessions and uses synthetic, non-personal data.
