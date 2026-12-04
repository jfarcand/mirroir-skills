---
version: 1
name: Vérifier l'écran À propos
app: Réglages
---

Navigate through Réglages to Général > Informations and verify device info

## Steps

1. Launch **Reglages**
2. Wait for "Général" to appear
3. Tap "Général"
4. Wait for "Informations" to appear
5. Tap "Informations"
6. Wait for "Nom du modèle" to appear
7. Screenshot: "about_screen_fr"

## Replay

```yaml
steps:
  - launch: "Reglages"
  - wait_for: "Général"
  - tap: "Général"
  - wait_for: "Informations"
  - tap: "Informations"
  - wait_for: "Nom du modèle"
  - screenshot: "about_screen_fr"
```
