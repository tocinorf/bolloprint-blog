---
slug: install-bolloprint-agent-windows
title: "Windows : connectez toutes vos imprimantes 3D"
description: "Un PC d'atelier toujours allumé ? Installez l'agent, associez-le et connectez vos Bambu Lab, Prusa ou Klipper via votre réseau local, sans le cloud."
date: 2026-12-20
updated: 2026-12-20
tags: [tutoriels]
---

Presque tous les ateliers en ont un : le PC du coin qui fait tourner le
trancheur, imprime les étiquettes d'expédition et qui, en réalité, ne s'éteint
jamais. Ce PC, c'est tout ce dont l'**agent local** a besoin.

L'agent est le petit programme qui parle à vos imprimantes via votre propre
réseau et transmet à BolloPrint ce qu'il voit. Sous Windows, il s'installe comme
n'importe quel autre programme, reste en marche en arrière-plan sans déranger et
s'associe à votre atelier en un clic.

- **Aucun code ni clé à copier** : vous l'associez depuis sa page et confirmez dans BolloPrint.
- **Pas de Docker** : c'est un installateur Windows comme on en a toujours vu.
- **Vous ne touchez pas à la box** : pas de ports ouverts, pas d'IP fixe.
- **Il se met à jour tout seul** : quand une nouvelle version sort, il l'installe lui-même.

## Ce qu'il vous faut

- Un **PC sous Windows 10 ou 11 64 bits**, avec un processeur Intel ou AMD.
- Que ce PC soit **toujours allumé** et **sur le même réseau que vos imprimantes**.
  S'il se met en veille, BolloPrint ne voit plus vos imprimantes jusqu'à son retour.
- Pouvoir y **installer des programmes** : Windows vous demandera l'autorisation
  d'administrateur.
- Être le **propriétaire** de l'atelier dans BolloPrint : seul le propriétaire
  peut ajouter un agent.

Inutile de créer quoi que ce soit au préalable dans BolloPrint. L'agent rejoint
votre atelier quand vous l'associez.

## 1. Téléchargez l'installateur depuis BolloPrint

Dans BolloPrint, allez dans **Paramètres → Imprimantes**, ouvrez l'onglet **Agent
local** et appuyez sur **Nouvel agent**. Dans **Avec un paquet ou un
installateur**, choisissez **Windows** et appuyez sur **Télécharger pour Windows**.

![La carte Windows dans la fenêtre Nouvel agent de BolloPrint : le bouton Télécharger pour Windows et les trois étapes de Comment l'installer](/blog/media/2026-11-03-windows-agent/01-download.png "75%")

La carte vous résume en trois étapes ce qui vient ensuite. Il n'y a rien à créer
ni à remplir : l'agent apparaît tout seul dans cette liste dès que vous
l'associez.

Téléchargez-le toujours depuis cet endroit : c'est là que se trouve la bonne
version. Si le navigateur vous avertit que ce fichier n'est pas souvent
téléchargé, choisissez **Conserver**.

## 2. Passez l'avertissement de Windows

Notre installateur n'a pas encore de signature numérique ; Windows le traite donc
comme un programme inconnu. À l'ouverture, vous verrez un écran bleu : **Windows
a protégé votre ordinateur**. C'est normal :

1. Appuyez sur **Informations complémentaires**.

![L'avertissement SmartScreen de Windows, avec Informations complémentaires mis en évidence](/blog/media/2026-11-03-windows-agent/02a-smartscreen.png "60%")

2. Appuyez sur **Exécuter quand même**.

![Windows SmartScreen après Informations complémentaires, avec le bouton Exécuter quand même](/blog/media/2026-11-03-windows-agent/02-smartscreen.png "60%")

Windows demande ensuite si vous autorisez l'application à apporter des
modifications à votre appareil. Appuyez sur **Oui** : l'agent en a besoin pour
s'installer comme service et pour pouvoir trouver vos imprimantes sur le réseau.

:::warning « Exécuter quand même » n'apparaît pas ?
Alors votre PC a le **Contrôle intelligent des applications**
(*Smart App Control*) activé. Il bloque les programmes non signés et ne permet
pas de faire d'exception. Nous ne vous recommandons pas de le désactiver. Mettez
plutôt l'agent sur **un autre appareil toujours allumé du même réseau** (un NAS,
un Raspberry Pi, un autre PC) : vous les trouverez tous dans le
[tutoriel sur le réseau local](/blog/connect-printers-local-network-agent).
:::

## 3. Suivez l'assistant

Il est très court :

1. Choisissez la langue et laissez le dossier proposé.
2. Dans **Page de l'agent**, laissez le port sur **8257**. Vous n'aurez à le
   changer que si un autre programme du PC l'utilise déjà ; dans ce cas, essayez **8364**.
3. Appuyez sur **Installer**.

![L'étape de l'assistant pour la page de l'agent, avec le port sur 8257](/blog/media/2026-11-03-windows-agent/03-port.png "75%")

À la fin, laissez cochée la case **Ouvrir la page de l'agent pour
l'associer** et appuyez sur **Terminer**.

![La dernière étape de l'assistant, avec Ouvrir la page de l'agent pour l'associer cochée](/blog/media/2026-11-03-windows-agent/04-finish.png "75%")

À ce stade, l'agent fonctionne déjà comme service Windows : il démarre avec le
PC, continue de travailler même si personne n'a ouvert de session et dispose
d'une petite **icône BolloPrint** à côté de l'horloge.

## 4. Associez-le à votre atelier

La page de l'agent s'ouvre dans votre navigateur. Elle indique que l'agent
n'appartient encore à aucun atelier et affiche un **code** court. Notez-le bien et
appuyez sur **Associer à BolloPrint**.

![La page de l'agent, avec son code et le bouton Associer à BolloPrint](/blog/media/2026-11-03-windows-agent/05-agent-page.png "60%")

BolloPrint s'ouvre. Connectez-vous avec le compte du propriétaire si ce n'était
pas déjà fait. Si vous êtes propriétaire de plusieurs ateliers, il vous demande
**À quel atelier l'ajoutez-vous ?**

![Choisir l'atelier auquel ajouter l'agent](/blog/media/2026-11-03-windows-agent/06-choose-workshop.png "60%")

Vous voyez ensuite la confirmation : le nom de votre PC et un **code**. Vérifiez
que c'est le même code que sur la page de l'agent, donnez à l'agent un nom que
vous reconnaîtrez (mieux vaut l'endroit où il est, comme « Bureau », que
« Agent 1 ») et appuyez sur **Ajouter à l'atelier**.

![Confirmer dans BolloPrint : le PC, le code qui correspond et le nom de l'agent](/blog/media/2026-11-03-windows-agent/07-confirm.png "75%")

:::warning 🔐 Seulement si c'est vous qui avez appuyé
Ne confirmez que si vous venez d'appuyer sur **Associer à BolloPrint** sur
votre propre PC. Si quelqu'un vous a envoyé un lien pour « ajouter un agent »,
fermez-le.
:::

## 5. Vérifiez qu'il fonctionne

Vous arrivez dans **Paramètres → Imprimantes → Agent local**, avec votre nouvel
agent dans la liste, **En ligne**, avec le logo Windows. La page de l'agent, sur
votre PC, affiche maintenant **Associé à** et le nom de votre atelier.

![L'agent Windows En ligne dans BolloPrint, avec le logo Windows et sa version](/blog/media/2026-11-03-windows-agent/08-online.png "75%")

En quelques minutes, les imprimantes qu'il trouve sur votre réseau commencent à
apparaître dans **Imprimantes sur le réseau local** (appuyez sur **Chercher
maintenant** si vous venez d'en allumer une). Ajoutez celles que vous voulez : le
[tutoriel sur le réseau local](/blog/connect-printers-local-network-agent) vous
guide marque par marque.

## L'icône à côté de l'horloge

L'icône BolloPrint est votre raccourci vers l'agent. Un clic ouvre la page de
l'agent ; avec le clic droit, vous voyez si l'agent est en marche, et vous
pouvez le désinstaller ou masquer l'icône. Si vous ne la voyez pas à côté de
l'horloge, elle se trouve sous la petite flèche **^** des icônes cachées.

![Le menu de l'icône BolloPrint dans la barre des tâches de Windows](/blog/media/2026-11-03-windows-agent/09-tray.png "50%")

Masquer l'icône n'arrête rien : l'agent continue de fonctionner et l'icône
revient la prochaine fois que vous ouvrez une session. Vous avez aussi **Agent
BolloPrint** dans le menu Démarrer.

## Le garder à jour

Vous n'avez rien à faire. Quand une nouvelle version sort, l'agent la télécharge,
vérifie qu'elle vient bien de nous et redémarre avec elle. Vos imprimantes, leur
historique et l'association avec votre atelier restent tels quels.

Si un jour vous voulez le mettre à jour vous-même, téléchargez à nouveau
l'installateur au même endroit et ouvrez-le **par-dessus** celui que vous avez.
Il se souvient de votre dossier et de votre port : il suffit d'appuyer sur
**Suivant** jusqu'au bout, et c'est toujours le même agent dans le même atelier.
Inutile de le désinstaller avant ou de l'associer à nouveau.

## Le déplacer ou le retirer

Le réinstaller sur le **même PC** ne change rien : l'agent se souvient de qui il
est et revient associé.

Le passer sur **un autre PC** revient à mettre un nouvel agent : installez-le
là-bas, associez-le et ajoutez-lui vos imprimantes. Elles passent vers lui avec
tout leur historique. Ensuite, supprimez l'ancien agent dans BolloPrint (**⋮** →
**Supprimer** sur sa ligne) et désinstallez-le de l'ancien PC.

Pour le retirer de votre atelier, supprimez-le dans BolloPrint (**⋮** →
**Supprimer** sur sa ligne). L'agent s'en aperçoit en quelques secondes et sa
page propose à nouveau **Associer à BolloPrint** ; si vous l'associez de
nouveau, il entre comme un nouvel agent.

Pour le désinstaller, clic droit sur l'icône BolloPrint → **Désinstaller…**,
ou allez dans **Paramètres Windows → Applications → Applications installées**,
cherchez **BolloPrint Agent** et désinstallez-le depuis là. Le programme, le
service, l'icône et son autorisation dans le pare-feu sont supprimés. Si vous ne
comptez plus l'utiliser, supprimez-le aussi dans BolloPrint.

## Quelque chose ne va pas ?

- **La page de l'agent ne s'ouvre pas** : faites un clic droit sur l'icône
  BolloPrint. Si elle indique que l'agent ne répond pas, redémarrez le PC. Si
  cela ne règle rien, un autre programme utilise peut-être le port : relancez
  l'installateur et choisissez **8364**.
- **« Le lien a expiré ou a déjà été utilisé »** : la confirmation ne dure que
  quelques minutes. Appuyez à nouveau sur **Associer à BolloPrint**.
- **Votre atelier n'apparaît pas lors de l'association** : seul le propriétaire
  de l'atelier peut associer un agent.
- **Il ne trouve pas d'imprimantes** : le PC et les imprimantes ne sont pas sur
  le même réseau (un VPN, le réseau invité ou un wifi séparé l'en empêchent).
  Ajoutez-les par IP : elles fonctionnent pareil.
- **Il se déconnecte toutes les nuits** : le PC se met en veille. Dans
  **Paramètres Windows → Système → Alimentation**, réglez-le pour qu'il ne se
  mette jamais en veille lorsqu'il est branché.

Tout le reste, pas à pas, se trouve dans le guide
[**Agent sur Windows**](/help/agente-en-windows).

Profitez de vos imprimantes sous les yeux, avec le PC de l'atelier qui fait le pont.

![Bollo, la mascotte de BolloPrint, à côté du logo Windows](/blog/media/2026-11-03-windows-agent/10-bollo.webp "60%")
