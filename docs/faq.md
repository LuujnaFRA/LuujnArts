# Questions fréquentes

[← Documentation](README.md)

- [Le logiciel](#le-logiciel)
- [Utilisation](#utilisation)
- [Sécurité et vie privée](#sécurité-et-vie-privée)
- [Licence et achat](#licence-et-achat)

## Le logiciel

### Qu'est-ce que LuujnArts ?
Un service d'optimisation réseau, INPUT et HID pour Windows, pensé pour le jeu compétitif. Il
réduit la variance (jitter, spikes, irrégularités) et coordonne processeur, réseau et entrées.

### Va-t-il baisser mon ping ?
Ce n'est pas l'objectif. LuujnArts vise une latence plus **régulière** et moins de **pics**. Il
n'améliore pas la connexion de votre fournisseur d'accès.

### En quoi est-il différent des « optimiseurs » gratuits ?
Il n'applique pas une recette universelle et ne modifie rien de façon permanente. Il détecte votre
matériel, calcule un score, n'applique que ce qui est supporté, vérifie le résultat, maintient les
réglages pendant la partie et restaure tout à la fin. Voir [Fonctionnement](fonctionnement.md).

### Fonctionne-t-il en Wi-Fi ?
Oui. LuujnArts a un profil Wi-Fi dédié de 32 modules, adapté au Wi-Fi 6, 6E et 7.

### Est-il compatible avec mes jeux ?
Oui pour les jeux en ligne compétitifs. Voir [Compatibilité](compatibilite.md).

### Consomme-t-il beaucoup de ressources ?
Non. Il a été conçu et ré-optimisé pour consommer le moins possible de processeur, de mémoire et
de GPU.

## Utilisation

### Combien de temps prend le lancement ?
Environ deux minutes : environ 90 secondes d'analyse, environ 40 secondes d'injection, puis le
redémarrage de l'adaptateur réseau.

### Pourquoi ma connexion coupe-t-elle à la fin ?
La fin de pipeline redémarre l'adaptateur réseau pour appliquer les réglages. Attendez le statut
**ACTIF** avant de jouer, et ne quittez pas pendant ce redémarrage.

### Les indicateurs sont verts mais le statut n'est pas ACTIF, est-ce normal ?
Oui. Pendant l'injection, des indicateurs passent au vert avant la fin réelle. Attendez **ACTIF**.

### Dois-je relancer l'optimisation pendant la partie ?
Non. Le hold et la boucle fermée maintiennent et corrigent les réglages automatiquement.

### Et avec un VPN ?
Les modules réseau sont mis en retrait quand un VPN est actif en permanence.

## Sécurité et vie privée

### Modifie-t-il Windows de façon permanente ?
Non. Tout est limité à la session et restauré à la fermeture, à la déconnexion, et après un
plantage.

### Pourquoi demande-t-il les droits administrateur ?
Pour accéder aux réglages de la carte réseau, de l'énergie et de la planification de Windows.

### Modifie-t-il mes pilotes ?
Non. LuujnArts n'installe aucun pilote tiers et ne force jamais un réglage non supporté.

### Quelles données sont collectées ?
Uniquement des données techniques nécessaires à la licence et à la sécurité. Jamais vos fichiers,
mots de passe ou conversations. Voir [Sécurité et vie privée](securite.md).

## Licence et achat

### Comment acheter LuujnArts ?
Sur le [Discord officiel](https://discord.com/invite/irys-tech), où sont publiées les formules,
les tarifs et les modalités d'achat. Une facture est remise à l'achat.

### Puis-je l'utiliser sur plusieurs PC ?
Une licence est liée à un PC. Pour changer de machine, contactez le support.

### Faut-il une connexion internet ?
Oui, la licence est contrôlée en ligne pendant l'utilisation.

### Puis-je télécharger LuujnArts sur GitHub ?
Non. Ce dépôt est une vitrine et une documentation. Le logiciel est fourni uniquement via le
Discord officiel, avec votre licence.
