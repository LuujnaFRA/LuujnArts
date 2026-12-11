# BUFFER

[← Documentation](README.md)

BUFFER est le **cœur de l'expérience LuujnArts** : l'espace où se lance l'optimisation complète du
profil Ethernet ou Wi-Fi, et où l'on voit, en direct, ce qui est engagé.

## L'anneau pipeline

Le bouton qui compte. Il suit un cycle strict :

```
INIT → PRÊT → [survol] LANCER → EN COURS → ACTIF (verrouillé)
```

| État | Signification |
|---|---|
| **INIT** | Initialisation de la console et détection de la liaison. |
| **PRÊT** | Liaison reconnue : vous pouvez lancer. |
| **LANCER** | Apparaît au survol de l'anneau. |
| **EN COURS** | Analyse (environ 90 secondes), puis injection des modules (environ 40 secondes). |
| **ACTIF** | Optimisation en place : anneau vert, lancement verrouillé. |

## Les phases d'EN COURS

```mermaid
flowchart LR
    A["1️⃣ Analyse<br/>cartographie de la liaison"] --> B["2️⃣ Injection<br/>module par module"] --> C["3️⃣ Fin de pipeline<br/>redémarrage de l'adaptateur"] --> D(["✅ ACTIF"])
```

1. **Analyse et cartographie.** Les modules passent en cartographie (bleu) : le logiciel profile la
   liaison en profondeur.
2. **Injection.** Les modules se déverrouillent un par un. Des indicateurs peuvent déjà être verts
   avant la fin réelle : ce n'est pas encore **ACTIF**.
3. **Fin de pipeline.** Une animation de fin, puis le **redémarrage automatique de l'adaptateur
   réseau**.

> [!WARNING]
> Ne quittez pas LuujnArts pendant le redémarrage de l'adaptateur. Attendez le statut **ACTIF**.

## La cartographie

- **Un champ de 32 modules** par profil, lu comme un ensemble, activé globalement par l'anneau.
- **Une légende claire** :

| Couleur | État |
|---|---|
| Neutre | Inactif |
| Vert | Actif |
| Bleu | Cartographie |
| Animé | Injection |
| Rouge | Erreur |

## L'impact live

Le panneau **Impact live** montre ce qui est engagé, catégorie par catégorie :

| Catégorie | Ce qu'elle couvre |
|---|---|
| **Jitter** | La régularité des échanges réseau. |
| **Pics** | Les spikes courts. |
| **Congestion** | La répartition du trafic quand la liaison est chargée. |
| **HID** | Clavier, souris, manette. |
| **Système** | Processeur, énergie, interruptions. |

## La console BUFFER

Un journal lisible de chaque étape : analyse, injection, boucle fermée, synchronisation. Tout ce
que fait le moteur est visible.

## La note d'utilisation

Toujours disponible dans le panel :

| Moment | À retenir |
|---|---|
| **Avant de lancer** | Vérifier le profil Ethernet ou Wi-Fi, lancer LuujnArts en administrateur. |
| **Lancer la pipeline** | LANCER quand l'anneau est PRÊT, puis suivre EN COURS et les indicateurs. |
| **Fin de pipeline** | Redémarrage de l'adaptateur, puis ACTIF. |
| **Après la session** | Nettoyage automatique. |

La session type, pas à pas : [Guide de session](guide-session.md).
