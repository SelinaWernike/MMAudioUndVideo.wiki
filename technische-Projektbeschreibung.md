## verwendete Technologien
* JavaScript
* CSS
* HTML

## Hauptfeatures
* File-Upload
* Drag & Drop (Audio/Video/Filter)
* basic Videofunktionen (Start/Stop, Vor/Zurück, zum Anfang/Ende, Loop aus/an)
* mehrere Videos hintereinander abspielen
* Video & Audio gleichzeitig abspielen
* Filter auf Video anwenden (Rot, Grün, Blau, Sepia, Schwarzweiß, invertierte Farben, Chromakeying)
* Reihenfolge Videos/Audios/Filter auf Track ändern

## Architektur
[Diagramm]
* 4 Schichten: Input, Tracks, Controller, Player
* Input: Audio- und Videofile Upload aus Filesystem des Clients, Filter aus Liste in Oberfläche auswählbar; hat Map der Files
* Tracks: Video, Audio, Filter – jeder Track verfügt über Informationen dazu, welches Element sich in welcher Reihenfolge auf ihm befindet
* Controller: verfügt über Tracks & Input und reagiert auf Anfragen der Player
* Player: sorgen dafür, dass Audio & Video wie gewünscht abgespielt werden