# People-of-Leonida (PoL)

**People-of-Leonida (PoL)** est une plateforme communautaire dédiée à une version modifiée multijoueur. Elle n'a pas — et n'aura jamais — pour objectif de fournir une alternative gratuite à la version officielle du mode Solo ni à ses différents DLC.

Techniquement, PoL s'appuie sur un **portage PC Windows 11 natif par hooks AOT (Ahead-of-Time), avec 0 % d'émulation**, afin d'offrir une base propre, fluide et performante (Direct3D 12 natif, Mesh Shaders, Ray Tracing DXR 1.1 et DirectStorage 1.2).

---

## État du portage

### Validé & fonctionnel
- **Conversion hors-ligne (AOT) & socle Win64 natif** : réécriture CPU hors-ligne, compilation des shaders en DXIL SM 6.8, cuisson des archives de textures et streaming via **DirectStorage 1.2**.
- **Rendu Direct3D 12 natif & stabilité mémoire** : pipeline Graphics / Mesh Shaders complet sans draw ignoré, mémoire GPU/CPU unifiée, **0 erreur et 0 warning D3D12** sur runs longs stables (sans crash ni TDR).
- **Ray Tracing DXR 1.1 matériel** : **100 %** de géométries triangles temps réel actives.
- **Séquence d'ouverture & vidéos** : décodage/upload Bink2 fonctionnel, intro et écrans titres affichés proprement.
- **Fidélité visuelle 3D complète** : finalisation du dé-tuilage hors-ligne des dernières archives de textures (`.pcrpf`) et validation complète des matériaux, couleurs, éclairages et GI.

### En cours
- **Optimisation des performances** : montée en charge vers **60 FPS+ soutenus** sur PC.

### Prochaines étapes
- **Finition PC complète** : support fenêtrage / Ultrawide / HDR10 / VRR, upscalers (DLSS, FSR, XeSS), contrôles clavier/souris 1:1 & manettes (DualSense / XInput) et audio spatial.
- **Développement de la couche multijoueur communautaire PoL** une fois le client PC natif finalisé.
