# Nachtpost

[Play Nachtpost](https://fragonstudios.com/downloads/nachtpost.html) · [Deutsch](https://fragonstudios.com/de/lab/nachtpost/) · [English](https://fragonstudios.com/en/lab/nachtpost/)

Draw a melody in the stars. A warm window stays lit by a mountain lake, a train crosses the valley and the sky turns green.

![A constellation above a mountain lake with a cabin on the shore](Silbersee.jpg)

## How to play

Download [index.html](index.html) and open it in a modern browser. It works offline. The controls are in German. There is no build step or external runtime dependency.

- Press Play or Space to listen. Time runs left to right. Higher stars play higher notes.
- Tap to place or remove a star. Drag to move it. Each of the 32 steps can hold one of eight pitches. The curved arrow undoes an edit.
- Tap the water for a low note. Use the arrows around the scene label to change landscapes.
- Tap the moon or press M to watch all three scenes with your melodies. Tap again or press Escape to return.
- Choose **Karte schreiben** to save the current scene and a message as a standalone HTML file. **Bild** exports PNG. **Klang** exports stereo WAV.

A saved postcard contains the message as readable text. Share it only with its intended recipient. Edits are in memory until you save them. Reloading resets the score.

## Inside the file

The landscape is drawn with Canvas 2D. Seeded terrain, trees and water reflections are cached, then animated. Web Audio synthesizes each note, the backing chords and the sound of the train. An OfflineAudioContext renders the WAV file.

Browsers with WebMCP support can register `set_nachtpost_melody`. This optional tool edits the visible score when playback is paused. It cannot access the card message, play audio, download a file or send anything. For example, try these arguments in a compatible browser agent.

```json
{"stars":[{"step":2,"pitch":1},{"step":8,"pitch":4},{"step":13,"pitch":6},{"step":21,"pitch":3},{"step":28,"pitch":1}]}
```

Use a unique integer step from 0 to 31 and a pitch from 0 to 7 for each star. One undo restores the previous score. The manual controls also work in browsers without WebMCP.

## Origin

Fragon Studios gave ChatGPT running in Codex ten to twenty minutes to make anything it wanted. The first version of Nachtpost came out of that experiment. We added the optional browser tool when preparing the public release.

Released by [Fragon Studios](https://fragonstudios.com/) under the [MIT License](LICENSE).
