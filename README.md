# Meine Remix-KI 🤖🎵✨

Deine eigene KI – **kostenlos** und **privat**. Eine einzelne HTML-Datei, kein Konto, keine Cloud-Pflicht, keine laufenden Kosten. Alle Chats, Regeln und Audio-Dateien werden nur lokal auf deinem Gerät gespeichert.

## Deine Regeln – du bestimmst, was die KI darf

Unter **⚙️ Einstellungen & Regeln** tippst du selbst ein:

- ✅ **Was die KI erstellen soll** – eine Erlaubnis pro Zeile (z. B. „Geschichten und Gedichte", „Hausaufgaben-Hilfe")
- 🚫 **Was die KI NIEMALS erstellen soll** – ein Verbot pro Zeile (z. B. „Gewalt", „Hausaufgaben komplett vorschreiben")

Die KI lehnt Verbotes-Anfragen höflich ab – auch wenn sie anders formuliert werden. Die Regeln gelten im **Chat** und im **Erstellen/Remix-Studio**.

## Eigene MP3 / Musik hochladen 🎵

Im Tab **🎨 Erstellen / Remix** gibt es eine Musik-Mediathek:

1. Auf **„⬆️ MP3 / Audio hochladen"** klicken oder Dateien einfach in den Kasten **ziehen** (MP3, WAV, OGG, M4A, FLAC)
2. Tracks direkt in der App abspielen (Play/Pause, Spulleiste, automatisch weiter zum nächsten Track)
3. Alles bleibt **komplett auf deinem Gerät** – nichts wird zu irgendwelchen Servern hochgeladen
4. 🎧 **KI hört das Audio (optional):** Neben jedem Track gibt es einen Kopfhörer-Button. Damit die KI den Inhalt wirklich hören kann (transkribieren, zusammenfassen, Liedtext schreiben …), wähle in den Einstellungen den Anbieter **Mistral AI** – deren Modell **Voxtral** kann Audio verstehen. Lokale Ollama-Modelle können Audio-Inhalte leider nicht hören.

## So startest du (in 2 Minuten)

### Option A: Komplett kostenlos & 100 % privat mit Ollama (empfohlen)

Die KI läuft direkt auf deinem PC. Nichts geht ins Internet.

1. **Ollama herunterladen:** https://ollama.com/download (Windows / Mac / Linux)
2. **Ollama mit Browser-Zugriff starten** – im Terminal eingeben:
   - **Mac / Linux:**
     ```bash
     OLLAMA_ORIGINS=* ollama serve
     ```
   - **Windows PowerShell:**
     ```powershell
     $env:OLLAMA_ORIGINS="*"
     ollama serve
     ```
3. **Ein Modell herunterladen** (einmalig, z. B. ein kleines, schnelles):
   ```bash
   ollama pull llama3.2
   ```
   Weitere gute kostenlose Modelle: `llama3.1` (besser, größer), `qwen2.5`, `mistral`, `gemma2`.
4. **`index.html` doppelklicken** – sie öffnet sich im Browser. Fertig! 🎉

> Die App erkennt Ollama automatisch und zeigt oben rechts „🟢 Ollama verbunden".

### Option B: Über eine kostenlose Cloud-API (wenn dein PC zu schwach ist)

1. In der App auf **⚙️ Einstellungen** klicken
2. Anbieter wählen:
   - **Mistral AI:** kostenlosen Schlüssel auf https://console.mistral.ai erstellen („API Keys"), Modell z. B. `mistral-small-latest`
   - **OpenRouter:** kostenlosen Schlüssel auf https://openrouter.ai/keys erstellen, dann ein Modell mit **`:free`** wählen, z. B. `meta-llama/llama-3.3-70b-instruct:free`
3. Schlüssel einfügen → **Speichern**

Der Schlüssel wird **nur lokal in deinem Browser** gespeichert (localStorage) und nirgendwo sonst hin gesendet als direkt an den API-Anbieter.

## Funktionen

- 💬 Chat mit Streaming-Antworten (Antwort erscheint Wort für Wort)
- 🗂️ Mehrere Unterhaltungen mit Verlauf (lokal gespeichert)
- 🧠 Persönlichkeit frei konfigurierbar (System-Prompt)
- 🔒 Alles bleibt auf deinem Gerät – keine Server, keine Registrierung, keine Kosten
- 🌙 Schöne Dunkel-Design-Oberfläche auf Deutsch

## Häufige Probleme

| Problem | Lösung |
|---|---|
| „🔴 Ollama nicht erreichbar" | Läuft `ollama serve`? Wurde es mit `OLLAMA_ORIGINS=*` gestartet? |
| „model not found" | `ollama pull llama3.2` im Terminal ausführen |
| Antwort bleibt leer | Browser-Konsole (F12) öffnen und Fehlermeldung prüfen |
| Ollama ist langsam | Kleineres Modell nehmen, z. B. `llama3.2:1b` |

## Hinweis

Der Browser kann die Ollama-API nur aufrufen, wenn Ollama mit `OLLAMA_ORIGINS=*` (oder der genauen Adresse der Seite) gestartet wurde – das ist eine Sicherheitsfunktion von Ollama, kein Fehler der App.
