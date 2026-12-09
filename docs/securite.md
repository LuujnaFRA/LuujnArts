# Sécurité et réversibilité

[← Documentation](README.md)

Un optimiseur agit au cœur de Windows : il doit inspirer confiance. Voici ce que LuujnArts fait,
ce qu'il ne fait pas, et comment il protège votre système.

## Réversibilité

Toutes les actions du moteur BUFFER sont **temporaires**. L'état d'origine est mémorisé avant
toute modification, puis rétabli :

- à la fermeture normale de LuujnArts ;
- à la déconnexion ;
- automatiquement après un plantage ou un incident.

## Ce que LuujnArts ne fait pas

- ❌ Il ne modifie pas les pilotes et ne force pas le matériel.
- ❌ Il ne touche pas aux fichiers des jeux.
- ❌ Il ne laisse pas de réglage permanent après sa fermeture.
- ❌ Il ne promet pas de chiffres artificiels.

## Pourquoi des droits administrateur

Les réglages de la carte réseau, de l'énergie et de la planification de Windows ne sont
accessibles qu'avec ces droits. Sans eux, les modules refusent de s'activer.

## Vos données

- La vérification de licence transmet la clé et un identifiant de la machine, nécessaires pour
  lier la licence à votre PC. Les échanges avec le serveur sont chiffrés.
- La clé mémorisée sur votre PC est chiffrée par Windows et peut être effacée depuis les
  Paramètres (**Oublier mes identifiants**).

## Intégrité

LuujnArts vérifie son intégrité. Une version modifiée est détectée et refusée. Ne téléchargez LuujnArts que via le lien officiel communiqué sur le
[Discord](https://discord.com/invite/irys-tech).

## Signaler une vulnérabilité

Voir [SECURITY.md](../SECURITY.md).
