# Fonctionnement

[← Documentation](README.md)

Une présentation publique de la façon dont LuujnArts agit. Le code source, le détail des
réglages et les mécanismes de licence et de sécurité sont propriétaires.

## Vue d'ensemble

```mermaid
flowchart LR
    U["Vous"] --> I["Interface LuujnArts"]
    I --> E["Moteur BUFFER<br/>analyse puis applique"]
    E --> W["Windows<br/>réseau · énergie · entrées"]
    I <--> L["Serveur de licence<br/>vérification en ligne"]
    E -. "fermeture, déconnexion, incident" .-> R["Restauration<br/>de l'état d'origine"]
```

## 1. Analyser

À chaque activation, BUFFER examine la machine plutôt que d'appliquer une recette universelle :
type de connexion (Ethernet ou Wi-Fi), carte réseau, état énergétique, charge du système et
contexte d'utilisation, dont le jeu en cours.

## 2. Appliquer

BUFFER sélectionne le profil le plus cohérent pour cette machine, puis applique les modules
demandés. Il agit sur trois chemins :

| Chemin | Objectif |
|---|---|
| Réseau | Un traitement des paquets UDP plus régulier, de la carte réseau jusqu'au jeu. |
| Entrées | Une chaîne clavier, souris, manette plus constante, sans modifier les pilotes. |
| Système | Moins de transitions d'énergie et d'arbitrages imprévisibles pendant la partie. |

## 3. Restaurer

Les modifications sont **temporaires**. LuujnArts mémorise l'état d'origine et le rétablit :

- à la fermeture normale ;
- à la déconnexion ;
- automatiquement après un plantage ou un incident.

## Architecture publique

| Élément | Rôle |
|---|---|
| Interface | Application Windows moderne (Electron, React) |
| Moteur BUFFER | Moteur natif .NET 8, embarqué : aucun runtime .NET à installer |
| Serveur de licence | Vérifie la licence et la session, en ligne et de façon chiffrée |
| Installateur | Programme d'installation Windows, vérifie les prérequis |
