# FAH-Friday – Sprachassistentin für den Mac

Friday hört auf „Hey Friday“, versteht Deutsch, spricht zurück und steuert deinen Mac: Apps öffnen, Termine vorlesen,
diktieren, Musik spielen, WiZ-Lampen schalten, den Roborock-Sauger losschicken, den Samsung-Fernseher bedienen – und für
alles Knifflige denkt sie mit Claude mit. Mit ihr plaudern kannst du auch einfach so, ganz ohne Weckwort.
Spracherkennung und Steuerung laufen lokal auf dem Mac – auf Wunsch mit Whisper, ganz ohne Cloud.

## ⬇️ Download

**[FAH-Friday herunterladen (ZIP, ca. 40 MB)](https://github.com/Arachnolord/fah-friday/releases/latest/download/FAH-Friday-ohne-Sprachmodell.zip)**

Alle Versionen: [Releases](https://github.com/Arachnolord/fah-friday/releases) · für Macs mit Apple-Chip (M1 und neuer)

## So sieht sie aus

**Das HUD** schwebt über allem und zeigt, was Friday gerade tut – wie eine KI, die mitdenkt: In Ruhe zuckt ab und zu ein
Gedanke durch ihr Netz, beim Zuhören öffnet sich die Blende um den Kern und schlägt im Takt deiner Stimme aus, beim
Denken feuern Signalketten in immer neuen Mustern, beim Arbeiten schießen sie nach außen. Drei Themen zur Wahl
(dazu HAL), am Orb frei verschiebbar:

<img src="screenshots/3-hud.gif" alt="HUD-Themen in Bewegung: Ruhe, hört zu, denkt, arbeitet" width="600">

<img src="screenshots/3-hud.png" alt="HUD-Themen FRIDAY (Mark 46), JARVIS (Mark 42) und JARVIS-Kern in allen Zuständen" width="760">

**FRIDAY als Figur** – statt des Orbs kann Friday als Figur auf deinen Bildschirmen wohnen (Hologramm oder
realistisch): Sie steht auf der Unterkante oder auf Fensterkanten, weicht Fenstern und der Maus aus, geht, springt und
wechselt den Bildschirm, hört zu, denkt nach, erklärt mit Gesten, tanzt zur Musik aus YouTube Music (passend zur Musikrichtung, mit ab und zu einem Spruch dazu – beides in den Einstellungen unter „Musik“ abschaltbar), lacht im Smalltalk – und wenn lange
niemand mit ihr spricht, langweilt sie sich, klopft an die Scheibe, setzt oder legt sich hin. Dafür bringt Friday eine
eigene, frei lizenzierte Figur mit („Original“, aus einer CC0-Grundfigur), wählbar im Menü unter „Darstellung“.

Als Hologramm steht sie auf dem Terminal eines Demo-Schreibtischs, winkt und sagt darunter, was sie erledigt hat:

<img src="screenshots/6-hologramm.png" alt="Friday als Hologramm auf einem Terminal-Fenster, winkt, darunter „Licht im Büro ist an.“" width="720">

Ihr Winken in Bewegung:

<img src="screenshots/6-hologramm.gif" alt="Friday als Hologramm winkt" width="480">

Einige ihrer 99 Bewegungen – stehen, zuhören, sprechen, tanzen, sitzen, liegen:

<img src="screenshots/7-hologramm-posen.png" alt="Friday als Hologramm in neun Posen nebeneinander" width="900">

Während einer Gesprächsaufnahme (Teams, sipgate) bleibt sie da und telefoniert, der Aufnahme-Hinweis steht über ihr:

<img src="screenshots/8-hologramm-telefon.png" alt="Friday als Hologramm mit der Hand am Headset, darüber „Aufnahme Teams 12:34“" width="720">

Realistisch dargestellt dieselbe Figur, mit ihrer Sprechzeile und in einigen Posen:

<img src="screenshots/9-friday.png" alt="Friday realistisch auf einem Terminal-Fenster, darunter „Morgen in München: 4 Grad und Sonne.“" width="720">

<img src="screenshots/9-friday-posen.png" alt="Friday realistisch in sieben Posen nebeneinander" width="900">

| Menü in der Menüleiste | Einstellungen – Seitenleiste mit Suche, hier „Smalltalk“ |
|---|---|
| <img src="screenshots/1-menue.png" alt="Friday-Menü: Stimme, Mikro, Darstellung, Licht, Sauger, Fernseher, Kamera, Tanzen, Gespräche" width="300"> | <img src="screenshots/2-einstellungen.png" alt="Einstellungen: Smalltalk mit Gemini und was Friday dabei darf" width="520"> |

Diktat mit lokalem Whisper – Friday tippt, was du sagst, Fachbegriffe und Namen inklusive:

<img src="screenshots/4-diktat.png" alt="Einstellungen: Diktat mit Whisper" width="520">

Ist Friday ausgeblendet, zeigt beim Diktieren per gehaltener Taste eine Pille unten in der Mitte, was du sagst:

<img src="screenshots/24-diktat-pille.png" alt="Pille mit dem gerade diktierten Satz" width="520">

Routinen zum Zusammenklicken – ein Befehlswort, und Friday arbeitet die Schritte der Reihe nach ab:

<img src="screenshots/5-routinen.png" alt="Einstellungen: Routinen-Bausatz mit „Start“ und „Feierabend“" width="520">

Zweimal klatschen startet eigene Schritte, je nachdem, ob der Mac gesperrt oder offen ist. Entsperrt wird nur, wenn dein
Schlüsselgerät (z. B. dein iPhone) in der Nähe ist:

<img src="screenshots/25-klatschen.png" alt="Einstellungen: Karte „Klatschen“ mit den Schritten für gesperrt und offen" width="520">

Friday sieht dich über die Kamera – sie winkt zurück, erwidert Zwinkern und Grimassen, erschrickt bei „Buh!“ und fragt
nach, wenn du sie lange keines Blickes würdigst. Alles bleibt auf dem Mac, kein Bild wird gespeichert:

<img src="screenshots/13-kamera.png" alt="Einstellungen: Kamera – worauf Friday reagiert" width="520">

## Erster Start

1. ZIP entpacken.
2. Rechtsklick auf **Entsperren.command** → „Öffnen“ → im Dialog „Öffnen“.
   Das entsperrt die App einmalig und startet sie (die App ist nicht von Apple notarisiert).
3. Mikrofon- und Spracherkennungs-Zugriff erlauben. Oben in der Menüleiste erscheint das Friday-Symbol.

Die ersten Schritte stehen auch in der **LIESMICH.txt** im ZIP.

## So benutzt du sie

- **„Hey Friday …“** oder **„Friday …“** vor jedem Befehl – z. B. „Hey Friday, öffne Safari“, „Friday, wie ist mein Tag heute“.
- **Smalltalk:** „Hey Friday, Lust auf Smalltalk?“ – danach redest du ohne Weckwort weiter, bis „Hey Friday, stopp“.
  Friday plaudert wahlweise mit **Gemini** (empfohlen, eigener API-Schlüssel), **Apple Intelligence** (lokal) oder
  **Claude**, geht auf dich ein und erledigt Wünsche zwischendurch (Wetter, Termine, Musik, Licht …). Was sie dabei ohne
  Weckwort darf, schaltest du in den Einstellungen einzeln frei; Humor und Sprechweise stellst du dort auch ein.
- **Diktat:** „Hey Friday, Diktat“ → alles Gesagte wird ins aktive Textfeld getippt, bis „Hey Friday, stopp“.
  Wahlweise mit **Whisper (lokal)**: Friday schreibt jedes Stück auf dem Mac neu und erkennt Fachbegriffe deutlich besser.
  Das Modell (large-v3-turbo, 574 MB) lädt Friday beim ersten Auswählen selbst und prüft es per Prüfsumme.
- **Routinen:** Unter Einstellungen → Routinen & Ruhezeit baust du dir Abläufe aus Bausteinen – z. B. „Hey Friday, Start“
  = Mac entsperren, Licht an, Browser öffnen, Playlist abspielen; „Hey Friday, Feierabend“ = Musik aus, Licht aus,
  Bildschirm sperren. Auch Ton und Bildschirm lassen sich aus- und einschalten, zwischen zwei Schritten kann Friday 1, 3 oder 5 Sekunden warten, und je Schritt wählst du, ob sie ihn bestätigt. Dazu Erinnerungen, Zeitpläne und eine Ruhezeit.
- **Gedächtnis und Recherche:** „Merk dir …“ behält Friday dauerhaft; längere Fragen recherchiert sie im Hintergrund.
- **Standard-Apps:** Welche App Friday für Musik (YouTube Music, Spotify, Apple Music), Browser, Mail, Kalender, Notizen,
  Nachrichten und Terminal nimmt, legst du unter Einstellungen → Standard-Apps fest.
- **Licht (WiZ):** „Hey Friday, Licht im Wohnzimmer an“, „Licht auf 30 Prozent“ – direkt im Heimnetz, ohne Cloud.
- **Sauger (Roborock):** „Hey Friday, saug die Küche“, „Sauger zur Station“ – nach einmaliger Anmeldung nur im Heimnetz.
- **Fernseher (Samsung):** „Hey Friday, starte YouTube auf dem Fernseher“, „Fernseher lauter“, „Fernseher zweimal runter
  und play“, „Fernseher aus“ – Apps starten, Auswahl bewegen, Ton und An/Aus direkt im Heimnetz, nach einmaligem Koppeln
  („Zulassen“ am Fernseher). Ist er aus, schaltet Friday ihn für die App ein.
- **Mac per Stimme entsperren (optional):** Mit hinterlegtem Mac-Passwort und einem Schlüsselgerät (iPhone, Watch, AirPods …)
  entsperrt „Hey Friday, entsperren“ den Sperrbildschirm – nur mit deiner angelernten Stimme UND wenn das Gerät in der
  Nähe ist. Das Passwort liegt nur im macOS-Schlüsselbund.
- **Gespräche (optional, ab Werk aus):** Teams- und sipgate-Gespräche aufnehmen, nach dem Auflegen lokal mitschreiben und
  zusammenfassen – verschlüsselt auf deinem Mac.
- **Sichern & Wiederherstellen:** Einstellungen, Routinen, Gedächtnis, Stimmprofil und Schlüssel als eine Datei, mit
  Passwort verschlüsselt – zum Sichern oder Umziehen auf einen neuen Mac.
- Alles Weitere (Name, Stimme, HUD-Thema, Licht, Sauger, Fernseher …) stellst du im Friday-Menü unter **Einstellungen**
  ein – mit Seitenleiste und Suche („Weckwort“, „Whisper“, „Smalltalk“ …).

## Stimme

Diese Ausgabe enthält **keine trainierte Friday-Stimme**. Friday spricht mit der besten installierten deutschen
macOS-Stimme (am schönsten mit einer „Premium“-Stimme) – optional über **ElevenLabs** mit deinem eigenen API-Schlüssel
(liegt nur im macOS-Schlüsselbund). Eine eigene lokale Piper-Stimme lässt sich in den Einstellungen einrichten.

## Voraussetzungen

- macOS auf einem Mac mit Apple-Chip.
- Für die mitdenkenden Antworten („Gehirn“) muss **[Claude Code](https://claude.ai/code)** installiert und angemeldet sein.
  Ohne das funktionieren Sprachsteuerung und direkte Befehle weiterhin.
- Smalltalk mit Gemini braucht einen eigenen API-Schlüssel (Google AI Studio), Smalltalk mit Apple braucht eingeschaltete
  Apple Intelligence.

## Gut zu wissen

- Friday führt Befehle **selbst auf deinem Mac aus**. Unumkehrbares (senden, kaufen, löschen, posten) macht sie nur nach
  Rückfrage – nur ein klares „Ja“ führt aus; „Nein“, „Stopp“ oder Schweigen bricht ab.
- Mit **„Nur meine Stimme“** (8 Sätze anlernen) reagiert Friday nur auf dich – fremde Stimmen und der Fernseher lösen nichts aus.
- Persönliche Einstellungen bleiben auf deinem Mac (`~/Library/Application Support/FAH-Friday/`); Schlüssel liegen im
  macOS-Schlüsselbund. Ins Protokoll schreibt Friday keine Diktat-, Smalltalk- oder Gesprächsinhalte.

## Fremdbestandteile

Sprechererkennung: [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (Apache-2.0), ONNX Runtime (MIT),
Modell [3D-Speaker ERes2Net](https://github.com/modelscope/3D-Speaker) (Apache-2.0). Lizenzangaben in der App unter
`Contents/Resources/stimme/LIZENZEN.txt`.
Spracherkennung lokal (optional): [whisper.cpp](https://github.com/ggml-org/whisper.cpp) v1.9.6 (MIT, Lizenz unter
`Contents/Resources/erkennung/LIZENZ-whisper.cpp.txt`), Modell OpenAI Whisper large-v3-turbo (MIT) – wird nicht
mitgeliefert, sondern bei Bedarf geladen.

---

© 2026 Fabian Hammer – Alle Rechte vorbehalten. Inoffiziell; nicht verbunden mit Apple, Anthropic, Google, ElevenLabs, WiZ,
Roborock oder Samsung.
