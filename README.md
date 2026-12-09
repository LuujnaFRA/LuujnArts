<div align="center">

# LuujnArts

**Une latence stable. Une entrée prévisible. Un PC qui répond pareil à chaque action.**

LuujnArts est un logiciel Windows auto-adaptatif, réseau et périphériques d'entrée,<br />
pensé pour le joueur compétitif exigeant. Il ne promet pas des chiffres :<br />
il réduit ce qui rend une partie imprévisible.

[![Version](https://img.shields.io/badge/version-13-f0a36a?style=flat-square)](docs/evolutions.md)
[![Windows 10 et 11](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64%20bits)-0078D6?style=flat-square&logo=windows&logoColor=white)](docs/acces-et-installation.md#configuration-requise)
[![100 % réversible](https://img.shields.io/badge/modifications-100%20%25%20r%C3%A9versibles-3dcf7a?style=flat-square)](docs/securite.md#réversibilité)
[![Discord officiel](https://img.shields.io/badge/Discord-officiel-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com/invite/irys-tech)

<br />

<a href="https://discord.com/invite/irys-tech"><img alt="Découvrir LuujnArts et rejoindre le Discord officiel" src="https://img.shields.io/badge/D%C3%A9couvrir%20LuujnArts-Rejoindre%20le%20Discord%20officiel-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="44" /></a>

<sub>Présentation, questions, accès et achat : tout passe par le Discord officiel.</sub>

</div>

<br />

> [!IMPORTANT]
> **LuujnArts s'obtient uniquement via son [Discord officiel](https://discord.com/invite/irys-tech).**
> Ce dépôt est la vitrine et la documentation publiques du logiciel : il ne contient ni le
> logiciel, ni son code source, ni aucun fichier d'installation.

## Sommaire

- [Le problème](#le-problème)
- [Ce que fait LuujnArts](#ce-que-fait-luujnarts)
- [Pour qui](#pour-qui)
- [Les six piliers](#les-six-piliers)
- [Fonctionnalités](#fonctionnalités)
- [Comment ça marche](#comment-ça-marche)
- [L'expérience LuujnArts](#lexpérience-luujnarts)
- [Configuration requise](#configuration-requise)
- [Obtenir LuujnArts](#obtenir-luujnarts)
- [Questions fréquentes](#questions-fréquentes)
- [Support](#support)
- [Propriété intellectuelle](#propriété-intellectuelle)

## Le problème

En jeu compétitif, ce qui fait perdre un duel n'est pas toujours un ping élevé. C'est un ping
**irrégulier**, un pic de latence trop court pour apparaître dans les outils classiques, une
souris qui ne répond pas exactement pareil d'un clic à l'autre.

Ces variations naissent dans Windows lui-même : économies d'énergie des cartes réseau,
changements d'état du processeur, interruptions traitées de façon irrégulière, priorités qui
fluctuent entre le jeu, le réseau et les périphériques. Elles suffisent à **annuler un tir,
retarder une action ou casser la mémoire musculaire**.

## Ce que fait LuujnArts

LuujnArts agit sur la **régularité** du chemin qui relie le joueur, le système et le réseau :

- de la réception d'un paquet réseau à sa transmission vers le jeu ;
- de l'événement matériel du clavier, de la souris ou de la manette à son interprétation par le jeu ;
- de la coordination entre le processeur, la pile réseau et les entrées.

Son moteur, **BUFFER**, analyse la machine à chaque activation et applique le profil le plus
cohérent pour elle. Toutes ses actions sont **temporaires** : à la fermeture, Windows retrouve
exactement l'état d'avant.

> LuujnArts ne cherche pas à afficher un ping plus bas que la réalité. Il vise une latence
> **constante et prévisible**, plus exploitable qu'un ping bas mais instable.

## Pour qui

| Profil | Ce que LuujnArts apporte |
|---|---|
| 🎯 **Joueurs compétitifs** | FPS, battle royale, jeux de combat, MOBA : là où chaque milliseconde irrégulière se ressent. |
| 🖱️ **Joueurs exigeants sur l'input** | Ceux qui veulent qu'une même action produise toujours la même réponse. |
| 📶 **Ethernet comme Wi-Fi** | LuujnArts détecte le type de connexion et adapte son profil. |
| 🛡️ **Ceux qui refusent les tweaks risqués** | Aucune modification permanente, aucun pilote modifié, aucun matériel forcé. |

## Les six piliers

| Pilier | Ce que LuujnArts réduit |
|---|---|
| **Stabilité** | Micro-freezes, délais sporadiques, réponses incohérentes lors d'actions rapides. |
| **Latence** | Les oscillations internes du traitement des paquets UDP, pour une latence plus régulière. |
| **Spikes** | Les pics de latence trop courts pour les métriques classiques, mais assez longs pour perdre un duel. |
| **Input** | Les écarts de traitement entre deux entrées identiques, quelle que soit la charge système. |
| **Synchronisation** | La contention entre processeur, réseau et entrées lors des fortes charges. |
| **Adaptation** | Les réglages universels inadaptés : chaque machine reçoit le profil qui lui correspond. |

Et un septième, qui les garantit tous : la **réversibilité**. Rien ne survit à la fermeture
de LuujnArts.

## Fonctionnalités

<table>
<tr>
<td width="50%" valign="top">

**⚡ Optimisation BUFFER**<br />
Un pipeline de **32 modules par profil**, Ethernet ou Wi-Fi, classés par effet (gigue, pics,
congestion, périphériques, système) et par gain attendu. Tout activer en un clic, ou module par
module, avec une console en direct.

</td>
<td width="50%" valign="top">

**🎮 Compatibilité jeux**<br />
LuujnArts reconnaît les jeux compétitifs majeurs (Valorant, CS2, Fortnite, Apex Legends,
Call of Duty, Rainbow Six Siege, League of Legends, Overwatch 2 et d'autres) et désactive
automatiquement les modules qui ne leur conviennent pas.

</td>
</tr>
<tr>
<td valign="top">

**🩺 Diagnostic**<br />
Un bilan complet de l'installation, du matériel, du réseau, de la sécurité et de la session,
avec alertes et rapport exportable en texte. Peut s'exécuter automatiquement au démarrage.

</td>
<td valign="top">

**↩️ Réversibilité totale**<br />
Fermeture normale, déconnexion, plantage ou incident : le système est restauré exactement dans
son état d'avant l'activation.

</td>
</tr>
<tr>
<td valign="top">

**🧠 Auto-adaptation**<br />
À chaque activation : type de connexion, matériel réseau, état énergétique, charge système et
contexte d'utilisation sont analysés avant d'appliquer quoi que ce soit.

</td>
<td valign="top">

**⚙️ Confort d'utilisation**<br />
Démarrage avec Windows (avec délai optionnel), zone de notification, fenêtre toujours au
premier plan, démarrage réduit, animations réduites, connexion automatique sécurisée.

</td>
</tr>
</table>

Le détail de chaque fonctionnalité : [docs/fonctionnalites.md](docs/fonctionnalites.md).

## Comment ça marche

1. **Vous lancez LuujnArts** et vous vous connectez avec votre clé de licence.
2. **BUFFER analyse votre PC** : connexion Ethernet ou Wi-Fi, carte réseau, énergie, charge, jeu en cours.
3. **Vous activez l'optimisation**, en entier ou module par module. Chaque action s'affiche dans la console.
4. **Vous jouez.** Si un jeu reconnu n'est pas compatible avec un module, celui-ci est désactivé automatiquement.
5. **Vous fermez LuujnArts.** Toutes les modifications sont annulées et Windows retrouve son état initial.

Plus de détails dans [docs/fonctionnement.md](docs/fonctionnement.md).

## L'expérience LuujnArts

Une interface sombre et sobre, en français, organisée en cinq espaces :

| Espace | Rôle |
|---|---|
| **Optimisation** | Le cœur du logiciel : les modules BUFFER, leur état et la console en direct. |
| **Projet** | La philosophie de LuujnArts, expliquée pilier par pilier. |
| **Diagnostic** | Le bilan de santé de la machine et de l'installation, exportable. |
| **Paramètres** | Licence, fenêtre, démarrage, confirmations, confidentialité. |
| **Mentions légales** | Licence d'utilisation et conditions, consultables à tout moment. |

Une fiche licence, toujours visible, affiche votre formule, le temps restant et l'état de la
connexion au serveur. Voir [docs/experience-utilisateur.md](docs/experience-utilisateur.md).

<!-- Les captures d'écran seront ajoutées dans assets/screenshots/ et présentées ici. -->

## Configuration requise

| Élément | Exigence |
|---|---|
| **Système** | Windows 10 ou Windows 11, 64 bits |
| **Droits** | Administrateur (nécessaires pour agir sur le réseau et le système) |
| **Composant** | Microsoft Visual C++ 2015-2022 x64, vérifié par l'installateur |
| **Connexion** | Internet, pour la vérification de la licence |
| **Langue** | Français |

## Obtenir LuujnArts

<div align="center">

<a href="https://discord.com/invite/irys-tech"><img alt="Rejoindre le Discord officiel LuujnArts" src="https://img.shields.io/badge/Rejoindre%20le%20Discord%20officiel-discord.com%2Finvite%2Firys--tech-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="44" /></a>

</div>

Le **Discord officiel** est le point d'entrée unique de LuujnArts. Il est hébergé sur le serveur
**IRYS × Software Engineer**, la communauté rattachée à LuujnArts. Vous y trouvez :

- 🔎 **la présentation du logiciel** et ses actualités ;
- 💬 **des réponses à vos questions**, avant comme après l'achat ;
- 🔑 **les formules de licence, les tarifs et les modalités d'achat** ;
- 🛠️ **le support** et le renouvellement de votre licence.

Chaque licence est personnelle et liée à un PC, pour une durée selon la formule choisie ou à
vie. Le parcours complet est décrit dans [docs/acces-et-installation.md](docs/acces-et-installation.md)
et le modèle de licence dans [docs/licence.md](docs/licence.md).

> [!WARNING]
> LuujnArts n'est distribué par aucun autre canal. N'installez jamais une version obtenue
> ailleurs que par le Discord officiel.

## Questions fréquentes

<details>
<summary><b>LuujnArts modifie-t-il Windows de façon permanente ?</b></summary>

Non. Toutes les actions de BUFFER sont temporaires et annulées à la fermeture, à la
déconnexion, en cas de plantage ou d'incident.
</details>

<details>
<summary><b>Va-t-il faire baisser mon ping ?</b></summary>

Ce n'est pas son objectif. LuujnArts vise une latence plus régulière et moins de pics, ce qui
compte davantage en jeu compétitif qu'une valeur moyenne.
</details>

<details>
<summary><b>Est-ce compatible avec mes jeux ?</b></summary>

LuujnArts reconnaît les grands jeux compétitifs et désactive automatiquement les modules
incompatibles. LuujnArts ne touche jamais aux fichiers des jeux.
</details>

<details>
<summary><b>Pourquoi des droits administrateur ?</b></summary>

Les réglages de la carte réseau, de l'énergie et de la planification ne sont accessibles
qu'avec ces droits. Sans eux, les modules refusent de s'activer.
</details>

<details>
<summary><b>Comment acheter ou renouveler ma licence ?</b></summary>

Sur le [Discord officiel](https://discord.com/invite/irys-tech), où sont publiées les formules
et les modalités. Le bouton « Renouveler » du logiciel y mène directement.
</details>

Toutes les questions : [docs/faq.md](docs/faq.md).

## Support

Le support se fait sur le **[Discord officiel](https://discord.com/invite/irys-tech)**. Le
bouton **Support** du logiciel y mène directement. Pensez à joindre le rapport exporté depuis
l'espace **Diagnostic**. Voir [docs/support.md](docs/support.md).

## Propriété intellectuelle

LuujnArts est un logiciel propriétaire. Le code source, le moteur BUFFER, les mécanismes de
licence et de sécurité, l'interface et l'identité visuelle sont protégés. **Ce dépôt ne
contient que la présentation et la documentation publiques** du logiciel. Toute reproduction,
décompilation ou redistribution est interdite. Voir [LICENSE](LICENSE).

<br />

<div align="center">

**[Découvrir LuujnArts sur le Discord officiel →](https://discord.com/invite/irys-tech)**

<sub>LuujnArts · Stabilité · Latence · Input</sub>

</div>
