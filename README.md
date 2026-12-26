# Smart-Home-Hub
Eigener Smart-Home-Hub: lokal, möglichst sicher, mit HomeLab und lokaler KI.


# Smart Home Hub mit HomeLab und lokaler KI

Ein eigener Smart-Home-Hub. Er läuft lokal, ist möglichst sicher und lässt sich später mit meinen eigenen Geräten, Apps, einem HomeLab und einer lokalen KI verbinden.

## Ziele

- Licht, Steckdosen und Sensoren funktionieren ohne Internet.
- Ein eigenes HomeLab kommt dazu, erreichbar von unterwegs über einen verschlüsselten Tunnel.
- Eine lokale KI läuft auf dem HomeLab. Sie liest Daten und schlägt Aktionen vor. Sie steuert nichts direkt.
- Eigene Apps wie Life Dashboard und Jarvis-Overlay binden sich über eine kleine Schnittstelle an.

## Sicherheit

- Der Hub hat keinen offenen Internetzugang. Fernzugriff läuft nur über VPN oder Tunnel mit zweitem Anmeldefaktor.
- Computer, HomeLab, Smart-Home-Geräte und Gäste sind in getrennten Netzen.
- Schlösser, Alarmanlage, Heizung und Kameras bleiben draußen, bis der Grundaufbau geprüft ist.
- Jede App hat eigene Zugangsdaten und liest zuerst nur.

## Stand

Das Projekt ist in der Planungsphase. Nichts ist gebaut und nichts gekauft. Die Basis soll Home Assistant OS sein, plus eigene Apps über eine kleine Schnittstelle.

Basis: Prompts und Regeln in dieser README gelten für alle, die an diesem Projekt arbeiten.
