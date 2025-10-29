# 🏀 Basketbal-klassement (gedeelde versie, met Import)

Mini-website met een **centrale database** zodat iedereen dezelfde rangschikking ziet.  
Frontend = `index.html`. Backend = Node/Express met JSON-bestand (`data.json`).  
**Admin key** standaard = `Falco2025` (aanpasbaar via env `ADMIN_KEY`).

## Snel starten (lokaal)

```bash
npm install
ADMIN_KEY=Falco2025 npm start
# http://localhost:3000
```

## Deploy (Render)
1. Upload de bestanden naar GitHub
2. Render → New Web Service → kies je repo
3. Start Command: `npm start` (Build Command: leeg)
4. Environment → `ADMIN_KEY=Falco2025`
5. Deploy → gebruik de public URL

## Importeren van JSON (Admin)
1. Log in als Admin (rechtsboven)
2. Klik **Import** en kies je `klassement.json` (van de offline site)
3. De server vervangt `data.json` met deze inhoud

## API (voor gevorderden)
- `POST /api/import-json` (admin) body = je JSON
