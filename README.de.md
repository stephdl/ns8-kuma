# ns8-kuma

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · **Deutsch**

[Uptime Kuma](https://github.com/louislam/uptime-kuma) für NethServer 8: ein selbst gehostetes
Überwachungswerkzeug für Websites, Ports, Mailserver und Zertifikate.

Dieses Modul entstand als Fork von [mrmarkuz/ns8-uptime-kuma](https://github.com/mrmarkuz/ns8-uptime-kuma).
Es hat einen eigenen Namen, `kuma`, sodass beide Module im selben Cluster installiert werden können.

## Installation

    add-module ghcr.io/stephdl/kuma:latest 1

Die Ausgabe nennt den Instanznamen, zum Beispiel `kuma1`.

## Konfiguration

Öffnen Sie in der Cluster-Verwaltung die Seite "Einstellungen" der App und legen Sie fest:

- den Hostnamen (FQDN) der Weboberfläche, mit einem optionalen Let's-Encrypt-Zertifikat
- den Benutzernamen und das Passwort des Uptime-Kuma-Administrators, nur beim ersten Mal abgefragt
- unter "Erweitert" die E-Mail-Warnungen, die über den Smarthost des Clusters gesendet werden

Dieselben Einstellungen auf der Kommandozeile:

    api-cli run module/kuma1/configure-module --data '{
      "host": "kuma.example.org",
      "lets_encrypt": false,
      "admin_username": "admin",
      "admin_password": "Example,Pass1",
      "smtp_enabled": true,
      "notification_emails": ["admin@example.org", "ops@example.org"]
    }'

`host` ist erforderlich. `admin_username` und `admin_password` gehören zusammen. Die anderen Felder
behalten ihren aktuellen Wert, wenn sie weggelassen werden. HTTP wird immer auf HTTPS umgeleitet.

### Datenbank

Uptime Kuma speichert seine Daten in einem MariaDB-11.4-LTS-Container, den das Modul verwaltet.
Das Modul übergibt die Datenbankeinstellungen an Uptime Kuma, sodass beim ersten Start nicht nach
einer Datenbank gefragt wird. SQLite und die eingebettete MariaDB von Uptime Kuma werden nicht
unterstützt.

### Administrator

Das Modul legt den Administrator bei der ersten Konfiguration über die Setup-API von Uptime Kuma an.
Die Seite "Einstellungen" verlangt mindestens 8 Zeichen mit Kleinbuchstabe, Großbuchstabe, Ziffer
und Sonderzeichen. Die API lehnt nur ab, was Uptime Kuma als zu schwach einstuft: weniger als
6 Zeichen oder nur eine einzige Zeichenart. Sobald der Administrator existiert, zeigt die Seite
"Einstellungen" seinen Namen schreibgeschützt an. Ändern Sie den Benutzernamen oder das Passwort
auf der Uptime-Kuma-Webseite.

### E-Mail-Warnungen

Wenn der Cluster einen Smarthost hat (Einstellungen > E-Mail Benachrichtigungen), kann der Schalter
"Warnungen über den Smarthost des Clusters senden" aktiviert werden, mit einem oder mehreren
Empfängern. Der Schalter lässt sich nicht einschalten, solange der Cluster keinen Smarthost hat.
Geben Sie einen Empfänger pro Zeile an, Kommas und Leerzeichen werden ebenfalls akzeptiert.

Das Modul pflegt dann in Uptime Kuma eine Benachrichtigung namens "NethServer smarthost":

- sie ist die Standardbenachrichtigung und wird bei ihrer Erstellung mit jedem vorhandenen Monitor
  verknüpft
- ihre SMTP-Einstellungen folgen dem Smarthost des Clusters und ändern sich, wenn sich der
  Smarthost ändert
- sie wird entfernt, wenn der Schalter deaktiviert oder der Smarthost des Clusters ausgeschaltet
  wird, und neu erstellt, wenn der Smarthost wieder verfügbar ist
- Warnungen werden von `kuma@<domain>` gesendet, wobei die Domain der Hostname ohne sein erstes
  Label ist (`kuma.example.org` sendet von `kuma@example.org`), daher muss der Smarthost diesen
  Absender akzeptieren

Bearbeiten Sie den Smarthost in NethServer, nicht diese Benachrichtigung in Uptime Kuma: Die nächste
Synchronisierung überschreibt sie. Andere Benachrichtigungen, zum Beispiel Telegram, werden auf der
Uptime-Kuma-Webseite hinzugefügt und nie angetastet.

### CrowdSec

CrowdSec kann Adressen sperren, die versuchen, ein Passwort von Uptime Kuma zu erraten. Das ist
standardmäßig nicht aktiv.

Installieren Sie das CrowdSec-Modul auf demselben Knoten, öffnen Sie dort die Seite "Sammlungen" und
aktivieren Sie `timokoessler/uptime-kuma`. CrowdSec ignoriert private Adressen standardmäßig, daher
löst ein Test aus dem lokalen Netzwerk keine Sperre aus.

CrowdSec braucht die echte Adresse des Clients in den Logs. Deshalb schaltet das Modul die Einstellung
"Proxy vertrauen" von Uptime Kuma bei jedem Start ein. Schalten Sie sie nicht aus.

## Backup, Wiederherstellung und Klonen

Das Backup sichert `state/database.env`, das Volume `kuma-data` und einen `mariadb-dump` der
Datenbank (`state/kuma.sql`, von `module-dump-state` erstellt und nach dem Backup entfernt). Das
Volume `mariadb-data` selbst wird nicht gesichert. Das Backup schlägt mit einer klaren Meldung fehl,
wenn der MariaDB-Container nicht läuft.

Eine Wiederherstellung lädt den Dump in ein neues MariaDB-Volume und konfiguriert das Modul dann mit
dem gespeicherten Host und den gespeicherten E-Mail-Einstellungen neu. Der Administrator kommt mit
der Datenbank zurück. Eine Wiederherstellung schlägt fehl, wenn das Backup keinen Dump enthält.

Beim Klonen werden der Zustand und die Volumes kopiert, dann wird das Modul auf dieselbe Weise neu
konfiguriert. Der Klon behält den Hostnamen der Quelle: Ändern Sie ihn, bevor Sie beide Instanzen
verwenden.

Let's Encrypt ist nach dem Klonen, Verschieben oder Wiederherstellen immer deaktiviert, weil der DNS
möglicherweise noch auf den anderen Knoten zeigt. Aktivieren Sie es auf der Seite "Einstellungen"
wieder.

## Aktualisierung

`update-module` installiert das neue Image und startet die drei Dienste neu. Die Daten bleiben in den Volumes `mariadb-data` und `kuma-data`.

Renovate hält MariaDB auf dem Zweig 11.4 LTS: Der Wechsel auf eine andere Hauptversion erfordert
einen Dump und eine Wiederherstellung.

## Dienste

| Unit | Container | Rolle |
| --- | --- | --- |
| `kuma.service` | Pod `kuma` | Podman-Pod, veröffentlicht Uptime Kuma auf dem TCP-Port des Moduls |
| `kuma-mariadb.service` | `kuma-mariadb` | MariaDB 11.4, Volume `mariadb-data` |
| `kuma-app.service` | `kuma-app` | Uptime Kuma 2.x, Volume `kuma-data` |

Jeder Klick auf "Speichern" auf der Seite "Einstellungen" startet die drei Dienste neu.

Nützliche Befehle:

    runagent -m kuma1 systemctl --user status kuma-app.service
    api-cli run module/kuma1/get-configuration

## Deinstallation

    remove-module --no-preserve kuma1

## Tests

Die [Robot-Framework](https://robotframework.org/)-Testsuite in `tests/` läuft nach jeder
Image-Veröffentlichung in der QEMU-CI von NethServer, auf Rocky Linux 9 und Debian 13. Sie
installiert und konfiguriert eine Instanz, prüft den Administrator, MariaDB, HTTPS, die
E-Mail-Einstellungen, den Backup-Dump und einen Klon, erstellt Screenshots der Oberfläche und
entfernt dann die Instanz. Das Update-Szenario ist deaktiviert, bis das Modul in einem Repository
veröffentlicht ist.

Um sie auf einem Testknoten auszuführen, verwenden Sie den gemeinsamen Runner von
ns8-github-actions:

    curl -sSL https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh -o /tmp/test-module.sh
    SSH_KEYFILE=~/.ssh/id_rsa RUN_UI_TESTS=false bash /tmp/test-module.sh <NODE_ADDR> ghcr.io/stephdl/kuma:latest

## Entwicklung der Oberfläche

Die Oberfläche wird mit Vue 2, ns8-ui-lib 2 und yarn 4 gebaut (in `ui/package.json` festgelegt, mit
corepack aktiviert). `build-images.sh` baut sie in einem `node:26-slim`-Container, mit corepack aus
npm installiert.

## Übersetzungen

Die Oberfläche ist in Englisch, Französisch, Italienisch, Deutsch, Spanisch, Portugiesisch und
Baskisch übersetzt, in `ui/public/i18n/<lang>/translation.json`. Dieses README ist ins
Französische, Spanische, Italienische und Deutsche übersetzt, in `README.<lang>.md`.
