# Lost-and-Found-Maestro
Lost and Found workflow built with UiPath Maestro Automate (Campus Quest Challenge 6)
# Lost and Found: UiPath Maestro Automate

Built for UiPath Automate Campus Quest, Challenge 6.

## Problem
Students report lost items and staff compare each report with the found-items list by hand. This workflow automates the matching.

## How it works
1. Manual trigger takes the student's report (7 fields)
2. A Script returns a sample list of found items
3. An AI agent compares the report with the list
4. A Decision node checks if there are enough details
5. A Switch node routes by confidence:
   - High: student is told where to collect the item
   - Medium: staff review through a Quick Form (Confirm or Reject)
   - Low: student is told no match yet
6. A separate run marks an item as returned

## Sample data
The found-items list, the student messages and the return update use sample data.

## 24-hour rule
Every run finishes within 24 hours. Returning an item happens days later, so it has its own run.

## Demo video
[Watch here](https://drive.google.com/file/d/1ajWuWiv4BkAuXS_DCg-wUOuhkGRWypTK/view?usp=drive_link)
## Screenshots
![Workflow](workflow.png)
![Workflow](workflow1.png)

## Built by
Prathyusha Raineni
