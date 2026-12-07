# Alphabet Meadow — Interactive 3D ABC Adventure

**Play Live in Browser:** https://shivvpokhariya-lgtm.github.io/alphabet-meadow/

A tactile, Montessori-inspired 3D alphabet learning game for children (`A–Z`), built with Three.js, Web Audio API, Web Speech API, and custom SVG illustrations.

## Features
- **Interactive 3D Toy Stage (`A–Z`)**: 26 custom Three.js 3D sculptures (Apple, Bus, Cat, Drum, Elephant, Fish, Guitar, House, Ice Cream, Jellyfish, Kite, Lion, Moon, Nest, Octopus, Penguin, Queen, Rocket, Sun, Train, Umbrella, Volcano, Whale, Xylophone, Yacht, Zebra) that kids can drag to spin and tap to bounce, with automatic SVG fallback.
- **5 Playful Game Modes**:
  - **Explore**: Tap wooden letter blocks or use keyboard keys (`A–Z`, arrows, `Space`) to hear phonics, facts, and marimba notes.
  - **Find Letter**: Audio + 3D visual quiz where kids find the starting letter for the shown toy.
  - **Spell It**: Complete the first missing letter of each toy's word.
  - **Mystery**: Guess the hidden 3D toy from its shadow silhouette and clue.
  - **Bubbles**: Pop floating iridescent soap bubbles matching the target letter.
- **ABC Sing-Along**: Plays the classic Alphabet Song on synthesized wooden xylophone notes while stepping across `A–Z`.
- **Sunny Meadow / Starry Bedtime Sky Toggle**: Switches between a warm sunlit playroom and a cozy night sky with twinkling stars and fireflies.
- **Sticker Album & Progress Saving**: Collect all 26 stickers with progress saved in `localStorage`.

## Run Locally
Open `index.html` directly in any modern browser, or serve the folder locally:
```bash
python3 -m http.server 8080
```
Then visit `http://localhost:8080`.
