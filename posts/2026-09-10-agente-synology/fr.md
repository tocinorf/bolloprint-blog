---
slug: install-bolloprint-agent-synology
title: "Synology : connectez toutes vos imprimantes 3D"
description: "Un paquet DSM : installez-le depuis le Centre de paquets, associez-le en un clic. Vos Bambu Lab, Prusa ou Klipper via votre réseau local, sans le cloud."
date: 2026-12-27
updated: 2026-12-27
tags: [tutoriels]
---

Si vous avez un Synology dans votre atelier, vous avez déjà où mettre l'agent
BolloPrint. Il est allumé jour et nuit, il est sur le même réseau que vos
imprimantes et il fait déjà tourner le reste de vos petits services.

L'agent se présente comme un **paquet DSM** : il s'installe comme n'importe
quelle autre application Synology et apparaît dans le menu principal de DSM. Pas
de Docker, pas de Container Manager, pas de texte à coller ni de code à copier.
Comptez dix minutes.

:::info
Cet article parle seulement d'**installer l'agent sur un Synology**. Ce qu'est
l'agent, quelles marques il prend en charge et comment ajouter chaque imprimante,
c'est dans le
[tutoriel sur le réseau local](/blog/connect-printers-local-network-agent). Quand
vous aurez terminé ici, continuez par là.
:::

## Pourquoi sur le NAS et pas sur votre portable

Parce que l'agent ne sert à rien s'il dort. Si vous le mettez sur l'ordinateur
que vous éteignez en partant, ces heures-là vous échappent : ni ce qui a été
imprimé, ni combien de temps cela a pris, ni si une impression s'est arrêtée à
trois heures du matin. Le NAS, lui, est allumé de toute façon.

Le reste vient en prime : il est sur le réseau des imprimantes, ce qui lui permet
de les trouver tout seul, et il est léger : le NAS continue de faire tout le
reste comme d'habitude.

:::info 💡 Non, vous n'aurez pas à toucher à la box
L'agent **appelle vers l'extérieur**, vers BolloPrint, comme lorsque vous ouvrez
une page web. Il ne reçoit jamais de connexions depuis internet : pas de ports à
ouvrir, pas d'IP fixe, pas de règles de pare-feu. Il fonctionne pareil derrière
une box domestique ou une fibre avec CGNAT.
:::

## Ce qu'il vous faut avant de commencer

Mieux vaut le vérifier maintenant qu'à mi-chemin :

- **DSM 7 ou ultérieur.** Vous le voyez dans **Panneau de configuration → Centre
  d'infos**. Avec DSM 6, cela ne fonctionne pas.
- **Le processeur de votre NAS.** Dans le même **Centre d'infos**. Intel ou
  AMD sont en 64 bits ; si c'est un ARM, la fiche de votre modèle sur le site de
  Synology précise s'il est en 64 ou en 32 bits. Il vous le faut pour choisir le téléchargement.
- **Un compte administrateur DSM.** Seuls les administrateurs peuvent installer
  des paquets et ouvrir la page de l'agent.
- **Être propriétaire de l'atelier dans BolloPrint.** Au moment d'associer l'agent,
  seuls les ateliers dont vous êtes propriétaire apparaissent.
- **Le NAS et les imprimantes sur le même réseau.** Sur des réseaux séparés (VLAN),
  l'agent fonctionne quand même, mais vous devrez ajouter chaque imprimante par son IP.

## 1. Téléchargez le paquet

Dans BolloPrint, allez dans **Paramètres → Imprimantes → Agent local → Nouvel agent**
et choisissez **Synology**.

Il y a un bouton de téléchargement par type de processeur : **Intel ou AMD (64 bits)**,
**ARM (64 bits)** et **ARM (32 bits)**. Appuyez sur le vôtre. Un fichier qui
se termine par `.spk` se télécharge : c'est un paquet DSM. Si vous ne savez pas
lequel prendre, le lien juste sous les boutons vous mène au site de Synology
pour le vérifier sur votre modèle.

![Nouvel agent → Synology dans BolloPrint : trois boutons de téléchargement, un par type de processeur, et en dessous les trois étapes d'installation](/blog/media/2026-09-10-agente-synology/01-new-agent-synology.png)

Remarquez ce qu'il n'y a **pas** sur cet écran : ni code, ni clé, rien à
créer. L'agent naît quand vous l'associez, à l'étape 3.

## 2. Installez-le depuis le Centre de paquets

Ouvrez DSM dans votre navigateur et allez dans le **Centre de paquets**. En haut à
droite, appuyez sur **Installation manuelle**, puis sur **Parcourir**, choisissez le `.spk` que
vous venez de télécharger et appuyez sur **Suivant**.

![Installation manuelle dans le Centre de paquets de DSM : le paquet de l'agent choisi et le bouton Suivant](/blog/media/2026-09-10-agente-synology/02-manual-install.png "60%")

DSM vous prévient que le paquet n'est pas publié par Synology. Acceptez pour continuer.

L'assistant ne vous montre qu'un seul réglage : le **port de la page de l'agent**,
avec **8257** déjà indiqué. Laissez-le tel quel, sauf si DSM vous dit qu'il est
déjà utilisé ; dans ce cas, indiquez **8364**. Appuyez sur **Suivant** puis, dans
le récapitulatif, sur **Terminé**.

![L'assistant d'installation du paquet : le port de la page de l'agent, 8257, et quoi faire ensuite](/blog/media/2026-09-10-agente-synology/03-install-wizard.png "60%")

En une minute, le paquet apparaît **En cours d'exécution** et **BolloPrint Agent**
s'ajoute au menu principal de DSM.

:::info 💡 « Ce paquet n'est pas compatible avec votre modèle »
Vous avez téléchargé le paquet d'un autre processeur. Revenez à BolloPrint et
téléchargez l'autre.
:::

## 3. Associez-le à votre atelier

C'est l'étape qui remplace l'ancien « copiez ce code et collez-le là-bas ».

Ouvrez le **menu principal** de DSM (l'icône en haut à gauche) et appuyez sur
**BolloPrint Agent**. La page de l'agent lui-même s'ouvre dans un nouvel onglet :
elle indique qu'il n'appartient encore à aucun atelier et affiche un **code** court.

![Le menu principal de DSM avec l'icône BolloPrint Agent mise en évidence](/blog/media/2026-09-10-agente-synology/04a-dsm-main-menu.webp "75%")

![La page de l'agent, pas encore associé, avec son code et le bouton Associer à BolloPrint](/blog/media/2026-09-10-agente-synology/04-agent-page.png "60%")

Appuyez sur **Associer à BolloPrint**. BolloPrint s'ouvre (connectez-vous si
nécessaire) et vous demande à quel atelier l'ajouter. Il vous montre ensuite
l'**appareil** — le nom de votre NAS et « Synology » — et le **code**. Vérifiez
que c'est **le même** que celui de la page de l'agent et appuyez sur **Ajouter à l'atelier**.

![BolloPrint demande de confirmer l'agent : l'appareil, AST-SYN01 · Synology, le même code que sur la page de l'agent et Ajouter à l'atelier](/blog/media/2026-09-10-agente-synology/05-confirm.png "60%")

Vous revenez à la page de l'agent, qui indique maintenant **Associé à** votre atelier.

:::warning 🔐 Ne confirmez que ce que vous venez de lancer vous-même
Si un jour vous recevez un lien pour « ajouter un agent » que vous n'avez pas
demandé, fermez-le. Un agent ne s'associe que depuis sa propre page, et sur un
Synology, seul un administrateur de votre NAS peut ouvrir cette page.
:::

## 4. Vérifiez qu'il fonctionne

Dans BolloPrint, **Paramètres → Imprimantes → Agent local** : l'agent est là,
avec le nom de votre NAS et le logo de Synology, **En ligne**. C'est ce qui
compte : cela veut dire que tout le circuit fonctionne.

![L'agent Synology En ligne dans Paramètres → Imprimantes → Agent local, avec en dessous les imprimantes qu'il a trouvées sur le réseau local](/blog/media/2026-09-10-agente-synology/06-agent-online.png "75%")

En une minute environ, il commence à trouver des imprimantes sur votre réseau. Elles
apparaissent dans **Imprimantes sur le réseau local** et c'est de là que vous les
ajoutez ; celles qui n'apparaissent pas toutes seules, avec **Ajouter par IP**. Marque
par marque, tout est dans le
[tutoriel sur le réseau local](/blog/connect-printers-local-network-agent).

## Le mettre à jour

**Vous n'avez presque jamais rien à faire :** l'agent se met à jour tout seul. Quand
une nouvelle version sort, il la télécharge, vérifie qu'elle vient bien de nous et
redémarre avec elle.

Ce n'est que si BolloPrint vous indique que l'agent a besoin d'une **mise à jour
manuelle** que vous la faites vous-même, et cela consiste à **installer le nouveau
paquet par-dessus celui que vous avez** : téléchargez-le à nouveau au même endroit
dans BolloPrint (**Agent local → Nouvel agent → Synology**) et, dans **Centre de
paquets → Installation manuelle**, choisissez le nouveau fichier. DSM voit qu'il est
déjà installé et le met à jour, sans redemander le port. L'agent reste associé au
même atelier, avec les mêmes imprimantes et tout leur historique. Il n'y a rien à
associer de nouveau.

Quand le paquet sera dans le catalogue du Centre de paquets de Synology, le
Centre de paquets vous préviendra lui-même et la mise à jour se fera en un clic.

:::warning Ne le désinstallez pas pour le mettre à jour
Désinstaller efface l'identité de l'agent : ce que vous installerez ensuite sera un
**nouvel** agent qu'il faudra associer à nouveau. Pour mettre à jour, installez
toujours par-dessus.
:::

## Le déplacer ou repartir de zéro

Un agent ne se « transfère » pas, mais ce n'est pas nécessaire : ce qui se
déplace, ce sont les imprimantes, et elles se déplacent avec tout leur historique.

1. Installez le paquet sur le nouveau NAS et associez-le. Il apparaît comme un
   deuxième agent.
2. Ouvrez chaque imprimante avec **Modifier** dans son menu **⋮** et passez-la au
   nouvel agent.
3. Quand l'ancien n'a plus d'imprimantes, **supprimez-le** depuis le menu **⋮**
   de sa ligne.

Pour retirer complètement l'agent : dans DSM, **Centre de paquets → BolloPrint Agent
→ Action → Désinstaller**, puis **supprimez** l'agent depuis son menu **⋮** dans
BolloPrint. Dans l'autre sens, cela marche aussi : dès que vous le supprimez dans
BolloPrint, l'agent s'en rend compte, oublie son association et sa page propose à
nouveau **Associer à BolloPrint**. Dans tous les cas, rien n'est perdu : si plus
tard vous ajoutez à nouveau l'une de ses imprimantes, elle revient avec son numéro
et son historique.

## Si quelque chose ne marche pas

| Ce que vous voyez | Ce que c'est en général |
|---|---|
| L'assistant indique que le port 8257 est déjà utilisé | Une autre application du NAS l'utilise. Indiquez 8364 et continuez. |
| « N'est pas compatible avec votre modèle » | Le paquet d'un autre processeur. Téléchargez le bon. |
| À l'ouverture, BolloPrint Agent vous demande de vous connecter à DSM | Ouvrez-le depuis le menu principal de DSM, avec la session d'un administrateur. |
| La page indique que l'agent ne répond pas | Le paquet est arrêté ou en train de démarrer. Dans le Centre de paquets, **Action → Exécuter**, et attendez quelques secondes. |
| Votre atelier n'apparaît pas au moment de l'association | Seuls apparaissent les ateliers dont vous êtes **propriétaire**. Demandez au propriétaire de l'associer. |
| « Cette demande d'association n'est pas valide », ou elle a expiré | Revenez à la page de l'agent et appuyez à nouveau sur **Associer à BolloPrint**. |
| Après un redémarrage du NAS, il met du temps à revenir | Laissez-lui quelques minutes : il démarre avec DSM et réessaie tout seul jusqu'à ce que le NAS ait internet. |
| Il ne trouve aucune imprimante | Même réseau ? Sinon, ajoutez-les par IP. Si vous venez d'en allumer une, appuyez sur **Chercher maintenant**. Si le pare-feu de DSM est activé, autorisez les ports de BolloPrint Agent (il figure dans la liste des applications lorsque vous créez une règle). |

## Vous préférez Docker ?

Si votre NAS utilise déjà Container Manager et que vous préférez tout avoir dans
des conteneurs, l'agent fonctionne aussi comme conteneur. Les étapes sont dans
[Agent sur Docker](/blog/install-bolloprint-agent-docker). Pour la plupart des ateliers, le
paquet est plus simple : c'est une application DSM comme une autre, et elle
s'associe en un clic.

Profitez de vos imprimantes sous les yeux, avec votre Synology qui fait le pont.

![Bollo, la mascotte de BolloPrint, à côté du logo Synology](/blog/media/2026-09-10-agente-synology/10-bollo.webp "60%")

## Pour aller plus loin

- [Agent sur Synology](/help/agente-en-synology) — le guide complet : installer, mettre à jour, déplacer, désinstaller et que faire si quelque chose ne va pas
- [L'agent local](/help/el-agente-local) — ce qu'il fait, plusieurs agents et diagnostic
- [Imprimantes en réseau local](/help/impresoras-por-red-local) — ajouter vos machines
- [Imprimantes compatibles](/help/impresoras-compatibles) — cherchez-y votre modèle
