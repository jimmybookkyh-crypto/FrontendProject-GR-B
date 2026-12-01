# DRIFT.md

## Produktionsmiljö

Filmvisarna är driftsatt på gruppens egen server och nås via:

https://filmvisarna.se

Användarnamn, lösenord, IP-adress och SSH-port lagras inte i det här repot. De finns dokumenterade internt.

### Så hänger det ihop

| Del           | Beskrivning                                                                                     |
| ------------- | ----------------------------------------------------------------------------------------------- |
| Server        | en VPS hos Contabo                                                                              |
| Ubuntu:       | operativsystemet                                                                                |
| Webbserver    | Caddy tar emot trafik på port 80/443, ordnar https och skickar vidare till port 3000             |
| Caddyfile     | `/var/www/Caddyfile`. Kör `caddy-ladda-om` efter varje ändring                                  |
| Projektmapp   | `/var/www/FrontendProject-GR-B`                                                                 |
| Branch        | `main`                                                                                          |
| Process       | PM2-processen `filmvisarna`, som kör `npm run serve`                                                |
| Port          | Appen lyssnar på `process.env.PORT` eller 3000. Sätt inte `PORT` till något annat i `.env`       |
| Applikation   | Express serverar både API:t (`/api`), WebSocket och den byggda frontenden från `frontend/dist`  |
| Databas       | PostgreSQL på Supabase. Den ligger inte på servern utan nås via uppgifterna i `.env`            |
| Schemaläggare | Startar med servern och lägger till kommande visningar och eventperioder var tionde minut       |

---

## Miljövariabler

`.env` checkas aldrig in i git, utan ligger bara i projektmappen på servern. Mallen finns i `.env.example`.

På servern ska `APP_URL` vara `https://filmvisarna.se`, annars pekar länkarna i bekräftelsemejlen på `localhost`.

Efter en ändring i `.env` måste servern startas om:

```bash
pm2 restart filmvisarna
```

---

## Deployment

Vid uppdatering av produktionsmiljön:

```bash
ssh -p [SSH-PORT] [ANVÄNDARE]@[IP-ADRESS]

cd /var/www/FrontendProject-GR-B

git pull origin main

npm install

npm run build

pm2 restart filmvisarna
```

`npm run build` skalar bilderna från `source-images/`, typkontrollerar koden och bygger frontenden till `frontend/dist`. Om bygget misslyckas ligger den gamla versionen kvar. Starta då inte om PM2 förrän felet är rättat.

Kontrollera efteråt att allt fungerar:

```bash
pm2 list
pm2 logs filmvisarna --lines 50
```

Öppna sedan https://filmvisarna.se (ladda om med Ctrl+Shift+R) och testa startsidan och en bokning.

Om `git pull` stoppar för att `package-lock.json` eller någon annan fil har ändrats på servern, ta bort de lokala ändringarna och försök igen:

```bash
git restore .
git pull origin main
```

### Första start på en ny server

Från början kör servern en exempelapp som heter `exempel` och upptar port 3000. Den måste tas bort innan vår app kan starta:

```bash
cd /var/www/FrontendProject-GR-B
npm install
npm run build
pm2 delete exempel
pm2 start npm --name filmvisarna -- run serve
pm2 save
```

Starta alltid med `npm run serve`. Använd inte `npm run backend` (kör `watch`, för utveckling) eller `npm start` (startar Vites dev-server).

---

## PM2

Kontrollera status för applikationen:

```bash
pm2 list
```

Visa loggar:

```bash
pm2 logs filmvisarna
```

Visa de senaste raderna utan att följa loggen:

```bash
pm2 logs filmvisarna --lines 100 --nostream
```

Om processen saknas i `pm2 list`, starta den från projektmappen:

```bash
pm2 start npm --name filmvisarna -- run serve
pm2 save
```

Om PM2-konfigurationen ändras:

```bash
pm2 save
```

---

## Felsökning

### Applikationen är inte tillgänglig

Kontrollera först att processen körs:

```bash
pm2 list
```

Om status inte är `online`, läs loggarna och starta om:

```bash
pm2 logs filmvisarna --lines 100 --nostream
pm2 restart filmvisarna
```

### Sidan visar "Servern fungerar. Här hamnar er app."

Det är exempelappen `exempel` som svarar på port 3000 i stället för vår app. Det händer om vår app aldrig sparades med `pm2 save`: servern startar om automatiskt kl. 04.00 vid säkerhetsuppdateringar, och då startar PM2 bara de appar som finns i den sparade listan.

Kontrollera med `pm2 list`. Om `exempel` syns och `filmvisarna` saknas, följ stegen under [Första start på en ny server](#första-start-på-en-ny-server).

Kontrollera sedan att appen svarar inne på servern:

```bash
curl -s http://127.0.0.1:3000 | head -5
```

Svaret ska börja med `<!doctype html>` och `<html lang="sv">`.

### Applikationen kraschar

Granska loggarna:

```bash
pm2 logs filmvisarna
```

### HTTP 502 Bad Gateway

Det betyder oftast att applikationen inte svarar bakom webbservern.

Börja med att kontrollera loggarna:

```bash
pm2 logs filmvisarna
```

och verifiera att processen är igång:

```bash
pm2 list
```

### Sidan laddar men filmer och visningar saknas

Backend når troligen inte databasen. Kontrollera `POSTGRES_*` i `.env` och att Supabase-projektet är igång. Fel från databasen syns i `pm2 logs filmvisarna`.

### Bekräftelsemejl skickas inte

Kontrollera `SMTP_*` och `MAIL_FROM` i `.env`. Bokningen fungerar ändå även när mejlet inte går iväg.

### Kommandon som klistras in ger `[200~...: command not found`

Git Bash på Windows lägger till osynliga tecken runt inklistrad text. Skriv kommandot för hand, eller kör det här en gång per SSH-session:

```bash
printf '\e[?2004l'
```

### Bygget misslyckas

Läs felmeddelandet från `npm run build`. Rätta felet i koden lokalt, pusha till `main` och kör deployment-stegen igen.

---

## Viktigt

- Byt inte Node-version på servern utan att först verifiera kompatibilitet. Projektet kräver Node.js 20.11 eller senare.
- Kör alltid `pm2 save` efter att en app har startats, tagits bort eller bytt namn i PM2. Annars försvinner ändringen vid nästa automatiska omstart kl. 04.00.
- Skriv aldrig `sudo` framför `npm` eller `pm2`. Användaren behöver inte sudo.
- Ändra inte kod direkt på servern. Gör ändringar via git, annars kan `git pull` stoppa på grund av konflikter.

---

## Kostnader och ägarskap

Server och domän är förbetalda ett år från projektets leveransdatum.