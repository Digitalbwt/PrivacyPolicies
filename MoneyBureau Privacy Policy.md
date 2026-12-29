# MoneyBureau — Privacy Policy / Politika privatnosti

**Effective Date / Datum stupanja na snagu:** 2026-12-29  
**Application / Aplikacija:** MoneyBureau (`.NET MAUI Blazor Hybrid`)  
**Languages / Jezici:**
[Srpski (ijekavica)](#sr-ijekavica) ·
[Srpski (ekavica)](#sr-ekavica) ·
[English](#en) ·
[Deutsch](#de) ·
[Magyar](#hu) ·
[Русский](#ru) ·
[Italiano](#it) ·
[Français](#fr) ·
[Español](#es)

| Guarantee / Garancija | Status |
| :--- | :--- |
| Developer servers / Serveri programera | **None / Nema** |
| User accounts & sign-in / Nalozi i prijava | **None / Nema** |
| Analytics, ads & tracking / Analitika, oglasi i praćenje | **None / Nema** |
| Financial data leaves device without your action | **No / Ne** |
| Offline-first local storage (`moneybureau_ledger.json`) | **Yes / Da** |
| Exchange-rate refresh (`open.er-api.com`) | **Optional (can be disabled)** |

---

<a id="sr-ijekavica"></a>
## Srpski (ijekavica) — Politika privatnosti

**Datum stupanja na snagu:** 29. decembar 2026.

### 1. Uvod i osnovno načelo privatnosti
**MoneyBureau** je *offline-first* aplikacija za lično praćenje finansija razvijena po principu „privatnost na prvom mjestu“. Aplikacija ne koristi servere programera, centralne baze podataka, korisničke naloge, lozinke ni bilo kakav sistem prijave. Svi podaci koje unesete ostaju isključivo pod vašom kontrolom.

### 2. Podaci koje NE prikupljamo
Programer aplikacije **MoneyBureau** ne prikuplja, ne obrađuje, ne prodaje i ne dijeli nijedan od sljedećih podataka:
- lične podatke (ime, prezime, e-mail adresa, broj telefona, adresa);
- finansijske podatke (transakcije, iznosi, kategorije, valute, početno stanje, ponavljajuća pravila, bilješke);
- analitiku korišćenja, telemetriju, izvještaje o padovima (*crash logs*) ili identifikatore uređaja i oglasa (Advertising ID);
- kontakte, preciznu ili približnu lokaciju, kameru, mikrofon ili SMS poruke.

### 3. Lokalno čuvanje podataka na vašem uređaju
Svi vaši podaci — transakcije, ponavljajuća pravila, prilagođeni kursevi valuta, odabrana tema, jezik i ostala podešavanja — čuvaju se **isključivo lokalno** u privatnoj memoriji aplikacije na vašem uređaju (`moneybureau_ledger.json` i pomoćna rezervna kopija `moneybureau_ledger.json.bak`). Ni programer ni treće strane nemaju pristup toj memoriji.

### 4. Opcionalna internet konekcija (samo za kursnu listu)
Jedini izlazni mrežni zahtjev koji aplikacija može uputiti jeste opcionalni anonimni `GET` zahtjev ka javnom servisu **`https://open.er-api.com/v6/latest/EUR`** radi osvježavanja kursne liste za 20 podržanih valuta.
- Uz taj zahtjev **ne šalju se** nikakvi lični ni finansijski podaci.
- Kao i kod svake internet konekcije, osnovni mrežni metapodaci (npr. vaša IP adresa) tehnički su vidljivi provajderu kursne liste u skladu sa njegovom politikom privatnosti.
- Ako želite 100% offline rad bez ikakvog mrežnog saobraćaja, ovu opciju možete u svakom trenutku isključiti u **Podešavanja → Valuta i kursna lista → Tiho osvježavanje kurseva online**.

### 5. Rezervne kopije (Backup), eksport, import i opcionalni Cloud
MoneyBureau nudi tri mehanizma zaštite podataka koji funkcionišu bez naloga unutar aplikacije:
1. **Android Auto Backup** — U manifestu aplikacije omogućena je sistemska Android rezervna kopija (`allowBackup="true"`) uz eksplicitna pravila (`backup_rules.xml` i `data_extraction_rules.xml`) koja obuhvataju `moneybureau_ledger.json` i folder `Backups/`. Kopiju u pozadini upravlja sam Android operativni sistem na vašem ličnom Google nalogu (ako je ta opcija uključena u sistemskim podešavanjima telefona) i možete je u svakom trenutku isključiti u podešavanjima Androida.
2. **Automatski lokalni / sinhronizovani folder backup** — Uključen je po podrazumijevanim podešavanjima i može se isključiti u **Podešavanja → Automatski backup**. Aplikacija čuva najnoviji snimak (`moneybureau_latest.json`) i do 5 dnevnih snimaka u folderu koji vi odaberete (lokalni folder ili sinhronizovani Google Drive, OneDrive, iCloud ili Dropbox folder). Na Androidu aplikacija koristi sistemski *Storage Access Framework (SAF)* isključivo za folder koji joj vi izričito dodijelite.
3. **Ručni JSON / CSV eksport i import** — Na vaš zahtjev aplikacija kreira JSON ili CSV fajl i predaje ga sistemskom dijalogu za dijeljenje/čuvanje. Kada fajl eksportujete van aplikacije (npr. na cloud disk, e-mail ili računar), na njega se primjenjuju uslovi i politika privatnosti odabrane platforme.

### 6. Dozvole aplikacije
MoneyBureau zahtijeva samo minimalne dozvole neophodne za rad:
- **`INTERNET` i `ACCESS_NETWORK_STATE`** — isključivo za opcionalno osvježavanje kursne liste;
- **Pristup izabranim fajlovima/folderima** — isključivo kada vi sami pokrenete eksport, import ili izbor foldera za rezervne kopije.

Aplikacija ne traži dozvole za lokaciju, kameru, mikrofon, kontakte, obavještenja ni pristup čitavoj memoriji uređaja.

### 7. Bezbjednost podataka i odgovornost korisnika
Lokalni fajl aplikacije i eksportovane `.json` / `.csv` rezervne kopije čuvaju se u čitljivom (nešifrovanom) formatu kako biste ih uvijek mogli prenijeti, pregledati ili uvesti na drugi uređaj. Preporučujemo da:
- koristite zaključavanje ekrana i sistemsko šifrovanje uređaja;
- pažljivo čuvate ručno eksportovane rezervne kopije i ne dijelite ih javno.

### 8. Čuvanje podataka, brisanje i vaša prava (GDPR i drugi zakoni)
Pošto MoneyBureau ne čuva vaše podatke na serverima programera, sva prava zagarantovana GDPR-om i drugim zakonima o privatnosti ostvarujete direktno na svom uređaju, u svakom trenutku i bez potrebe da nas kontaktirate:
- **Pravo pristupa i ispravke:** pregledajte i mijenjajte sve unose u okviru same aplikacije.
- **Pravo na prenosivost podataka:** eksportujte cijelu finansijsku knjigu u `.json` ili `.csv` formatu.
- **Pravo na brisanje:** obrišite pojedinačne stavke, izbrišite sve podatke odmah putem **Podešavanja → Podaci trezora → Obriši sve podatke**, ili deinstalirajte aplikaciju. Napominjemo da kopije koje ste ranije sačuvali u eksternom folderu, na cloud servisu ili u Android Auto Backup-u morate zasebno obrisati na toj lokaciji.

### 9. Privatnost djece
MoneyBureau ne prikuplja svjesno lične podatke ni od koga, uključujući djecu mlađu od 13 odnosno 16 godina.

### 10. Izmjene ove politike i kontakt
U slučaju izmjena ove Politike privatnosti (npr. uvođenja novih funkcija u budućim verzijama aplikacije), ažurirani tekst biće objavljen sa novim datumom stupanja na snagu.

- **Programer / izdavač:** `[Unesite ime programera ili firme]`
- **Kontakt e-mail:** `[Unesite e-mail adresu za podršku]`

---

<a id="sr-ekavica"></a>
## Srpski (ekavica) — Politika privatnosti

**Datum stupanja na snagu:** 29. decembar 2026.

### 1. Uvod i osnovno načelo privatnosti
**MoneyBureau** je *offline-first* aplikacija za lično praćenje finansija razvijena po principu „privatnost na prvom mestu“. Aplikacija ne koristi servere programera, centralne baze podataka, korisničke naloge, lozinke ni bilo kakav sistem prijave. Svi podaci koje unesete ostaju isključivo pod vašom kontrolom.

### 2. Podaci koje NE prikupljamo
Programer aplikacije **MoneyBureau** ne prikuplja, ne obrađuje, ne prodaje i ne deli nijedan od sledećih podataka:
- lične podatke (ime, prezime, e-mail adresa, broj telefona, adresa);
- finansijske podatke (transakcije, iznosi, kategorije, valute, početno stanje, ponavljajuća pravila, beleške);
- analitiku korišćenja, telemetriju, izveštaje o padovima (*crash logs*) ili identifikatore uređaja i oglasa (Advertising ID);
- kontakte, preciznu ili približnu lokaciju, kameru, mikrofon ili SMS poruke.

### 3. Lokalno čuvanje podataka na vašem uređaju
Svi vaši podaci — transakcije, ponavljajuća pravila, prilagođeni kursevi valuta, odabrana tema, jezik i ostala podešavanja — čuvaju se **isključivo lokalno** u privatnoj memoriji aplikacije na vašem uređaju (`moneybureau_ledger.json` i pomoćna rezervna kopija `moneybureau_ledger.json.bak`). Ni programer ni treće strane nemaju pristup toj memoriji.

### 4. Opcionalna internet konekcija (samo za kursnu listu)
Jedini izlazni mrežni zahtev koji aplikacija može uputiti jeste opcionalni anonimni `GET` zahtev ka javnom servisu **`https://open.er-api.com/v6/latest/EUR`** radi osvežavanja kursne liste za 20 podržanih valuta.
- Uz taj zahtev **ne šalju se** nikakvi lični ni finansijski podaci.
- Kao i kod svake internet konekcije, osnovni mrežni metapodaci (npr. vaša IP adresa) tehnički su vidljivi provajderu kursne liste u skladu sa njegovom politikom privatnosti.
- Ako želite 100% offline rad bez ikakvog mrežnog saobraćaja, ovu opciju možete u svakom trenutku isključiti u **Podešavanja → Valuta i kursna lista → Tiho osvežavanje kurseva online**.

### 5. Rezervne kopije (Backup), eksport, import i opcionalni Cloud
MoneyBureau nudi tri mehanizma zaštite podataka koji funkcionišu bez naloga unutar aplikacije:
1. **Android Auto Backup** — U manifestu aplikacije omogućena je sistemska Android rezervna kopija (`allowBackup="true"`) uz eksplicitna pravila (`backup_rules.xml` i `data_extraction_rules.xml`) koja obuhvataju `moneybureau_ledger.json` i folder `Backups/`. Kopiju u pozadini upravlja sam Android operativni sistem na vašem ličnom Google nalogu (ako je ta opcija uključena u sistemskim podešavanjima telefona) i možete je u svakom trenutku isključiti u podešavanjima Androida.
2. **Automatski lokalni / sinhronizovani folder backup** — Uključen je po podrazumevanim podešavanjima i može se isključiti u **Podešavanja → Automatski backup**. Aplikacija čuva najnoviji snimak (`moneybureau_latest.json`) i do 5 dnevnih snimaka u folderu koji vi odaberete (lokalni folder ili sinhronizovani Google Drive, OneDrive, iCloud ili Dropbox folder). Na Androidu aplikacija koristi sistemski *Storage Access Framework (SAF)* isključivo za folder koji joj vi izričito dodelite.
3. **Ručni JSON / CSV eksport i import** — Na vaš zahtev aplikacija kreira JSON ili CSV fajl i predaje ga sistemskom dijalogu za deljenje/čuvanje. Kada fajl eksportujete van aplikacije (npr. na cloud disk, e-mail ili računar), na njega se primenjuju uslovi i politika privatnosti odabrane platforme.

### 6. Dozvole aplikacije
MoneyBureau zahteva samo minimalne dozvole neophodne za rad:
- **`INTERNET` i `ACCESS_NETWORK_STATE`** — isključivo za opcionalno osvežavanje kursne liste;
- **Pristup izabranim fajlovima/folderima** — isključivo kada vi sami pokrenete eksport, import ili izbor foldera za rezervne kopije.

Aplikacija ne traži dozvole za lokaciju, kameru, mikrofon, kontakte, obaveštenja ni pristup čitavoj memoriji uređaja.

### 7. Bezbednost podataka i odgovornost korisnika
Lokalni fajl aplikacije i eksportovane `.json` / `.csv` rezervne kopije čuvaju se u čitljivom (nešifrovanom) formatu kako biste ih uvek mogli preneti, pregledati ili uvesti na drugi uređaj. Preporučujemo da:
- koristite zaključavanje ekrana i sistemsko šifrovanje uređaja;
- pažljivo čuvate ručno eksportovane rezervne kopije i ne delite ih javno.

### 8. Čuvanje podataka, brisanje i vaša prava (GDPR i drugi zakoni)
Pošto MoneyBureau ne čuva vaše podatke na serverima programera, sva prava zagarantovana GDPR-om i drugim zakonima o privatnosti ostvarujete direktno na svom uređaju, u svakom trenutku i bez potrebe da nas kontaktirate:
- **Pravo pristupa i ispravke:** pregledajte i menjajte sve unose u okviru same aplikacije.
- **Pravo na prenosivost podataka:** eksportujte celu finansijsku knjigu u `.json` ili `.csv` formatu.
- **Pravo na brisanje:** obrišite pojedinačne stavke, izbrišite sve podatke odmah putem **Podešavanja → Podaci trezora → Obriši sve podatke**, ili deinstalirajte aplikaciju. Napominjemo da kopije koje ste ranije sačuvali u eksternom folderu, na cloud servisu ili u Android Auto Backup-u morate zasebno obrisati na toj lokaciji.

### 9. Privatnost dece
MoneyBureau ne prikuplja svesno lične podatke ni od koga, uključujući decu mlađu od 13 odnosno 16 godina.

### 10. Izmene ove politike i kontakt
U slučaju izmena ove Politike privatnosti (npr. uvođenja novih funkcija u budućim verzijama aplikacije), ažurirani tekst biće objavljen sa novim datumom stupanja na snagu.

- **Programer / izdavač:** `[Unesite ime programera ili firme]`
- **Kontakt e-mail:** `[Unesite e-mail adresu za podršku]`

---

<a id="en"></a>
## English — Privacy Policy

**Effective Date:** December 29, 2026

### 1. Introduction & Core Privacy Principle
**MoneyBureau** is an offline-first personal finance tracker built on a privacy-by-design architecture. The application operates without developer-run servers, cloud databases, user accounts, passwords, or any sign-in flow. All financial information you enter remains strictly under your control.

### 2. Data We Do NOT Collect
The developer of **MoneyBureau** does not collect, transmit, sell, rent, or share any of the following:
- Personal identifiers (name, email address, phone number, physical address);
- Financial records (transactions, amounts, categories, currencies, opening balances, recurring rules, notes);
- Usage analytics, telemetry, crash reports, or device/advertising identifiers (Advertising ID);
- Contacts, precise or approximate location, camera, microphone, or SMS data.

### 3. Local Data Storage on Your Device
All data you create — transactions, recurring schedules, custom exchange rates, selected theme, language, and preferences — is stored **exclusively locally** inside the application's private sandbox storage (`moneybureau_ledger.json` and a local fallback copy `moneybureau_ledger.json.bak`). Neither the developer nor any third party can access this storage.

### 4. Optional Internet Connection (Currency Exchange Rates Only)
The only outbound network request the app can make is an optional, anonymous `GET` request to **`https://open.er-api.com/v6/latest/EUR`** to refresh reference exchange rates for the 20 supported currencies.
- **No personal or financial data** is attached to this request.
- As with any standard internet request, basic routing metadata (such as your IP address) may be technically visible to that third-party rate provider under its own privacy policy.
- For 100% offline operation with zero network requests, disable **Settings → Currency & Exchange Rates → Auto-refresh rates online** at any time.

### 5. Backups, Export, Import & Optional Cloud Storage
MoneyBureau provides three user-controlled backup options that require no in-app account or login:
1. **Android Auto Backup** — Android OS backup is enabled (`allowBackup="true"`) with explicit rules (`backup_rules.xml` and `data_extraction_rules.xml`) covering `moneybureau_ledger.json` and `Backups/`. Backups are managed by Android OS and your personal Google account (if enabled in your device settings) and can be disabled anytime in Android system settings.
2. **Automatic Local / Synced Folder Backup** — Enabled by default and optional to turn off in **Settings → Automatic backup**. The app maintains the latest file (`moneybureau_latest.json`) plus up to 5 dated snapshots in a folder you choose (local folder or synced Google Drive, OneDrive, iCloud, or Dropbox folder). On Android, the app uses the system *Storage Access Framework (SAF)* strictly for the folder you explicitly grant.
3. **Manual JSON / CSV Export & Import** — When requested by you, the app generates a `.json` or `.csv` file and hands it to the operating system's Share/FilePicker dialog. Once exported outside the app (e.g., to a cloud drive, email, or PC), that destination's privacy policy and security controls apply.

### 6. App Permissions
MoneyBureau requests only minimal, necessary permissions:
- **`INTERNET` and `ACCESS_NETWORK_STATE`** — solely for optional currency exchange-rate updates;
- **User-selected file/folder access** — solely when you explicitly export, import, or choose a backup folder.

The app does not request location, camera, microphone, contacts, notifications, or broad device storage permissions.

### 7. Data Security & User Responsibility
The local ledger file and exported `.json` / `.csv` backup files are stored in plain, human-readable (unencrypted) format so you can always inspect, migrate, or restore them across devices. We recommend:
- Enabling device screen lock and OS full-disk encryption;
- Protecting exported backup files and never uploading them to untrusted or public locations.

### 8. Data Retention, Deletion & Your Rights (GDPR & International Laws)
Because MoneyBureau never stores your data on developer servers, you exercise all privacy rights (including GDPR rights) directly on your device at any time without contacting us:
- **Access & Rectification:** view and edit all entries inside the app.
- **Data Portability:** export your entire ledger in `.json` or `.csv` format.
- **Erasure:** delete individual entries, wipe all data immediately via **Settings → Vault Data → Clear All Data**, or uninstall the app. Any external backups previously saved to a user-selected folder, cloud service, or Android Auto Backup must be deleted separately from that location.

### 9. Children's Privacy
MoneyBureau does not knowingly collect personal information from anyone, including children under the age of 13 or 16.

### 10. Changes to This Policy & Contact
If this Privacy Policy is updated (for example, when introducing optional features in a future release), the revised document will be published with an updated effective date.

- **Developer / Publisher:** `[Insert Developer / Publisher Name]`
- **Support Email:** `[Insert Support Email]`

---

<a id="de"></a>
## Deutsch — Datenschutzerklärung

**Datum des Inkrafttretens:** 29. Dezember 2026

### 1. Einleitung & Grundprinzip
**MoneyBureau** ist eine Offline-First-Anwendung zur persönlichen Finanzverwaltung nach dem Prinzip *Privacy by Design*. Die App arbeitet ohne Entwickler-Server, ohne Cloud-Datenbank, ohne Benutzerkonten, ohne Passwörter und ohne Anmeldung. Alle eingegebenen Daten bleiben vollständig unter Ihrer Kontrolle.

### 2. Daten, die wir NICHT erfassen
Der Entwickler von **MoneyBureau** erhebt, verarbeitet, verkauft oder teilt keine der folgenden Daten:
- personenbezogene Daten (Name, E-Mail-Adresse, Telefonnummer, Anschrift);
- Finanzdaten (Transaktionen, Beträge, Kategorien, Währungen, Anfangssaldo, wiederkehrende Regeln, Notizen);
- Nutzungsanalysen, Telemetrie, Absturzberichte (*Crash Logs*) oder Geräte-/Werbe-IDs (Advertising ID);
- Kontakte, genaue oder ungefähre Standortdaten, Kamera, Mikrofon oder SMS.

### 3. Lokale Speicherung auf Ihrem Gerät
Alle Ihre Daten — Transaktionen, wiederkehrende Regeln, eigene Wechselkurse, Design, Sprache und Einstellungen — werden **ausschließlich lokal** im privaten App-Speicher Ihres Geräts abgelegt (`moneybureau_ledger.json` sowie `moneybureau_ledger.json.bak`). Weder der Entwickler noch Dritte haben Zugriff darauf.

### 4. Optionale Internetverbindung (nur für Wechselkurse)
Die einzige optionale ausgehende Netzwerkabfrage ist ein anonymer `GET`-Aufruf an **`https://open.er-api.com/v6/latest/EUR`** zur Aktualisierung der Referenzkurse für die 20 unterstützten Währungen.
- Es werden **keine persönlichen oder finanziellen Daten** übertragen.
- Wie bei jeder Internetverbindung können grundlegende Verbindungsmetadaten (z. B. Ihre IP-Adresse) für den Drittanbieter im Rahmen seiner eigenen Datenschutzerklärung technisch sichtbar sein.
- Für 100 % Offline-Betrieb ohne jeglichen Netzwerkverkehr können Sie **Einstellungen → Währung & Wechselkurse → Kurse online automatisch aktualisieren** jederzeit deaktivieren.

### 5. Backups, Export, Import & optionaler Cloud-Speicher
MoneyBureau bietet drei benutzergesteuerte Sicherungsmethoden ohne Konto in der App:
1. **Android Auto Backup** — Die Android-System-Sicherung ist aktiviert (`allowBackup="true"`) mit expliziten Regeln (`backup_rules.xml`, `data_extraction_rules.xml`) für `moneybureau_ledger.json` und `Backups/`. Verwaltung erfolgt durch Android OS und Ihr persönliches Google-Konto (sofern in den Geräteeinstellungen aktiviert) und lässt sich dort jederzeit abschalten.
2. **Automatisches lokales / synchronisiertes Ordner-Backup** — Standardmäßig aktiviert und optional abschaltbar unter **Einstellungen → Automatisches Backup**. Gespeichert werden die aktuelle Datei (`moneybureau_latest.json`) sowie bis zu 5 Tageskopien im von Ihnen gewählten Ordner (lokal oder synchronisierter Google-Drive-, OneDrive-, iCloud- oder Dropbox-Ordner). Unter Android wird ausschließlich das *Storage Access Framework (SAF)* für den von Ihnen freigegebenen Ordner verwendet.
3. **Manueller JSON-/CSV-Export & -Import** — Auf Ihren Wunsch erstellt die App eine `.json`- oder `.csv`-Datei und übergibt sie dem Systemdialog zum Teilen/Speichern. Außerhalb der App gelten die Datenschutzbestimmungen des jeweiligen Zielspeichers.

### 6. App-Berechtigungen
MoneyBureau fordert nur minimale, notwendige Berechtigungen an:
- **`INTERNET` und `ACCESS_NETWORK_STATE`** — ausschließlich für optionale Wechselkursabrufe;
- **Zugriff auf ausgewählte Dateien/Ordner** — nur bei aktivem Export, Import oder der Wahl eines Backup-Ordners.

Es werden keine Berechtigungen für Standort, Kamera, Mikrofon, Kontakte, Benachrichtigungen oder den gesamten Gerätespeicher verlangt.

### 7. Datensicherheit & Verantwortung der Nutzer
Die lokale Datei und exportierte `.json`- / `.csv`-Backups liegen im unverschlüsselten Klartextformat vor, um sie jederzeit auf andere Geräte übertragen oder prüfen zu können. Wir empfehlen:
- eine Bildschirmsperre und Geräteverschlüsselung zu aktivieren;
- exportierte Backups sicher aufzubewahren und nicht öffentlich zu teilen.

### 8. Speicherdauer, Löschung & Ihre Rechte (DSGVO / GDPR)
Da keine Daten auf Entwickler-Servern liegen, üben Sie sämtliche Datenschutzrechte jederzeit direkt auf Ihrem Gerät aus:
- **Auskunft & Berichtigung:** Alle Einträge sind direkt in der App einsehbar und bearbeitbar.
- **Datenübertragbarkeit:** Export des gesamten Buchs als `.json` oder `.csv`.
- **Löschung:** Einzelne Einträge entfernen, alle Daten sofort über **Einstellungen → Tresordaten → Alle Daten löschen** leeren oder die App deinstallieren. Zuvor extern gesicherte Kopien (Ordner, Cloud, Android Auto Backup) müssen dort separat gelöscht werden.

### 9. Datenschutz für Kinder
MoneyBureau erfasst wissentlich keine personenbezogenen Daten von Personen, einschließlich Kindern unter 13 bzw. 16 Jahren.

### 10. Änderungen & Kontakt
Bei Anpassungen dieser Datenschutzerklärung (z. B. bei neuen optionalen Funktionen) wird eine aktualisierte Fassung mit neuem Datum veröffentlicht.

- **Entwickler / Herausgeber:** `[Name des Entwicklers / Unternehmens einfügen]`
- **Support-E-Mail:** `[Support-E-Mail-Adresse einfügen]`

---

<a id="hu"></a>
## Magyar — Adatvédelmi tájékoztató

**Hatálybalépés dátuma:** 2026. december 29.

### 1. Bevezetés és alapelv
A **MoneyBureau** egy *offline-first* személyes pénzügyi nyilvántartó alkalmazás, amely a beépített adatvédelem (*Privacy by Design*) elvén működik. Az alkalmazás nem használ fejlesztői szervereket, felhős adatbázist, felhasználói fiókot, jelszót vagy bejelentkezést. Minden rögzített adat kizárólag az Ön ellenőrzése alatt marad.

### 2. Adatok, amelyeket NEM gyűjtünk
A **MoneyBureau** fejlesztője nem gyűjt, nem dolgoz fel, nem értékesít és nem oszt meg az alábbiak közül semmit:
- személyes azonosítók (név, e-mail-cím, telefonszám, lakcím);
- pénzügyi adatok (tranzakciók, összegek, kategóriák, pénznemek, nyitó egyenleg, ismétlődő szabályok, megjegyzések);
- használati analitika, telemetria, összeomlási naplók (*crash logs*), illetve eszköz- vagy hirdetési azonosítók (Advertising ID);
- névjegyek, pontos vagy hozzávetőleges helyadatok, kamera, mikrofon vagy SMS-üzenetek.

### 3. Helyi adattárolás az Ön készülékén
Minden adata — tranzakciók, ismétlődő szabályok, egyéni árfolyamok, téma, nyelv és beállítások — **kizárólag helyileg**, az alkalmazás privát tárhelyén tárolódik (`moneybureau_ledger.json` és biztonsági másolatként `moneybureau_ledger.json.bak`). Sem a fejlesztő, sem harmadik fél nem fér hozzá ehhez a tárhelyhez.

### 4. Opcionális internetkapcsolat (kizárólag árfolyamfrissítéshez)
Az egyetlen opcionális kimenő hálózati kérés egy névtelen `GET` lekérdezés a **`https://open.er-api.com/v6/latest/EUR`** címre a 20 támogatott pénznem referenciaárfolyamának frissítéséhez.
- A kéréssel **semmilyen személyes vagy pénzügyi adat** nem kerül továbbításra.
- Mint minden internetes kérés esetében, az alapvető hálózati metaadatok (pl. IP-cím) technikailag láthatók lehetnek az árfolyam-szolgáltató számára a saját adatvédelmi szabályzata szerint.
- Teljesen offline, hálózati forgalom nélküli használathoz bármikor kikapcsolható: **Beállítások → Pénznem és árfolyamok → Árfolyamok automatikus frissítése online**.

### 5. Biztonsági mentések, exportálás, importálás és opcionális felhő
A MoneyBureau három, alkalmazáson belüli fiók nélküli mentési lehetőséget biztosít:
1. **Android Auto Backup** — Az Android rendszerbiztonsági mentése engedélyezve van (`allowBackup="true"`), explicit szabályokkal (`backup_rules.xml`, `data_extraction_rules.xml`) a `moneybureau_ledger.json` fájlra és a `Backups/` mappára. A mentést az Android OS és az Ön saját Google-fiókja kezeli (ha a telefon beállításaiban aktív), és ott bármikor kikapcsolható.
2. **Automatikus helyi / szinkronizált mappamentés** — Alapértelmezetten bekapcsolva, de kikapcsolható a **Beállítások → Automatikus mentés** menüben. Az alkalmazás a legfrissebb mentést (`moneybureau_latest.json`) és legfeljebb 5 napi pillanatképet tárol az Ön által kiválasztott mappában (helyi vagy szinkronizált Google Drive, OneDrive, iCloud, Dropbox mappa). Androidon kizárólag a rendszer *Storage Access Framework (SAF)* mechanizmusát használja az Ön által megadott mappához.
3. **Kézi JSON / CSV export és import** — Kérésére az alkalmazás `.json` vagy `.csv` fájlt készít, és átadja a rendszer megosztási/fájlkezelő ablakának. Az alkalmazáson kívülre exportált fájlokra a célplatform adatvédelmi feltételei vonatkoznak.

### 6. Alkalmazásengedélyek
A MoneyBureau kizárólag a működéshez szükséges minimális engedélyeket kéri:
- **`INTERNET` és `ACCESS_NETWORK_STATE`** — csak az opcionális árfolyamfrissítéshez;
- **Kiválasztott fájlok/mappák elérése** — csak exportálás, importálás vagy mentési mappa választásakor.

Az alkalmazás nem kér hely-, kamera-, mikrofon-, névjegy-, értesítés- vagy teljes tárhely-hozzáférési engedélyt.

### 7. Adatbiztonság és felhasználói felelősség
A helyi naplófájl és az exportált `.json` / `.csv` biztonsági mentések olvasható (titkosítatlan) formátumban készülnek, hogy bármikor áthozhatók és ellenőrizhetők legyenek más eszközre. Javasoljuk:
- a képernyőzár és a készülékszintű titkosítás használatát;
- az exportált fájlok körültekintő tárolását (ne tegye őket nyilvánossá).

### 8. Adatmegőrzés, törlés és az Ön jogai (GDPR)
Mivel a fejlesztő nem tárol adatot szerverein, minden adatvédelmi jogát (GDPR) közvetlenül az eszközén gyakorolhatja:
- **Hozzáférés és helyesbítés:** minden bejegyzés megtekinthető és szerkeszthető az alkalmazáson belül.
- **Adathordozhatóság:** a teljes napló exportálható `.json` vagy `.csv` formátumban.
- **Törlés:** egyes tételek törlése, teljes adattörlés a **Beállítások → Trezor adatai → Összes adat törlése** gombbal, vagy az alkalmazás eltávolítása. A külső mappába, felhőbe vagy Android Auto Backupba mentett másolatokat ott külön kell törölni.

### 9. Gyermekek adatainak védelme
A MoneyBureau tudatosan senkitől — beleértve a 13, illetve 16 év alatti gyermekeket — nem gyűjt személyes adatokat.

### 10. A tájékoztató módosítása és kapcsolat
A tájékoztató esetleges módosítása esetén az új verzió frissített hatálybalépési dátummal kerül közzétételre.

- **Fejlesztő / Kiadó:** `[Adja meg a fejlesztő / cég nevét]`
- **Kapcsolati e-mail:** `[Adja meg a támogatási e-mail-címet]`

---

<a id="ru"></a>
## Русский — Политика конфиденциальности

**Дата вступления в силу:** 29 декабря 2026 г.

### 1. Введение и основной принцип
**MoneyBureau** — это *offline-first* приложение для учёта личных финансов, созданное по принципу встроенной конфиденциальности (*Privacy by Design*). В приложении нет серверов разработчика, облачной базы данных, учётных записей, паролей и авторизации. Все введённые данные полностью остаются под вашим контролем.

### 2. Данные, которые мы НЕ собираем
Разработчик **MoneyBureau** не собирает, не обрабатывает, не продаёт и не передаёт третьим лицам:
- персональные данные (имя, адрес электронной почты, телефон, почтовый адрес);
- финансовые записи (операции, суммы, категории, валюты, начальный баланс, регулярные правила, заметки);
- аналитику использования, телеметрию, отчёты о сбоях (*crash logs*), идентификаторы устройства и рекламные идентификаторы (Advertising ID);
- контакты, точную или приблизительную геолокацию, камеру, микрофон и SMS.

### 3. Локальное хранение данных на устройстве
Все ваши данные — операции, регулярные правила, пользовательские курсы валют, выбранная тема, язык и настройки — хранятся **исключительно локально** в закрытой памяти приложения на вашем устройстве (`moneybureau_ledger.json` и резервная копия `moneybureau_ledger.json.bak`). Ни разработчик, ни третьи лица не имеют к ним доступа.

### 4. Необязательное подключение к интернету (только курсы валют)
Единственный необязательный исходящий сетевой запрос — анонимный `GET`-запрос к публичному сервису **`https://open.er-api.com/v6/latest/EUR`** для обновления справочных курсов 20 поддерживаемых валют.
- Вместе с этим запросом **не отправляются** никакие личные или финансовые данные.
- Как и при любом HTTP-запросе, базовые сетевые метаданные (например, IP-адрес) могут быть технически видны стороннему поставщику курсов в рамках его политики конфиденциальности.
- Для полностью автономной работы без сетевых запросов в любой момент отключите **Настройки → Валюта и курсы → Тихое обновление курсов онлайн**.

### 5. Резервные копии, экспорт, импорт и облачное хранилище
MoneyBureau предоставляет три способа резервного копирования без аккаунта внутри приложения:
1. **Android Auto Backup** — Включена системная резервная копия Android (`allowBackup="true"`) с явными правилами (`backup_rules.xml`, `data_extraction_rules.xml`) для `moneybureau_ledger.json` и папки `Backups/`. Копированием управляет ОС Android и ваш личный аккаунт Google (если опция включена в настройках телефона); её можно отключить там же в любое время.
2. **Автоматический бэкап в локальную / синхронизируемую папку** — Включён по умолчанию и может быть выключен в **Настройки → Автоматический бэкап**. Сохраняется актуальный файл (`moneybureau_latest.json`) и до 5 ежедневных снимков в выбранную вами папку (локальную либо синхронизируемую Google Drive, OneDrive, iCloud, Dropbox). На Android используется системный *Storage Access Framework (SAF)* только для выбранной вами папки.
3. **Ручной экспорт и импорт JSON / CSV** — По вашей команде приложение создаёт файл `.json` или `.csv` и передаёт его системному диалогу обмена/сохранения. После экспорта за пределы приложения действуют правила выбранного вами сервиса хранения.

### 6. Разрешения приложения
MoneyBureau запрашивает только минимально необходимые разрешения:
- **`INTERNET` и `ACCESS_NETWORK_STATE`** — исключительно для необязательного обновления курсов валют;
- **Доступ к выбранным файлам/папкам** — только когда вы сами выполняете экспорт, импорт или выбор папки бэкапа.

Приложение не запрашивает доступ к геолокации, камере, микрофону, контактам, уведомлениям или всему хранилищу устройства.

### 7. Безопасность данных и ответственность пользователя
Локальный файл и экспортированные резервные копии `.json` / `.csv` сохраняются в открытом (незашифрованном) виде для удобного переноса и восстановления. Рекомендуем:
- использовать блокировку экрана и системное шифрование устройства;
- бережно хранить экспортированные копии и не публиковать их в открытом доступе.

### 8. Хранение, удаление и ваши права (GDPR и иное законодательство)
Поскольку разработчик не хранит данные на серверах, вы реализуете все права напрямую на устройстве:
- **Доступ и исправление:** просмотр и редактирование всех записей внутри приложения.
- **Переносимость данных:** экспорт всей книги в `.json` или `.csv`.
- **Удаление:** удаление отдельных записей, полная очистка через **Настройки → Данные сейфа → Очистить все данные** или удаление приложения. Ранее сохранённые внешние копии (папка, облако, Android Auto Backup) необходимо удалять отдельно в соответствующем месте.

### 9. Конфиденциальность детей
MoneyBureau сознательно не собирает персональные данные ни от кого, включая детей младше 13 или 16 лет.

### 10. Изменения политики и контакты
При обновлении настоящей Политики конфиденциальности новая редакция публикуется с обновлённой датой вступления в силу.

- **Разработчик / издатель:** `[Укажите имя разработчика или компании]`
- **Контактный e-mail:** `[Укажите e-mail поддержки]`

---

<a id="it"></a>
## Italiano — Informativa sulla privacy

**Data di entrata in vigore:** 29 dicembre 2026

### 1. Introduzione e principio fondamentale
**MoneyBureau** è un'applicazione *offline-first* per la gestione delle finanze personali progettata secondo il principio *Privacy by Design*. Non utilizza server dello sviluppatore, database cloud, account utente, password né accessi. Tutti i dati inseriti restano esclusivamente sotto il tuo controllo.

### 2. Dati che NON raccogliamo
Lo sviluppatore di **MoneyBureau** non raccoglie, non elabora, non vende e non condivide nessuno dei seguenti dati:
- dati personali (nome, email, numero di telefono, indirizzo);
- dati finanziari (transazioni, importi, categorie, valute, saldo iniziale, regole ricorrenti, note);
- analisi di utilizzo, telemetria, log di arresto (*crash logs*) o identificativi del dispositivo / pubblicitari (Advertising ID);
- contatti, posizione precisa o approssimativa, fotocamera, microfono o SMS.

### 3. Archiviazione locale sul dispositivo
Tutti i dati — transazioni, regole ricorrenti, tassi personalizzati, tema, lingua e impostazioni — sono salvati **esclusivamente in locale** nella memoria privata dell'app (`moneybureau_ledger.json` e copia di sicurezza `moneybureau_ledger.json.bak`). Né lo sviluppatore né terze parti possono accedervi.

### 4. Connessione Internet opzionale (solo tassi di cambio)
L'unica richiesta di rete opzionale in uscita è una chiamata `GET` anonima verso **`https://open.er-api.com/v6/latest/EUR`** per aggiornare i tassi di cambio di riferimento delle 20 valute supportate.
- **Nessun dato personale o finanziario** viene inviato con questa richiesta.
- Come per ogni connessione web, i metadati di instradamento di base (es. indirizzo IP) possono essere tecnicamente visibili al fornitore terzo secondo la sua informativa sulla privacy.
- Per un funzionamento 100% offline senza alcun traffico di rete, disattiva in qualsiasi momento **Impostazioni → Valuta e tassi di cambio → Aggiorna tassi online automaticamente**.

### 5. Backup, esportazione, importazione e Cloud opzionale
MoneyBureau offre tre modalità di backup controllate dall'utente senza account nell'app:
1. **Android Auto Backup** — È abilitato il backup di sistema Android (`allowBackup="true"`) con regole esplicite (`backup_rules.xml`, `data_extraction_rules.xml`) per `moneybureau_ledger.json` e `Backups/`. Il backup è gestito dal sistema Android e dal tuo account Google personale (se attivo sul telefono) ed è disattivabile nelle impostazioni di sistema.
2. **Backup automatico in cartella locale / sincronizzata** — Attivo per impostazione predefinita e disattivabile in **Impostazioni → Backup automatico**. Salva la copia più recente (`moneybureau_latest.json`) e fino a 5 istantanee giornaliere nella cartella scelta (locale o sincronizzata Google Drive, OneDrive, iCloud, Dropbox). Su Android utilizza *Storage Access Framework (SAF)* solo per la cartella concessa esplicitamente.
3. **Esportazione e importazione manuale JSON / CSV** — Su tua richiesta genera un file `.json` o `.csv` tramite il dialogo di condivisione/file di sistema. Fuori dall'app si applicano le policy della destinazione scelta.

### 6. Autorizzazioni dell'app
MoneyBureau richiede solo le autorizzazioni minime essenziali:
- **`INTERNET` e `ACCESS_NETWORK_STATE`** — unicamente per l'aggiornamento opzionale dei tassi di cambio;
- **Accesso a file/cartelle selezionati** — solo quando avvii esportazione, importazione o selezione della cartella di backup.

Non richiede posizione, fotocamera, microfono, contatti, notifiche né accesso completo alla memoria.

### 7. Sicurezza dei dati e responsabilità dell'utente
Il file locale e i backup `.json` / `.csv` esportati sono salvati in formato leggibile (non cifrato) per consentire sempre il trasferimento e il ripristino su altri dispositivi. Si consiglia di:
- attivare blocco schermo e crittografia del dispositivo;
- custodire con cura i file esportati evitando la condivisione pubblica.

### 8. Conservazione, eliminazione e diritti dell'utente (GDPR)
Poiché nessun dato risiede su server dello sviluppatore, eserciti tutti i tuoi diritti GDPR direttamente dal dispositivo:
- **Accesso e rettifica:** visualizza e modifica ogni voce nell'app.
- **Portabilità:** esporta l'intero registro in `.json` o `.csv`.
- **Cancellazione:** elimina singole voci, cancella tutto da **Impostazioni → Dati cassaforte → Cancella tutti i dati**, o disinstalla l'app. Eventuali copie esterne (cartelle cloud o Android Auto Backup) vanno eliminate separatamente nella relativa posizione.

### 9. Privacy dei minori
MoneyBureau non raccoglie consapevolmente dati personali da nessuno, inclusi i minori di 13 o 16 anni.

### 10. Modifiche e contatti
Eventuali aggiornamenti alla presente informativa saranno pubblicati con una nuova data di entrata in vigore.

- **Sviluppatore / Editore:** `[Inserisci nome dello sviluppatore o azienda]`
- **Email di supporto:** `[Inserisci email di supporto]`

---

<a id="fr"></a>
## Français — Politique de confidentialité

**Date d'entrée en vigueur :** 29 décembre 2026

### 1. Introduction et principe fondamental
**MoneyBureau** est une application de suivi financier *offline-first* conçue selon le principe *Privacy by Design*. Elle fonctionne sans serveur développeur, sans base de données cloud, sans compte utilisateur, sans mot de passe et sans connexion. Toutes vos données restent exclusivement sous votre contrôle.

### 2. Données que nous NE collectons PAS
Le développeur de **MoneyBureau** ne collecte, ne traite, ne vend et ne partage aucune des données suivantes :
- identifiants personnels (nom, e-mail, numéro de téléphone, adresse) ;
- données financières (transactions, montants, catégories, devises, solde initial, règles récurrentes, notes) ;
- statistiques d'utilisation, télémétrie, rapports de plantage (*crash logs*) ou identifiants publicitaires/appareil (Advertising ID) ;
- contacts, localisation précise ou approximative, caméra, microphone ou SMS.

### 3. Stockage local sur votre appareil
Toutes vos données — transactions, règles récurrentes, taux personnalisés, thème, langue et préférences — sont stockées **exclusivement en local** dans l'espace privé de l'application (`moneybureau_ledger.json` et copie de secours `moneybureau_ledger.json.bak`). Ni le développeur ni aucun tiers n'y a accès.

### 4. Connexion Internet facultative (taux de change uniquement)
La seule requête réseau sortante facultative est une requête `GET` anonyme vers **`https://open.er-api.com/v6/latest/EUR`** afin d'actualiser les taux de référence des 20 devises prises en charge.
- **Aucune donnée personnelle ou financière** n'est transmise.
- Comme pour toute connexion Internet, les métadonnées techniques de routage (par ex. votre adresse IP) peuvent être visibles par ce fournisseur tiers selon sa propre politique de confidentialité.
- Pour un fonctionnement 100 % hors ligne sans aucun trafic réseau, désactivez à tout moment **Réglages → Devise & taux de change → Actualiser les taux en ligne**.

### 5. Sauvegardes, export, import et Cloud optionnel
MoneyBureau propose trois mécanismes contrôlés par l'utilisateur sans compte dans l'application :
1. **Android Auto Backup** — La sauvegarde système Android est activée (`allowBackup="true"`) avec des règles explicites (`backup_rules.xml`, `data_extraction_rules.xml`) incluant `moneybureau_ledger.json` et `Backups/`. Elle est gérée par Android OS et votre compte Google personnel (si activé sur l'appareil) et peut être désactivée dans les paramètres Android.
2. **Sauvegarde automatique dans un dossier local / synchronisé** — Activée par défaut et désactivable dans **Réglages → Sauvegarde automatique**. Enregistre le fichier le plus récent (`moneybureau_latest.json`) et jusqu'à 5 instantanés quotidiens dans le dossier choisi (local ou dossier Google Drive, OneDrive, iCloud, Dropbox synchronisé). Sur Android, seul le *Storage Access Framework (SAF)* est utilisé pour le dossier autorisé.
3. **Export / Import manuel JSON / CSV** — Sur votre action, génère un fichier `.json` ou `.csv` via le dialogue système de partage/fichiers. Une fois exporté hors de l'application, la politique de la destination choisie s'applique.

### 6. Autorisations de l'application
MoneyBureau demande uniquement les autorisations minimales nécessaires :
- **`INTERNET` et `ACCESS_NETWORK_STATE`** — uniquement pour la mise à jour optionnelle des taux de change ;
- **Accès aux fichiers/dossiers sélectionnés** — uniquement lors d'un export, import ou choix de dossier de sauvegarde.

Aucune autorisation de localisation, caméra, microphone, contacts, notifications ou stockage global n'est demandée.

### 7. Sécurité des données et responsabilité de l'utilisateur
Le fichier local et les sauvegardes `.json` / `.csv` exportées sont enregistrés en clair (non chiffrés) afin de permettre leur consultation et leur migration vers un autre appareil. Nous recommandons :
- d'activer le verrouillage d'écran et le chiffrement de l'appareil ;
- de conserver les fichiers exportés en lieu sûr et hors de tout partage public.

### 8. Conservation, suppression et droits (RGPD / GDPR)
Aucune donnée n'étant stockée sur des serveurs développeur, vous exercez vos droits directement sur votre appareil :
- **Accès et rectification :** consultez et modifiez chaque entrée dans l'application.
- **Portabilité :** exportez l'ensemble du livre en `.json` ou `.csv`.
- **Suppression :** supprimez des entrées individuelles, effacez tout via **Réglages → Données du coffre → Tout effacer**, ou désinstallez l'application. Les copies externes (dossiers cloud ou Android Auto Backup) doivent être supprimées séparément à leur emplacement.

### 9. Confidentialité des enfants
MoneyBureau ne collecte sciemment aucune donnée personnelle, y compris auprès des enfants de moins de 13 ou 16 ans.

### 10. Modifications et contact
Toute mise à jour de la présente politique sera publiée avec une nouvelle date d'entrée en vigueur.

- **Développeur / Éditeur :** `[Insérer le nom du développeur ou de la société]`
- **E-mail de support :** `[Insérer l'e-mail de support]`

---

<a id="es"></a>
## Español — Política de privacidad

**Fecha de entrada en vigor:** 29 de diciembre de 2026

### 1. Introducción y principio fundamental
**MoneyBureau** es una aplicación *offline-first* de control financiero personal diseñada bajo el principio de *Privacidad desde el Diseño*. Funciona sin servidores del desarrollador, sin bases de datos en la nube, sin cuentas de usuario, sin contraseñas y sin inicio de sesión. Todos tus datos permanecen exclusivamente bajo tu control.

### 2. Datos que NO recopilamos
El desarrollador de **MoneyBureau** no recopila, procesa, vende ni comparte ninguno de los siguientes datos:
- datos personales (nombre, correo electrónico, teléfono, dirección);
- información financiera (transacciones, importes, categorías, monedas, saldo inicial, reglas recurrentes, notas);
- analíticas de uso, telemetría, registros de fallos (*crash logs*) o identificadores de dispositivo/publicidad (Advertising ID);
- contactos, ubicación precisa o aproximada, cámara, micrófono o SMS.

### 3. Almacenamiento local en tu dispositivo
Todos tus datos — transacciones, reglas recurrentes, tipos de cambio personalizados, tema, idioma y preferencias — se guardan **exclusivamente de forma local** en el almacenamiento privado de la app (`moneybureau_ledger.json` y copia de respaldo `moneybureau_ledger.json.bak`). Ni el desarrollador ni terceros pueden acceder a ellos.

### 4. Conexión a Internet opcional (solo tipos de cambio)
La única solicitud de red saliente opcional es una petición `GET` anónima a **`https://open.er-api.com/v6/latest/EUR`** para actualizar los tipos de cambio de referencia de las 20 monedas admitidas.
- **No se envía ningún dato personal ni financiero.**
- Como en cualquier conexión web, los metadatos técnicos de red (por ejemplo, tu dirección IP) pueden ser visibles para el proveedor externo según su propia política de privacidad.
- Para un uso 100 % sin conexión y sin tráfico de red, desactiva en cualquier momento **Ajustes → Moneda y tipos de cambio → Actualizar tipos online automáticamente**.

### 5. Copias de seguridad, exportación, importación y nube opcional
MoneyBureau ofrece tres opciones de respaldo controladas por el usuario sin necesidad de cuenta en la app:
1. **Android Auto Backup** — El respaldo del sistema Android está habilitado (`allowBackup="true"`) con reglas explícitas (`backup_rules.xml`, `data_extraction_rules.xml`) para `moneybureau_ledger.json` y `Backups/`. Lo gestiona Android OS junto con tu cuenta personal de Google (si está activo en los ajustes del teléfono) y puede desactivarse allí en cualquier momento.
2. **Copia automática en carpeta local / sincronizada** — Activada por defecto y opcional para desactivar en **Ajustes → Copia automática**. Guarda el archivo más reciente (`moneybureau_latest.json`) y hasta 5 copias diarias en la carpeta elegida (local o carpeta sincronizada de Google Drive, OneDrive, iCloud o Dropbox). En Android utiliza *Storage Access Framework (SAF)* únicamente para la carpeta autorizada.
3. **Exportación e importación manual JSON / CSV** — Cuando lo solicitas, genera un archivo `.json` o `.csv` mediante el diálogo del sistema para compartir/guardar. Fuera de la app aplican las políticas del servicio de destino elegido.

### 6. Permisos de la aplicación
MoneyBureau solicita solo los permisos mínimos necesarios:
- **`INTERNET` y `ACCESS_NETWORK_STATE`** — únicamente para la actualización opcional de tipos de cambio;
- **Acceso a archivos/carpetas seleccionados** — solo cuando tú inicias una exportación, importación o selección de carpeta de copias.

No solicita permisos de ubicación, cámara, micrófono, contactos, notificaciones ni acceso global al almacenamiento.

### 7. Seguridad de los datos y responsabilidad del usuario
El archivo local y las copias `.json` / `.csv` exportadas se almacenan en formato legible (sin cifrar) para permitir siempre su revisión y migración entre dispositivos. Recomendamos:
- activar el bloqueo de pantalla y el cifrado del dispositivo;
- proteger las copias exportadas y evitar compartirlas públicamente.

### 8. Conservación, eliminación y tus derechos (RGPD / GDPR)
Dado que no almacenamos datos en servidores propios, ejerces todos tus derechos directamente en tu dispositivo:
- **Acceso y rectificación:** consulta y edita cada movimiento dentro de la app.
- **Portabilidad:** exporta todo tu libro en formato `.json` o `.csv`.
- **Supresión:** elimina movimientos individuales, borra todo desde **Ajustes → Datos de la bóveda → Borrar todos los datos**, o desinstala la app. Las copias externas guardadas en carpetas en la nube o en Android Auto Backup deben borrarse por separado en su ubicación.

### 9. Privacidad de los menores
MoneyBureau no recopila conscientemente información personal de ninguna persona, incluidos menores de 13 o 16 años.

### 10. Cambios en esta política y contacto
Cualquier actualización de esta Política de privacidad se publicará con una nueva fecha de entrada en vigor.

- **Desarrollador / Editor:** `[Inserta el nombre del desarrollador o empresa]`
- **Correo de soporte:** `[Inserta el correo de soporte]`
