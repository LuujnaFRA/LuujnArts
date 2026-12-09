# Fonctionnalités

[← Documentation](README.md)

- [Optimisation BUFFER](#optimisation-buffer)
- [Profils Ethernet et Wi-Fi](#profils-ethernet-et-wi-fi)
- [Compatibilité jeux](#compatibilité-jeux)
- [Diagnostic](#diagnostic)
- [Licence et session](#licence-et-session)
- [Paramètres](#paramètres)

## Optimisation BUFFER

L'espace **Optimisation** est le cœur de LuujnArts. Le moteur BUFFER y présente un pipeline de
**32 modules** adapté à votre connexion.

- **Tout activer / tout désactiver** en un clic, ou piloter chaque module séparément.
- Chaque module indique **l'effet qu'il vise** et son **gain attendu** (élevé, moyen, faible).
- Une **console en direct** retrace chaque action appliquée ou annulée.
- Les droits administrateur sont vérifiés avant toute activation.

| Effet visé | Ce que cela signifie en jeu |
|---|---|
| **Gigue** | Une latence qui varie moins d'un paquet à l'autre. |
| **Pics** | Moins de pointes de latence brèves et imprévisibles. |
| **Congestion** | Un trafic réseau mieux réparti quand la connexion est chargée. |
| **Périphériques** | Clavier, souris et manette traités de façon plus constante. |
| **Système** | Un processeur et une gestion d'énergie plus stables pendant la partie. |

## Profils Ethernet et Wi-Fi

LuujnArts détecte automatiquement votre type de connexion et charge le profil correspondant :

- **Profil Ethernet** : réglages de la carte réseau filaire orientés régularité (économies
  d'énergie de la carte, modération des interruptions, répartition de la charge réseau).
- **Profil Wi-Fi** : réglages adaptés aux contraintes du sans-fil (économies d'énergie de la
  carte, itinérance, protection des entrées pendant les pics réseau).
- **Modules communs** : précision de la souris, mise en veille USB, résolution du minuteur,
  plan d'alimentation, états du processeur, priorité du jeu, qualité de service réseau, et d'autres.

Le détail exact des réglages relève du savoir-faire propriétaire de LuujnArts et n'est pas publié.

## Compatibilité jeux

LuujnArts reconnaît les grands jeux compétitifs, parmi lesquels :

> Valorant · Counter-Strike 2 · Fortnite · Apex Legends · Call of Duty · Rainbow Six Siege ·
> League of Legends · Overwatch 2 · PUBG · Battlefield 6 · Rust · Escape from Tarkov ·
> Rocket League · Destiny 2 · Minecraft

Quand un jeu reconnu est lancé, les modules qui ne lui conviennent pas sont **désactivés
automatiquement**. LuujnArts ne touche jamais aux fichiers des jeux.

## Diagnostic

L'espace **Diagnostic** dresse un bilan complet de la machine :

- **Installation** : intégrité de LuujnArts et de ses composants.
- **Matériel** : processeur, carte réseau, périphériques.
- **Réseau** : connexion active et son état.
- **Sécurité** et **session** : droits, licence, connexion au serveur.

Les points à surveiller sont signalés en alerte ou en échec. Le rapport s'**exporte en texte**,
prêt à être partagé avec le support. Le diagnostic peut s'exécuter automatiquement au démarrage.

## Licence et session

- Connexion par **clé de licence**, avec option de mémorisation chiffrée par Windows et de connexion automatique.
- **Fiche licence** toujours visible : formule, temps restant, état de la synchronisation avec le serveur.
- Bouton **Renouveler** qui mène au Discord officiel.

Voir [Licence](licence.md).

## Paramètres

| Réglage | Effet |
|---|---|
| Démarrage avec Windows | Avec un délai optionnel, pour laisser Windows finir de démarrer |
| Zone de notification | LuujnArts reste disponible en arrière-plan |
| Toujours au premier plan | La fenêtre reste visible au-dessus des autres |
| Démarrage réduit | LuujnArts s'ouvre directement dans la zone de notification |
| Animations réduites | Interface plus sobre, pour les machines modestes |
| Confirmations | Demander une confirmation avant les actions importantes |
| Oublier mes identifiants | Supprime la clé mémorisée sur ce PC |
