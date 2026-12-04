# Funk-Toolbox als eigene App

Alles Wichtige steckt in `www/index.html` (eine Datei, keine Server-Technik nötig).
Als eigene App oder von einem eigenen https-Server darf die Seite das Mikrofon benutzen.
Dann empfängt sie FT4 live (Auswertung am Ende jedes 7,5-s-Slots) und nimmt SSTV auf.
Zusätzlich kann sie die Sendetöne als WAV-Datei speichern.

## Weg A: Installierbare Web-App (einfach, ohne Android Studio)

1. Lade den Inhalt des Ordners `www` auf einen Webspace mit https
   (zum Beispiel GitHub Pages, Netlify, oder dein eigener Server).
2. Öffne die Adresse in Chrome auf dem Android-Gerät.
3. Menü, dann "App installieren" oder "Zum Startbildschirm hinzufügen".
4. Beim ersten Tippen auf "Mikrofon starten" das Mikrofon erlauben.

Nach dem ersten Laden läuft die App auch ohne Netz. Die Schrift fällt dann auf die
Systemschrift zurück.

## Weg B: Echte Android-App (APK) mit Capacitor

Das habe ich in meiner Umgebung nicht bauen können, weil dort kein Android-SDK und kein
npm-Zugang vorhanden sind. Die Web-App selbst ist getestet, die Schritte unten folgen der
Capacitor-Dokumentation und sind nicht von mir ausgeführt.

Voraussetzungen: Node.js, Android Studio (mit Android SDK), JDK 17 oder neuer.

```
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap add android
npx cap sync android
```

Dann in `android/app/src/main/AndroidManifest.xml` direkt vor `<application` ergänzen:

```
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
```

Danach:

```
npx cap open android
```

In Android Studio: Build, Build Bundle(s) / APK(s), Build APK(s). Die Datei `app-debug.apk`
auf das Handy kopieren und installieren (Installation aus unbekannter Quelle erlauben).
Für den Play Store brauchst du ein signiertes App-Bundle.

Die App-Kennung `de.example.funktoolbox` in `capacitor.config.json` solltest du vorher
durch deine eigene ersetzen.

## Hinweise zum Betrieb

- Stelle die Uhrzeit des Geräts auf automatische Zeit. FT4 braucht etwa eine Sekunde Genauigkeit.
- Der Pegelbalken soll nie ganz ausschlagen. Bei Übersteuerung meldet die App es.
- Echo- und Rauschunterdrückung schaltet die App für den Mikrofonzugriff ab.
- Das Funkgerät schaltest du selbst auf Senden (VOX oder Taste). Die App steuert keine PTT.
- Zum Empfang führst du den Empfängerton per Kabel oder Audio-Interface auf den
  Mikrofon- oder Headset-Eingang. Über den Lautsprecher geht es auch, ist aber schlechter.
- Senden nur mit gültiger Amateurfunkzulassung und innerhalb des Bandplans.

## Bekannte Grenzen

- FT4: sicher bis etwa -10 dB, bei -14 dB etwa jede zweite Nachricht. WSJT-X ist bei sehr
  schwachen und überlagerten Signalen besser. Nicht-Standard-Rufzeichen (Typ 4) werden nicht
  angezeigt.
- SSTV: Martin M1/M2, Scottie S1/S2, Robot 36, PD50/90/120. Robot 36 und die PD-Modi sind
  etwas unschärfer.
- Die Live-Aufnahme für SSTV ist auf 4 Minuten begrenzt, das Bild erscheint nach "Stopp und dekodieren".
