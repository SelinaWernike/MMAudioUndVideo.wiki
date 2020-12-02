## Technologies used
* JavaScript
* CSS
* HTML

## Main features
* file upload
* drag & drop of audio/video/filter into corresponding track
* basic video functions (start/stop, forward/back, to start/end, loop off/on)
* play several videos in a row
* Play video & audio simultaneously
* Apply filters to video (red, green, blue, sepia, black and white, inverted colors, chromakeying)
* change order of videos/audios/filters on track

## Architecture
[Diagram]
* 4 layers: Input, Tracks, Controller, Player
* Input: Audio and video file upload from the client's file system, filter can be selected from the list in the interface; has a map of uploaded files
* Tracks: video, audio, filter - each track has information about which elements are on it and in which order
* Controller: has tracks & input and reacts to requests from the Players
* Player: make sure that audio & video are played as desired