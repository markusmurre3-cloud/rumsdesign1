# Rumsdesign

En React-app (Vite) som analyserar ett rumsfoto, föreslår möbler inom en
budget, låter dig justera förslagen i en chatt, och genererar en
förhandsvisningsbild. Ett enda projekt, en enda deploy.

## Vad som ändrats jämfört med Claude-förhandsgranskningen

`RoomDesignIntake.jsx` anropade tidigare `https://api.anthropic.com/v1/messages`
direkt från webbläsaren. Det fungerar bara inuti claude.ai, som sköter
autentiseringen osynligt. Här går anropen istället mot `/api/anthropic` — en
egen serverless-funktion som håller din riktiga API-nyckel på servern och
vidarebefordrar anropet till Anthropic. Nyckeln syns aldrig i webbläsaren.

Förhandsvisningsbilden går via `/api/generate`, en egen serverless-funktion i
samma projekt. Den laddar upp fotot till Litterbox (gratis, tidsbegränsat
bildhotell) för en offentlig URL, och skickar den till Pollinations Kontext
(gratis, nyckellös bildredigeringsmodell) som redigerar bilden med de
föreslagna möblerna. Ingen betald tjänst inblandad — bra för utveckling och
testning. Se avsnittet om Gemini nedan om du senare vill ha produktionskvalitet.

Anledningen till att den gratis vägen inte gick att få att fungera direkt i
claude.ai men fungerar här: i claude.ai kördes anropen i webbläsaren, som
blockerade dem av säkerhetsskäl (en sandlåda som bara tillåter anrop till
Anthropic). Här körs samma anrop på servern, som inte omfattas av
webbläsarens säkerhetsregler (CSP/CORS).

## 1. Skaffa en Anthropic-nyckel

Gå till [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys).
Det är ett separat, betalt API-konto — inte samma sak som ett claude.ai-abonnemang.

Bildgenereringen kräver ingen nyckel för att komma igång (se `.env.example`
för det valfria `POLLINATIONS_TOKEN`).

## 2. Kör lokalt (valfritt men rekommenderat först)

```bash
npm install -g vercel
vercel dev
```

`vercel dev` proxyar `/api`-rutorna lokalt, till skillnad från `npm run dev`.

## 3. Deploya till Vercel

**Via GitHub-webben (inget terminal-kommando behövs):**

1. Packa upp projektet, ladda upp filerna i ett nytt GitHub-repo via
   "Upload files" på repots sida.
2. På [vercel.com](https://vercel.com/dashboard): **Add New → Project →**
   importera repot. Vercel känner igen Vite automatiskt.
3. Klicka **Deploy**.

**Via CLI:**

```bash
npm install -g vercel
vercel login
vercel --prod
```

## 4. Lägg in nyckeln på Vercel

1. Öppna projektet på [vercel.com](https://vercel.com/dashboard)
2. **Settings → Environment Variables**
3. Lägg till `ANTHROPIC_API_KEY` (kryssa alla miljöer), Save
4. (Valfritt) lägg till `POLLINATIONS_TOKEN` om du skaffat en
5. **Deployments → senaste deployen → ⋯ → Redeploy**

## Uppgradera bildgenereringen till Gemini

Om ni senare vill ha snabbare, mer pålitlig, mer fotorealistisk bildgenerering
(betalt, ca 0,04 dollar/bild): byt innehållet i `api/generate.js` mot ett
anrop till `gemini-2.5-flash-image` istället för Litterbox/Pollinations, och
lägg till `GEMINI_API_KEY` i miljövariablerna. Frontend behöver inte ändras —
`generatePreview` bryr sig bara om att `/api/generate` tar samma indata och
ger samma `{ mediaType, imageData }` tillbaka.

## Kända begränsningar

- Bildgenerering är fortfarande experimentell till sin natur — att behålla
  rummet exakt medan möbler byts ut kräver ofta några försök.
- Gratisläget: anonym användning är begränsad till ~1 bild/15 sek och får en
  vattenstämpel. Gratis, nyckellösa community-tjänster utan garanterad
  drifttid — bra för utveckling, mindre lämpligt för mycket riktig trafik.
