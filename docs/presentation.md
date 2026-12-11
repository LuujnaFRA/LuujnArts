# Présentation

[← Documentation](README.md)

## LuujnArts en quelques lignes

LuujnArts est un service professionnel d'optimisation **réseau, INPUT et événements HID**, conçu
pour les joueurs en ligne exigeants. Son objectif central : **stabiliser la connexion, réduire les
variances réseau** et offrir une expérience en jeu plus fluide, plus constante et plus fiable.

Ce n'est pas un « ping à 0 ms ». C'est une **réduction de la variance** :

- le jitter et les spikes ;
- les micro-irrégularités du chemin UDP ;
- la cohérence des entrées clavier, souris et manette ;
- l'orchestration processeur ↔ réseau ↔ HID.

Le tout **sans pilote tiers, sans forçage aveugle, avec restauration automatique**.

## Une logique adaptative

LuujnArts standardise le comportement réseau en limitant les irrégularités responsables des
micro-coupures et des performances inconstantes. Son architecture intègre un système de
modifications **adaptatives**, corrélé à un grand nombre de paramètres matériels et contextuels,
afin d'appliquer automatiquement, module par module, les réglages les plus pertinents pour votre
configuration, en Ethernet comme en Wi-Fi.

## Ce que LuujnArts n'est pas

| ❌ Ce n'est pas | ✅ C'est |
|---|---|
| Un « optimiseur Windows » générique | Un moteur d'optimisation de session pensé pour le compétitif |
| Un tweak de registre permanent | Des ajustements de session, restaurés à la fermeture |
| Un outil qui promet 0 ms | Une latence plus régulière et prévisible |
| Un logiciel qui casse Steam ou la pile réseau | Des ajustements ciblés et compatibles |
| Un assemblage de scripts | Une architecture propriétaire de bout en bout, un seul auteur |

## Une architecture de bout en bout

```mermaid
flowchart TB
    P["🖥️ Panel desktop<br/>connexion · BUFFER · diagnostic · paramètres"]
    E["⚙️ Moteur natif<br/>détection · scoring · application · hold"]
    L["🔐 Hub de licence<br/>contrôle serveur permanent"]
    W["🪟 Windows<br/>réseau · énergie · entrées"]
    P <--> E
    P <--> L
    E --> W
    E -. "restauration" .-> W
```

Panel desktop, moteur natif, hub de licence, diagnostic et BUFFER : une seule vision, un seul
auteur. Le logiciel a été développé à 100 % par son créateur, au fil de centaines d'heures de
travail sur la pipeline, la cartographie, le moteur adaptatif, le hold live, la sécurité de la
licence, la fluidité de l'interface et la stabilité.

## Sobriété

Tout le logiciel a été conçu pour consommer le moins possible de processeur, de mémoire et de GPU,
vérifié et ré-optimisé un très grand nombre de fois, sans jamais négliger la sécurité ni la
fiabilité.

## Pour aller plus loin

- [Fonctionnalités](fonctionnalites.md) : les sept piliers, en détail.
- [Fonctionnement](fonctionnement.md) : la chaîne de traitement et la matrice de capacités.
- [BUFFER](buffer.md) et [Moteur live](moteur-live.md) : le cœur du produit.
