# Le moteur live

[← Documentation](README.md)

Ce qui se passe « sous le capot » une fois la session **ACTIVE**. Le détail des mesures, des
seuils et des corrections est propriétaire ; cette page en décrit le principe.

## Moteur adaptatif de session

Pendant que vous jouez, LuujnArts reconstruit en continu un **contexte live** (liaison, erreurs,
processeur, batterie, Wi-Fi) et ajuste ses cibles, sans vous demander de cocher trente options.

## Hold temps réel

Certains modules ne s'appliquent pas une fois pour disparaître ensuite : ils sont **maintenus**
pour que le gain tienne toute la session.

## Boucle fermée mesure → action

La nouveauté majeure du moteur. LuujnArts surveille la session et **corrige automatiquement** :

```mermaid
flowchart LR
    M["📏 Mesure<br/>entrées · réseau · système"] --> D{"Dérive<br/>détectée ?"}
    D -- "non" --> M
    D -- "oui" --> G{"Garde-fous<br/>OK ?"}
    G -- "non" --> M
    G -- "oui" --> A["🛠️ Correction ciblée"] --> C["⏱️ Délai de récupération"] --> M
```

| Dérive surveillée | Réponse du moteur |
|---|---|
| Irrégularité des entrées souris | Recalage de la cohérence HID |
| Baisse de la fréquence de polling | Correction côté entrées |
| Perte de paquets à la carte réseau | Ajustement prudent des tampons |
| Navigateur qui sature la carte réseau pendant un jeu | Priorisation du trafic du jeu |
| Charge système élevée | Allègement de certains points de la pipeline |

## Garde-fous

Batterie, VPN, délais de récupération et mode prudent : la boucle ne s'emballe jamais et ne casse
jamais la session.

## Cohérence HID ↔ réseau

Quand vous bougez ou tirez, LuujnArts peut renforcer la cohérence entre vos entrées et le réseau,
pour coller au rythme réel du jeu plutôt qu'à un réglage figé.

## Réseau et qualité de service

Des optimisations ciblées sur le chemin réseau utile au jeu, discrètes, avec compatibilité et
prudence.

## Fin de session

Fermeture, déconnexion ou plantage : le moteur restaure l'état d'origine depuis les snapshots.
Rien ne survit à la session.
