# SOS 110 · In-class Assignment 1: Ecosystem Services of Grand Canyon National Park

A five-slide web deck for In-class Assignment 1 (Module 2).

**Live:** https://ryanpcornell.github.io/sos110-in-class-assignment-1/

1. Title
2. The assignment sheet
3. What to include
4. Example diagram
5. The Systems Builder: table, diagram and impact paragraph, then Save as PDF for Canvas

Everything is self-contained — no build step, no dependencies, no media folder.
The only external requests are Google Fonts.

## Running it in class
Open the live link. Press <kbd>→</kbd> / <kbd>space</kbd> or click to advance;
<kbd>M</kbd> or the ☰ button opens the slide menu.

Add `?host` to the URL for the instructor copy, which shows the in-class code.

## Built from
`_deck-builder/module2_assignment.py` + `_deck-builder/module2_set_builder.py`
(not in this repo — this is the built output).

    DECK_OUT=".../module-2-assignment-web/index.html" python3 module2_assignment.py

`firebase-config.js` holds the Firebase web config and the attendance endpoints.
Those values are not secrets — they ship in every web page that uses them, and
access is controlled by the Firestore security rules. No student data is written
to Firestore; attendance goes straight from the browser to a Google Form.
