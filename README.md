# Word Cascade

**Catch the falling letters. Forge the words.**

Word Cascade is a small, complete, self-contained browser word game. It runs from a
single `index.html` file — no install, no network, no dependencies. Just open the
file in any browser and play.

## The twist

This is not a crossword, and it is not a guessing game. The letters come to you:
they rain down the board like a waterfall, and you must decide in seconds what to
catch, what to keep, and what to let fall. You build words from the letters you
catch, while the rain keeps getting faster. It is part reflex game, part word game
— quick eyes, quick vocabulary.

## How to play

1. **Catch letters.** Click a falling letter (or press its key) to catch it into
   your tray. The tray holds at most 7 letters.
2. **Forge a word.** Click tray letters (or press their keys) to build a word of
   3 to 7 letters, then press Enter or SUBMIT.
3. **Score.** Letter points plus a length bonus, multiplied by your combo. Chain
   valid words without a miss to raise the combo up to ×5.
4. **Watch the floor.** Any letter that hits the red floor costs one life.
   You have 3 lives.
5. **Level up.** Every 4 words the rain falls faster and more golden letters
   appear.

## Controls

- **Mouse / touch:** click falling letters to catch them, click tray letters to
  build the word, click a letter in the word to send it back to the tray.
- **Keyboard:** `A–Z` catches a falling letter or builds with a tray letter,
  `Enter` submits the word, `Backspace` undoes one letter, `Esc` clears the
  word, `Space` pauses.

## Scoring

- Letter values: 1 point — A E I O U L N S T R · 2 — D G · 3 — B C M P ·
  4 — F H V W Y · 5 — K · 8 — J X · 10 — Q Z (golden letters ★).
- Length bonus: 4 letters +3, 5 letters +6, 6 letters +10, 7 letters +15.
- Combo multiplier: ×1, ×2, ×3, ×4, ×5 for consecutive valid words.
- The word list holds 2,800+ common English words (3–7 letters).

## The wordplay at its heart

Every round is a small dilemma: grab the rare golden Z now, or save tray space
for the vowels you need? Cash in a safe 3-letter word, or risk waiting one more
second for the letters of a 7-letter word worth five times as much? The falling
letters force the choice on you — there is no perfect rack, only the rain you
are given and the words you can see in it.

## Run it

Open `index.html` in any modern browser. No server, no build step, no internet
needed. Your best score is saved on your own device.

## License

MIT — see `LICENSE`.
