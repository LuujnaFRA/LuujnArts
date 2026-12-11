# Guide de session

[← Documentation](README.md)

La session type, du lancement à la fermeture.

```mermaid
flowchart TB
    A["1. Lancer LuujnArts<br/>en administrateur"] --> B["2. Ouvrir BUFFER<br/>attendre la détection"]
    B --> C["3. Vérifier le profil<br/>Ethernet ou Wi-Fi"]
    C --> D["4. Survoler l'anneau<br/>LANCER quand PRÊT"]
    D --> E["5. Laisser EN COURS<br/>analyse puis injection"]
    E --> F["6. Attendre le redémarrage<br/>de l'adaptateur"]
    F --> G["7. Statut ACTIF"]
    G --> H["8. Jouer<br/>le hold et la boucle travaillent"]
    H --> I["9. Fermer ou se déconnecter<br/>nettoyage automatique"]
```

| Étape | À faire | À savoir |
|---|---|---|
| 1 | Lancer LuujnArts **en administrateur** | Sans ces droits, les modules refusent de s'activer. |
| 2 | Ouvrir **BUFFER** | Attendre l'initialisation de la console et la détection. |
| 3 | Vérifier le **profil** | Ethernet ou Wi-Fi ; il peut être forcé manuellement. |
| 4 | Survoler l'anneau, puis **LANCER** | Seulement quand l'anneau affiche **PRÊT**. |
| 5 | Laisser **EN COURS** aller au bout | Environ 90 secondes d'analyse, puis environ 40 secondes d'injection. |
| 6 | Attendre le **redémarrage de l'adaptateur** | ⚠️ Ne pas quitter pendant ce temps. |
| 7 | Statut **ACTIF** | L'optimisation est en place. |
| 8 | **Jouer** | Le hold et la boucle fermée travaillent seuls. |
| 9 | **Fermer** ou se déconnecter | Tout est restauré automatiquement. |

## Conseils

- Faites un premier passage par **Diagnostic** et utilisez **FIX** si des points sont signalés.
- Lancez la pipeline avant d'entrer en partie, pas en plein match : le redémarrage de l'adaptateur
  coupe brièvement la connexion.
- Pour tout annuler, il suffit de fermer LuujnArts.
