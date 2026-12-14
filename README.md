# Rundenlauf Tracker v3 (Render Web-App + Android App / APK)

Live-Tracking-App für den Rundenlauf von **08:01 Uhr** (Sonnenaufgang) bis **16:16 Uhr** (Sonnenuntergang) mit **7,96 km pro Runde**.

## Neu in Version 3

1. **Vorzeitiger Start-Klick mit automatischem Start um 08:01 Uhr:**
   - Teilnehmer können bereits **vor 08:01 Uhr** auf **Start drücken** und sich startklar melden.
   - Der Zeitzähler bleibt bis zum Sonnenaufgang auf `00:00:00` (*Startklar*) und beginnt **automatisch ab 08:01:00 Uhr** zu laufen.
2. **Übersichtliche Rangliste:**
   - Im Tab **Rangliste** wird oben nur noch die Gesamtzahl der angemeldeten **Läufer** angezeigt (ohne aufsummierte Gesamtrunden/-kilometer aller Läufer).
3. **Android-Unterstützung & Passwortschutz (aus v2 enthalten):**
   - Direkt über Chrome auf Android installierbar (PWA inkl. Manifest, Service Worker & App-Icons) oder als native `.apk` über GitHub Actions kompilierbar.
   - Optionaler Teilnehmer-Passwortschutz über die Render-Umgebungsvariable `APP_PASSWORD` (`ADMIN_PIN` und `APP_PASSWORD` werden dank `sync: false` in `render.yaml` beim GitHub-Upload nicht überschrieben).
