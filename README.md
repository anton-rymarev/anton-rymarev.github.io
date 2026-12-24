# Anton Rymarev: portfolio

A one-page portfolio of learning tools and staff training. The vocabulary trainer at the top works, so you can try a round.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The portfolio page, with its CSS inside |
| `trainer.html` | The vocabulary trainer, shown in a frame on the page |
| `preview.png` | The picture that appears when someone shares the link |

## Run it on your computer

There is nothing to install or build. Start a local server in this folder:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## The trainer

- Four steps: recognise the phrase, fill the gap, build it from words, type it from memory.
- A missed card comes back after three turns and again at the end of the round.
- Missed words are saved only in your browser.
- The demo set has four business phrases with Russian meanings.

To use other words, edit `LESSON_DATA` in `trainer.html`.
