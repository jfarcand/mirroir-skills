---
version: 1
name: Find My Left Place
app: Localiser, Messages
ios_min: "17.0"
locale: "fr_CA"
tags: ["workflow", "cross-app", "localiser", "find-my", "messages", "monitoring", "assistant"]
---

Tell someone when a person who shares their location with you in Localiser
(Find My) leaves a place. One run is one check: while the person's card still
shows ${PLACE}, the run ends and nothing is written. When it shows another
address, the skill writes a message to ${PHONE} with the new address and the
distance, and stops before sending: the user reads it and says yes first.

Watching is this skill run again on a timer, one check per run:

```
/loop 5m run the find-my-left-place skill
```

Stop the loop after the first alert.

Set the three variables before running it:

| Variable | Example | What it is |
|---|---|---|
| `PERSON` | `Marie Tremblay` | The name as Localiser lists it under Personnes |
| `PLACE` | `Rue Saint-Denis, Montréal` | The address line on the person's card, street and city |
| `PHONE` | `5145550123` | The number to text, typed in Messages' "À :" field |

What the screens do (measured on iOS fr_CA):
- Tapping a name in Personnes toggles its card. Collapsed, the row shows only
  the city ("Montréal QC • Maintenant"); expanded, it shows the street line and
  a "Contact" button. Expand the card before reading, and never tap the name
  when "Contact" is already visible.
- Give `PLACE` as the whole "street, city" line. The map behind the list prints
  street names in capitals, so a bare street name can still be on screen after
  the person has left.
- Find My's address can flicker between nearby streets while someone stands
  still, so a change is read twice before it counts.
- Messages reopens whatever was open last: a conversation (back chevron) or an
  unfinished "Nouvel iMessage" sheet (the X at its top right). Compose is the
  unlabelled icon at the bottom right of the list, beside "Rechercher"; the
  icon at the top right is the filter menu.
- OCR can read the iMessage field as "¡Message". Tap the field at the bottom,
  not text matching "iMessage", which also matches the "Nouvel iMessage" title.
- Accented letters depend on the iPhone's hardware keyboard layout: read the
  message back before sending ("bougé" typed with the wrong layout shows as
  "boug/").

> Note: --- Localiser: read the address ---
> Note: --- Messages: write the alert only when the address changed ---

## Steps

1. Launch **Localiser**
2. Wait for "Personnes" to appear
3. Tap "Personnes"
4. Wait for "${PERSON}" to appear
5. If "Contact" is not visible, tap "${PERSON}" to expand the card
6. Wait for "Contact" to appear
7. If "${PLACE}" is visible:
   1. Remember: ${PERSON} is still at ${PLACE}. End this run here; write nothing.
   2. Press Home
8. Otherwise:
   1. Remember: Read the address line and the distance on ${PERSON}'s card (e.g. 'Rue Rachel, Montréal' and '3 km'); call them {new_address} and {distance}. If the card shows 'Position introuvable' or no street, end this run and write nothing.
   2. Remember: Read the card again about 30 s later. If it shows ${PLACE} again, the address flickered: end this run and write nothing.
   3. Screenshot: "left_place"
   4. Press Home
   5. Launch **Messages**
   6. If "Rechercher" is not visible, leave the open screen: close a "Nouvel iMessage" sheet with the X at its top right, or press back from a conversation
   7. Wait for "Rechercher" to appear
   8. Tap the compose icon at the bottom right, beside "Rechercher"
   9. Wait for "Nouveau message" to appear
   10. Type "${PHONE}"
   11. Remember: Tap the suggestion that shows the number ${PHONE} below the "À :" field.
   12. Tap the message field at the bottom of the screen
   13. Type "${PERSON} a bougé: {new_address} ({distance})"
   14. Screenshot: "alert_ready"
   15. Remember: The message is written, not sent. Show it to the user and send it only after they say yes; never press Return without that yes. Once it is sent, stop the loop.
