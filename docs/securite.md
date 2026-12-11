# Sécurité, réversibilité et vie privée

[← Documentation](README.md)

Un optimiseur agit au cœur de Windows : il doit inspirer confiance. Voici ce que LuujnArts fait,
ce qu'il ne fait pas, et comment il protège votre système et vos données.

## Réversibilité

Toutes les actions du moteur sont **limitées à la session**. L'état d'origine est capturé avant
toute modification (snapshot), puis rétabli :

- à la désactivation ;
- à la fermeture normale de LuujnArts ;
- à la déconnexion ;
- automatiquement après un plantage.

Aucune pollution du registre, aucune trace durable après la fermeture.

## Ce que LuujnArts ne fait pas

- ❌ Il n'installe aucun pilote tiers.
- ❌ Il ne force jamais un réglage que votre pilote ne supporte pas.
- ❌ Il ne touche pas aux fichiers des jeux.
- ❌ Il ne casse ni Steam, ni les launchers, ni la pile réseau.
- ❌ Il ne promet pas de chiffres artificiels.

## Pourquoi des droits administrateur

Les réglages de la carte réseau, de l'énergie et de la planification de Windows ne sont
accessibles qu'avec ces droits. Sans eux, les modules refusent de s'activer.

## Protection et intégrité du logiciel

LuujnArts a été conçu avec une **exigence de sécurité élevée** : contrôle d'intégrité,
authentification de la licence, contrôles côté serveur et version officielle vérifiée à la
fabrication. Une version modifiée est détectée et refusée. Le détail de ces mécanismes n'est pas
publié.

## Données techniques traitées

Pour fonctionner et se protéger, LuujnArts traite uniquement des **données techniques
strictement nécessaires** :

| Catégorie | Donnée |
|---|---|
| `LICENCE` | Licence et état d'activation |
| `DEVICE` | Identifiant technique de l'appareil |
| `SECURITY` | Événements et alertes de sécurité |
| `INTEGRITY` | Résultats des contrôles d'intégrité |
| `TIME` | Horodatages techniques |

Ces données servent uniquement à l'activation, à la sécurisation et à la protection du logiciel,
conformément à la réglementation applicable. Les échanges avec le serveur sont chiffrés.

## Respect de la vie privée

LuujnArts n'a pas vocation à accéder ou à collecter :

- ❌ vos fichiers et documents personnels ;
- ❌ vos mots de passe ;
- ❌ vos conversations ou contenus privés ;
- ❌ des données sans rapport avec le service.

La clé mémorisée sur votre PC est chiffrée par Windows et peut être effacée depuis les
**Paramètres**.

## Bonnes pratiques

- Téléchargez LuujnArts uniquement via le lien officiel du [Discord](https://discord.com/invite/irys-tech).
- Ne partagez jamais votre clé de licence.

## Signaler une vulnérabilité

Voir [SECURITY.md](../SECURITY.md).
