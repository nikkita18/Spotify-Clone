# Implementation Tasks

## Phase 1: Structure, UI, and Library Grid
- [x] Create the single `index.html` file with HTML boilerplate, inline CSS styles, and a `<script>` tag.
- [x] Define the hardcoded track array in JS based on `TRACKS.md`.
- [x] Render the library grid by dynamically injecting track cards into the DOM. (Implements Req 1)
- [x] Implement the search input functionality to filter the rendered library grid based on track titles or artists. (Implements Req 11)
- [x] Add the navigation sidebar with the official Spotify logo and branding. (Implements Req 15)

**Verification for Phase 1**: Open `index.html` in the local live server. You should visually see the Spotify sidebar with logo and the styled library grid displaying all tracks. Typing in the search bar should instantly filter the displayed track cards.

## Phase 2: Core Audio Playback and Player Controls
- [x] Add the persistent player bar markup and a hidden `<audio>` element to the DOM. (Implements Req 3)
- [x] Add click event listeners to track cards to load and play the selected track. (Implements Req 2)
- [x] Wire up the play and pause buttons in the player bar to control the audio element. (Implements Req 4, 5)
- [x] Implement next and previous button logic to cycle through the track list. (Implements Req 6, 7)
- [x] Add an event listener to the `<audio>` element to automatically play the next track when the current one ends. (Implements Req 14)

**Verification for Phase 2**: Open `index.html`. Clicking a track in the grid should start audio playback. The player bar should update with the track details. You should be able to pause, play, skip to the next track, go to the previous track, and hear the next track auto-play when a song finishes.

## Phase 3: Advanced Controls and Persistent State
- [x] Implement the seek control (range slider) to allow jumping to different parts of the audio track. (Implements Req 8)
- [x] Add logic to continuously update the current time and total time displays in the player bar during playback. (Implements Req 9)
- [x] Wire up the volume control slider to adjust the audio element's volume. (Implements Req 10)
- [x] Add a like button to each track card that toggles the liked state and saves the array of liked track IDs to `localStorage`. (Implements Req 12)
- [x] Add initialization logic to read `localStorage` on page load and apply the "liked" visual state to the appropriate track cards. (Implements Req 13)

**Verification for Phase 3**: Open `index.html`. You should be able to seek through a playing track, watch the time update in real-time, and adjust the volume. Click the like button on a few tracks, refresh the page, and verify that those tracks are still visually marked as liked.

## Phase 4: Feature Challenges & Enhancements
- [x] Implement **Challenge 1: Liked Songs View** to show only liked tracks with playlist header, count, and empty state. (Implements Req 16)
- [x] Implement **Challenge 2: Recently Played** history saved to `localStorage` with a dedicated Recently Played view and section. (Implements Req 17)
- [x] Implement **Challenge 3: Play Queue** with add-to-queue buttons, an interactive Queue side-drawer/view, and priority playback over regular library order. (Implements Req 18)
- [x] Implement **Challenge 4: Light / Dark Theme** switcher with theme toggle button, full CSS variable palettes, and persistence in `localStorage`. (Implements Req 19)

**Verification for Phase 4**: Open `index.html`. Toggle between Dark and Light mode and refresh to confirm persistence. Like some tracks and click "Liked Songs" in the sidebar/pill to see only liked tracks. Play tracks and check the "Recently Played" view. Add tracks to the Queue, click the Queue icon to view/manage the queue, and verify that queued tracks play next automatically or on clicking Next.

## Phase 5: Polish & UX Improvements
- [x] Add **Shuffle & Repeat** buttons with 3-state repeat (off → all → one) and visual active indicators. (Implements Req 20, 21)
- [x] Replace plain range sliders with **styled progress/volume bars** that show colored fill tracking the current value. (Implements Req 22)
- [x] Add a **toast notification system** for user actions like liking, queuing, and theme switching. (Implements Req 23)
- [x] Add a **sort dropdown** to reorder the library grid by Title, Artist, or Duration. (Implements Req 24)
- [x] Add **drag-and-drop reordering** in the queue drawer. (Implements Req 25)

**Verification for Phase 5**: Open `index.html`. Toggle shuffle and repeat buttons; verify visual state changes. Seek through a track and observe the green fill on the seek bar. Like a track and verify a toast appears. Sort by Artist or Duration. Open the queue, add multiple tracks, and drag items to reorder them.
