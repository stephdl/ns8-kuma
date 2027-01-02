# ns8-kuma

[English](README.md) · **Français** · [Español](README.es.md) · [Italiano](README.it.md) · [Deutsch](README.de.md)

[Uptime Kuma](https://github.com/louislam/uptime-kuma) pour NethServer 8 : un outil de supervision
auto-hébergé pour les sites web, les ports, les serveurs de messagerie et les certificats.

Ce module est à l'origine un fork de [mrmarkuz/ns8-uptime-kuma](https://github.com/mrmarkuz/ns8-uptime-kuma).
Il porte son propre nom, `kuma`, ce qui permet d'installer les deux modules sur le même cluster.

## Installation

    add-module ghcr.io/stephdl/kuma:latest 1

La sortie donne le nom de l'instance, par exemple `kuma1`.

## Configuration

Ouvrez la page Paramètres de l'application dans cluster-admin et définissez :

- le nom d'hôte (FQDN) de l'interface web, avec un certificat Let's Encrypt facultatif
- le nom d'utilisateur et le mot de passe de l'administrateur d'Uptime Kuma, demandés uniquement la
  première fois
- dans Avancé, les alertes email envoyées par le smarthost du cluster

Les mêmes réglages en ligne de commande :

    api-cli run module/kuma1/configure-module --data '{
      "host": "kuma.example.org",
      "lets_encrypt": false,
      "admin_username": "admin",
      "admin_password": "Example,Pass1",
      "smtp_enabled": true,
      "notification_emails": ["admin@example.org", "ops@example.org"]
    }'

`host` est obligatoire. `admin_username` et `admin_password` vont ensemble. Les autres champs
conservent leur valeur actuelle quand ils sont omis. HTTP est toujours redirigé vers HTTPS.

### Base de données

Uptime Kuma stocke ses données dans un conteneur MariaDB 11.4 LTS géré par le module.
Le module transmet les réglages de la base de données à Uptime Kuma. Son premier démarrage ne demande
donc pas de base de données.
SQLite et la MariaDB embarquée d'Uptime Kuma ne sont pas pris en charge.

### Administrateur

Le module crée l'administrateur avec l'API d'installation d'Uptime Kuma lors de la première
configuration.
La page Paramètres demande au moins 8 caractères avec minuscule, majuscule, chiffre et symbole.
L'API ne rejette que ce qu'Uptime Kuma considère comme trop faible : moins de 6 caractères, ou un seul
type de caractère.
Une fois l'administrateur créé, la page Paramètres affiche son nom en lecture seule.
Changez le nom d'utilisateur ou le mot de passe depuis la page web d'Uptime Kuma.

### Alertes email

Quand le cluster dispose d'un smarthost (Settings > Email notifications, soit Paramètres >
Notifications email), l'option « Envoyer les alertes via le smarthost du cluster » peut être activée,
avec un ou plusieurs destinataires. L'option ne peut pas être activée tant que le cluster n'a pas de
smarthost. Saisissez un destinataire par ligne. Les virgules et les espaces sont aussi acceptés.

Le module maintient alors dans Uptime Kuma une notification nommée « NethServer smarthost » :

- c'est la notification par défaut, attachée à toutes les sondes existantes lors de sa création
- ses réglages SMTP suivent le smarthost du cluster et changent quand le smarthost change
- elle est supprimée quand l'option est désactivée ou que le smarthost du cluster est coupé, puis
  recréée quand le smarthost revient
- les alertes sont envoyées depuis `kuma@<domain>`, où le domaine est le nom d'hôte sans son premier
  label (`kuma.example.org` envoie depuis `kuma@example.org`). Le smarthost doit donc accepter cet
  expéditeur

Modifiez le smarthost dans NethServer, et non cette notification dans Uptime Kuma : la prochaine
synchronisation l'écrase.
Les autres notifications, par exemple Telegram, s'ajoutent depuis la page web d'Uptime Kuma et ne sont
jamais modifiées.

### CrowdSec

CrowdSec peut bannir les adresses qui tentent de deviner un mot de passe d'Uptime Kuma. Ce n'est pas
actif par défaut.

Installez le module CrowdSec sur le même nœud, ouvrez sa page Collections et activez
`timokoessler/uptime-kuma` (bouton « Enable »). CrowdSec ignore les adresses privées par défaut : un
test depuis le réseau local ne déclenche donc pas de bannissement.

CrowdSec a besoin de la vraie adresse du client dans les logs. Pour cela, le module active le réglage
« Proxy de confiance » d'Uptime Kuma à chaque démarrage. Ne le désactivez pas.

## Sauvegarde, restauration et clonage

La sauvegarde enregistre `state/database.env`, le volume `kuma-data` et un `mariadb-dump` de la base de
données (`state/kuma.sql`, créé par `module-dump-state` et supprimé après la sauvegarde). Le volume
`mariadb-data` lui-même n'est pas sauvegardé. La sauvegarde échoue avec un message clair quand le
conteneur MariaDB n'est pas en cours d'exécution.

Une restauration charge le dump dans un nouveau volume MariaDB, puis reconfigure le module avec le nom
d'hôte et les réglages email sauvegardés. L'administrateur est restauré avec la base de données. Une
restauration échoue si la sauvegarde ne contient pas de dump.

Un clonage copie l'état et les volumes, puis reconfigure le module de la même façon. Le clone conserve
le nom d'hôte de la source : changez-le avant d'utiliser les deux instances.

Let's Encrypt est toujours désactivé après un clonage, un déplacement ou une restauration, car le DNS
peut encore pointer vers l'autre nœud. Réactivez-le dans la page Paramètres.

## Mise à jour

`update-module` installe la nouvelle image et redémarre les trois services. Les données restent dans les volumes `mariadb-data` et `kuma-data`.

Renovate maintient MariaDB sur la branche 11.4 LTS : le passage à une autre version majeure nécessite un
dump et une restauration.

## Services

| Unité | Conteneur | Rôle |
| --- | --- | --- |
| `kuma.service` | pod `kuma` | Pod Podman, publie Uptime Kuma sur le port TCP du module |
| `kuma-mariadb.service` | `kuma-mariadb` | MariaDB 11.4, volume `mariadb-data` |
| `kuma-app.service` | `kuma-app` | Uptime Kuma 2.x, volume `kuma-data` |

Chaque clic sur « Enregistrer » dans la page Paramètres redémarre les trois services.

Commandes utiles :

    runagent -m kuma1 systemctl --user status kuma-app.service
    api-cli run module/kuma1/get-configuration

## Désinstallation

    remove-module --no-preserve kuma1

## Tests

La suite [Robot Framework](https://robotframework.org/) de `tests/` s'exécute sur la CI QEMU de
NethServer après chaque publication d'image, sur Rocky Linux 9 et Debian 13. Elle installe et configure
une instance, vérifie l'administrateur, MariaDB, HTTPS, les réglages email, le dump de sauvegarde et un
clonage, prend des captures d'écran de l'interface, puis supprime l'instance. Le scénario de mise à jour
est désactivé tant que le module n'est pas publié dans un dépôt.

Pour l'exécuter sur un nœud de test, utilisez le lanceur partagé de ns8-github-actions :

    curl -sSL https://raw.githubusercontent.com/NethServer/ns8-github-actions/v1/scripts/test-module.sh -o /tmp/test-module.sh
    SSH_KEYFILE=~/.ssh/id_rsa RUN_UI_TESTS=false bash /tmp/test-module.sh <NODE_ADDR> ghcr.io/stephdl/kuma:latest

## Développement de l'interface

L'interface est construite avec Vue 2, ns8-ui-lib 2 et yarn 4 (version fixée dans `ui/package.json`,
activé avec corepack).
`build-images.sh` la compile dans un conteneur `node:26-slim`, avec corepack installé depuis npm.

## Traductions

L'interface est traduite en anglais, français, italien, allemand, espagnol, portugais et basque,
dans `ui/public/i18n/<lang>/translation.json`. Ce README est traduit en français, espagnol,
italien et allemand, dans `README.<lang>.md`.
