# TODO 12 · Test Log and Reflection

Name: Gabot, Kelly B.  Section: COM242  Date: 12/03/2026

Device or emulator used (name and API level): Pixel 8 Pro 35
Does it have a map app? (yes / no / tested both): yes

## Self-check result

LabSelfCheckTest: 7 / 8 passed. If any failed, write the test name and what you think caused it:

t01: It failed since it proceeded with an untitled event which is not from what was expected. It failed because I wrote the fallback "Untitled Event" 
as a fallback title and not as a warning for the users that they should change. 

## Manual tests
Seats unavailable · Venue unavailable · map button disabled

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila | proceeded with no errors | y |
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 | proceeded with 0 seats | y |
| 3 | Blank title | (spaces), 40 | Error on title, stays on form | proceeded with an untitled event | n |
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form | required the user to enter a whole number | y |
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form | error on seats and stays on form | y |
| 6 | MissinE putExtra lines commented out | SEATS and VENUE putExtra lines commented out|Seats unavailable · Venue unavailable · map button disabled | same with the expected results | y |
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open | app changes tab to maps | y |

Screenshots attached (file names): screenshot_ni_kelly_T#

## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?
2. Why does opening the venue use an **implicit** Intent?
3. How does the receiver tell **0 seats** apart from **missing** seat data?

> 

Opening Event Details uses an explicit Intent because that screen is already part of our own app, so we can point directly to it by name. Opening the venue uses an implicit Intent because we do not know which map app is installed on the user's phone, so we ask Android to open any map app that can show the location. To tell 0 seats apart from missing seat data, the Event Details screen uses -1 as the fallback value instead of 0 when reading the seat count. Since 0 is a valid number of seats, any number 0 or higher is displayed as a seat count, while -1 means no seat data was sent and shows "Seats unavailable."