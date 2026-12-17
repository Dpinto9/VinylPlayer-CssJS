# Vinyl Player

Music player for the browser that looks and behaves like a record player. Press play, the arm moves to the record, the needle crackles and the music starts.

![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-no%20framework-F7DF1E?logo=javascript&logoColor=black)

**[Try it live](https://dpinto9.github.io/VinylPlayer-CssJS/)**

![Record player with the arm on the record](docs/player.png)

## Features

- Spinning record and moving arm that follow play and pause.
- Needle sound at the start and a scratch when you skip.
- Skip 5 seconds back or forward.
- Loop of the last 10 seconds, for that part you want to hear again.
- Volume slider, time display and a title that scrolls when it doesn't fit.
- Playlist read from a JSON file.

## How it works

**No images.** The whole player is drawn with HTML and CSS. The grooves are the borders of round elements, the needle is a border shaped like a trapezoid, and the arm turns from its base with `transform-origin`.

**CSS moves, JavaScript decides.** Pressing play only adds a class to the record and to the arm, and the animations are in the stylesheet. The browser can run them on the graphics card, so they stay smooth while the audio loads.

**Three sounds, one state.** The music, the needle and the scratch are separate audio elements. A scratch pauses the music, plays, and then lets it continue.

**The loop checks the clock.** It remembers where the last 10 seconds began and returns there when the time is up, checking 20 times per second.

## Run it

The playlist is loaded with `fetch`, so the page needs a local server:

```bash
git clone https://github.com/Dpinto9/VinylPlayer-CssJS.git
cd VinylPlayer-CssJS
npx serve
```

### Use your own music

Edit `songs.json`. Each song needs these three fields:

```json
[
  {
    "song_name": "Song title",
    "artist": "Artist",
    "link": "https://example.com/song.mp3"
  }
]
```

Songs are played from their links. No music is stored in this repository.

## Project structure

```
├── index.html       Player
├── style.css        Drawing and animations
├── script.js        Playback, sounds, loop and playlist
├── songs.json       Playlist
└── Sounds/          Needle and scratch
```

## Next steps

- Continue to the next song at the end. Today each one repeats until you change it.
- Add keyboard controls and labels for screen readers.
