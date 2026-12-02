# SH | Skaitītāju nolasīšana

Ūdens, siltuma un elektrības skaitītāju nolasīšana ar telefona kameru: objekts → kamera → AI nolasa sērijas nr. un rādījumu → salīdzina ar reģistru → patēriņš un anomālijas → apstiprināt → nākamais. Bezsaistes rinda, kopsavilkums, CSV/akts.

- **Portālā** (https://vaitkevix.cloud/sh/#skait): īsti dati — objekti no D1, skaitītāji `skait_meter`, rādījumi `ml_skait` (redzami arī Mājas lietā), bildes R2. API: Worker `/skait` (`portals/worker/src/skaititaji.js`).
- **Skaitītāju saraksts:** izvēlne → «Importēt skaitītājus» (Excel/CSV: adrese, dzīvoklis, veids, sērijas nr., pēc izvēles vieta, pēdējais rādījums, datums) vai pa vienam objektā ar «+».
- **Bez portāla sesijas** (tieši GitHub Pages): demo ar izdomātiem datiem.

iPhone — Safari → Kopīgot → «Pievienot sākuma ekrānam». Viss kods ir `index.html`.

© VAITKEVIX, SIA
