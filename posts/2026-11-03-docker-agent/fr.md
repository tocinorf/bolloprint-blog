---
slug: install-bolloprint-agent-docker
title: "Docker : connectez toutes vos imprimantes 3D"
description: "Un NAS, un mini-PC ou un Raspberry Pi avec Docker ? Collez le manifeste de BolloPrint et connectez vos Bambu Lab, Prusa ou Klipper via votre réseau local."
date: 2026-12-29
updated: 2026-12-29
tags: [tutoriels]
---

L'**agent local** est le petit programme qui parle à vos imprimantes via votre
propre réseau et transmet à BolloPrint ce qu'il voit. Si votre atelier a déjà un
poste qui fait tourner **Docker**, ce poste est tout ce dont l'agent a besoin.

- **N'importe quel poste avec Docker** : un NAS, un mini-PC, le PC de l'atelier,
  un Raspberry Pi ou un serveur que vous avez déjà. Aussi avec **Portainer**.
- **Un seul fichier, déjà rempli** : BolloPrint vous donne le manifeste avec les
  clés de votre agent dedans. Il n'y a rien à modifier.
- **Vous ne touchez pas à la box** : pas de ports ouverts, pas d'IP fixe, pas de
  règles de pare-feu.
- **Il se met à jour tout seul** : quand une nouvelle version sort, il l'installe lui-même.

:::info 💡 Votre poste est un Synology, un QNAP, un TrueNAS, un PC sous Windows ou Home Assistant ?
Alors regardez d'abord son paquet : il s'installe comme n'importe quelle autre
application et s'associe en un clic, sans manifeste. Vous les trouverez tous dans le
[tutoriel sur le réseau local](/blog/connect-printers-local-network-agent). Docker, c'est pour tout le reste.
:::

## Ce qu'il vous faut

- Un poste de l'atelier **toujours allumé**.
- **Docker** avec **Docker Compose**, ou **Portainer**.
- Idéalement, que le poste soit **sur le même réseau que les imprimantes**, pour
  que l'agent les trouve tout seul.

L'agent est léger : il n'a pas besoin d'une machine puissante, le manifeste le limite
à 512 Mo de mémoire et l'image fonctionne aussi bien sur Intel/AMD que sur ARM.

:::info 💡 Docker Desktop sous Windows ou Mac
Là, Docker tourne dans une machine virtuelle qui ne voit pas votre réseau : les
imprimantes ne sont donc pas découvertes toutes seules. L'agent fonctionne
exactement pareil ; vous ajoutez simplement chaque imprimante par son IP. Sous Windows,
l'[installateur Windows](/blog/install-bolloprint-agent-windows) n'a pas cette limitation.
:::

## 1. Créez l'agent dans BolloPrint

Dans BolloPrint, allez dans **Paramètres → Imprimantes**, ouvrez l'onglet **Agent
local** et appuyez sur **Nouvel agent**. Il vous demande **Où allez-vous l'installer ?** :
choisissez **Docker**, sous **Avec un conteneur**.

![La fenêtre Nouvel agent local : les paquets pour Synology, QNAP, Windows, Home Assistant et TrueNAS, et Docker et Kubernetes sous Avec un conteneur](/blog/media/2026-11-03-docker-agent/01-new-agent.png "75%")

Donnez-lui un nom qui vous parlera encore dans six mois : **où il est, pas ce
qu'il est**. « Rez-de-chaussée » ou « Atelier 2 » conviennent ; « Agent 1 », non.
Puis appuyez sur **Créer l'agent**.

![Étape 2 sur 3 : le nom de l'agent, Rez-de-chaussée, et le bouton Créer l'agent](/blog/media/2026-11-03-docker-agent/02-name.png "75%")

## 2. Copiez le manifeste

BolloPrint vous affiche alors le **manifeste** : un `docker-compose.yml` court avec
le code de votre agent, son identité et la bonne version **déjà écrits dedans**.
Laissez l'onglet **Docker Compose** sélectionné, appuyez sur **Copier** et gardez-le
en lieu sûr. Puis appuyez sur **Enregistrer**.

![Le manifeste Docker Compose du nouvel agent, avec ses deux clés (floutées ici) et le bouton Copier](/blog/media/2026-11-03-docker-agent/03-manifest.png "75%")

:::warning 🔐 Copiez-le maintenant : les clés ne sont affichées qu'une seule fois
Nous ne les conservons pas, nous ne pouvons donc pas vous les montrer à nouveau. Si
vous perdez le manifeste, pas de souci : ouvrez l'agent avec **Modifier** (dans son
menu **⋮**), allez dans **Déploiement** et appuyez sur **Régénérer les clés**. S'il
ne s'est jamais connecté, rien n'est coupé.
:::

Deux lignes qu'il vaut mieux comprendre, même si vous n'allez pas y toucher :

- `BP_AGENT_CODE` et `BP_AGENT_INSTANCE_ID` sont **les clés de l'agent** : dans
  quel atelier il travaille et qui il est. Traitez-les comme un mot de passe.
- `network_mode: host` est ce qui permet à l'agent de **voir votre réseau** pour
  trouver les imprimantes. Il n'ouvre aucun port.

## 3. Démarrez-le sur votre poste

Collez le manifeste **tel quel**. Choisissez la méthode avec laquelle vous utilisez Docker :

**Docker Compose.** Créez un dossier, par exemple `bolloprint-agent`, enregistrez-y
le manifeste sous le nom `docker-compose.yml` et, depuis ce dossier, lancez :

```
docker compose up -d
```

**Portainer.** Allez dans **Stacks → Add stack**, nommez-la `bolloprint-agent`,
collez le manifeste dans le **Web editor** et appuyez sur **Deploy the stack**.

Ce que vous collez, c'est le manifeste entier, qui ressemble à ceci. Le vôtre
contient vos deux clés là où celui-ci indique `<…>` : copiez toujours celui de
BolloPrint, pas celui-ci.

```yaml
services:
  bolloprint-agent:
    image: ghcr.io/bolloprint/bolloprint-agent:2026.1.14
    container_name: bolloprint_agent
    restart: unless-stopped
    network_mode: host
    mem_limit: 512m
    pids_limit: 512
    ulimits:
      nofile:
        soft: 65536
        hard: 65536
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    environment:
      BP_AGENT_CODE: <le code de votre agent>
      BP_AGENT_INSTANCE_ID: <l'identité de votre agent>
      BP_PLATFORM: docker
    volumes:
      - identity:/var/lib/bolloprint

volumes:
  identity:
    name: bolloprint_agent_identity
```

**Le gestionnaire de conteneurs de votre NAS.** Si votre NAS a le sien (le **Container
Manager** de Synology, par exemple), créez un nouveau **projet** et collez le
manifeste comme son `docker-compose.yml`. C'est Docker Compose avec une interface.

## 4. Vérifiez qu'il est en ligne

De retour dans BolloPrint, la ligne de l'agent indique **Non installé** jusqu'à sa
première connexion. Ce n'est pas une erreur : vous ne l'avez simplement pas encore
démarré. Son bouton **Installer** vous donne la version courte de ces étapes, au cas où.

![Le nouvel agent Docker, Non installé, avec son bouton Installer, au-dessus d'un autre agent En ligne](/blog/media/2026-11-03-docker-agent/05-not-installed.png)

Moins d'une minute après le démarrage du conteneur, il passe **En ligne**, avec le
nom du poste sur lequel il tourne et sa version. Il ne vous demandera aucune
autorisation : cette installation est déjà autorisée.

![L'agent Docker En ligne, avec le logo Docker, le nom du poste et sa version](/blog/media/2026-11-03-docker-agent/06-online.png)

S'il ne passe pas en ligne, regardez ce que dit l'agent sur ce poste :

```
docker logs bolloprint_agent --tail 50
```

C'est presque toujours l'une de ces trois choses : le manifeste a été collé **à
moitié**, le poste **n'a pas internet** ou un **pare-feu** bloque la sortie.

À partir de là, vos imprimantes apparaissent toutes seules dans **Imprimantes sur
le réseau local**, prêtes à **Ajouter**. La suite, marque par marque, se trouve dans
[connectez vos imprimantes via votre propre réseau](/blog/connect-printers-local-network-agent).

## Le garder à jour

Depuis la version **2026.1.1**, l'agent **se met à jour tout seul** : il télécharge
la nouvelle version, vérifie qu'elle vient bien de nous et redémarre avec elle. Il ne
le fait jamais pendant qu'une de ses imprimantes est en train d'imprimer. Vous ne
touchez pas à votre fichier.

Ce n'est que si BolloPrint vous demande de le mettre à jour à la main (un agent
installé il y a longtemps, avant la mise à jour automatique) que vous avez quelque
chose à faire, et c'est peu : changer **seulement la version** à la fin de la ligne
`image:` et redéployer.

```yaml
    image: ghcr.io/bolloprint/bolloprint-agent:2026.1.14
```

La bonne version est celle de la ligne `image:` dans l'onglet **Déploiement** de
l'agent (**⋮ → Modifier**). Ensuite, depuis le dossier de votre `docker-compose.yml` :

```
docker compose pull
docker compose up -d
```

Dans Portainer, ouvrez la stack, changez la version, activez **Re-pull image and
redeploy** et appuyez sur **Update the stack**.

![L'onglet Déploiement de l'agent : le manifeste avec CHANGE_ME à la place des clés, et Régénérer les clés en bas](/blog/media/2026-11-03-docker-agent/07-deployment-tab.png "75%")

:::warning ⚠️ Ne collez pas le manifeste de l'onglet Déploiement par-dessus votre fichier
Sur un agent qui existe déjà, BolloPrint affiche **CHANGE_ME** à la place des clés,
car il ne les conserve pas. Si vous le collez par-dessus votre fichier, l'agent perd
ses clés. Changez seulement la version.
:::

## Le déplacer sur un autre poste

L'identité de l'agent se trouve **dans le manifeste** : le même fichier démarré sur
une autre machine **est donc le même agent**, avec toutes ses imprimantes et sans
autorisation à donner.

1. Arrêtez-le sur l'ancien poste : `docker compose down` dans son dossier, ou
   supprimez la stack dans Portainer.
2. Copiez le `docker-compose.yml` sur le nouveau et démarrez-le là-bas avec
   `docker compose up -d`.

Arrêtez l'ancien **avant** : deux postes avec les mêmes clés en même temps se
disputent la connexion sans arrêt.

## Quand régénérer les clés

**Régénérer les clés** (dans l'onglet **Déploiement** de l'agent) crée un nouveau
code et une nouvelle identité et vous affiche un nouveau manifeste. Ne l'utilisez que
si **vous avez perdu le manifeste** ou si vous pensez que **quelqu'un d'autre a vos
clés**. Cela coupe sur-le-champ l'agent en marche, jusqu'à ce que vous déployiez le
nouveau manifeste à la place de l'ancien.

Pour mettre à jour l'agent, vous n'en avez jamais besoin.

## Questions fréquentes

### Faut-il un agent par imprimante ?

Non. **Un seul agent gère toute la flotte.** N'en ayez plusieurs que si vous avez des
réseaux séparés ou des locaux différents, un par site.

### Puis-je utiliser le même manifeste sur deux postes ?

Non. Pour deux postes, créez deux agents dans BolloPrint, chacun avec son manifeste.

### Que se passe-t-il si j'éteins le poste ?

Rien. Quand il revient, l'agent se reconnecte tout seul. Et si internet tombe,
l'agent continue de lire les imprimantes et envoie tout au retour de la connexion.

### Comment le retirer ?

Supprimez-le dans BolloPrint (**⋮ → Supprimer** sur sa ligne), puis arrêtez et
supprimez le conteneur sur votre poste (`docker compose down`). Ses imprimantes
conservent leur numéro et leur historique si vous les ajoutez à nouveau plus tard.

:::info 💡 Besoin d'aide ?
Ouvrez une demande au [support](/help/soporte), depuis **Aide** dans BolloPrint. Les
dernières lignes de
`docker logs bolloprint_agent` sont la première chose que nous vous demanderons.
:::

## Pour aller plus loin

- [Agent sur Docker](/help/agente-en-docker) : toutes les étapes et tous les détails
- [L'agent local](/help/el-agente-local) : quelle installation vous convient
- [Imprimantes en réseau local](/help/impresoras-por-red-local) : ajouter vos imprimantes
- [Imprimantes compatibles](/help/impresoras-compatibles) : cherchez votre modèle
