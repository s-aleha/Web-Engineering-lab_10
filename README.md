# Lab 10: Authentication

**Name:** Saleha Afzal  
**Roll No:** 2330-0149  
**Program:** BSAI, 7th Semester

## Setup (inside `web`, dev server stopped)
```
npm install
npx drizzle-kit migrate
npx tsx scripts/seed.mts
npx tsx scripts/hash.mts
npx tsx scripts/jwt.mts
npm run dev
```
Open `http://localhost:3000/register`, register, log in and open `/account`.
Then stop the server and run `npx tsx scripts/show-users.mts`.

Use a test password only. See `AUTH-NOTES.md` and `AI-USAGE.md`.
