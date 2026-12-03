---
version: 1
name: Create Note
app: Notes
ios_min: "17.0"
locale: "en_US"
tags: ["notes", "create", "assistant"]
---

Write a new note in iOS Notes. The first line becomes the title.

What the screens do (measured on iOS 26, English): Notes reopens the last note
it showed. The new-note button is the unlabelled icon at the bottom right, in
a note and in the list. A new note opens with the cursor in it. Notes saves as
you type, so the note exists as soon as text is typed; a note emptied before
going back is thrown away.

## Steps

1. Launch **Notes**
2. Tap the new-note icon at the bottom right
3. Type "${NOTE_TITLE}"
4. Press **Return**
5. Type "${NOTE_BODY:-}"
6. Screenshot: "note_written"
7. Press back
