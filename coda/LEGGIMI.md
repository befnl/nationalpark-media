# Coda di pubblicazione

Un file `.json` qui dentro = un contenuto che uscirà da solo alla sua ora.
Di solito non si scrive a mano: lo crea `social/publish.py coda …`.

```json
{
  "quando": "2026-12-20T18:30:00+01:00",
  "dove": ["ig", "fb"],
  "immagini": ["media/20261220-spa-1.jpg", "media/20261220-spa-2.jpg"],
  "didascalia": "testo del post"
}
```

- `quando`: ora italiana con il fuso (`+01:00` d'inverno, `+02:00` d'estate).
- `dove`: `ig`, `fb` per post e caroselli (fino a 10 immagini); `ig_story`, `fb_story` per una storia foto;
  `ig_story_video`, `fb_story_video` per una storia video; `ig_reel`, `fb_reel` per un reel (immagini = [video.mp4, copertina.jpg]).
- GitHub può far partire il controllo con qualche minuto di ritardo, a volte anche un'ora o più.
- Per annullare: sposta il file in `../annullati/` (nessuno la legge).
