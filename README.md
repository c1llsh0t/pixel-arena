# Pixel Arena

Online-Multiplayer-Ballerspiel auf schwebenden Himmelsinseln – komplett im Browser, auf PC und Handy.

**Spielen:** https://c1llsh0t.github.io/pixel-arena/

## Features
- **Online mit Freunden** (bis 8 Spieler), auch über verschiedene Netzwerke: Raum erstellen, Code oder Link teilen, beitreten. Läuft über MQTT mit öffentlichen Servern (wie beim Fragewürfel) – funktioniert in jedem WLAN und mit mobilen Daten.
- **Solo gegen Bots**, die zielen, klettern und den Greifhaken benutzen.
- **Grosse Karte** mit 7 Ebenen, Minikarte und Gegner-Pfeilen.
- **Greifhaken** (Rechtsklick) zum Hochziehen.
- **Waffenwahl** am Anfang: Sturmgewehr, Schrotflinte, Sniper. Vom Himmel fallen Minigun, Raketenwerfer und Laser.
- Rückstoss – schiess Gegner von den Inseln! Killserien, XP, Level und freischaltbare Farben.
- Selbst gezeichnete Pixelart (Canvas), keine externen Grafiken.

## Steuerung
| | PC | Handy (quer) |
|---|---|---|
| Laufen | A / D | linker Daumen |
| Springen (2× Doppelsprung) | W / Leertaste | linker Daumen nach oben |
| Durch Brücken fallen | S | linker Daumen nach unten |
| Zielen | Maus | rechter Daumen |
| Schiessen | Linksklick | rechter Daumen |
| Greifhaken | Rechtsklick halten (oder F) | Haken-Knopf |
| Waffe wählen | 1 / 2 / 3 | Tippen |

## Technik
Eine einzige `index.html`. Der Host (wer den Raum erstellt) rechnet das Spiel, die anderen schicken nur Eingaben. Den Host-Tab offen lassen.
