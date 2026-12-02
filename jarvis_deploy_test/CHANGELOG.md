# Changelog – Testkanal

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
