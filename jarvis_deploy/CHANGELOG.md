# Changelog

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
