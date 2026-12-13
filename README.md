# GetGoing Homepage Study

A practice recreation of a travel homepage. The page combines a carousel, popular cities, local guides, private trips, articles, and testimonials.

[Original project link](https://getgoing-clone.vercel.app/) · [Home page source](getgoing-clone/src/app/page.js)

## Run locally

The Next.js application lives in the [getgoing-clone](getgoing-clone/) subdirectory. Create `getgoing-clone/.env.local` and set `NEXT_PUBLIC_API_URL` to the local app origin, typically `http://localhost:3000`. Use the origin only, without an `/api` suffix.

```sh
cd getgoing-clone
npm ci
npm run dev
```

Open the URL printed by Next.js. The home page requests articles, cities, guides, and testimonials in parallel from the [API routes](getgoing-clone/src/app/api). If those sections are empty, check that the configured origin matches the running server.

This is a learning project. Use the official service for actual travel arrangements.
