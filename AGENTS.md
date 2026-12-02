# SquadTimer – Projektanweisungen

Lies zuerst [Entwicklungsstand und Übergabe](docs/entwicklungsstand.md). Die [README](README.md) erklärt Architektur, lokalen Betrieb und Katalogupdates; [INSTALLATION.md](INSTALLATION.md) richtet sich an Anwender.

## Zusammenarbeit und Pflege

- Planung und Abnahme bleiben nach Wunsch des Maintainers in GPT‑6.2 Sol; Code-Implementierung an GPT‑6 Luna delegieren, sofern das Modell und die Delegation verfügbar sind. Änderungen erst als abgeschlossen melden, wenn sie geprüft wurden.
- Halte **diese Datei** bei Änderungen an Architekturregeln, Build-/Testbefehlen, Veröffentlichungsablauf oder Zusammenarbeit im selben Commit aktuell. Aktualisiere `docs/entwicklungsstand.md`, wenn sich Funktionsstand, Entscheidungen oder nächste Schritte ändern. Prüfe beides vor dem Commit; halte Momentaufnahmen aus `AGENTS.md` heraus.
- Verfolge offene, konkrete Aufgaben in GitHub Issues und verlinke sie in der Übergabe. Das Repository ist öffentlich: keine Chatprotokolle, Zugangsdaten, echten Squad-Logs oder privaten Arbeitsdateien committen; für Tests synthetische Logzeilen verwenden. Releases nur auf ausdrücklichen Auftrag veröffentlichen.

## Architekturregeln

- Rundenauswahl, Timer und Verlauf laufen im Browser mit einem lokalen Katalog. SquadMaps ist die Quelle des separat gestarteten Updaters, keine Laufzeitabhängigkeit. Generierten Katalog und Coverage-Bericht mit dem Updater aktualisieren, nicht von Hand.
- Unterstützt werden AAS und RAAS sowie MBT, MGS und IFV. Fehlende Aufstellungen sind nicht dasselbe wie bestätigte leere Aufstellungen.
- Jede gespeicherte Runde hält ihre eigene Fahrzeugaufstellung. Kompatibilität mit älteren Runden bewahren. Aus absoluten Zeitpunkten rechnen und bei späterem Einstieg keine früheren Abschüsse oder Verfügbarkeit als bekannt annehmen. Mehrere Timer für verschiedene Fahrzeuge getrennt anzeigen.
- Der optionale Logleser liest Squad-Clientlogs nur lokal und read-only. `/api/status` enthält normalisierte Felder und darf nicht im Service Worker landen. Erkannte Layer überschreiben keine laufende Runde. Gegnerische Aufstellung und Staging-Ende werden manuell bestätigt.
- Entwicklungs-Compose im Projektstamm und Windows-Anwenderpaket unter `distribution/` getrennt halten. Beide bleiben an Loopback gebunden. Das öffentliche Windows-ZIP enthält beide Images; der Starter aktiviert den Logleser automatisch, wenn der Logordner vorhanden ist. Die Adresse `http://127.0.0.1:8080` beibehalten, damit bestehende Browserdaten erreichbar bleiben.

## Prüfen

- Web-App: `npm ci`, `npm test`, `npm run build` (Node 22 wie im Dockerfile). Alternativ `docker build --target build .` für Tests und Produktionsbuild ohne lokal installiertes Node.
- Logleser und Windows-Paket, vom Projektstamm: `py -3 -m unittest discover -s watcher -v` und `py -3 -m unittest tests.test_windows_package -v`.
- Bei UI-Änderungen den betroffenen Ablauf im Browser prüfen. Bei Änderungen am Windows-Paket ein frisch entpacktes ZIP mit und ohne Squad-Logordner testen, ohne einen bestehenden Entwicklungscontainer zu stoppen.
