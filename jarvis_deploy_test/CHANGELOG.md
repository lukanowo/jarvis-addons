# Changelog – Testkanal

## 0.5.0

- Sprache kann Entwicklungsaufträge jetzt erstellen, überwachen und zusammenfassen: neues Ereignis `jarvis_development_summary`; `jarvis_development_status` ohne `run_id` liefert den Gesamtstand mit Kosten.
- `jarvis_development_approve` ist zurückgezogen. Ein HA-Ereignis kann keinen Lauf mehr freigeben; Freigabe und Deployment bleiben der Weboberfläche mit Anmeldung und CSRF-Schutz vorbehalten. Das Ereignis wird mit einem klaren Hinweis abgelehnt.
- Kostengrenze je Lauf: neue Option `development_max_cost_usd` (Standard 5,00 USD, Bereich 0–100). Ein Auftrag kann sie über `limits.max_cost_usd` nur senken. Bei Überschreitung stoppt die Schleife Lauf und externen Auftrag.
- Ein Abbruch über die Oberfläche stoppt jetzt auch den externen Agentenauftrag; zuvor lief der Agent weiter und verursachte Kosten.
- Ein gescheiterter Agentenstart nennt jetzt den Grund aus der Cloud (zum Beispiel „Zweig nicht vorhanden“) und merkt sich die Sandbox-Kennung, damit sie sich pausieren lässt. Zuvor blieb nur „Start des Agenten ist fehlgeschlagen.“
- Die Konversationsadresse zeigt auf die Weboberfläche (`https://app.all-hands.dev/conversations/…`) statt auf die Sandbox. Der alte Link war für Menschen nicht nutzbar.
- Echter Ende-zu-Ende-Nachweis mit der Cloud: Sprachbefehl → Entwurf → Freigabe → Agent → Ergebnis → Sicherheitsprüfung, danach Abbruch und Aufräumen. Kosten je Probelauf etwa 0,002 USD. Die Kostengrenze kann einen laufenden Auftrag nicht unterbrechen, weil die Cloud Kosten erst am Ende meldet; dort greifen Zeitlimit und Abbruch.
- Neue Selbsttest-Gruppe „Entwicklungsschleife" (rein lesend, sechs Schritte): Entwurfszwang für Fremdinhalt, Sprachvertrag ohne Freigabe, Kostengrenze, Konfiguration des Agentenkanals, Planbindung mit Überschreibschutz und Assist-Paket. Sie ruft weder Agenten noch externe Dienste auf.
- Die Add-on-Metadaten des Produktions- und Testkanals enthalten jetzt die Optionen der Entwicklungsschleife. Zuvor fehlten sie, sodass sich die Funktion auf dem Gerät nicht einrichten ließ.
- Der Metadaten-Check vergleicht Optionen und Schema beider Kanäle mit dem Quell-Add-on und schlägt bei Abweichungen fehl.
- CI weist jetzt nach, welche Tests in welchem Job laufen: JUnit-Berichte als Artefakt und ein verbindlicher Testplan (`scripts/ci_test_plan.yaml`). Ein unerwarteter Skip oder ein fehlender Pflicht-Test lässt den Job fehlschlagen. Neuer Integrationstest: ein echtes HA-Ereignis erreicht die Assist-Brücke über die reale WebSocket-Verbindung und erzeugt nur einen Entwurf.

- Sicherheitslücke geschlossen: Ein Deployment-Plan war nicht an Lauf und Ergebnis gebunden. Jetzt fließen `run_id` und ein Ergebnis-Hash (`result_digest`) in die Plan-ID ein; ein Plan eines anderen Laufs oder mit veraltetem Ergebnis wird abgewiesen. Zuvor ließ sich ein freigegebener Plan auf einen fremden Lauf anwenden.
- Sicherheitslücke geschlossen: Ein Plan mit gleichen Schritten überschrieb einen bereits freigegebenen Plan samt Freigabe. Jetzt liefert das Anlegen einen Konflikt, statt die Freigabe stillschweigend zu verwerfen.
- Läufe werden nicht mehr parallel bearbeitet: Senden, Abfragen und Ausführen eines Laufs laufen unter einer Sperre je Lauf. Zuvor konnten zwei gleichzeitige Aufrufe doppelt senden, Kosten doppelt zählen oder Schritte doppelt ausführen.
- Fehlgeschlagene Prompt-Schreibversuche schließen den offenen HA-Reconfigure-Flow. Zuvor blieb er offen und blockierte weitere Versuche.
- Neue Assist-Paket-Übersicht („Paket erzeugen“): liefert Skript-YAML, Freigabe-Nutzlast und Reihenfolge in einem Schritt, damit die Anbindung nicht einzeln zusammengesucht werden muss. Das Paket enthält nur Daten und vergibt keine Rechte; der YAML-Schritt bleibt bewusst manuell, weil der Add-on keine ereignisauslösenden Skripte schreiben darf.

## 0.4.1

- Fehler aus dem ersten echten Lauf gegen die OpenHands-Cloud behoben: Statusabfragen liefern eine nackte Liste, nicht die im Schema beschriebene Seite mit `items`. Beide Formen werden übernommen; Aufträge bleiben nicht mehr dauerhaft auf „gesendet“ stehen.
- Konversationsadresse und Kosten werden korrekt übernommen (`conversation_url`, `metrics.accumulated_cost`). Kosten erscheinen verzögert; direkt nach dem Abschluss kann der Wert noch 0 sein.
- Deployment-Ausführung ruft Skript-, Automations- und Exposure-Verwaltung mit den richtigen Argumenten auf. Zuvor endete jeder solche Plan-Schritt mit einem Typfehler, weil `approved_by` an der Stelle von `confirm` übergeben wurde.
- Sprachbefehle erzeugen nur noch einen Entwurf. Ein Lauf aus Fremdinhalt startet nicht von selbst; ein Mensch gibt ihn über die neue Aktion „release“ mit `confirm: APPROVE` frei.
- Ausführung eines Plans verlangt `confirm: APPROVE`; die Rücknahme von KI-Anweisungen unterliegt denselben Sicherheitssperren wie die Anwendung (Testkanal, Dry-Run, deaktiviertes Deployment).
- CI-Erfolg wird nur noch nach dem Agentenergebnis angenommen; ein laufender Agent kann die Freigabe nicht mehr überspringen.
- Fortsetzen eines Plans verweigert unterbrochene Schritte, statt sie zu überspringen. Eine fehlgeschlagene Rücknahme bleibt dauerhaft als `rollback_failed` vermerkt.

## 0.4.0

- KI-Anweisungen (Prompt-Verwaltung 2.1.4) sind integriert: Vorschau über die HA-Reconfigure-Subentry, signierte Freigabe, Anwendung mit Sicherung, Drift-Erkennung und Rücknahme. Unverwaltete Passagen bleiben unverändert.
- Agenten-Kommunikation (3.1) ist angebunden: Aufträge werden lokal vorbereitet, als Konversation an OpenHands gesendet, nachverfolgt und auf CI-Ergebnisse bezogen. Ohne API-Schlüssel bleibt alles lokal, es wird nichts gesendet.
- Deployment-Plan und Ausführung (2.1.5) sind integriert: Schritte werden geplant, freigegeben, in fester Reihenfolge ausgeführt und bei Fehlern in umgekehrter Reihenfolge zurückgenommen. Schritte ohne Transaktion werden als offen ausgewiesen.
- Autonome Lernschleife (3.2/3.3): Wunsch, Auftrag, Agent, CI, Sicherheitsprüfung, Freigabe, Deployment, Verifikation als nachvollziehbarer Lauf mit Versuchsgrenze. Läufe überstehen einen Neustart.
- Assist-Brücke: Sprachbefehle lösen über Skript und HA-Ereignis einen Entwicklungsauftrag aus. Ereignisse erteilen keine Berechtigungen; Freigaben brauchen `confirm: APPROVE`, Deployments sind über Sprache nicht möglich.
- Weboberfläche: neuer Bereich "Entwicklung" mit Auftrags-, Prompt-, Plan- und Agentenverwaltung. Alle Aufrufe laufen relativ, damit Ingress-Prefixe erhalten bleiben.
- Konfiguration: `openhands_api_key`, `openhands_base_url`, `openhands_enabled`, `development_loop_enabled` (Standard: aus).

## 0.3.2

- Assist-Vorschau nutzt bei fehlender synthetischer Testentität eine vorhandene, nicht freigegebene Skriptentität. Die Vorschau bleibt rein lesend; ohne geeignete Entität wird der Schritt weiterhin offen als blockiert ausgewiesen.
- Integritätsprüfung unterscheidet gelesene, nicht vorhandene und durch AppArmor absichtlich gesperrte Dateien. `scripts.yaml` und `automations.yaml` werden nicht mehr roh gelesen, sondern über die Home-Assistant-Config-API geprüft.
- Statusaggregation: Ein Lauf gilt nur noch als bestanden, wenn alle ausgewählten Gruppen vollständig durchlaufen wurden und die Integritätsprüfung fehlerfrei war. Blockierte Schritte und unvollständige Daten erscheinen im Gesamtergebnis und im Bericht.
- Neue lesende Prüfungen: Funktionstest der Erinnerungssuche über den Dienst `jarvis_memory.search_memory` (nur Zähler, keine Inhalte), Vergleich der Erinnerungsdatei mit einer Referenzprüfsumme und Vergleich des Produktionsinventars mit einer Referenz. Referenzen liegen ausschließlich unter `/data/selftest`.
- Neue Berichtsabschnitte „Prüfabdeckung" und „Sicherheitszustand".
- Oberfläche zeigt bei unvollständiger Prüfung die konkreten Gründe unter „Prüfabdeckung: unvollständig“.
- Berichte enthalten keine Erinnerungsinhalte, Skriptinhalte, Tokens oder Secrets, sondern nur Status, Zähler und Hashes.
- Referenzprüfsummen werden niemals automatisch aktualisiert. Eine unlesbare oder inhaltlich unbrauchbare Referenzdatei blockiert den Schritt, statt überschrieben zu werden; ein Ersetzen erfolgt nur durch den Verantwortlichen.
- Eine Momentaufnahme gilt nur als vollständig, wenn Skripte, Automationen, Assist-Freigaben und KI-Anweisungen tatsächlich erfasst wurden. Eine leere Liste (0 Einträge) ist ein gültiger Wert und wird von einer fehlenden Erfassung unterschieden.
- Der Bericht trennt das Home-Assistant-Inventar (Abschnitt Integrität) vom Zustand des Add-ons mit Transaktionen und Artefakten (Abschnitt Artefakte).
- Die Erinnerungssuche ist durch einen Vertragstest gegen Jarvis Memory 1.0.2 abgesichert: echter Dienstaufruf, ausschließlich synthetische Erinnerungen, keine Inhalte in Ergebnis oder Bericht.
- Keine zusätzlichen Berechtigungen, keine Änderung des AppArmor-Profils, keine Schreibvorgänge an produktiven Objekten.

## 0.3.1

- Testkanal übernimmt den automatisierten Self-Test aus 0.3.1; alle Prüfungen bleiben lesend.
- Der Self-Test verändert keine produktiven Skripte, Automationen, Assist-Freigaben oder `memories.json`; getestet wird nur mit synthetischen Dateien.
- Die schreibende Stufe B bleibt im Testkanal nicht freigegeben und wird mit `403` abgelehnt.
- Neue Oberflächenbereiche für Skript-, Automations- und Assist-Verwaltung sowie Self-Test mit Berichtdownload.
- Daten aus 0.2.1 und 0.3.0 (Zustand, Journale, Freigaben, Snapshots) bleiben lesbar; offene Transaktionen blockieren neue Vorgänge.

## 0.3.0

- Testkanal übernimmt Automations- und Assist-Verwaltung aus 0.3.0; produktive Freigaben, Apply, Rollback und schreibende Recovery bleiben technisch gesperrt.
- Neue Automationen werden auch im Testkanal ausschließlich mit `initial_state: false` geprüft; Schreibvorgänge sind gesperrt.

## 0.2.1

- Testimage übernimmt die service/action-Normalisierung und die sichere 0.2.0-Recovery aus 0.2.1.
- Produktive Skript-Freigaben, Apply, Rollback und schreibende Recovery bleiben im Testkanal technisch gesperrt.
- Vorschau, Diagnosen und synthetische Transaktionslisten bleiben testbar.

## 0.2.0

- Testimage übernimmt die sichere Skriptverwaltung aus 0.2.0, jedoch ohne produktive Schreibfreigabe.
- Skript-Apply bleibt im Testkanal technisch gesperrt, auch bei `deployment_enabled: true`.
- Automatische Recovery, manueller Rollback und Apply bleiben im Testkanal technisch gesperrt, auch bei `deployment_enabled: true` und `dry_run: false`.
- Eine ausstehende Recovery bleibt im Testkanal unverändert erhalten und wird in der Oberfläche angezeigt; neue Apply-Vorgänge bleiben blockiert.
- Vorschau, Dry-Run, Journal- und Transaktionslisten sind synthetisch testbar.
- Keine Änderungen an Jarvis Memory, Automatisierungen, Assist-Freigaben oder OpenAI-Prompts.

## 0.1.7

- Testimage übernimmt die Migrationstoleranz für Supervisor-Wurzel-Verzeichniseinträge `.` und `./`.
- Vollständige synthetische Migrationen und Archive über 50 MiB werden geprüft.
- Import produktiver Migrationsarchive, Schlüssel, Zustände und Backups bleibt im Testkanal vollständig deaktiviert.
- Produktive Deployments, Rollbacks und Recovery bleiben technisch gesperrt.
- `ingress_stream` und das AppArmor-Profil bleiben unverändert.

## 0.1.6

- Testimage übernimmt den gestreamten Migrationsupload und das getrennte 256-MiB-Limit aus 0.1.6.
- Import produktiver Migrationsarchive, Schlüssel, Zustände und Backups bleibt im Testkanal vollständig deaktiviert.
- Produktive Deployments, Rollbacks und Recovery bleiben technisch gesperrt.
- Das native Test-Add-on liefert das bestehende `apparmor.txt` mit; Supervisor lädt daraus das Profil `jarvis_deploy_test`.

## 0.1.5

- Testimage mit allen Inventar-, Snapshot- und Vorschaufunktionen aus 0.1.5.
- Produktive Deployments sind im Testimage technisch gesperrt, unabhängig von den Add-on-Optionen.
- Der Testkanal hat eine eigene App-ID, ein eigenes `/data` und ein eigenes GHCR-Image.
- Datenmigration legt importierte Optionen nur als Vorschlag ab; Supervisor-Optionen bleiben maßgeblich.
- Import produktiver Migrationsarchive, Schlüssel, Zustände und Backups in den Testkanal vollständig deaktiviert; Migrationstests nur mit synthetischen Testdaten.
- Produktive Deployments, Rollbacks und Recovery sind technisch gesperrt.
