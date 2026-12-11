# Diagnostic

[← Documentation](README.md)

L'espace **Diagnostic** scanne le système, le réseau, la licence et la session, puis présente un
bilan clair. Objectif : comprendre l'état de la machine vite, et le corriger proprement.

## Ce qu'il affiche

| Élément | Rôle |
|---|---|
| **Score global** | L'état de la machine, en un chiffre. |
| **Pastilles** | Réseau · Licence · Session · Système, chacune avec son propre état. |
| **Compteurs** | Points OK, alertes et échecs. |
| **Bouton FIX** | Les corrections groupées, en un clic, avec un rapport si besoin. |
| **Rapport texte** | Exportable, à joindre à une demande de support. |

```mermaid
flowchart LR
    S["🩺 Scan<br/>système · réseau · licence · session"] --> R["📊 Score global<br/>OK · alertes · échecs"]
    R -- "tout est vert" --> P(["Prêt à jouer"])
    R -- "points à corriger" --> F["🔧 FIX<br/>corrections groupées"] --> S
```

## Ce qui a changé

- Un seul bouton **FIX** pour corriger en masse, au lieu de boutons « Corriger » sur chaque ligne.
- Des cartes à la direction artistique de la licence : effet verre, liserés selon la gravité.
- Le diagnostic peut s'exécuter automatiquement au démarrage.

## Avec le support

Exportez le rapport depuis **Diagnostic** et joignez-le à votre message sur le
[Discord officiel](https://discord.com/invite/irys-tech). Voir [Support](support.md).
