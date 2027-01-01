# Agent 00Cheese in den App Store bringen

Die App-Kennung `de.miezsweeper.app`, der Projektname und die Webadressen heißen weiter Miezsweeper. Die Kennung lässt sich nicht mehr ändern, Spieler sehen sie nicht. Die frühere Katzenversion steht im Verlauf als Stand `96797cd`.

Das Spiel liegt in `www/index.html`. Die Ordner `ios` und `android` sind die fertigen App-Projekte darum herum. Technik: Capacitor 8.

## Vor dem ersten Hochladen

1. **App-Kennung festlegen.** Voreingestellt ist `de.miezsweeper.app`. Sie lässt sich nach der Veröffentlichung nicht mehr ändern. Wenn sie vergeben ist oder du eine eigene möchtest (zum Beispiel deine Domain rückwärts):
   - iPhone: in `codemagic.yaml` bei `BUNDLE_ID` (mit eigenem Mac: in Xcode unter "Signing & Capabilities")
   - Android: in `android/app/build.gradle` die Zeile `applicationId` ändern
   - `appId` in `capacitor.config.json` genauso anpassen
2. **Hilfe und Datenschutzerklärung veröffentlichen.** In `docs/index.html` und `docs/datenschutz.html` die gelben Stellen (`<mark>…</mark>`) ausfüllen. Danach auf GitHub unter "Settings > Pages" bei "Branch" `main` und `/docs` wählen und speichern. Adressen für App Store Connect:
   - Support-URL: https://demi-c0de.github.io/Miezsweeper/
   - Datenschutz-URL: https://demi-c0de.github.io/Miezsweeper/datenschutz.html
3. **Namen prüfen.** Im App Store, bei Google Play und in den Markenregistern (DPMA, EUIPO) nach dem gewünschten Namen suchen. Achtung bei "Agent 00…": Der Name erinnert an James Bond, dessen Rechteinhaber auch gegen Parodien vorgegangen sind.

## iPhone mit Windows-PC

Der Mac steht in der Cloud: Codemagic baut die App nach den Vorgaben in `codemagic.yaml`.

### A. Probebau, noch ohne Kosten

1. Kostenloses Konto auf github.com anlegen und "GitHub Desktop" installieren.
2. In GitHub Desktop: "File > Add local repository", diesen Ordner wählen, "create a repository" anklicken, dann "Publish repository". Den Haken bei "Keep this code private" lassen.
3. Auf codemagic.io mit GitHub anmelden, als persönliches Konto (nicht als Team, sonst fallen die Freiminuten weg).
4. "Add application" wählen, das Projekt `miezsweeper-app` auswählen.
5. "Start new build", Ablauf "1 Probebau" wählen. Wird alles grün, lässt sich die App bauen. Bei Rot die Fehlermeldung kopieren.

### B. Apple-Konto

1. Auf developer.apple.com/programs/enroll als "Individual" anmelden. Den echten Namen verwenden, er steht später als Anbieter im Store. Der Apple Account braucht die Zwei-Faktor-Anmeldung.
2. Nach der Freischaltung auf developer.apple.com/account/resources/identifiers eine "App ID" vom Typ "App" anlegen: Description `Miezsweeper`, Bundle ID "Explicit" `de.miezsweeper.app`. Keine Zusatzfunktionen anhaken. Ist die Kennung vergeben, eine andere nehmen und sie in `codemagic.yaml` bei `BUNDLE_ID` und in `capacitor.config.json` bei `appId` eintragen.
3. Auf appstoreconnect.apple.com unter "Apps" auf das Plus klicken, "Neue App": iOS, Name Miezsweeper, Sprache Deutsch, die Bundle-ID von eben, SKU `miezsweeper`.

### C. Codemagic mit Apple verbinden

1. In App Store Connect: "Benutzer und Zugriff > Integrationen > App Store Connect API", neuen Schlüssel mit der Rolle "App Manager" erzeugen. Die .p8-Datei lässt sich nur einmal herunterladen.
2. In der Windows-Eingabeaufforderung (cmd) einen Signierschlüssel erzeugen:

       ssh-keygen -t rsa -b 2048 -m PEM -f "%USERPROFILE%\Documents\ios_schluessel" -q -N ""

3. In Codemagic beim Projekt unter "Environment variables" vier Werte anlegen, jeweils als "Secret" und in der Gruppe `apple`:
   - `APP_STORE_CONNECT_ISSUER_ID`: die Issuer ID, steht über der Schlüsselliste
   - `APP_STORE_CONNECT_KEY_IDENTIFIER`: die Schlüssel-ID
   - `APP_STORE_CONNECT_PRIVATE_KEY`: kompletter Inhalt der .p8-Datei
   - `CERTIFICATE_PRIVATE_KEY`: kompletter Inhalt der Datei `ios_schluessel` (die ohne .pub), mit BEGIN- und END-Zeile

**Beide Schlüsseldateien sicher aufbewahren** und niemandem schicken, auch nicht in einen Chat kopieren. Sie gehören nicht in den Projektordner.

### D. Testen und einreichen

1. In Codemagic den Ablauf "2 App Store" starten. Die App landet danach in App Store Connect unter "TestFlight".
2. Dich dort als internen Tester eintragen, auf dem iPhone die App "TestFlight" laden und das Spiel ausprobieren: Ton, Vibration, App schließen und wieder öffnen (ist der Spielstand noch da?).
3. In App Store Connect die Texte aus `store/store-texte.md` und die Bilder aus `store/screenshots-iphone-mittel` (mittleres Display) oder `store/screenshots-iphone` (großes Display) einfügen, Preis kostenlos, dazu Datenschutz-Adresse, Support-Adresse, Altersfreigabe und Händlerstatus.
4. Den Build auswählen, "Zur Prüfung hinzufügen" und absenden.

## iPhone mit Mac

Node.js 22 oder neuer und Xcode 26 oder neuer installieren, dann in diesem Ordner `npm install` und `npm run ios`. In Xcode das Team auswählen und mit "Product > Archive" hochladen.

## Android (Windows, Mac oder Linux)

1. Android Studio und Node.js (Version 22 oder neuer) installieren.
2. Im Terminal in diesem Ordner:

       npm install
       npm run android

3. Handy anschließen und auf den Play-Knopf drücken, um das Spiel zu testen.
4. Bei play.google.com/console ein Entwicklerkonto anlegen.
5. In Android Studio "Build > Generate Signed App Bundle" wählen und einen Schlüssel erstellen. **Schlüsseldatei und Passwort sicher aufbewahren**, du brauchst sie für jedes Update.
6. Die .aab-Datei in der Play Console in einen geschlossenen Test hochladen und die Tester einladen.
7. Danach den Produktionszugriff beantragen. Symbol, Banner und Bilder liegen im Ordner `store`.

## Später etwas ändern

`www/index.html` bearbeiten, dann `npm run ios` oder `npm run android` ausführen. Für jedes Update die Versionsnummer erhöhen: beim iPhone `MARKETING_VERSION` in `ios/App/App.xcodeproj/project.pbxproj` (zwei Stellen), die Build-Nummer zählt Codemagic selbst hoch. Bei Android in `android/app/build.gradle` (`versionCode` und `versionName`).

## Schriften

Lilita One und Nunito stehen unter der SIL Open Font License. Die Lizenztexte liegen in `www/fonts` und müssen dort bleiben.
