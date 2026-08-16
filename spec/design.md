# Design Specification

## 1. Structure of `index.html`
The application will consist of a single `index.html` file adhering to standard HTML5 structure, divided into three main sections:
- **Styles (`<style>` in `<head>`)**: Contains all inline vanilla CSS for layout, typography, components, and animations.
- **Markup (`<body>`)**:
  - **Header**: Contains the application branding and a search input for filtering tracks.
  - **Library Grid**: A main container where individual track cards (with artwork, info, and like buttons) will be dynamically rendered.
  - **Player Bar**: A fixed footer anchored to the bottom of the screen containing:
    - Now Playing info (thumbnail, track name, artist).
    - Playback controls (Previous, Play/Pause, Next).
    - Seek control (progress bar slider) with current time and total duration.
    - Volume control slider.
  - **Audio Element**: A hidden `<audio>` tag used to handle the actual media playback.
- **Logic (`<script>` before closing `</body>`)**: Contains all vanilla JS, including the track data array, state variables, DOM element references, and event listeners.

## 2. Track Array Shape
The hardcoded tracks will be represented as an array of JavaScript objects. Each object will have the following shape:
- `id` (String/Number): A unique identifier for the track.
- `title` (String): The title of the song.
- `artist` (String): The artist or creator of the track.
- `coverUrl` (String): The local path or URL to the track's cover image.
- `audioUrl` (String): The local path or URL to the actual audio file.

## 3. Liked State Management
- **Storage Mechanism**: The liked status of tracks will be saved in the browser's `localStorage` under a specific key (e.g., `spotifyClone_likedTracks`).
- **Data Format**: The state will be stored as a JSON-stringified array of `id`s representing the tracks the user has liked (e.g., `["1", "4"]`).
- **Restoration**: Upon initial page load, the application will retrieve the JSON string from `localStorage`, parse it into an array, and use it to visually reflect the "liked" status (e.g., filled vs. empty heart icons) when rendering the library grid.
- **Updating**: When a user clicks a like toggle button on a track card, the system will add or remove the track's `id` from the in-memory liked array, update the UI, and immediately write the stringified array back to `localStorage` to ensure persistence across reloads.
