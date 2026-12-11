# Accès et installation

[← Documentation](README.md)

Le service LuujnArts est conçu pour être **simple côté client** et **sécurisé côté serveur**.

## Le parcours

```mermaid
flowchart LR
    A["🛒 Commande"] --> B["📦 Livraison"] --> C["🖥️ Identification"] --> D["🔐 Activation"] --> E["🔄 Contrôle permanent"]
```

| Étape | Détail |
|---|---|
| 🛒 **Commande** | Sur le [Discord officiel](https://discord.com/invite/irys-tech), selon les modalités communiquées. Une facture est remise à l'achat. |
| 📦 **Livraison** | Le package client officiel et son installation. |
| 🖥️ **Identification** | La machine est liée à la licence. |
| 🔐 **Activation** | La clé de licence est saisie dans le panel, puis authentifiée par le serveur. |
| 🔄 **Contrôle permanent** | La licence et l'intégrité du logiciel sont vérifiées pendant l'utilisation. |

<a href="https://discord.com/invite/irys-tech"><img alt="Rejoindre le Discord officiel LuujnArts" src="https://img.shields.io/badge/Rejoindre%20le%20Discord%20officiel-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40" /></a>

Le Discord officiel est hébergé sur le serveur **IRYS × Software Engineer**, rattaché à LuujnArts.
Les formules de licence, leurs tarifs et les modalités d'achat à jour y sont publiés.

> [!WARNING]
> N'installez jamais LuujnArts depuis une autre source que le lien officiel communiqué sur le
> Discord. Ce dépôt GitHub ne distribue pas le logiciel.

## Prérequis

| Élément | Exigence |
|---|---|
| Système | Windows 10 ou Windows 11, 64 bits |
| Droits | Compte administrateur |
| Composant | Microsoft Visual C++ 2015-2022 x64, si l'installateur le demande |
| Moteur | Rien à installer : il est embarqué |
| Connexion | Internet ou cloud gaming, pour la licence |

## Installer

1. Lancez le programme d'installation officiel et acceptez la demande d'autorisation de Windows.
2. L'installateur vérifie les prérequis et vous indique s'il manque un composant.
3. Ouvrez LuujnArts depuis le raccourci créé.

## Première utilisation

1. **Entrez votre clé de licence.** Elle se lie à ce PC lors de la première connexion.
2. Activez la **connexion automatique** si vous le souhaitez : la clé est chiffrée par Windows sur ce PC.
3. Ouvrez **Diagnostic** pour un premier bilan, et utilisez **FIX** si besoin.
4. Suivez le [guide de session](guide-session.md) pour lancer votre première optimisation.
