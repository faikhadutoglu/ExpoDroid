# DUAL-E – der Messeroboter der DHBW

<p align="center">
  <img src="bilder/dual-e.jpg" alt="DUAL-E, der Messeroboter" width="420">
</p>

DUAL-E ist ein Roboter für Hochschulmessen. Er fährt über den Stand, winkt, schaut Besucher an
und **beantwortet Fragen zum dualen Studium an der DHBW** – mit eigener Stimme.

Entstanden ist er als Studienarbeit im 5. und 6. Semester an der DHBW.

## Was DUAL-E kann

- 🗣️ **Zuhören und sprechen:** Knopf drücken, Frage stellen – DUAL-E antwortet laut.
- 🧠 **Antworten mit KI:** mit Internet über eine Cloud-KI (Google Gemini), ohne Internet über eine **lokale KI direkt auf dem Roboter**. Er bleibt also auch ohne WLAN gesprächig.
- 📚 **Wissen über die DHBW:** Offline sucht er in einer kleinen Wissensdatenbank die passenden Fakten heraus und gibt sie der KI mit (eine einfache Form von RAG). So erfindet er nichts, sondern erzählt, was wirklich stimmt.
- 🎮 **Zwei Arten der Steuerung:**
  - mit einer **RC-Fernsteuerung** (wie bei einem Modellauto): fahren und winken
  - **per Handy:** Der Roboter öffnet ein eigenes WLAN, im Browser erscheint ein Joystick.
- 👋 **Arme, Hände und Kopf bewegen:** Er winkt, öffnet und schließt die Klammern an den Fingern und dreht den Kopf.
- 👀 **Augen auf dem Display:** Die Augen folgen per Kamera dem Gesicht des Besuchers.
- 🛑 **Sicherheit:** Ultraschall-Sensoren erkennen Hindernisse, eine Notbremse stoppt ihn.

## So beantwortet DUAL-E eine Frage

```
Besucher spricht  →  Sprache wird zu Text  →  Internet da?
                                                ├─ ja:   Cloud-KI (Gemini) antwortet
                                                └─ nein: passende DHBW-Fakten suchen
                                                         → lokale KI antwortet damit
                  →  Text wird zu Sprache  →  DUAL-E spricht
```

Ob Internet da ist, prüft er vor jeder Frage neu. Fällt das WLAN auf der Messe aus, wechselt er von selbst auf die lokale KI.

## Technik

| Bereich | Verwendet |
|---|---|
| Gehirn | Raspberry Pi 5 (Python) |
| Fahren, Arme, Kopf | ESP32 (C++, PlatformIO), Servos, Motortreiber BTS7960 |
| Fernsteuerung | RC-Sender mit Spektrum-Empfänger AR637T, oder Handy über WLAN |
| Sprache → Text | faster-whisper |
| Text → Sprache | Piper (deutsche Stimme) |
| KI online / offline | Google Gemini / Ollama mit Gemma 3 (1B) |
| Augen | Python mit OpenCV, MediaPipe, Pygame |
| Gehäuse | CAD und 3D-Druck |

## Ordner

| Ordner | Inhalt |
|---|---|
| [`Code/AI_Expodroide`](Code/AI_Expodroide) | Sprach-KI (`ki_api.py`) und Wissensdatenbank (`wissen.json`) |
| [`Code`](Code) | Augen (`Augen.py`) |
| [`drivecontrol-main`](drivecontrol-main) | Fahren und Winken mit RC-Fernsteuerung, inklusive Ultraschall und Notbremse |
| [`drivecontrol-main WLAN`](drivecontrol-main%20WLAN) | Fahren, Winken und Kopf drehen per Handy übers WLAN |
| [`Documentation`](Documentation) | Schaltpläne, Ablaufdiagramme, Datenblätter, [Bedienungsanleitung](Documentation/sonstige/Bedienungsanleitung_Expo%20Droid.pdf) |
| [`Studienarbeit`](Studienarbeit), [`Studienarbeit_2`](Studienarbeit_2) | Die beiden schriftlichen Studienarbeiten (LaTeX) |

## Team

Faik Hadutoglu, Angus Bach, Hai Nam Nguyen, Simon Steiger – DHBW
