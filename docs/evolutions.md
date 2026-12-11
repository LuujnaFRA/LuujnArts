# Évolutions

[← Documentation](README.md)

Les annonces de nouvelles versions sont publiées sur le
[Discord officiel](https://discord.com/invite/irys-tech).

```mermaid
timeline
    title LuujnArts
    Versions précédentes : Premières générations du moteur d'optimisation
    V12 : Refonte produit complète
        : BUFFER immersif, pipeline unifiée
        : Hold live et boucle fermée
        : Diagnostic avec FIX
    V13 : Version actuelle
        : 32 modules par profil, Ethernet ou Wi-Fi
        : Compatibilité jeux automatique
```

## Version 13 · version actuelle

- **Moteur BUFFER** : 32 modules par profil, Ethernet ou Wi-Fi, chacun classé par effet.
- **Réversibilité totale** : tout est limité à la session et restauré à la fermeture, à la
  déconnexion et après un incident.
- **Compatibilité jeux** : détection des grands jeux compétitifs et désactivation automatique des
  modules qui ne leur conviennent pas.
- **Licence** : fiche licence intégrée et renouvellement direct depuis le logiciel.

## Version 12 · la refonte

La V12 n'était pas une « petite mise à jour » : c'est une **refonte produit complète** de
l'expérience BUFFER, de la logique pipeline, du moteur live, du diagnostic, de la fluidité, de la
sécurité de la licence et de la lisibilité.

| Pilier | Ce qui a changé |
|---|---|
| **Pipeline unifiée** | Une seule chaîne stricte, de la détection au retour arrière. |
| **Cartographie vivante** | Un champ de modules lisible, avec légende et états en direct. |
| **Adaptation live** | Un contexte reconstruit en continu pendant la partie. |
| **Boucle fermée** | Mesure → action, avec délais de récupération et garde-fous. |
| **Redémarrage de l'adaptateur** | Automatique en fin de pipeline. |
| **Diagnostic FIX** | Corrections groupées en un clic. |
| **Note BUFFER** | Une note d'utilisation claire, toujours dans le panel. |

### BUFFER

- Un **anneau pipeline** au cycle strict : INIT → PRÊT → LANCER → EN COURS → ACTIF.
- Trois phases visibles : analyse et cartographie, injection, redémarrage de l'adaptateur.
- Un **panneau Impact live** et une **console** lisible.

### Moteur

- **Moteur adaptatif de session** et **hold temps réel**.
- **Boucle fermée mesure → action**, la nouveauté majeure.
- **Cohérence HID ↔ réseau** et qualité de service discrète.

### Diagnostic

- Score global et pastilles Réseau, Licence, Session, Système.
- Compteurs OK, alertes, échecs, et bouton **FIX** unique.

### Licence, sécurité et panel

- Licence liée à la machine, contrôles d'intégrité et de signature.
- Connexion avec vérification préalable renforcée, hub de licence durci côté serveur.
- Version officielle livrée avec un contrat de sécurité vérifié à la fabrication.

### Fluidité et qualité logicielle

- Moins de rendus inutiles dans BUFFER, animation allégée, progression lissée.
- Analyse statique, tests et vérification des types dans la fabrication officielle.
- Interfaces BUFFER, Diagnostic et Licence harmonisées.

> Aucun « miracle ping » de fournisseur d'accès. Beaucoup plus de constance, de hold et de
> propreté de session.
