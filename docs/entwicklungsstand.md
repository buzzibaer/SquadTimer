# SquadTimer – Entwicklungsstand und Übergabe

## Auf einem neuen PC weiterarbeiten

1. `git clone https://github.com/buzzibaer/SquadTimer.git`
2. Den Projektordner in einer frischen OpenCode-Session öffnen. OpenCode lädt die [`AGENTS.md`](../AGENTS.md) automatisch.
3. Als Einstieg: „Lies `docs/entwicklungsstand.md`, prüfe den aktuellen Git-Stand und die offenen Issues und schlage den nächsten Schritt vor.“

Für einen lokalen Test Docker Desktop im Linux-Container-Modus starten und der [README](../README.md#lokaler-docker-test) folgen. Für den Anwenderstart das [Windows-ZIP](https://github.com/buzzibaer/SquadTimer/releases/latest) und die [Installationsanleitung](../INSTALLATION.md) verwenden. Der Git-Klon enthält den Quellcode, die Projektdokumentation und den Fahrzeugkatalog. Browser-Runden sind geräte- und profilgebunden und werden nicht über Git wiederhergestellt.

## Was aktuell funktioniert

- **Windows-Release [v0.1.0](https://github.com/buzzibaer/SquadTimer/releases/tag/v0.1.0)** im Hauptrepository. Ein ZIP enthält App- und Watcher-Image. Doppelklick startet SquadTimer im PC-Browser ohne GitHub- oder Registry-Anmeldung. Kein öffentliches Hosting und kein Handyzugriff über das Heimnetz im aktuellen Release.
- **Katalog und Rundeneinstieg:** AAS-/RAAS-Aufstellungen für beide Teamseiten aus SquadMaps. `src/data/squadmaps-coverage.json` zeigt den jeweiligen Datenstand und die Abdeckung. Die App startet entweder ab bekanntem Staging-Ende oder in einer laufenden Runde mit unbekannter Ausgangslage. Der SquadMaps-Link öffnet Karte und Layer in einem neuen Tab.
- **Im Match:** Einzelne Erstspawn- und Respawn-Timer für MBT, MGS und IFV; mögliche Zeiten und Zusammensetzungen bei unbekanntem Typ. Abschussmeldungen lassen sich rückgängig machen, korrigieren oder löschen. Abgelaufene Meldungen wechseln in den Verlauf. Der gesamte Rundenstand bleibt im Browser.
- **Optionaler Logleser:** Erkennt Beitritt und Layerwechsel sowie einzelne Karten-/Fraktionsabstimmungen und die Ladephase. Er kann die Spielversion anzeigen, sofern sie im Log erkennbar ist. Er liest weder Discord noch den Spielprozess. Team, Fraktion, Einheit, Staging-Ende und frühere Abschüsse werden daraus nicht zuverlässig ermittelt.

## Entscheidungen, die für spätere Änderungen wichtig sind

- **Offline im Betrieb:** SquadMaps wird nur beim separaten Katalogupdate abgefragt. Ein neuer Build übernimmt den geprüften Katalog und erzeugt einen neuen Service-Worker-Cache. Laufende und gespeicherte Runden behalten ihren Katalog-Snapshot.
- **Logsignale sind Hinweise:** Ein Kartenwechsel bietet eine neue Runde an, löscht aber keine Timer. Das Ende eines einzelnen Votes ist nicht das Ende der gesamten Voting-Phase. Ein geladener Layer ist kein Beleg dafür, dass das Staging vorbei ist.
- **Verteilung:** Releases gehören ins Hauptrepository. Das öffentliche ZIP enthält beide Images; `scripts/package-windows.ps1 -Version <VERSION> -IncludeImages` erstellt es aus den lokal gebauten, entsprechend getaggten Images. Der manuelle Registry-Workflow ist ein separater Verteilweg, nicht der Weg, über den v0.1.0 veröffentlicht wurde. Details stehen in der [README](../README.md#windows-benutzerpaket).
- **Herkunft:** Der Katalog stammt aus SquadMaps. Die drei Fahrzeugpiktogramme stammen aus dem Squad Wiki und sind als Spielgrafiken gekennzeichnet; eine Weitergabelizenz wurde nicht verifiziert. Der Maintainer hat entschieden, sie im aktuellen Release mitzuliefern. Der Hinweis auf KI-Unterstützung steht in der README.

## Offene Prüfungen

1. [#1 – Erstspawn-Zeitbezug im Spiel verifizieren](https://github.com/buzzibaer/SquadTimer/issues/1): prüfen, ob die Fahrzeugverzögerungen tatsächlich ab Staging-Ende zählen.
2. [#2 – PWA auf Android und iPhone praktisch prüfen](https://github.com/buzzibaer/SquadTimer/issues/2): HTTPS, Installation und Offline-Wiederherstellung testen. Das ist getrennt vom aktuellen Windows-Verteilweg.
