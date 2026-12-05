# OpenDoor – social prescribing prototype

- `index.html` – the animated story website (problem → Doris → how it works → impact → business model).
- `app.html` – the working app (AI chat, matching, first-visit ticket, check-in, link worker view).
- `api/chat.js` – serverless function that calls Claude so your API key stays secret.

## Deploy
1. Upload all files (keep `api/chat.js` inside an `api` folder) to a GitHub repo.
2. Import the repo into Vercel and deploy.
3. Vercel → Settings → Environment Variables → add `ANTHROPIC_API_KEY`, then redeploy.

The site lives at your Vercel link; the app is at `/app.html`. Every "Try the app" button links there.
