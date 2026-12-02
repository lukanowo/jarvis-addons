# Changelog

## 0.3.2

- Assist-Vorschau nutzt bei fehlender synthetischer Testentität eine vorhandene, nicht freigegebene Skriptentität. Die Vorschau bleibt rein lesend und ändert keine Freigabe; ohne geeignete Entität bleibt der Schritt offen als blockiert ausgewiesen.
- Integritätsprüfung trennt gelesene, nicht vorhandene und durch AppArmor absichtlich gesperrte Dateien. `scripts.yaml` und `automations.yaml` werden nicht mehr roh gelesen, sondern über die Home-Assistant-Config-API geprüft. Ein echter Lesefehler wird als solcher gemeldet.
- Statusaggregation: Ein Lauf gilt nur noch als bestanden, wenn alle ausgewählten Gruppen vollständig durchlaufen wurden und die Integritätsprüfung fehlerfrei war. Blockierte Schritte und unvollständige Daten sind im Gesamtergebnis, im JSON-Bericht und im Markdown-Bericht sichtbar.
- Neue lesende Prüfungen: Funktionstest der Erinnerungssuche über den Dienst `jarvis_memory.search_memory` (nur Zähler, niemals Inhalte), Vergleich der Erinnerungsdatei mit einer Referenzprüfsumme und Vergleich des Produktionsinventars mit einer Referenz. Die Referenzen liegen ausschließlich unter `/data/selftest`.
- Neue Berichtsabschnitte „Prüfabdeckung" und „Sicherheitszustand"; die Sicherheitsaussage fasst Kanalmarker, AppArmor, Berechtigungen, Schreibschutz sowie Admin- und CSRF-Schutz zusammen.
- Oberfläche zeigt bei unvollständiger Prüfung die konkreten Gründe unter „Prüfabdeckung: unvollständig“.
- Berichte enthalten keine Erinnerungsinhalte, Skriptinhalte, Tokens oder Secrets, sondern nur Status, Zähler und Hashes.
- Referenzprüfsummen werden niemals automatisch aktualisiert. Eine unlesbare oder inhaltlich unbrauchbare Referenzdatei blockiert den Schritt, statt überschrieben zu werden; ein Ersetzen erfolgt nur durch den Verantwortlichen.
- Eine Momentaufnahme gilt nur als vollständig, wenn Skripte, Automationen, Assist-Freigaben und KI-Anweisungen tatsächlich erfasst wurden. Eine leere Liste (0 Einträge) ist ein gültiger Wert und wird von einer fehlenden Erfassung unterschieden.
- Der Bericht trennt das Home-Assistant-Inventar (Abschnitt Integrität) vom Zustand des Add-ons mit Transaktionen und Artefakten (Abschnitt Artefakte).
- Die Erinnerungssuche ist durch einen Vertragstest gegen Jarvis Memory 1.0.2 abgesichert: echter Dienstaufruf, ausschließlich synthetische Erinnerungen, keine Inhalte in Ergebnis oder Bericht.
- Keine zusätzlichen Berechtigungen, keine Änderung des AppArmor-Profils, keine Änderung des Schreibschutzes und keine Schreibvorgänge an produktiven Objekten.

## 0.3.1

- Neuer automatisierter Self-Test (Phase 2.1.3a) ersetzt den Großteil der manuellen Praxistests: System-, Oberflächen-, Integritäts- und Vorschauprüfungen mit einem Bericht als JSON und Markdown.
- Der Self-Test arbeitet ausschließlich lesend. Er ändert keine Skripte, Automationen, Assist-Freigaben, Benachrichtigungen, Transaktionen und keine `memories.json`.
- Getestet wird ausschließlich mit synthetischen Dateien im Namensraum `jarvis_deploy_selftest_*`; produktive Objekte bleiben unberührt.
- Eine einzige ausdrückliche Freigabe startet einen kompletten Lauf. Die schreibende Stufe B (echter synthetischer Trigger, Testpunkt A5b) ist nicht freigegeben und wird mit `403` abgelehnt.
- Integritätsfingerabdruck vor und nach jedem Lauf (`memories.json`, `configuration.yaml`, `scripts.yaml`, `automations.yaml`, Inventar) mit Meldung jeder Abweichung.
- Der interne HTTP-Client ist auf lesende Endpunkte und Vorschau-POSTs beschränkt; `apply`, `approve`, `rollback`, `deploy`, `migration` und `DELETE` werden clientseitig verweigert.
- Neue Endpunkte unter `/api/selftest/*` (Gruppen, Testdateien, Plan, Läufe, Abbruch, Berichte) mit Admin- und CSRF-Schutz; höchstens 20 Läufe unter `/data/selftest/runs`.
- Oberfläche: sichtbare Bereiche für Skript-, Automations- und Assist-Verwaltung sowie Self-Test mit Fortschritt, Schrittdetails und Berichtdownloads. Damit ist die Lücke aus 0.3.0 geschlossen, in der die Endpunkte zwar existierten, aber nicht bedienbar waren.
- Neue Tests: API-Vertrag, Oberflächen-Backend-Vertrag (Markierungen, Element-IDs, relative URLs, Endpunktabdeckung) und echte Browsertests mit Playwright/Chromium inklusive Ingress-Präfix.
- Rückwärtskompatibilität geprüft: Zustand, Sicherungen, Journale, Freigaben und Inventar-Snapshots aus 0.2.1 und 0.3.0 bleiben lesbar; offene Transaktionen blockieren weiterhin neue Vorgänge.

## 0.3.0

- Neue kontrollierte Automationsverwaltung über die Home-Assistant-Config-API (`/api/config/automation/config/{id}`) mit Vorschau, Diff, lokaler Ed25519-Freigabe, Drift-Prüfung, exakter Sicherung, dauerhaftem Journal, Verifikation, Rollback und Recovery.
- Nur synthetische IDs im Namensraum `jarvis_deploy_*`, nur `state`-Trigger und ausschließlich `persistent_notification.create`; keine Templates, Variablen, Shell-Befehle oder dynamischen Dienstaufrufe.
- Neue Automationen werden zwingend mit `initial_state: false` angelegt und nach dem Schreiben als deaktiviert und unausgeführt verifiziert. Bei vorhandenen Automationen muss `initial_state` dem beobachteten Zustand entsprechen; Zustand und `last_triggered` werden vor und nach dem Schreiben verglichen.
- Neue gezielte Assist-Freigabeverwaltung über `homeassistant/expose_entity`, `homeassistant/expose_entity/list` und `homeassistant/expose_new_entities/get`. Ausschließlich `conversation` wird verändert; Alexa, Google Assistant und globale `expose_new`-Einstellungen werden nur gelesen.
- Providerübergreifende Transaktionssperre: Skript-, Automations- und Assist-Verwaltung teilen sich eine Sperre und blockieren sich bei ausstehender Recovery gegenseitig.
- Zentrale Versionsquelle (`jarvis_deploy_app/version.py`); die harten Versionsstrings in `main.py` und `github.py` entfallen.
- Testkanal, Dry-Run und `deployment_enabled=false` sperren weiterhin alle produktiven Änderungen. Keine neuen Berechtigungen, keine neuen Add-on-Optionen.

## 0.2.1

- Korrigiert die von Home Assistant Core 2026.11.1 ausgelöste service/action-Normalisierung: `service` und `action` werden zentral und deterministisch verglichen.
- Vorschau, Freigabe, Apply, Verifikation, Drift, Rollback und Recovery verwenden dieselben Vergleichsregeln. Aktionsreihenfolge, unbekannte Felder und alle anderen Unterschiede bleiben sicherheitsrelevant.
- Die Aktions-Allowlist gilt für `service` und `action`; es werden keine Dienste ergänzt.
- Exakte lokale Sicherungen und SHA-256-Integritätsprüfungen bleiben unverändert.
- Bestehende 0.2.0-Journale werden nicht blind umgeschrieben. Ein manueller Rollback akzeptiert nur die eindeutige service/action-Normalisierung; sonst bleibt die Transaktion als Konflikt stehen.
- Ungeklärte `rollback_failed`-Transaktionen blockieren neue Freigaben und Apply-Vorgänge. Die Oberfläche aktualisiert den echten Status nach Fehlern und lässt den zulässigen manuellen Rollback zu.
- Alte 0.2.0-Freigaben werden abgelehnt. Diagnosen enthalten keine Skriptinhalte, Tokens oder Secrets.

## 0.2.0

- Sichere Skriptverwaltung ausschließlich über die Home-Assistant-Config-API; keine direkten Schreibzugriffe auf `scripts.yaml`, `configuration.yaml` oder `.storage`.
- Redigierte Vorschau mit `new`/`changed`/`unchanged`, Diff, Paket- und Ausgangszustands-Hash.
- Lokale Ed25519-signierte, einmalige und kurzlebige Freigabe, gebunden an Paket-, Konfigurations- und Ausgangszustands-Hash.
- Drift-Erkennung vor Freigabe und unmittelbar vor jedem Schreibvorgang; manuelle Änderungen werden nicht überschrieben.
- Exakte lokale Rollback-Sicherung (B) unter `/data/script_backups/<transaction_id>/` und Journal unter `/data/script_transactions/`.
- Rollback bei Fehlern sowie best-effort-Recovery unterbrochener Transaktionen nach Neustart; im Testkanal, im Dry-Run und bei `deployment_enabled: false` deaktiviert.
- Bei gesperrter Recovery bleiben Journal, Sicherung und Skripte unverändert. Die Transaktion bleibt aktiv, wird nicht als abgeschlossen markiert und blockiert neue Apply-Vorgänge.
- Status und Oberfläche nennen Sperrgrund und Anzahl ausstehender Recovery-Transaktionen.
- Der `attempted`-Marker wird vor jedem API-Schreibvorgang dauerhaft gesetzt. Ein Absturz nach dem Schreiben, aber vor `applied`, wird erkannt; ein Absturz vor `verified` führt bewusst zum Rollback.
- Vorhandene Skripte mit nicht unterstützten Feldern oder Aktionen werden nicht verändert. Nicht-endliche Zahlen, tiefe Verschachtelung und unbekannte Felder werden abgelehnt.
- Exakte Sicherungen, Journale und Freigaben bleiben lokal unter `/data`; keine Übertragung an GitHub.
- Restriktive Aktions-Allowlist: nur `persistent_notification.create` als Dienst, keine Templates, `target`, `device_id`, `script.*`, `shell_command.*` oder `python_script.*`.
- `dry_run`, `deployment_enabled: false` und Testkanal bleiben harte Sperren.
- Keine Änderungen an Jarvis Memory, Automatisierungen, Assist-Freigaben oder OpenAI-Prompts.

## 0.1.7

- Migration toleriert die von Supervisor 2026.11.0 erzeugten Wurzel-Verzeichniseinträge `.` und `./` im äußeren und inneren App-Archiv.
- Die strikte Prüfung von Pfaden, absoluten Pfaden, `..`-Pfaden, Symlinks, Hardlinks, doppelten Einträgen und Größenlimits bleibt unverändert.
- Wurzel-Verzeichniseinträge werden weiterhin auf das Eintragslimit angerechnet.
- Eine vollständige synthetische Supervisor-Migration sowie ein Upload über 50 MiB werden getestet.
- `ingress_stream: true` und das mitgelieferte AppArmor-Profil bleiben unverändert.

## 0.1.6

- Migrationsupload über Home-Assistant-Ingress streamt jetzt (`ingress_stream: true`); die 16-MiB-Grenze des Ingress-Proxys wird dadurch umgangen.
- Eigenes Upload-Limit von 256 MiB für Migrationsarchive; normale API-Anfragen bleiben auf 16 MiB begrenzt.
- Das innere App-Archiv wird direkt aus dem äußeren Supervisor-Backup gestreamt und nicht vollständig in den Arbeitsspeicher geladen.
- Nicht benötigte Bestandteile wie `image.tar` und `supervisor.tar.gz` werden weder extrahiert noch in `/data` abgelegt.
- Staging- und Upload-Temporärdateien werden nach Erfolg, Fehler und abgebrochener Verbindung entfernt; beim Start werden Reste eines früheren Prozesses aufgeräumt.
- Produktive Dateien werden erst nach bestandener Vorprüfung verändert.
- Tar-Bomben-, Pfad-, Symlink- und Größenprüfungen bleiben erhalten; Testkanal-Sperren bleiben vollständig aktiv.
- Das native Add-on liefert das bestehende `apparmor.txt` wieder mit; dadurch wird das restriktive Profil `jarvis_deploy` statt `docker-default` geladen.
- Automatisierte Tests decken synthetische Backups über 50 MiB, Abbrüche, Größenüberschreitungen und beschädigte Archive ab.

## 0.1.5

- Schreibgeschütztes Konfigurationsinventar für Skripte, Automatisierungen, Assist-Freigaben und OpenAI-Conversation-Agenten.
- Redigierte Inventar-Snapshots (A) mit Download über die authentifizierte Admin-Oberfläche.
- Vorschau von Config-Bundles ohne Apply-Funktion.
- Native Add-on-Updates über ein Home-Assistant-Repository; keine manuellen ZIP-Updates mehr.
- Datenmigration legt importierte Optionen nur als Vorschlag ab; Supervisor-Optionen bleiben maßgeblich.
- Migration prüft alle Ziele vor der ersten Änderung und stellt Zustand/Schlüssel bei Fehlern aus einem Sicherungsordner wieder her.
- Testkanal blockiert produktive Deployments, Rollbacks und Recovery; Import produktiver Migrationsarchive, Schlüssel, Zustände und Backups ist vollständig deaktiviert.
- Release-Veröffentlichung nur manuell mit `confirm_publish=PUBLISH`; Tag-Pushes veröffentlichen nichts.
- Produktive Deployments bleiben standardmäßig deaktiviert und benötigen weiterhin eine ausdrückliche Freigabe.
