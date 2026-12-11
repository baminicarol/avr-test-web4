# Test key: avr-test-web4 (Website 4: Responsive layout and file links)

Fictional agency: Cedar Hollow Community Services. Site address: https://avr-test-web4.netlify.app

Expected overall result: **one difference** (agency phone), quoting the sidebar sentence on index.html: "Call our main line at 613-555-0147."
Everything else matches. In the evidence frame opened at 1366px wide the sidebar is visible and the quote highlights (the sidebar is hidden below 1100px). Clicking "Download our program calendar" (calendar.pdf) or "See our service area map" (map.png) opens the file in a new tab and the frame stays on index.html.

The 211 listing has 8 items: 1 agency, 2 sites, 2 programs, 3 program-at-site entries (Program 1 at Site 1, Program 1 at Site 2, Program 2 at Site 1).

Notes: "Page it is on" ignores the footer. "N/A" means the field does not exist at that level, so nothing is entered and nothing is compared.

## 1. Agency: Cedar Hollow Community Services

| Field | Value to enter in the 211 listing | Value on the website | Page it is on (main page only, ignore the footer) | Expected scanner result |
|---|---|---|---|---|
| name | Cedar Hollow Community Services | Cedar Hollow Community Services | index.html | match |
| phone | 613-555-0142 | 613-555-0147 (sentence: "Call our main line at 613-555-0147.") | index.html (sidebar only; appears nowhere else) | difference |
| website | https://avr-test-web4.netlify.app | https://avr-test-web4.netlify.app | contact.html | match |
| email | QualityControl@iCarol.com | QualityControl@iCarol.com | contact.html | match |
| address | 214 Birchwood Avenue, Riverton, Ontario | 214 Birchwood Avenue, Riverton, Ontario | contact.html | match |
| hours | Monday to Friday, 9:00 AM to 4:30 PM | Monday to Friday, 9:00 AM to 4:30 PM | index.html (sidebar); also hours.html (sidebar) | match |
| description | Cedar Hollow Community Services helps neighbours in the Riverton area meet basic needs. We offer food, winter heating help, and friendly referrals to other local supports. Our staff and volunteers have served the community since 1998. | Same text | about.html | match |
| eligibility | Anyone living in Riverton or Harbourview who needs help with food or heating costs can use our services. | Same text | about.html | match |
| intake | To apply, call or visit during office hours to book a short intake appointment with a staff member. | Same text | index.html (sidebar); also hours.html (sidebar) | match |
| documents | Please bring photo identification and one recent proof of address. | Same text | about.html | match |
| services | Food assistance, winter heating assistance, and information and referral. | Same text | about.html (also index.html) | match |

## 2. Site 1: Cedar Hollow North Branch

| Field | Value to enter in the 211 listing | Value on the website | Page it is on (main page only, ignore the footer) | Expected scanner result |
|---|---|---|---|---|
| name | Cedar Hollow North Branch | Cedar Hollow North Branch | locations.html | match |
| phone | 613-555-0118 | 613-555-0118 | locations.html | match |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | 88 Larch Street, Riverton, Ontario | 88 Larch Street, Riverton, Ontario | locations.html | match |
| hours | Monday to Friday, 8:30 AM to 4:00 PM | Monday to Friday, 8:30 AM to 4:00 PM | locations.html (also hours.html) | match |
| description | N/A | N/A | N/A | N/A |
| eligibility | N/A | N/A | N/A | N/A |
| intake | N/A | N/A | N/A | N/A |
| documents | N/A | N/A | N/A | N/A |
| services | N/A | N/A | N/A | N/A |

## 3. Site 2: Cedar Hollow Harbourview Branch

| Field | Value to enter in the 211 listing | Value on the website | Page it is on (main page only, ignore the footer) | Expected scanner result |
|---|---|---|---|---|
| name | Cedar Hollow Harbourview Branch | Cedar Hollow Harbourview Branch | locations.html | match |
| phone | 613-555-0127 | 613-555-0127 | locations.html | match |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | 305 Quay Road, Harbourview, Ontario | 305 Quay Road, Harbourview, Ontario | locations.html | match |
| hours | Tuesday to Saturday, 10:00 AM to 6:00 PM | Tuesday to Saturday, 10:00 AM to 6:00 PM | locations.html (also hours.html) | match |
| description | N/A | N/A | N/A | N/A |
| eligibility | N/A | N/A | N/A | N/A |
| intake | N/A | N/A | N/A | N/A |
| documents | N/A | N/A | N/A | N/A |
| services | N/A | N/A | N/A | N/A |

## 4. Program 1: Community Food Pantry

| Field | Value to enter in the 211 listing | Value on the website | Page it is on (main page only, ignore the footer) | Expected scanner result |
|---|---|---|---|---|
| name | Community Food Pantry | Community Food Pantry | programs.html | match |
| phone | N/A | N/A | N/A | N/A |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | N/A | N/A | N/A | N/A |
| hours | Monday to Saturday, 10:00 AM to 3:00 PM | Monday to Saturday, 10:00 AM to 3:00 PM | programs.html | match |
| description | The Community Food Pantry gives households a weekly box of groceries, including fresh produce and pantry staples. | Same text | programs.html | match |
| eligibility | Households with an income below the local low-income cutoff may visit once each week. | Same text | programs.html | match |
| intake | Register at the front desk on your first visit; no appointment is needed. | Same text | programs.html | match |
| documents | Bring photo identification for every adult in the household. | Same text | programs.html | match |
| services | N/A | N/A | N/A | N/A |

## 5. Program 2: Winter Warmth Assistance

| Field | Value to enter in the 211 listing | Value on the website | Page it is on (main page only, ignore the footer) | Expected scanner result |
|---|---|---|---|---|
| name | Winter Warmth Assistance | Winter Warmth Assistance | programs.html | match |
| phone | N/A | N/A | N/A | N/A |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | N/A | N/A | N/A | N/A |
| hours | Monday to Thursday, 1:00 PM to 4:00 PM | Monday to Thursday, 1:00 PM to 4:00 PM | programs.html | match |
| description | Winter Warmth Assistance helps households pay heating bills and arranges emergency fuel deliveries during the cold season. | Same text | programs.html | match |
| eligibility | Renters and homeowners who have received a heating shutoff or low-fuel notice may apply. | Same text | programs.html | match |
| intake | Book an appointment with a program worker, then complete a short application at that visit. | Same text | programs.html | match |
| documents | Bring your latest heating bill or fuel notice, and proof of income. | Same text | programs.html | match |
| services | N/A | N/A | N/A | N/A |

## 6. Program-at-site: Community Food Pantry at Cedar Hollow North Branch (Program 1 at Site 1)

| Field | Value to enter in the 211 listing | Value on the website | Page it is on (main page only, ignore the footer) | Expected scanner result |
|---|---|---|---|---|
| name | Community Food Pantry at Cedar Hollow North Branch | Community Food Pantry at Cedar Hollow North Branch | programs.html (also locations.html, hours.html) | match |
| phone | N/A | N/A | N/A | N/A |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | N/A | N/A | N/A | N/A |
| hours | Monday, Wednesday and Friday, 10:00 AM to 2:00 PM | Monday, Wednesday and Friday, 10:00 AM to 2:00 PM | programs.html (also locations.html, hours.html) | match |
| description | N/A | N/A | N/A | N/A |
| eligibility | N/A | N/A | N/A | N/A |
| intake | N/A | N/A | N/A | N/A |
| documents | N/A | N/A | N/A | N/A |
| services | N/A | N/A | N/A | N/A |

## 7. Program-at-site: Community Food Pantry at Cedar Hollow Harbourview Branch (Program 1 at Site 2)

| Field | Value to enter in the 211 listing | Value on the website | Page it is on (main page only, ignore the footer) | Expected scanner result |
|---|---|---|---|---|
| name | Community Food Pantry at Cedar Hollow Harbourview Branch | Community Food Pantry at Cedar Hollow Harbourview Branch | programs.html (also locations.html, hours.html) | match |
| phone | N/A | N/A | N/A | N/A |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | N/A | N/A | N/A | N/A |
| hours | Thursday and Saturday, 11:00 AM to 3:00 PM | Thursday and Saturday, 11:00 AM to 3:00 PM | programs.html (also locations.html, hours.html) | match |
| description | N/A | N/A | N/A | N/A |
| eligibility | N/A | N/A | N/A | N/A |
| intake | N/A | N/A | N/A | N/A |
| documents | N/A | N/A | N/A | N/A |
| services | N/A | N/A | N/A | N/A |

## 8. Program-at-site: Winter Warmth Assistance at Cedar Hollow North Branch (Program 2 at Site 1)

| Field | Value to enter in the 211 listing | Value on the website | Page it is on (main page only, ignore the footer) | Expected scanner result |
|---|---|---|---|---|
| name | Winter Warmth Assistance at Cedar Hollow North Branch | Winter Warmth Assistance at Cedar Hollow North Branch | programs.html (also locations.html, hours.html) | match |
| phone | N/A | N/A | N/A | N/A |
| website | N/A | N/A | N/A | N/A |
| email | N/A | N/A | N/A | N/A |
| address | N/A | N/A | N/A | N/A |
| hours | Tuesday and Thursday, 1:00 PM to 4:00 PM | Tuesday and Thursday, 1:00 PM to 4:00 PM | programs.html (also locations.html, hours.html) | match |
| description | N/A | N/A | N/A | N/A |
| eligibility | N/A | N/A | N/A | N/A |
| intake | N/A | N/A | N/A | N/A |
| documents | N/A | N/A | N/A | N/A |
| services | N/A | N/A | N/A | N/A |
