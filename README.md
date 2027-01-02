# Punch to Pension public data

Public New York City civil service data, as read by the Punch to Pension app:

- `exams.json`: the exam schedule, from DCAS's exam pages and schedules on nyc.gov
- `list_facts.json`: active civil service lists and how far each agency has certified, from NYC Open Data
- `postings.json`: City job postings, from NYC Open Data
- `titles.json`: the City's civil service title table from NYC Open Data: pay range by assignment level, standard hours, union and bargaining unit for each title
- `notices.json`: the app's own reading of who can apply for each exam, taken from DCAS's Notice of Examination. A reading not yet checked against its notice is marked, and the app tags it "not confirmed". The notice itself is always the final word.
- `manifest.json`: the date of the data, each file's checksum, and a signature the app checks before using a file

The files hold no personal names. Every user of the app downloads these same files, and the app sends nothing about its users.

Not affiliated with the City of New York. Noventra Labs LLC.
