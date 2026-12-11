# Fonctionnement

[← Documentation](README.md)

Une présentation publique de la logique de LuujnArts. Le code source, le détail des réglages, le
scoring et les mécanismes de licence et de sécurité sont **propriétaires et ne sont pas publiés**.

## La pipeline en six temps

LuujnArts n'applique pas de réglages « génériques ». Chaque activation suit une pipeline
professionnelle :

1. une **détection matérielle** complète ;
2. un **scoring contextuel** ;
3. la sélection du **profil** et de l'**intensité** ;
4. l'**éligibilité** module par module ;
5. la chaîne **Détection → Snapshot → Application → Vérification** (avec nouvel essai ou retour arrière) ;
6. le **hold de session** et la **boucle fermée**.

```mermaid
flowchart TB
    subgraph A["Phase A · Contexte matériel"]
        A1["Adaptateur actif<br/>Ethernet ou Wi-Fi"] --> A2["Exclusion<br/>virtuel · VPN · inactif"] --> A3["Contexte<br/>processeur · liaison · pilote · énergie · Wi-Fi"]
    end
    subgraph B["Phase B · Scores"]
        B1["Score de contexte<br/>machine et liaison"]
        B2["Score de santé réseau"]
    end
    subgraph C["Phase C · Application"]
        C1["Profil et intensité"] --> C2["Éligibilité par module"] --> C3["Chaîne stricte<br/>par module"]
    end
    A --> B --> C --> D["Hold et boucle fermée"]
```

## Phase A · Détection et contexte matériel

Avant toute action, le moteur construit un **contexte matériel exhaustif** :

- il résout l'adaptateur cible : l'interface réseau active, Ethernet ou Wi-Fi ;
- il exclut automatiquement les interfaces virtuelles, les VPN et les adaptateurs non opérationnels ;
- il collecte notamment : cœurs du processeur, architecture, charge courante, débit réel de la
  liaison, fabricant de la carte réseau, type de bus (PCI ou USB, les dongles étant traités plus
  prudemment), fraîcheur du pilote, état énergétique (secteur ou batterie), signal et bande Wi-Fi
  (2,4, 5 ou 6 GHz), erreurs de paquets, et le contexte de jeu quand il est pertinent.

Ce contexte est mis en cache le temps d'un traitement, pour éviter les détections inutiles.

## Phase B · Scores de contexte et de santé réseau

Deux scores complémentaires, de 0 à 100, pilotent les décisions :

| Score | Ce qu'il évalue |
|---|---|
| **Score de contexte** | La capacité de la machine et de la liaison : processeur, débit, bus, fabricant, pilote, type de connexion, énergie. Une interface virtuelle ou un VPN ramène le score à 0. |
| **Score de santé réseau** | L'état réel de la connexion : adaptateur opérationnel, erreurs de paquets, signal Wi-Fi, débit, énergie. |

Ces scores déterminent le **niveau d'intervention** appliqué. Leurs pondérations et leurs seuils
sont propriétaires.

## Phase C · La chaîne stricte de chaque module

| Étape | Rôle |
|---|---|
| **Détection** | Résolution des adaptateurs cibles selon le profil, exclusion des interfaces virtuelles et des VPN. |
| **Snapshot** | Capture de l'état actuel avant toute modification. |
| **Plan** | Sélection du profil et de l'intensité par le scoring. |
| **Application** | Uniquement ce qui est supporté et éligible. |
| **Vérification** | Relecture des états attendus ; en cas d'échec, nouvel essai puis retour arrière du module. |
| **Hold** | Maintien live des réglages critiques pendant la session. |
| **Retour arrière** | À la désactivation, à la fermeture ou après un crash, restauration depuis les snapshots. |

## La matrice de capacités

Si une propriété ou une option n'est pas supportée par le pilote (absente ou non modifiable), le
module **ne s'active pas et ne force jamais** un réglage. La détection passe par les interfaces
officielles du système.

**Résultat :** chaque client reçoit des optimisations adaptées à sa configuration réelle, sans
approximation et sans réglage manuel obligatoire, avec une stabilité maximale sur les cartes Intel,
Realtek et Killer, les dongles USB 2,5G et 5G, le Wi-Fi 6, 6E et 7, les PC fixes, les portables et
les machines multi-adaptateurs.

## Architecture publique

| Élément | Rôle |
|---|---|
| Panel desktop | Application Windows moderne : connexion, BUFFER, diagnostic, paramètres |
| Moteur natif | Embarqué, aucun runtime à installer ; détection, application, hold et restauration |
| Hub de licence | Vérifie la licence et la session, en ligne et de façon chiffrée |
| Installateur | Programme d'installation Windows, vérifie les prérequis |
