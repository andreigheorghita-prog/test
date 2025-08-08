# Creatopy Live Gallery (Next.js on Vercel/Netlify, Free Frontend)

Frontend is free to host. Secrets stay server-side in a tiny API route.

## Quick start

1. **Create API credentials** in Creatopy (Client ID + Secret).
2. **Do not commit secrets.** Set environment variables on your host:

   - `CREATOPY_CLIENT_ID`
   - `CREATOPY_CLIENT_SECRET`

3. Deploy to **Vercel** (recommended) or **Netlify**.

### Vercel
- Import this repo into Vercel.
- Set env vars under *Project → Settings → Environment Variables*.
- Deploy.

### Netlify
- Add env vars in *Site settings → Build & deploy → Environment*.
- The API route in `pages/api/designs.ts` works on Netlify via Next Runtime.

---

## How it works

- Client fetches `/api/designs` (same origin).
- API route gets a short-lived token using your Client ID/Secret.
- Calls Creatopy GraphQL `https://graphql.creatopy.com/public`.
- Normalizes results to `{ items: [...] }` for the gallery.

> If the GraphQL schema differs for your account, edit the query in `pages/api/designs.ts` and/or the normalizer.

## Local dev

```bash
npm install
npm run dev
```

Create a `.env.local` with:

```env
CREATOPY_CLIENT_ID=your_id_here
CREATOPY_CLIENT_SECRET=your_secret_here
```

Then open http://localhost:3000

---

## Security

- Never expose secrets in the browser code.
- Rotate credentials if they were ever pasted into public chat/logs.
