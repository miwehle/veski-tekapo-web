# Download-Vorversuch · 26. November 2026

Ergebnis: erfolgreich. Das vollständige Tekapo-Paket lässt sich aus dem Ursprung der öffentlichen VeSKi-Web-App ohne Anmeldung in JavaScript laden.

| Prüfung | Ergebnis |
|---|---|
| Browser | Microsoft Edge, automatisiert über Playwright, frisches isoliertes Profil |
| Ausgangsseite | https://miwehle.github.io/vehicle-simulation-kit-web/experimental/ |
| Paketadresse | https://miwehle.github.io/veski-tekapo-web/tekapo_full_detail_streaming-1.zip |
| HTTP | 200 |
| Empfangene Bytes | 556433626 |
| Downloadzeit | 99.293 s |
| SHA-256 | `4f1fd472e04d569ad8d804d63c02bd93934fbb1af5ae8265f9e345a2a58fb420` – identisch mit lokalem Paket |
| Anmeldung | keine; `fetch` mit `credentials: omit` |
| Cache | frisches Profil, `cache: no-store` |
| Zusätzliche Headerprüfung | `Access-Control-Allow-Origin: *`, Content-Length stimmt |

GitHub Actions lädt das Paket aus dem Release, prüft die feste SHA-256 und veröffentlicht nur Paket, Prüfsummendatei und Startseite. Der private Tekapo-Quellcode bleibt privat. [Erfolgreicher Veröffentlichungslauf](https://github.com/miwehle/veski-tekapo-web/actions/runs/45847503653).

Der Browsertest öffnete die echte VeSKi-Einstiegsseite, blockierte deren Spielressourcen und führte anschließend einen vollständigen `fetch` mit `arrayBuffer()` und Web-Crypto-Prüfsumme aus. Die Pages-Websites teilen denselben Ursprung; zusätzlich ist die CORS-Freigabe vorhanden. Gemessen wurde ein einzelner Download an diesem Rechner, keine allgemeine Geschwindigkeitsgarantie.

Noch nicht geprüft oder implementiert: automatischer Installer, Browser-Persistenz, direkter Fluglink, Cessna-Flug, P-Checks und App-Merges. Diese gehören zu den nächsten Schritten. Dieser Test veröffentlicht keine neue VeSKi-App.
