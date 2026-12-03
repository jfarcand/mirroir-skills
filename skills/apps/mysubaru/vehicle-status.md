---
version: 1
name: Car Status
app: MySubaru
ios_min: "17.0"
locale: "fr_CA"
tags: ["mysubaru", "car", "read-only", "remember", "summarize", "assistant"]
---

Report the car's status from MySubaru: diagnostics, recalls, the service
interval and the remote-start settings. Nothing is started, locked or changed.

What the screens do (measured in MySubaru for iOS 26; the app showed French
labels on an English iPhone):
- The home screen shows "Statut du véhicule : Normal" with "Dernière mise à
  jour", the round "Démarrage rapide" button (it starts the engine: never tap
  it here), "Afficher les paramètres de démarrage", "Verrouillage",
  "Déverrouiller", "Localiser le véhicule" and "Klaxon et éclairages".
- Tapping the status line (its "Dernière mise à jour" text; "Statut du
  véhicule" alone also names a tab at the bottom) opens the status screen: "Diagnostics
  automobiles", "Rappels et campagnes de service", "Intervalle d'entretien
  courant" and "Mon concessionnaire".
- "Afficher les paramètres de démarrage" (OCR splits it over four lines:
  tap "Afficher les") opens "Paramètres actuels" (engine
  run time, temperature, airflow, seats, defrost). Leave it with back, not
  "OK".
- The vehicle number shown under the logo is private: never repeat it.

## Steps

1. Launch **MySubaru**
2. Wait for "Démarrage rapide" to appear
3. Tap "Dernière mise à jour"
4. Remember: Read the last update time, the diagnostics, the recalls and the service interval.
5. Press back
6. Tap "Afficher les"
7. Remember: Read the current remote-start settings: engine run time, temperature, airflow, seats, defrost.
8. Press back
9. Summarize: The car's status in a few lines: any warning or recall first, then the last update, the next service, and what a remote start would do (run time and temperature).
