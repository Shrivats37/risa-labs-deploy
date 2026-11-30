# Deploy to Vercel (5 minutes)

1. Push this folder to a GitHub repo (or use `vercel` CLI from this folder).
2. vercel.com -> Add New Project -> import the repo. Framework: "Other". No build command, no output directory.
3. Settings -> Environment Variables: add `GEMINI_API_KEY` (free key from Google AI Studio). Apply to Production.
4. Deploy. Open the URL: the copilot badge should read "Gemini via server proxy".
5. Check: https://<your-app>.vercel.app/api/chat must return {"ready":true}.

The API key stays on the server; it is never sent to the browser.
