# Requirements

1. WHEN the application loads THE SYSTEM SHALL display a library grid of all music tracks hardcoded from TRACKS.md.
2. WHEN the user clicks on a track in the library grid THE SYSTEM SHALL begin playing the selected track.
3. WHEN a track is playing THE SYSTEM SHALL display its details and playback controls in a persistent player bar.
4. WHEN the user clicks the play button in the player bar THE SYSTEM SHALL resume playback of the paused track.
5. WHEN the user clicks the pause button in the player bar THE SYSTEM SHALL pause playback of the current track.
6. WHEN the user clicks the next button in the player bar THE SYSTEM SHALL start playing the next track in the queue or library.
7. WHEN the user clicks the previous button in the player bar THE SYSTEM SHALL start playing the previous track in the library.
8. WHEN the user interacts with the seek control in the player bar THE SYSTEM SHALL change the current playback position of the track.
9. WHEN a track is playing THE SYSTEM SHALL continuously update the current time and total time displayed in the player bar.
10. WHEN the user interacts with the volume control in the player bar THE SYSTEM SHALL adjust the audio volume accordingly.
11. WHEN the user types a query into the search input THE SYSTEM SHALL filter the library grid to display only tracks matching the search query.
12. WHEN the user clicks the like button on a track THE SYSTEM SHALL toggle the liked status of that track and save the updated state to localStorage.
13. WHEN the application loads THE SYSTEM SHALL restore the liked status of all tracks from localStorage.
14. WHEN a track finishes playing THE SYSTEM SHALL automatically start playing the next track in the queue or library.
15. WHEN the application loads THE SYSTEM SHALL display a navigation sidebar containing the official Spotify logo and branding.
16. WHEN the user opens Liked Songs THE SYSTEM SHALL show only the tracks they've liked.
17. WHEN a track is played THE SYSTEM SHALL remember it in localStorage and display the most recent ones first in a Recently Played section/view.
18. WHEN the user adds a track to the queue THE SYSTEM SHALL play queued tracks next in order before continuing normal playback.
19. WHEN the user toggles the theme THE SYSTEM SHALL switch appearance between light and dark modes and remember the preference in localStorage on reload.
20. WHEN the user clicks the shuffle button THE SYSTEM SHALL randomise the playback order and visually indicate shuffle is active.
21. WHEN the user clicks the repeat button THE SYSTEM SHALL cycle through repeat modes (off → repeat-all → repeat-one) and visually indicate the active mode.
22. WHEN the seek bar or volume slider value changes THE SYSTEM SHALL display a colored fill bar tracking the current position in real time.
23. WHEN the user performs a state-changing action (like, queue add, theme switch) THE SYSTEM SHALL display a brief toast notification confirming the action.
24. WHEN the user clicks a sort control THE SYSTEM SHALL reorder the library grid by the selected criterion (Title, Artist, or Duration).
25. WHEN the user drags a queue item to a new position THE SYSTEM SHALL reorder the play queue accordingly.
