# STATUS – Schwimmgrüppchen PWA (2026-10-21)

## Aktuelle Version
- v2.0.0 (Supabase + GitHub Pages), Repository `signbotsgitti/Schwimmgrueppchen`
- v1 (Cloudflare Pages + D1) wurde am selben Tag gemerged und durch v2 ersetzt, weil kein Cloudflare-Konto vorhanden ist
- Deployt: https://signbotsgitti.github.io/Schwimmgrueppchen/ (GitHub Pages, Repo public), Supabase-Projekt `yjwqqupabzwxqonxdzcm` (Irland)
- Sprachen: de/en/fr; Buchten: Binisafúa, Alcaufar, Mesquida, Son Bou

## Architektur
- Statische PWA in `public/` (Vanilla JS, Service Worker für App-Shell mit relativen Pfaden, Manifest, Icons), Hosting GitHub Pages unter `/Schwimmgrueppchen/`
- Supabase Postgres; API = SQL-Funktionen `api_*` (SECURITY DEFINER), Aufruf per PostgREST-RPC mit anon-Key
- Token-Prüfung in `app_me()`; Fehler als `PTxxx`-Errcodes → PostgREST liefert passende HTTP-Status (401/403/404/409)
- Tabellen mit RLS ohne Policies, Rechte für anon/authenticated entzogen; nur `api_*` sind ausführbar
- Tagesdaten pro Datum (Europe/Madrid in SQL) → automatischer Reset 00:00
- Wetter: Browser holt Open-Meteo Forecast (past_days=3) + Marine für alle Buchten in je einem Request, Auswertung in `public/lib/weather.js`
- Ampellogik in `public/lib/ampel.js` (rein, 21 Tests), Konfiguration in `public/lib/config.js`
- Standard-Treffzeit/-Bucht: Admin-Einstellung in `settings` (api_admin_settings), Fallback 16:15/Binisafúa in SQL und config.js; DB speichert pro Tag nur Abweichungen (`day_settings`: Uhrzeit und Bucht je mit Vorschlagendem)
- Eingaben: Bucht per Auswahlliste, Uhrzeit per nativem Zeitfeld (iOS-Rad); während ein Feld aktiv ist, wird nicht neu gerendert
- Quallenmeldung überlagert die Berechnung (mind. rot); Empfehlung = niedrigste Stufe, Gleichstand → Reihenfolge in `BAYS`
- Geolokation nur im Client; außerhalb der Bounding-Box ist „Ich komme“ gesperrt und der Status wird einmal pro Tag automatisch auf „away“ gesetzt (außer bei „no“)
- „away“ gilt über Tage weiter: `app_state` übernimmt das letzte frühere „away“, solange am Zieltag kein Eintrag steht (`carried: true`); die Statistik schreibt es clientseitig fort
- Ungelesene Pinnwand-Nachrichten: Badging API + Zähler am Tab
- Zieltag: `app_target_day()` in SQL liefert morgen, sobald 1 h nach der Treffzeit (Standard 16:15 auch in SQL hinterlegt) vergangen ist; Status, Treffzeit, Bucht, Quallen und Wetterfenster folgen dem Zieltag
- Status „maybe“ (Überraschung) als eigener Wert; Admin kann per `api_admin_attendance` den Status anderer setzen (Liste: Zieltag; Statistik-Kalender: beliebiger Tag, Nachtrag für Personen ohne Link)
- Fotos in der Pinnwand: Browser verkleinert auf 1280 px JPEG, Upload per Storage-REST in Bucket `pinnwand` (öffentlich lesbar, Insert nur JPEG ≤ 2 MB mit Pfadmuster Tag/hex.jpg), Pfad in `messages.attachment`; Lightbox in der App. Keine Videos (Free-Tier-Limits).
- Statistik-Tab: `api_history` (letzte 30/90/365 Tage), Rangliste nach Zusagen, Kalenderraster (Statusfarben), Excel-Export über eigenen XLSX-Writer `public/lib/xlsx.js` (ohne Abhängigkeiten)
- Tests: 21 Ampel + 11 SQL-API auf PGlite (Postgres in WASM), GitHub Actions führt sie vor jedem Deploy aus

## Entscheidungen
- 2026-11-04 Fehler behoben: Eine für heute gesetzte Uhrzeit, deren Stunde Nachlauf schon vorbei war, ließ die App sofort auf morgen springen; alle Folgeeingaben landeten am Folgetag. Jetzt lehnt `api_time` solche Zeiten ab (PT409) und erlaubt mit `p_day = 'today'` die Korrektur der heutigen Zeit aus dem Morgen-Modus; `app_state` liefert `todayMeet`.
- 2026-10-22 Ampel gegen Quallen-Zusammenfassung (Mittelmeer) abgeglichen: Abklingen jetzt zweistufig (ablandiger Wind 4 h/Stufe, Flaute 12 h/Stufe), Starkwind-Hinweis ab 40 km/h auflandig in den letzten 12 h. Stufen 12/24/48 h und 10 km/h bestätigt.
- Supabase statt Cloudflare: vorhandenes Konto. Konsequenz: Backend in SQL statt JavaScript, Wetterabruf in den Browser verlegt.
- RPC-Funktionen statt Edge Functions: kein CLI, kein Deploy-Schritt, eine SQL-Datei im Editor genügt. Nachteil: Logik in plpgsql, dafür mit Tests abgedeckt.
- Wetter im Browser statt im Backend: Open-Meteo erlaubt CORS, 5 Personen erzeugen vernachlässigbare Last; dafür kein serverseitiger Cache mehr.
- GitHub Pages statt Supabase Storage für das Frontend: sauberer Pfad für Service-Worker-Scope und PWA-Installation.
- Lovable nicht genutzt: erwartet eigene React-Projekte und würde den Code überschreiben.
- Seeds/Links bleiben in `handover/` und sind per `.gitignore` ausgeschlossen (Tokens = Zugang).

## Offene Punkte
- [x] Supabase-Projekt, Schema, Seed, Key/URL, GitHub Pages: erledigt am 2026-10-21
- [x] `supabase/2026-10-21-update-franzoesisch.sql` ausgeführt (fr zulassen, Marie Solange auf fr)
- [x] `supabase/2026-10-21-update-bucht.sql` ausgeführt (Bucht pro Tag wählbar)
- [x] Historie-Update ausgeführt (komplettes Schema erneut eingespielt)
- [x] Status „Überraschung“ und Admin-Nachtrag eingespielt
- [x] Standardwerte-Update eingespielt
- [x] Foto-Update eingespielt
- [x] Zeitschutz-Update eingespielt
- [ ] `supabase/2026-11-15-update-insel.sql` oder komplettes Schema ausführen („Nicht auf der Insel“ gilt weiter)
- [x] Windsektoren nach Ortskenntnis gesetzt (2026-10-22): Mesquida E, Alcaufar SE, Binisafúa S, Son Bou S–W
- [ ] Open-Meteo live prüfen (aus der Entwicklungsumgebung gesperrt; lokal nur gemockt)
- [ ] Nach erstem Betrieb Schwellen (12/24/48 h, 10 km/h, Abklingen 4/12 h) mit Erfahrung abgleichen
- [ ] Supabase-Pause nach 7 Tagen Inaktivität im Blick behalten (Winterpause)

## Pfade
- Frontend: `public/index.html`, `public/app.js`, `public/i18n.js`, `public/styles.css`, `public/sw.js`, `public/manifest.webmanifest`, `public/supabase-config.js`
- Logik/Konfig: `public/lib/config.js`, `public/lib/ampel.js`, `public/lib/weather.js`, `public/lib/time.js`
- Backend: `supabase/2026-10-21-schema.sql`, Updates: `supabase/2026-10-21-update-franzoesisch.sql`, `supabase/2026-10-21-update-bucht.sql`, `supabase/2026-10-21-update-historie.sql`, `supabase/2026-10-21-update-ueberraschung.sql`, `supabase/2026-10-27-update-standardwerte.sql`, `supabase/2026-10-28-update-fotos.sql`, `supabase/2026-11-04-update-zeitschutz.sql`, `supabase/2026-11-15-update-insel.sql`
- Skripte: `scripts/seed.mjs`, `scripts/dev-server.mjs`, `scripts/make-icons.mjs`, `scripts/weather-mock.mjs`
- Tests: `test/ampel.test.mjs`, `test/api.test.mjs`, `test/_pg.mjs`
- CI/Deploy: `.github/workflows/pages.yml`
- Doku: `README.md`, `docs/2026-10-21-DEPLOYMENT.md`
