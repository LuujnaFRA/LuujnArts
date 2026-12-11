# Le panel

[← Documentation](README.md)

LuujnArts n'est pas « juste un moteur ». C'est un **panel desktop complet**, pensé pour que vous
compreniez, lanciez et contrôliez votre optimisation sans vous perdre, en quelques clics.

## Les espaces

```mermaid
flowchart LR
    L["🔐 Connexion"] --> B["🎯 BUFFER"]
    B <--> D["🩺 Diagnostic"]
    B <--> P["⚙️ Paramètres"]
    B <--> Li["🪪 Licence"]
    B <--> M["📚 Docs et mentions"]
```

### Connexion

Authentification de la licence, **vérification préalable de la machine**, identification de
l'appareil et initialisation sécurisée. La session est le point d'entrée de tout le service. La
clé peut être mémorisée sur le PC, chiffrée par Windows, avec connexion automatique en option.

### BUFFER

Le cœur du produit : cartographie des modules, anneau pipeline, impact live et console. C'est ici
que se lance l'optimisation complète. Voir [BUFFER](buffer.md).

### Diagnostic

Scan du système, du réseau, de la licence et de la session. Score global, alertes, échecs et
bouton **FIX**. Voir [Diagnostic](diagnostic.md).

### Paramètres

| Réglage | Effet |
|---|---|
| Démarrage avec Windows | Avec un délai optionnel, pour laisser Windows finir de démarrer |
| Zone de notification | LuujnArts reste disponible en arrière-plan |
| Toujours au premier plan | La fenêtre reste visible au-dessus des autres |
| Démarrage réduit | LuujnArts s'ouvre directement dans la zone de notification |
| Animations réduites | Une interface plus sobre, pour les machines modestes |
| Confirmations | Une confirmation avant les actions importantes ou avant de quitter |
| Diagnostic au démarrage | Un bilan automatique à chaque lancement |
| Oublier la clé | Supprime la clé mémorisée sur ce PC |

### Licence

L'état de la licence, de la machine, du panel et de la session, la formule, le temps restant et
la latence de la connexion au serveur. Voir [Licence](licence.md).

### Docs et mentions

Le cadre légal, la transparence et la compréhension du service, consultables à tout moment.

## Principes de conception

- **Tout est visible** : chaque action du moteur apparaît dans la console.
- **Un clic suffit** : la pipeline complète se lance depuis l'anneau.
- **Réversible par conception** : fermer LuujnArts suffit à tout annuler.
- **Fluide** : moins de rendus inutiles, une animation allégée quand de nombreux modules sont
  actifs, une progression lissée.
- **Interface en français.**
