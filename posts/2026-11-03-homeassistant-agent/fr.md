---
slug: install-bolloprint-agent-home-assistant
title: "Home Assistant : connectez vos imprimantes 3D"
description: "L'agent en application Home Assistant OS : ajoutez-le d'un clic, associez-le et connectez vos Bambu Lab, Prusa ou Klipper en local, sans le cloud."
date: 2027-01-02
updated: 2027-01-02
tags: [tutoriels]
---

Si votre atelier a un Home Assistant allumé jour et nuit, vous avez déjà réglé
la partie la plus difficile de la mise en place de l'**agent local** : trouver
un appareil toujours en marche et sur le même réseau que vos imprimantes.

L'agent est le petit programme qui parle à vos imprimantes via votre propre
réseau et transmet à BolloPrint ce qu'il voit. Dans Home Assistant, il
s'installe comme **une application**, depuis la boutique d'applications de Home
Assistant elle-même, et vous l'associez à votre atelier d'un clic.

- **Aucun code ni clé à copier** : vous l'associez depuis sa page et confirmez
  dans BolloPrint.
- **Vous ne touchez pas à la box** : pas de ports ouverts, pas d'IP fixe.
- **Il se débrouille tout seul** : l'agent se met à jour tout seul, et
  l'application quand Home Assistant vous le propose.

## Ce qu'il vous faut

- **Home Assistant OS**, qui est l'installation livrée avec une boutique
  d'applications. Si votre Home Assistant tourne dans Docker (« Container »), il
  n'a pas d'applications : installez l'agent avec Docker, comme l'explique
  [l'article sur Docker](/blog/install-bolloprint-agent-docker).
- **Un appareil 64 bits** : un mini-PC ou un PC Intel ou AMD, un Raspberry
  Pi 4 ou 5, ou un Home Assistant Green ou Yellow. Un Raspberry Pi 3 ou tout
  système 32 bits ne convient pas.
- Que Home Assistant soit **sur le même réseau que vos imprimantes**. S'il
  tourne dans une machine virtuelle, son réseau doit être en mode **pont**
  (bridge), pas en NAT.
- Être **propriétaire** de l'atelier dans BolloPrint : l'agent ne peut être
  associé qu'à un atelier qui vous appartient.

## 1. Ajoutez BolloPrint à votre Home Assistant

Il y a deux façons de l'ajouter. Les deux mènent au même endroit.

### Option A : avec le bouton (automatique)

Depuis un ordinateur ou un téléphone connecté au réseau de l'atelier, ouvrez
BolloPrint et allez dans **Paramètres → Imprimantes → Agent local → Nouvel
agent**. Dans **Avec un paquet ou un installateur**, choisissez **Home
Assistant** et appuyez sur **Ajouter à Home Assistant**.

![La carte Home Assistant dans BolloPrint, avec le bouton Ajouter à Home Assistant et les trois étapes d'installation](/blog/media/2026-11-03-homeassistant-agent/01-ha-card.png "75%")

Le bouton ouvre **My Home Assistant**, une page de Home Assistant qui vous
redirige vers votre propre Home Assistant. Comme elle ne sait pas où se trouve
le vôtre, **la première fois, elle vous demande son adresse** : celle que vous
tapez dans le navigateur pour accéder à Home Assistant, quelque chose comme
`http://homeassistant.local:8123` ou `http://192.168.1.50:8123`. Elle n'est
enregistrée que dans ce navigateur.

![My Home Assistant demandant l'adresse de votre Home Assistant, avec la mention qu'elle n'est enregistrée que dans votre navigateur](/blog/media/2026-11-03-homeassistant-agent/02b-instance-url.png "60%")

Ensuite, elle vous affiche **Your instance URL** avec cette adresse (le crayon
permet de la changer) et il ne vous reste qu'à appuyer sur **Open link**.

![My Home Assistant prêt à ouvrir le lien dans votre Home Assistant, avec l'adresse enregistrée en dessous](/blog/media/2026-11-03-homeassistant-agent/02-my-home-assistant.png "60%")

Votre Home Assistant vous demande si vous voulez ajouter le dépôt d'applications
de BolloPrint (`github.com/bolloprint/agent-home-assistant`). Appuyez sur
**Ajouter**.

![Home Assistant demandant d'ajouter le dépôt d'applications de BolloPrint](/blog/media/2026-11-03-homeassistant-agent/03-add-repository.png "60%")

### Option B : à la main

Si le bouton ne vous mène pas à votre Home Assistant (autre navigateur, autre
adresse), ajoutez le dépôt vous-même :

1. Dans Home Assistant, allez dans **Paramètres → Applications → Magasin
   d'applications**.
2. Ouvrez le menu **⋮** en haut à droite et entrez dans **Dépôts**.

![Le menu ⋮ du magasin d'applications avec Dépôts](/blog/media/2026-11-03-homeassistant-agent/03b-repositories-menu.png "60%")

3. Appuyez sur **Ajouter**, collez `https://github.com/bolloprint/agent-home-assistant`
   et appuyez sur **Ajouter**.

![La fenêtre pour ajouter un dépôt avec l'adresse de celui de BolloPrint](/blog/media/2026-11-03-homeassistant-agent/03c-add-repository.png "60%")

BolloPrint a alors sa propre section dans le magasin.

## 2. Installez et démarrez l'application

**BolloPrint Agent** apparaît maintenant dans le magasin d'applications, dans sa
propre section BolloPrint : c'est celle avec le chien de BolloPrint. Ouvrez-la et
appuyez sur **Installer**. Home Assistant prépare l'application lui-même ; cela
prend une ou deux minutes.

![L'application BolloPrint Agent dans Home Assistant, prête à être installée](/blog/media/2026-11-03-homeassistant-agent/04-install.png)

Appuyez ensuite sur **Démarrer** et laissez **Lancer au démarrage** activé, pour
que l'agent revienne tout seul à chaque redémarrage de Home Assistant.

![L'application en marche, avec Lancer au démarrage activé et le bouton Ouvrir l'interface utilisateur web](/blog/media/2026-11-03-homeassistant-agent/05-started.png)

## 3. Associez-le à votre atelier

Appuyez sur **Ouvrir l'interface utilisateur web** dans la fiche de
l'application. La page de l'agent s'ouvre dans un nouvel onglet : elle indique
qu'il n'appartient encore à aucun atelier et affiche un code court.

![La page de l'agent, avec son code et le bouton Associer à BolloPrint](/blog/media/2026-11-03-homeassistant-agent/06-agent-page.png "60%")

Appuyez sur **Associer à BolloPrint**. Vous arrivez sur BolloPrint
(connectez-vous avec votre compte s'il vous le demande) :

1. Choisissez l'atelier.
2. Vérifiez que le code est **le même** que sur la page de l'agent.
3. Relisez le nom qu'il vous propose pour l'agent, changez-le si vous le
   souhaitez et confirmez.

![Confirmer l'association dans BolloPrint : l'atelier, le code et le nom de l'agent](/blog/media/2026-11-03-homeassistant-agent/07-confirm.png "60%")

Vous revenez sur la page de l'agent, qui indique maintenant qu'il est associé à
votre atelier. Dans BolloPrint, dans **Paramètres → Imprimantes → Agent local**,
l'agent apparaît **En ligne** en moins d'une minute, avec le logo de Home
Assistant, et commence à chercher vos imprimantes.

![L'agent Home Assistant dans la liste des agents locaux de BolloPrint : En ligne, avec le logo de Home Assistant et sa version](/blog/media/2026-11-03-homeassistant-agent/08-online.png)

:::warning Faites-le depuis le réseau de l'atelier
La page de l'agent ne s'ouvre qu'à l'intérieur de votre réseau local. Si vous
accédez à Home Assistant depuis l'extérieur (avec l'accès à distance ou un VPN),
**Ouvrir l'interface utilisateur web** ne chargera pas. Associez-le depuis un
ordinateur ou un téléphone connecté au réseau de l'atelier.
:::

Dans BolloPrint, il n'y a rien à créer : c'est la confirmation de l'association
qui ajoute l'agent à la liste.

## Si le port 8257 est déjà occupé

La page de l'agent utilise le port **8257** de l'appareil Home Assistant. Si
quelque chose d'autre l'utilise déjà, l'application s'arrête dès son démarrage
et son onglet **Journal** indique `address already in use`. Ouvrez l'onglet
**Configuration** de l'application, indiquez un autre numéro dans **Réseau**
(par exemple, 8364), appuyez sur **Enregistrer** et acceptez quand Home Assistant
vous demande s'il doit redémarrer l'application. **Ouvrir l'interface
utilisateur web** vous mène désormais au nouveau port, et l'agent reste associé.

## Le garder à jour

Deux choses se mettent à jour ici, et vous n'aurez presque jamais rien à faire :

- **L'agent**, ce qui parle avec vos imprimantes, se met à jour tout seul chaque
  fois que BolloPrint publie une nouvelle version.
- **L'application**, ce qui lance l'agent dans Home Assistant, se met à jour
  quand Home Assistant vous signale une nouvelle version de **BolloPrint
  Agent** : appuyez sur **Mettre à jour** dans sa fiche, ou activez **Mise à
  jour automatique** et n'y pensez plus.

Mettre à jour ne dissocie jamais l'agent. Son identité est conservée dans les
données de l'application, qui sont aussi incluses dans les sauvegardes de Home
Assistant.

## Le changer d'appareil ou le retirer

Si vous réinstallez l'application ou la mettez sur **un autre Home Assistant**,
associez-la à nouveau : ce sera un **nouvel agent**. Ajoutez vos imprimantes
avec lui et elles passeront avec leur numéro et tout leur historique. Ensuite,
supprimez l'ancien agent, qui se sera retrouvé sans imprimantes.

Pour le retirer complètement, supprimez d'abord l'agent dans BolloPrint (**⋮** →
**Supprimer** sur sa ligne). En quelques secondes, sa page propose à nouveau
**Associer à BolloPrint**. Désinstallez ensuite l'application dans Home
Assistant et, si vous n'en avez plus besoin, retirez le dépôt dans **Dépôts**.

Si vous désinstallez l'application sans supprimer l'agent avant, il reste dans
BolloPrint comme **Hors ligne** : supprimez-le depuis son menu **⋮**.

## Quelque chose ne va pas ?

Le premier réflexe, c'est l'onglet **Journal** de l'application dans Home
Assistant : il raconte ce que fait l'agent et, s'il s'arrête, pourquoi. Les
accrocs les plus fréquents :

- **L'application n'apparaît pas dans le magasin** : dans le magasin
  d'applications, **⋮** → **Rechercher des mises à jour**, puis rechargez la page.
- **Impossible de l'installer** : l'appareil est en 32 bits. L'application a
  besoin de 64 bits.
- **Il ne trouve aucune imprimante** : Home Assistant et les imprimantes ne sont
  pas sur le même réseau, ou la machine virtuelle utilise le NAT. Ajoutez-les
  par IP : elles fonctionnent pareil.
- **Votre atelier n'apparaît pas lors de l'association** : seul le propriétaire
  de l'atelier peut associer un agent.

Pour ajouter vos imprimantes marque par marque, suivez le
[tutoriel sur le réseau local](/blog/connect-printers-local-network-agent). Tout le reste, étape par étape, se trouve dans le guide
[**Agent sur Home Assistant**](/help/agente-en-home-assistant).

Profitez de vos imprimantes bien en vue, avec Home Assistant pour faire le pont.

![Bollo, la mascotte de BolloPrint, à côté du logo de Home Assistant](/blog/media/2026-11-03-homeassistant-agent/10-bollo.webp "60%")
