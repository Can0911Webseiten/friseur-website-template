# Friseur-Website-Vorlage

Next.js-Vorlage für Friseursalon-Websites mit Online-Terminbuchung:
Kunden-, Mitarbeiter- und Owner-Konten, automatische Mitarbeiterzuweisung
bei "keine Präferenz", wiederkehrende Termine, Passwort-Reset, DSGVO-Basics
(Datenschutzerklärung, Cookie-Hinweis).

Ursprünglich gebaut für "Showtime" (Friseur, Peine) und hier als
wiederverwendbare Basis für weitere Salons aufbereitet.

## Neuen Salon aufsetzen — Schritt für Schritt

1. **Repo als Vorlage nutzen:** Auf GitHub "Use this template" klicken →
   neues Repo für den Salon.
2. **Neon-Datenbank anlegen:** Auf [neon.tech](https://neon.tech) ein neues
   Projekt erstellen. Aus dem "Connect"-Dialog die *pooled* Connection
   String (`DATABASE_URL`) und die *direct* Connection String (`DIRECT_URL`)
   kopieren.
3. **`.env` anlegen:** `.env.example` zu `.env` kopieren und die beiden
   Connection Strings sowie ein neu generiertes `SESSION_SECRET`
   (`openssl rand -base64 32`) eintragen.
4. **Design & Inhalte anpassen:**
   - `src/lib/business.ts` — Name, Adresse, Kontakt, Öffnungszeiten
   - `src/app/globals.css` — Farben (`--primary` etc.) und ggf. Fonts in
     `src/app/layout.tsx`
   - `prisma/seed.ts` — Leistungen/Preise, Owner-Zugangsdaten
   - `src/components/sections/*` — Texte für Hero, Team, Galerie, Damen
5. **Datenbank einrichten:**
   ```bash
   npm install
   npx prisma migrate dev --name init
   npx prisma db seed
   ```
6. **Lokal testen:** `npm run dev` → http://localhost:3000
7. **Deployen:** Neues Vercel-Projekt → Repo importieren → die 3
   Umgebungsvariablen (`DATABASE_URL`, `DIRECT_URL`, `SESSION_SECRET`)
   eintragen → Deploy. `vercel.json` pinnt die Funktionen bereits auf
   `fra1` (Frankfurt), am besten in der Nähe der gewählten Neon-Region
   lassen.
8. **Mitarbeiter anlegen:** Als Owner einloggen → "Mitarbeiter" → Logins
   für das Team erstellen (kein E-Mail nötig, nur Benutzername + Passwort).

## Was bei jedem neuen Salon getrennt sein muss

- **Eigene Neon-Datenbank** (niemals eine Datenbank für zwei Salons teilen)
- **Eigenes Vercel-Projekt** mit eigener Domain
- **Eigenes `SESSION_SECRET`**

## Wichtige Dateien im Überblick

| Datei | Zweck |
|---|---|
| `src/lib/business.ts` | Name, Adresse, Öffnungszeiten |
| `src/app/globals.css` | Farbschema (Design-Tokens) |
| `prisma/schema.prisma` | Datenmodell |
| `prisma/seed.ts` | Start-Daten (Leistungen, Owner-Account) |
| `src/lib/actions/booking.ts` | Buchungslogik inkl. Mitarbeiter-Zuweisung |
| `src/app/datenschutz`, `src/app/impressum` | Rechtstexte (Platzhalter — vor Go-Live prüfen lassen) |
