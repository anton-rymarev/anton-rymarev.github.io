# Anton Rymarev: portfolio

My one-page portfolio: **[anton-rymarev.github.io](https://anton-rymarev.github.io)**

![The first screen: the words "I train staff to use AI at work, and I build learning tools myself" above the Abu Dhabi skyline](preview.png)

It shows the staff training I run and the learning tools I build. Most sections have a small demo that works in the browser.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The portfolio page, with its CSS and JavaScript inside |
| `teaching/index.html` | A page about teaching and teacher training |
| `trainer.html` | The vocabulary trainer, shown in a frame on the page |
| `fonts/` | Outfit and Inter, two open fonts, with their licences |
| `me.jpg`, `folio.jpg`, `datum.jpg` | My photo and two app windows with sample data |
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
