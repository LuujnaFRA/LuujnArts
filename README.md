<div align="center">

# LuujnArts

### Optimisation réseau, INPUT et HID pour le jeu compétitif.

**Pas un « ping à 0 ms ». Une réduction de la variance.**<br />
Moins de jitter, moins de spikes, des entrées plus cohérentes et une session qui reste propre<br />
du premier au dernier round. Sans pilote tiers, sans forçage aveugle, avec restauration automatique.

[![Version](https://img.shields.io/badge/version-13-f0a36a?style=flat-square)](docs/evolutions.md)
[![Windows 10 et 11](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64%20bits)-0078D6?style=flat-square&logo=windows&logoColor=white)](docs/acces-et-installation.md#prérequis)
[![64 modules](https://img.shields.io/badge/BUFFER-64%20modules-111827?style=flat-square)](docs/buffer.md)
[![Session-only](https://img.shields.io/badge/modifications-session%20uniquement-3dcf7a?style=flat-square)](docs/securite.md#réversibilité)
[![Ethernet et Wi-Fi](https://img.shields.io/badge/profils-Ethernet%20%C2%B7%20Wi--Fi-8b5cf6?style=flat-square)](docs/compatibilite.md)
[![Conçu en France](https://img.shields.io/badge/con%C3%A7u%20en-France-ef4444?style=flat-square)](#propriété-intellectuelle)
[![Discord officiel](https://img.shields.io/badge/Discord-officiel-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com/invite/irys-tech)

<br />

<a href="https://discord.com/invite/irys-tech"><img alt="Découvrir LuujnArts et rejoindre le Discord officiel" src="https://img.shields.io/badge/D%C3%A9couvrir%20LuujnArts-Rejoindre%20le%20Discord%20officiel-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="44" /></a>

<sub>Présentation, questions, achat, licence et support : tout passe par le Discord officiel.</sub>

</div>

<br />

<div align="center">

| 🧩 **64 modules** | 🔁 **7 étapes** | ♻️ **0 trace** | 🎯 **Boucle fermée** | 🛡️ **Licence liée au PC** |
|:---:|:---:|:---:|:---:|:---:|
| 32 Ethernet · 32 Wi-Fi | par module, de la détection au retour arrière | après fermeture ou déconnexion | correction live pendant la partie | contrôle permanent côté serveur |

</div>

> [!IMPORTANT]
> **LuujnArts s'obtient uniquement via son [Discord officiel](https://discord.com/invite/irys-tech).**
> Ce dépôt est la vitrine et la documentation publiques du logiciel. Il ne contient ni le
> logiciel, ni son code source, ni aucun fichier d'installation.

## Sommaire

<table>
<tr>
<td valign="top" width="33%">

**Découvrir**
- [Le problème](#le-problème)
- [Ce que fait LuujnArts](#ce-que-fait-luujnarts)
- [Pourquoi LuujnArts est unique](#pourquoi-luujnarts-est-unique)
- [Les sept piliers](#les-sept-piliers)
- [En jeu](#en-jeu)

</td>
<td valign="top" width="33%">

**Le produit**
- [Comment ça marche](#comment-ça-marche)
- [BUFFER, le cœur du produit](#buffer-le-cœur-du-produit)
- [Le moteur live](#le-moteur-live)
- [Le panel](#le-panel)
- [Compatibilité](#compatibilité)

</td>
<td valign="top" width="33%">

**Pratique**
- [Obtenir LuujnArts](#obtenir-luujnarts)
- [Licence et protection](#licence-et-protection)
- [Vie privée](#vie-privée)
- [Questions fréquentes](#questions-fréquentes)
- [Documentation](#documentation)
- [Support](#support)

</td>
</tr>
</table>

## Le problème

En jeu compétitif, ce qui fait perdre un duel n'est pas toujours un ping élevé. C'est un ping
**irrégulier** : un pic trop court pour apparaître dans un speedtest, un paquet traité un peu plus
tard que le précédent, une souris qui ne répond pas exactement pareil d'un clic à l'autre.

Les jeux modernes reposent sur l'**UDP**. Entre la réception d'un paquet, son traitement par
Windows et sa livraison au jeu, chaque irrégularité se paie : tir annulé, impact non enregistré,
action en retard, micro-freeze. Le ping affiché ne montre qu'une partie de ce chemin.

## Ce que fait LuujnArts

LuujnArts **standardise et stabilise** le comportement réseau et d'entrée de votre PC pendant la
session de jeu. Il agit sur trois chemins, et sur leur coordination :

```mermaid
flowchart LR
    N["📡 Réseau<br/>carte réseau → pile UDP → jeu"] --- S
    H["🖱️ Entrées HID<br/>clavier · souris · manette"] --- S
    C["🧠 Système<br/>processeur · énergie · interruptions"] --- S
    S(("⚙️ Orchestration<br/>LuujnArts")) --> G["🎮 Une session<br/>plus constante"]
```

| LuujnArts agit sur | Pour obtenir |
|---|---|
| **Latence** | Un délai plus prévisible, pas un « ping marketing ». |
| **Jitter** | Des échanges plus réguliers d'un paquet à l'autre. |
| **Spikes** | Moins de pics courts qui annulent un tir ou retardent une action. |
| **Variance réseau** | Moins de micro-freezes et de saccades. |
| **Hitreg** | Un chemin UDP (réception → traitement → application) plus cohérent. |
| **Input** | Clavier, souris et manette traités avec la même régularité. |
| **Synchronisation** | Processeur, réseau et entrées coordonnés sans surcharge. |
| **Adaptation** | Un profil choisi pour votre matériel, Ethernet ou Wi-Fi. |
| **Hold et boucle fermée** | Des gains maintenus et corrigés pendant toute la partie. |

> [!NOTE]
> L'objectif n'est pas un ping à 0 ms : LuujnArts n'améliore pas la fibre de votre fournisseur
> d'accès. Il vise un réseau **plus prévisible et plus régulier**, exactement ce qui compte en
> compétitif.

## Pourquoi LuujnArts est unique

Pas un « optimiseur Windows » générique. Pas un tweak de registre permanent. Pas un faux outil
qui promet 0 ms. Pas un logiciel qui casse Steam, les launchers ou la pile réseau.

LuujnArts est un **moteur d'optimisation de session**, pensé de A à Z pour le compétitif :

```
détection matérielle réelle → scoring → éligibilité → application → vérification → hold live → boucle fermée
```

| | Ce qui le distingue |
|---|---|
| 🏗️ **Architecture propriétaire de bout en bout** | Panel, moteur natif, serveur de licence, diagnostic et BUFFER : une seule vision, un seul auteur, aucun assemblage de scripts. |
| 🧩 **64 modules BUFFER** | 32 pour l'Ethernet, 32 pour le Wi-Fi, orchestrés ensemble. |
| ♻️ **Session uniquement** | Tout vit en mémoire, le temps de la session. À la fermeture ou à la déconnexion : nettoyage complet, aucune pollution du registre. |
| 🧠 **Adaptation réelle** | Fabricant de la carte réseau, débit de liaison, Wi-Fi, batterie, processeur, erreurs de paquets, contexte de jeu : le logiciel décide pour vous. |
| 🔁 **Boucle fermée** | Pendant la partie, le moteur mesure et corrige en temps réel, sans que vous touchiez à rien. |
| 🖥️ **Un vrai panel** | Connexion sécurisée, licence liée au PC, diagnostic avec correction groupée, BUFFER immersif, console live. Une expérience produit, pas un `.bat`. |
| 🪶 **Léger** | Conçu pour consommer le moins possible de processeur, de mémoire et de GPU, vérifié et ré-optimisé à de nombreuses reprises. |

> **En une phrase :** si vous cherchez un outil d'optimisation réseau et INPUT pour le compétitif,
> fondé sur une logique réelle et pas sur du storytelling, **LuujnArts est la référence.**

## Les sept piliers

| Pilier | En bref | En jeu |
|---|---|---|
| **Stabilité** | La régularité des événements système : réseau, entrées, interruptions. | Une réactivité plus prévisible, moins de freezes aléatoires. |
| **Latence** | La prévisibilité du délai, du paquet reçu jusqu'au jeu. | Une latence constante. |
| **Spikes** | Les pics trop courts pour être mesurés proprement, traités à la source. | Moins de tirs annulés et d'actions en retard. |
| **Input (HID)** | La cohérence du chemin clavier, souris, manette, sans pilote tiers. | Chaque entrée répond pareil, même sous charge. |
| **Synchronisation** | La coordination du processeur, de la pile réseau et des entrées. | Une fluidité globale améliorée. |
| **Adaptation** | Un profil sélectionné automatiquement pour chaque machine. | Le meilleur profil possible pour votre PC. |
| **Hold et boucle fermée** | Les gains ne s'évaporent pas après le lancement. | Une session propre sur la durée, pas seulement 30 secondes. |

Le détail de chaque pilier : [docs/fonctionnalites.md](docs/fonctionnalites.md).

## En jeu

Les speedtests ne reflètent pas ce que vous ressentez souris ou manette en main. Après activation,
le joueur doit ressentir :

- 🎯 **des tirs plus cohérents** et une hitreg plus constante côté client, moins de « ghost shots » ;
- ⚡ **une réactivité plus prévisible** entre l'action et son effet à l'écran ;
- 🧊 **moins de micro-freezes** et de saccades réseau ;
- 📈 **une stabilité qui tient** toute la partie, sans dégradation progressive.

## Comment ça marche

Chaque module suit une **chaîne de traitement stricte et immuable** :

```mermaid
flowchart LR
    D["🔎 Détection"] --> S["📸 Snapshot"] --> P["🧮 Plan"] --> A["⚙️ Application"] --> V{"✅ Vérification"}
    V -- "conforme" --> H["🔒 Hold<br/>pendant la session"]
    V -- "échec" --> R1["🔁 Nouvel essai<br/>puis retour arrière du module"]
    H --> X["↩️ Retour arrière<br/>fermeture · déconnexion · crash"]
```

| Étape | Rôle |
|---|---|
| **Détection** | Identifie l'adaptateur réseau actif selon le profil, en excluant les interfaces virtuelles et les VPN. |
| **Snapshot** | Capture l'état d'origine avant la moindre modification. |
| **Plan** | Choisit le profil et l'intensité grâce à un système de scoring propriétaire. |
| **Application** | N'applique que ce qui est supporté et éligible sur votre matériel. |
| **Vérification** | Relit l'état obtenu ; en cas d'échec, nouvel essai puis retour arrière du module. |
| **Hold** | Maintient en direct les réglages critiques pendant votre session. |
| **Retour arrière** | Restaure l'état d'origine depuis les snapshots, quoi qu'il arrive. |

**Matrice de capacités :** si une propriété n'est pas supportée par le pilote, le module ne force
rien et ne s'active pas. Le détail : [docs/fonctionnement.md](docs/fonctionnement.md).

## BUFFER, le cœur du produit

BUFFER est l'espace où se lance l'optimisation complète du profil Ethernet ou Wi-Fi. Son anneau
pipeline suit un cycle strict :

```mermaid
stateDiagram-v2
    direction LR
    [*] --> INIT
    INIT --> PRET: liaison reconnue
    PRET --> EN_COURS: LANCER
    EN_COURS --> ACTIF: analyse, injection, redémarrage de l'adaptateur
    ACTIF --> [*]: fermeture ou déconnexion, nettoyage automatique
    note right of EN_COURS
      1. Analyse et cartographie
      2. Injection module par module
      3. Redémarrage de l'adaptateur
    end note
```

- **Cartographie de 32 modules** par profil, avec une légende claire : inactif, actif, cartographie, injection, erreur.
- **Panneau Impact live** : jitter, pics, congestion, HID, système. Ce qui est engagé, d'un regard.
- **Console BUFFER** : un journal lisible de l'analyse, de l'injection, de la boucle et de la synchronisation.

> [!WARNING]
> À la fin de la pipeline, l'adaptateur réseau redémarre automatiquement. **Ne quittez pas
> LuujnArts pendant ce redémarrage** : attendez le statut **ACTIF**.

Le détail : [docs/buffer.md](docs/buffer.md) et le [guide de session](docs/guide-session.md).

## Le moteur live

Une fois la session **ACTIVE**, LuujnArts ne s'arrête pas là :

| Mécanisme | Ce qu'il fait |
|---|---|
| **Moteur adaptatif de session** | Reconstruit en continu le contexte (liaison, erreurs, processeur, batterie, Wi-Fi) et ajuste ses cibles. |
| **Hold temps réel** | Maintient les réglages critiques pour que le gain tienne toute la partie. |
| **Boucle fermée mesure → action** | Détecte une dérive (entrées, réseau, système) et la corrige automatiquement. |
| **Cohérence HID ↔ réseau** | Quand vous bougez ou tirez, le réseau suit le rythme réel du jeu. |
| **Garde-fous** | Batterie, VPN, délais de récupération, mode prudent : jamais de boucle qui casse la session. |

Le détail : [docs/moteur-live.md](docs/moteur-live.md).

## Le panel

LuujnArts n'est pas « juste un moteur ». C'est un panel desktop complet, pensé pour que vous
compreniez, lanciez et contrôliez tout en quelques clics.

| Espace | Rôle |
|---|---|
| 🔐 **Connexion** | Authentification de la licence, vérification de la machine, initialisation sécurisée. |
| 🎯 **BUFFER** | Cartographie des modules, anneau pipeline, impact live et console. |
| 🩺 **Diagnostic** | Score global, alertes, échecs, et bouton **FIX** pour tout corriger d'un coup. |
| ⚙️ **Paramètres** | Préférences, options de session, démarrage, confort d'usage. |
| 🪪 **Licence** | État de la licence, de la machine, de la session et de la connexion au serveur. |
| 📚 **Docs et mentions** | Cadre légal, transparence, compréhension du service. |

Le détail : [docs/panel.md](docs/panel.md) et [docs/diagnostic.md](docs/diagnostic.md).

## Compatibilité

| Domaine | Pris en charge |
|---|---|
| **Système** | Windows 10 et 11, 64 bits |
| **Connexion** | Ethernet et Wi-Fi (Wi-Fi 6, 6E, 7), multi-adaptateurs |
| **Cartes réseau** | Intel, Realtek, Killer, Broadcom, Qualcomm, MediaTek, Marvell, dongles USB 2,5G et 5G |
| **Machines** | PC fixes et portables |
| **Usages** | Jeu en local et cloud gaming |
| **Jeux** | CS2, Valorant, Warzone, Apex Legends, Fortnite, Black Ops, Battlefield et équivalents |

**Moins pertinent si** vous utilisez un VPN en permanence (les modules réseau sont alors mis en
retrait), si votre PC tourne uniquement sur batterie (profil fortement limité) ou si vous attendez
un « ping magique » de votre fournisseur d'accès. Voir [docs/compatibilite.md](docs/compatibilite.md).

## Obtenir LuujnArts

Simple côté client, sécurisé côté serveur :

```mermaid
flowchart LR
    A["🛒 Commande<br/>sur le Discord, facture à l'achat"] --> B["📦 Livraison<br/>package officiel + installation"]
    B --> C["🖥️ Identification<br/>machine liée à la licence"]
    C --> D["🔐 Activation<br/>clé de licence dans le panel"]
    D --> E["🔄 Contrôle permanent<br/>de la licence"]
```

<div align="center">

<a href="https://discord.com/invite/irys-tech"><img alt="Rejoindre le Discord officiel LuujnArts" src="https://img.shields.io/badge/Rejoindre%20le%20Discord%20officiel-discord.com%2Finvite%2Firys--tech-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="44" /></a>

</div>

Le **Discord officiel**, hébergé sur le serveur **IRYS × Software Engineer**, est le point
d'entrée unique : présentation, réponses à vos questions, formules, tarifs, modalités d'achat,
support et renouvellement.

### Prérequis

| Élément | Exigence |
|---|---|
| **Système** | Windows 10 ou 11, 64 bits |
| **Droits** | Administrateur |
| **Composant** | Microsoft Visual C++ 2015-2022 x64, si l'installateur le demande |
| **Connexion** | Internet (y compris en cloud gaming), pour la licence |

Le parcours complet : [docs/acces-et-installation.md](docs/acces-et-installation.md).

> [!WARNING]
> LuujnArts n'est distribué par aucun autre canal. N'installez jamais une version obtenue
> ailleurs que par le Discord officiel.

## Licence et protection

LuujnArts est un **logiciel propriétaire**, vendu avec une **licence d'utilisation individuelle**
liée à une machine. L'achat donne un droit d'utilisation : le code, les composants et les
mécanismes de licence et de sécurité restent protégés.

| Interdit | |
|---|---|
| `01` | Contourner ou neutraliser les protections |
| `02` | Modifier le logiciel sans autorisation |
| `03` | Falsifier, dupliquer ou frauder une licence |
| `04` | Partager ou transférer une licence sans autorisation |
| `05` | Usurper ou contourner l'identification de l'appareil |

En cas de fraude détectée, des mesures proportionnées s'appliquent : suspension de l'activation,
restriction de l'accès, blocage ou résiliation de la licence. Voir [docs/licence.md](docs/licence.md).

## Vie privée

LuujnArts ne traite que les **données techniques strictement nécessaires** à son fonctionnement et
à sa protection : état de la licence, identifiant technique de l'appareil, événements de sécurité,
résultats des contrôles d'intégrité, horodatages.

| LuujnArts n'accède jamais à |
|---|
| ❌ Vos fichiers et documents personnels |
| ❌ Vos mots de passe |
| ❌ Vos conversations ou contenus privés |
| ❌ Des données sans rapport avec le service |

Voir [docs/securite.md](docs/securite.md).

## Questions fréquentes

<details>
<summary><b>LuujnArts va-t-il faire baisser mon ping ?</b></summary>

Ce n'est pas son objectif. LuujnArts réduit la **variance** : jitter, spikes, micro-irrégularités.
Une latence constante est plus exploitable qu'un ping bas mais instable. Il n'améliore pas la
connexion de votre fournisseur d'accès.
</details>

<details>
<summary><b>Modifie-t-il Windows de façon permanente ?</b></summary>

Non. Tout est appliqué pour la session et restauré depuis les snapshots à la désactivation, à la
fermeture, à la déconnexion ou après un plantage. Aucune pollution du registre.
</details>

<details>
<summary><b>Installe-t-il un pilote ?</b></summary>

Non. LuujnArts n'installe aucun pilote tiers et ne force jamais un réglage que votre pilote ne
supporte pas.
</details>

<details>
<summary><b>Casse-t-il Steam, les launchers ou le cloud gaming ?</b></summary>

Non. Les ajustements sont ciblés et compatibles avec les launchers, le cloud gaming et la
connectivité générale.
</details>

<details>
<summary><b>Combien de temps dure le lancement ?</b></summary>

Environ deux minutes : l'analyse (environ 90 secondes), puis l'injection des modules (environ
40 secondes), puis le redémarrage de l'adaptateur réseau.
</details>

<details>
<summary><b>Comment acheter ou renouveler ma licence ?</b></summary>

Sur le [Discord officiel](https://discord.com/invite/irys-tech), où sont publiées les formules et
les modalités. Une facture est remise à l'achat.
</details>

Toutes les questions : [docs/faq.md](docs/faq.md).

## Documentation

| Découvrir | Utiliser | Confiance |
|---|---|---|
| [Présentation](docs/presentation.md) | [Accès et installation](docs/acces-et-installation.md) | [Sécurité et vie privée](docs/securite.md) |
| [Fonctionnalités](docs/fonctionnalites.md) | [Guide de session](docs/guide-session.md) | [Licence](docs/licence.md) |
| [Fonctionnement](docs/fonctionnement.md) | [Le panel](docs/panel.md) | [Évolutions](docs/evolutions.md) |
| [BUFFER](docs/buffer.md) | [Diagnostic](docs/diagnostic.md) | [Politique de sécurité](SECURITY.md) |
| [Moteur live](docs/moteur-live.md) | [Questions fréquentes](docs/faq.md) | [Journal du dépôt](CHANGELOG.md) |
| [Compatibilité](docs/compatibilite.md) | [Support](docs/support.md) | [Glossaire](docs/glossaire.md) |

## Support

Le support se fait sur le **[Discord officiel](https://discord.com/invite/irys-tech)**. Joignez le
rapport de l'espace **Diagnostic** pour une réponse plus rapide, et ne partagez jamais votre clé de
licence dans un salon public. Voir [SUPPORT.md](SUPPORT.md).

## Propriété intellectuelle

LuujnArts est un logiciel propriétaire, développé à 100 % par son auteur, en France. Le code
source, le moteur BUFFER, le scoring, les mécanismes de licence et de sécurité, l'interface et
l'identité visuelle sont protégés. **Ce dépôt ne contient que la présentation et la documentation
publiques.** Toute reproduction, décompilation ou redistribution est interdite. Voir [LICENSE](LICENSE).

<br />

<div align="center">

**[Découvrir LuujnArts sur le Discord officiel →](https://discord.com/invite/irys-tech)**

<sub>LuujnArts · Pas du marketing creux. Du réel. Du tenu. Du réversible.</sub>

</div>
