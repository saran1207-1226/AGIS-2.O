# AEGIS Full AI Brain — Deploy Guide (Tanglish)

Boss, indha package ready. **Demo brain illa** — link thirakkura ellarukkum full AI brain (Gemini) reply pannum.
Neenga panna vendiyadhu 3 steps mattum dhaan. Selavu: free tier-la start panna mudiyum (card thevai illa nu Google AI Studio solludhu; limits irukkum).

## Step 1 — Free Gemini API key (1 minute)
1. https://aistudio.google.com/apikey open pannunga, unga Google account-la sign in pannunga.
2. Terms accept pannunga. **Create API key** thattunga.
3. Key-a copy panni safe-ah vechukonga. **Key-a yaarkittayum anuppadhinga, GitHub-la podadhinga, enakku kooda chat-la anuppadhinga.**

## Step 2 — Code-a GitHub-la podunga
1. https://github.com la pudhu repository create pannunga (name: `aegis-full-brain`, Public or Private rendu-me ok).
2. Indha zip-a unzip panni, ulla irukkura ella files-um repo-la upload pannunga (`.env` file irundha adha mattum upload pannaadhinga).

## Step 3 — Render-la free deploy
1. https://render.com la **Sign up with GitHub** pannunga (free, card thevai illa).
2. **New → Blueprint** → unga `aegis-full-brain` repo-va connect pannunga. `render.yaml` ella settings-um automatic-ah edukkum.
3. `GEMINI_API_KEY` kekkum bodhu, Step 1 key-a paste pannunga. **Deploy** thattunga.
4. 2–5 minutes-la `https://aegis-full-brain.onrender.com` maari oru link varum. Adha dhaan friends / girlfriend-ku share pannanum. 🎉

## Theriyapadutha vendiyadhu
- Free hosting konja neram use pannama irundha thoongidum; adutha visitor-ku open aaga 30–60 seconds aagalam. Adhu normal.
- Free Gemini tier-ku daily limits irukku; adhigam peru use panna limit mudiyalam. Appo dhaan paid pathi yosikkanum.
- AEGIS sexual / harmful / illegal vishayangal polite-ah avoid pannum — adhu package-laye set pannirukken.
- Model maathanumna Render Environment-la `GEMINI_MODEL` value maathina podhum.

## Files
- `server.js` — backend (key-a safe-ah vechu Gemini kitta pesum, rate-limit oda)
- `public/index.html` — AEGIS website UI (Chat / Study / Code / Ideas / News)
- `render.yaml` — one-click Render deploy settings
