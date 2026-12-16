# BloodConnect ZC: context for Claude Code

## What this is
BloodConnect ZC is a web app for Zamboanga City that matches blood requests with donors who are compatible (ABO + Rh) and eligible. It was made for IT 312 System Development & Design at Universidad de Zamboanga, BSIT 3A.
- **Owner and team:** Mark Christian S. Eroy (CEO / lead). Team company name: LifeLink Technologies.
- **Client and medical consultant:** a 4th-year Medical Technology intern. Medical values must come from her, never from guesses.
- **The owner does not code.** Explain changes in simple Taglish, and keep the app as one plain file.

## Files
- `index.html`: the whole app (HTML + CSS + JavaScript module). There is no build step and no framework. Settings are marked with `EDIT HERE`.
- `config.js`: Firebase web config (public keys, safe to commit).
- `firestore.rules`: Firestore security rules. **Changing this file does nothing by itself.** The owner must paste it into Firebase Console > Firestore > Rules > Publish, so tell him every time it changes.
- `GABAY.md`: setup and edit guide in Tagalog. Keep it updated when settings move.

## Deploy
- **Hosting:** GitHub `markinjo1337/bloodconnect-zc`, branch `main`, auto-deploys to Netlify at https://bloodconnect-zc.netlify.app. Anything pushed to `main` goes live in about 1 minute.
- **Safer workflow:** work on a branch and open a pull request. Netlify makes a deploy preview link, the owner checks it, then merges.
- **Prototype:** the old prototype (localStorage, "Viewing as" demo switch) is a separate site, https://bloodconnect-uz.netlify.app. Don't touch it unless asked; it is the one in the defense slides' QR code.

## Firebase
- **Project:** `bloodconnect-zc`, Spark (free) plan, so there are no Cloud Functions. Uses Firestore (asia-southeast1) and Email/Password Auth.
- **Collections:**
  - `users/{uid}`: `{ role: 'user' | 'staff', email, donorCode? }`. New accounts are always `user`. Staff is set by hand in the console.
  - `donors/{code}`: PUBLIC, no names. Holds code, bloodType, btConfirmed, available, lastDonation, donorType, eligFrom, eligUntil, hold, uid.
  - `donorsPrivate/{code}`: name, phone, email, barangay, birthdate, weight. Staff and the owner only.
  - `screenings/{id}`: written by staff. The donor (ownerUid) can read their own.
  - `requests/{code}`: PUBLIC. Holds bloodType, units, urgency, hospitalId, status, notified[], responses{}, donated[], ownerUid.
  - `requestsPrivate/{code}`: patient and requester details. Staff and the owner only.
  - `hospitals/{id}`: anyone reads, staff writes. Seeded from `DEFAULT_HOSPITALS` the first time staff opens the app.
  - `sms/{id}`: simulated SMS log. Donor ID and Request ID only.
- **IDs:** 10 digits. Donors are `000` + 7 random digits, requests are `100` + 7. Uniqueness is checked with `getDoc` before writing.

## Rules that must not break
- **Privacy (RA 10173 Data Privacy Act):**
  - Names and phone numbers never appear to non-staff. The public sees only IDs and barcodes.
  - Staff contact donors; requesters never get donor contacts.
  - Every request and every donor registration needs Terms + 3 consent checkboxes.
  - Deferral reasons shown to others stay generic.
- **Matching:**
  - First check compatibility with the `COMPAT` table (ABO and Rh).
  - Then check eligibility, in `RULES`:
    - age 18–65
    - weight at least 50 kg
    - at least 90 days since the last donation
    - latest screening "cleared"
    - alerts on
  - Only donors who pass both are alerted.
- **Screening:** reference ranges are in `VITALS` (BP 90–160 / 60–100, pulse 50–100, temperature up to 37.5 °C). Any Reactive TTI result (HIV, HBsAg, HCV, Syphilis, Malaria) forces "Deferred". Staff make the final decision.
- **Voluntary donation (RA 7719):** no buying or selling of blood.

## Known limits and next ideas
- **SMS is simulated.** Real SMS needs the Blaze plan, a Cloud Function, and a gateway such as Semaphore, which costs money. Ask the owner before adding anything paid.
- **Matching runs in the browser,** so any signed-in user can add to `notified`. Moving it to a Cloud Function is a future step.
- **Capstone ideas:**
  - request verification by hospitals
  - target response time per urgency (the times must come from the medtech client)
  - blood inventory
  - staff dashboard
  - partnership with a hospital or the Philippine Red Cross

## How to test
Open `index.html` through a local server. ES modules don't load from `file://`, so run, for example, `python3 -m http.server`.
- **Without touching real data:** mock the three gstatic Firebase imports.
- **With real data:** test on the deploy preview using test accounts. Never use or ask for the owner's staff account password.
