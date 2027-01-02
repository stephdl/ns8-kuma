# ns8-kuma

[English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · **Italiano** · [Deutsch](README.de.md)

[Uptime Kuma](https://github.com/louislam/uptime-kuma) per NethServer 8: uno strumento di monitoraggio
self-hosted per siti web, porte, server di posta e certificati.

Questo modulo è nato come fork di [mrmarkuz/ns8-uptime-kuma](https://github.com/mrmarkuz/ns8-uptime-kuma).
Ha un nome proprio, `kuma`, quindi entrambi i moduli possono essere installati sullo stesso cluster.

## Installazione

    add-module ghcr.io/stephdl/kuma:latest 1

L'output indica il nome dell'istanza, per esempio `kuma1`.

## Configurazione

Aprire la pagina Impostazioni dell'applicazione in cluster-admin e impostare:

- il nome host (FQDN) dell'interfaccia web, con un certificato Let's Encrypt facoltativo
- il nome utente e la password dell'amministratore di Uptime Kuma, richiesti solo la prima volta
- in Avanzate, gli avvisi email inviati tramite lo smarthost del cluster

Le stesse impostazioni dalla riga di comando:

    api-cli run module/kuma1/configure-module --data '{
      "host": "kuma.example.org",
      "lets_encrypt": false,
      "admin_username": "admin",
      "admin_password": "Example,Pass1",
      "smtp_enabled": true,
      "notification_emails": ["admin@example.org", "ops@example.org"]
    }'

`host` è obbligatorio. `admin_username` e `admin_password` vanno indicati insieme. Gli altri campi
mantengono il valore corrente quando vengono omessi. HTTP è sempre reindirizzato a HTTPS.

### Database

Uptime Kuma memorizza i dati in un container MariaDB 11.4 LTS gestito dal modulo.
Il modulo passa le impostazioni del database a Uptime Kuma, quindi il primo avvio non chiede un database.
SQLite e la MariaDB incorporata di Uptime Kuma non sono supportati.

### Amministratore

Il modulo crea l'amministratore tramite l'API di setup di Uptime Kuma alla prima configurazione.
La pagina Impostazioni richiede almeno 8 caratteri con minuscola, maiuscola, cifra e simbolo.
L'API rifiuta solo ciò che Uptime Kuma considera troppo debole: meno di 6 caratteri, o un solo tipo
di carattere.
Una volta che l'amministratore esiste, la pagina Impostazioni ne mostra il nome in sola lettura.
Il nome utente o la password si cambiano dalla pagina web di Uptime Kuma.

### Avvisi email

Quando il cluster ha uno smarthost (Impostazioni > Notifiche email), è possibile abilitare l'opzione
"Invia gli avvisi tramite lo smarthost del cluster", con uno o più destinatari. L'opzione non può essere
attivata finché il cluster non ha uno smarthost. I destinatari vanno uno per riga. Sono accettati anche
virgole e spazi.

Il modulo mantiene quindi in Uptime Kuma una notifica chiamata "NethServer smarthost":

- è la notifica predefinita, associata a ogni monitoraggio esistente quando viene creata
- le sue impostazioni SMTP seguono lo smarthost del cluster e cambiano quando cambia lo smarthost
- viene rimossa quando l'opzione è disabilitata o lo smarthost del cluster è disattivato, e viene
  ricreata quando lo smarthost ritorna
- gli avvisi sono inviati da `kuma@<domain>`, dove il dominio è il nome host senza la sua prima etichetta
  (`kuma.example.org` invia da `kuma@example.org`), quindi lo smarthost deve accettare quel mittente

Modificare lo smarthost in NethServer, non questa notifica in Uptime Kuma: la sincronizzazione successiva
la sovrascrive. Le altre notifiche, per esempio Telegram, si aggiungono dalla pagina web di Uptime Kuma
e non vengono mai toccate.

### CrowdSec

CrowdSec può bloccare gli indirizzi che tentano di indovinare una password di Uptime Kuma. Non è attivo
per impostazione predefinita.

Installare il modulo CrowdSec sullo stesso nodo, aprire la sua pagina Raccolte e abilitare
`timokoessler/uptime-kuma`. CrowdSec ignora gli indirizzi privati per impostazione predefinita, quindi
una prova dalla rete locale non provoca alcun blocco.

CrowdSec ha bisogno dell'indirizzo reale del client nei log. Per questo il modulo attiva l'impostazione
"Proxy di fiducia" di Uptime Kuma a ogni avvio. Non disattivarla.

## Backup, ripristino e clonazione

Il backup salva `state/database.env`, il volume `kuma-data` e un `mariadb-dump` del database
(`state/kuma.sql`, creato da `module-dump-state` e rimosso dopo il backup). Il volume `mariadb-data` in sé
non viene salvato. Il backup fallisce con un messaggio chiaro quando il container MariaDB non è in esecuzione.

Un ripristino carica il dump in un nuovo volume MariaDB, poi riconfigura il modulo con il nome host
e le impostazioni email salvati. L'amministratore ritorna insieme al database. Un ripristino fallisce se il
backup non contiene il dump.

Una clonazione copia lo stato e i volumi, poi riconfigura il modulo nello stesso modo. Il clone mantiene
il nome host dell'origine: cambiarlo prima di usare entrambe le istanze.

Let's Encrypt è sempre disattivato dopo una clonazione, uno spostamento o un ripristino, perché il DNS
potrebbe puntare ancora all'altro nodo. Riattivarlo nella pagina Impostazioni.

## Aggiornamento

`update-module` installa la nuova immagine e riavvia i tre servizi. I dati restano nei volumi `mariadb-data` e `kuma-data`.

Renovate mantiene MariaDB sul ramo 11.4 LTS: il passaggio a un'altra versione principale richiede un dump
e un ripristino.

## Servizi

| Unit | Container | Ruolo |
| --- | --- | --- |
| `kuma.service` | pod `kuma` | Pod Podman, pubblica Uptime Kuma sulla porta TCP del modulo |
| `kuma-mariadb.service` | `kuma-mariadb` | MariaDB 11.4, volume `mariadb-data` |
| `kuma-app.service` | `kuma-app` | Uptime Kuma 2.x, volume `kuma-data` |

Ogni clic su Salva nella pagina Impostazioni riavvia i tre servizi.

Comandi utili:

    runagent -m kuma1 systemctl --user status kuma-app.service
    api-cli run module/kuma1/get-configuration

## Disinstallazione

    remove-module --no-preserve kuma1

## Test

La suite [Robot Framework](https://robotframework.org/) in `tests/` viene eseguita sulla CI QEMU di
NethServer dopo ogni pubblicazione dell'immagine, su Rocky Linux 9 e Debian 13. Installa e configura
un'istanza, verifica l'amministratore, MariaDB, HTTPS, le impostazioni email, il dump del backup e una
clonazione, acquisisce screenshot dell'interfaccia, poi rimuove l'istanza. Lo scenario di aggiornamento è
disattivato finché il modulo non è pubblicato in un repository.

Per eseguirla su un nodo di test, usare il runner condiviso di ns8-github-actions:

    curl -sSL https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh -o /tmp/test-module.sh
    SSH_KEYFILE=~/.ssh/id_rsa RUN_UI_TESTS=false bash /tmp/test-module.sh <NODE_ADDR> ghcr.io/stephdl/kuma:latest

## Sviluppo dell'interfaccia

L'interfaccia è realizzata con Vue 2, ns8-ui-lib 2 e yarn 4 (versione fissata in `ui/package.json`,
abilitato con corepack).
`build-images.sh` la compila in un container `node:26-slim`, con corepack installato da npm.

## Traduzioni

L'interfaccia è tradotta in inglese, francese, italiano, tedesco, spagnolo, portoghese e basco, in
`ui/public/i18n/<lang>/translation.json`. Questo README è tradotto in francese, spagnolo,
italiano e tedesco, in `README.<lang>.md`.
