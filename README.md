# MIDI Typewriter 🎹

Um yes you can type on a midi keyboard.

Plug a MIDI keyboard into your computer, open `index.html` in Chrome, Edge or Opera, and every key you play types a letter, number, punctuation mark or emoji into the text box.

## Features

- **Layouts:** Random shuffle (remembered, with a Reshuffle button), Alphabetical, Easy typer (space on middle C, common letters nearby), QWERTY piano, Emoji party, and Chaos mode (reshuffles after every key).
- **Special keys:** space, delete (backspace) and enter live on keys in every layout.
- **CAPS:** hold the sustain pedal or hit a key hard (velocity 112+) for capital letters.
- **Key map:** an on-screen 61-key piano (C2 to C7) shows what each key types and lights up as you play. Notes outside that range fold in by octave. You can click the keys too.
- **Sound:** a small built-in synth plays each note (toggle off if your keyboard makes its own sound).
- Falls back to a friendly message when Web MIDI isn't available.

## Deploy

It's one self-contained file with no build step. Drag the folder (or just `index.html`) onto [Netlify Drop](https://app.netlify.com/drop). Web MIDI needs https, which Netlify provides.
