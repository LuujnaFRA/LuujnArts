# Fonctionnalités

[← Documentation](README.md)

- [Ce sur quoi LuujnArts agit](#ce-sur-quoi-luujnarts-agit)
- [Les sept piliers](#les-sept-piliers)
- [Profils Ethernet et Wi-Fi](#profils-ethernet-et-wi-fi)
- [Compatibilité jeux](#compatibilité-jeux)
- [Les espaces du panel](#les-espaces-du-panel)

## Ce sur quoi LuujnArts agit

```
• Latence          → prévisibilité du délai (pas « ping marketing »)
• Jitter           → variations internes réduites, échanges plus réguliers
• Spikes           → pics courts qui impactent la hitreg et les actions
• Variance réseau  → stabilité, moins de micro-freezes
• Cohérence hitreg → chemin UDP : réception → traitement → application
• Fluidité INPUT   → souris et manette, cohérence temporelle
• Synchronisation  → processeur, réseau et entrées orchestrés ensemble
• Adaptation       → profil selon Ethernet / Wi-Fi, matériel et charge
• Compatibilité    → fixe, portable, multi-adaptateurs, cloud gaming
• Hold             → maintien des gains pendant toute la partie
• Boucle fermée    → correction automatique en temps réel
```

## Les sept piliers

### 1. Stabilité

**En bref :** la régularité temporelle des événements système (réseau, entrées, interruptions).

**Techniquement :** des variations naissent des changements d'état de la carte réseau et du GPU,
des transitions d'énergie, de l'ordonnanceur de Windows et d'interruptions irrégulières.
LuujnArts limite le superflu et stabilise le comportement UDP côté pile réseau.

**En jeu :** une réactivité plus prévisible, moins de freezes aléatoires.

### 2. Latence

**En bref :** la prévisibilité du délai.

**Techniquement :** le ping affiché ne reflète qu'une partie du chemin. Entre la réception, le
traitement système et la livraison à l'application, un jitter interne crée des délais invisibles.
LuujnArts agit sur des points précis de ce chemin.

**En jeu :** une latence constante et prévisible.

### 3. Spikes

**En bref :** la réduction des pics trop courts pour être mesurés proprement.

**Techniquement :** ces pics viennent des changements d'état, de l'arbitrage des ressources et des
priorités. Les modules ciblent leur source.

**En jeu :** moins d'annulations de tir et de retards d'action imprévisibles.

### 4. Input (HID)

**En bref :** la cohérence du clavier, de la souris et de la manette.

**Techniquement :** le chemin HID va du périphérique au noyau puis à l'application. LuujnArts
n'installe aucun pilote tiers et agit sur l'énergie et la cohérence entre entrées et réseau.

**En jeu :** chaque entrée répond de façon prévisible, même sous charge.

### 5. Synchronisation

**En bref :** la coordination du processeur, de la pile réseau et des événements d'entrée.

**En jeu :** une fluidité globale améliorée.

### 6. Adaptation

**En bref :** un profil sélectionné automatiquement selon la machine.

**Techniquement :** à chaque activation, LuujnArts tient compte notamment du type de liaison, du
fabricant de la carte réseau, du débit, de la batterie, du signal et de la bande Wi-Fi, de
l'ancienneté du pilote, des erreurs de paquets et de la charge du processeur. Seuls les modules
supportés et éligibles s'appliquent.

**En jeu :** chaque machine reçoit le meilleur profil possible pour elle.

### 7. Hold et boucle fermée

**En bref :** les gains ne s'évaporent pas après le clic sur **LANCER**.

**Techniquement :** un hold live maintient les réglages critiques, et une boucle mesure → action
corrige les dérives avec des délais de récupération et des garde-fous. Voir
[Moteur live](moteur-live.md).

**En jeu :** la session reste propre sur la durée, pas seulement les 30 premières secondes.

## Profils Ethernet et Wi-Fi

LuujnArts détecte automatiquement votre type de connexion et charge le profil correspondant :
**32 modules Ethernet** ou **32 modules Wi-Fi**, soit **64 modules** au total. Le profil peut aussi
être choisi manuellement dans BUFFER.

Le détail exact des réglages relève du savoir-faire propriétaire de LuujnArts et n'est pas publié.

## Compatibilité jeux

LuujnArts est pensé pour les FPS et les jeux en ligne compétitifs, parmi lesquels :

> Counter-Strike 2 · Valorant · Call of Duty: Warzone · Black Ops · Apex Legends · Fortnite ·
> Battlefield · Rainbow Six Siege · Overwatch 2 · PUBG · League of Legends · Rocket League

Quand un jeu reconnu est lancé, les modules qui ne lui conviennent pas sont désactivés
automatiquement. LuujnArts ne touche jamais aux fichiers des jeux. Voir [Compatibilité](compatibilite.md).

## Les espaces du panel

| Espace | Détail |
|---|---|
| Connexion | [Le panel](panel.md#connexion) |
| BUFFER | [BUFFER](buffer.md) |
| Diagnostic | [Diagnostic](diagnostic.md) |
| Paramètres | [Le panel](panel.md#paramètres) |
| Licence | [Licence](licence.md) |
