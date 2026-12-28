# Pythoness: Design and Roadmap

Pythoness is a tarot app named after the prophetess of ancient Greece. It has one card, three card (You Now, The Lesson, Next Action), and relationship spreads, a short overview of each reading, a library of all the cards, and a journal of saved readings.

## Roadmap

`[x]` is done, `[ ]` is not done yet.

### Done before this document

- [x] Draw three cards, upright or reversed
- [x] Tap a card to read its meaning
- [x] One-sentence overview of the reading
- [x] Reset the spread

### 1. Journal (first called the memory log)

- [x] Save a reading
- [x] View past readings, newest first
- [x] Open a past reading to see its cards, meanings, and overview
- [x] Delete a saved reading
- [x] Open the Journal from a menu in the top right corner

### 2. Spreads

- [x] Open a Spreads page from the menu
- [x] One card spread
- [x] Three card spread as an option (selected when the app opens)
- [x] Six card relationship spread, in two columns of three (you on the left, them on the right): how each person sees the other, what each wants, and where each sees it going
- [x] Show in the Journal which spread each reading used

### 3. Library (first called the card index)

- [x] Browse all 78 cards, grouped by Major Arcana and suit
- [x] Search by name, number, suit, or meaning
- [x] Filter buttons for Major Arcana, Wands, Cups, Swords, and Pentacles, which combine with the search
- [x] A page for each card: upright, reversed, the picture, and its suit
- [x] Book icon for the Library and a pencil icon for the Journal

### 4. Welcome page

- [x] Name the app Pythoness
- [x] Welcome page as the first thing people see, with a large welcome and a smaller call to action
- [x] App name in the top left corner, which leads back to the welcome page
- [x] Library and Journal buttons on the welcome page
- [x] Sacred geometry on the welcome page in fine gold lines: a frame with fan corners, a lotus mandala, an all-seeing eye, and a serpent for Python of Delphi
- [x] App name in all caps
- [x] Remove the "Back to the cards" buttons, now that the menu and app name handle getting around

### 5. Card reveal

- [x] Face-down cards with a serpent design before a reading
- [x] "Reveal cards" button that turns the cards over one by one
- [x] "Draw again" turns the cards face down, then reveals new ones

### Ideas, not decided yet

- [ ] Add a personal note to a saved reading
- [ ] Download a backup of the Journal and load it on another device

## Design decisions

- **One HTML file.** Plain HTML, CSS, and JavaScript, plus the `images/` folder. No frameworks, build tools, or installs.
- **Readings are saved in the browser** (`localStorage`). There are no accounts and nothing is sent anywhere. The Journal stays on that one browser and device, and clearing the browser's site data erases it.
- **Saving is a choice.** A reading is kept only when someone taps "Save this reading".
- **One card overviews** use all three of that card's phrases, so the sentence reads the same way as a three card reading.
- **The relationship spread calls the person asking "you"** and the other person "they". It has its own overview wording, with one short theme per card, upright and reversed.
- **The Library uses the tarot API's text**, which comes from A. E. Waite's *The Pictorial Key to the Tarot*. The app's own short themes sit above it in plain language.
- **A saved reading never changes.** The Journal stores the reading's words, so later edits to the app's phrases don't rewrite old readings.
