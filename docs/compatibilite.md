# Compatibilité

[← Documentation](README.md)

## Système

| Élément | Exigence |
|---|---|
| Windows | 10 ou 11, 64 bits |
| Droits | Administrateur |
| Composant | Microsoft Visual C++ 2015-2022 x64, si l'installateur le demande |
| Connexion | Internet, y compris en cloud gaming |

## Matériel réseau

LuujnArts a été conçu et affiné pour les cas réels, en évitant les réglages instables :

| Catégorie | Pris en charge |
|---|---|
| Fabricants | Intel, Realtek, Killer, Broadcom, Qualcomm, MediaTek, Marvell |
| Ethernet | Cartes intégrées et cartes PCI, dongles USB 2,5G et 5G (traités avec plus de prudence) |
| Wi-Fi | Wi-Fi 6, 6E et 7, bandes 2,4, 5 et 6 GHz |
| Machines | PC fixes, portables, configurations multi-adaptateurs |

Si une option n'est pas supportée par votre pilote, le module concerné ne s'active pas : LuujnArts
ne force jamais un réglage. Voir [la matrice de capacités](fonctionnement.md#la-matrice-de-capacités).

## Jeux

| Genre | Exemples |
|---|---|
| FPS tactiques | Counter-Strike 2, Valorant, Rainbow Six Siege |
| Battle royale | Call of Duty: Warzone, Apex Legends, Fortnite, PUBG |
| FPS d'action | Black Ops, Battlefield, Overwatch 2 |
| Autres compétitifs | League of Legends, Rocket League et équivalents |

LuujnArts ne touche jamais aux fichiers des jeux, ne casse ni Steam ni les launchers, et reste
compatible avec le cloud gaming.

## Pour qui

- ✅ Les joueurs compétitifs.
- ✅ Les joueurs sensibles au jitter, aux spikes, à la latence et à la hitreg.
- ✅ Ceux qui veulent du réel, pas du marketing creux.
- ✅ Ceux qui veulent un panel professionnel et une vraie logique moteur.

## Moins pertinent si

| Situation | Pourquoi |
|---|---|
| VPN forcé en permanence | Les modules réseau sont mis en retrait par sécurité. |
| Machine uniquement sur batterie | Le profil est fortement limité pour préserver l'autonomie et la stabilité. |
| Attente d'un « ping magique » | LuujnArts n'améliore pas la connexion de votre fournisseur d'accès. |
