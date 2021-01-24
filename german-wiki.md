Willkommen im MMAudioUndVideo-Wiki!

Dieses Wiki bietet Informationen über das Semesterprojekt der Gruppe 2 des Kurses "Audio-Video-Technik" im Wintersemester 2020/2021. Diese Seite ist auch in [Englisch](https://github.com/SelinaWernike/MMAudioUndVideo/wiki) verfügbar.

## Inhalt
 1. [Konzept](https://github.com/SelinaWernike/MMAudioUndVideo/wiki/german-wiki#1-konzept) 
 2. [Prototypen](https://github.com/SelinaWernike/MMAudioUndVideo/wiki/german-wiki#2-prototypen)
 3. [User Interface](https://github.com/SelinaWernike/MMAudioUndVideo/wiki/german-wiki#3-user-interface)
 4. [Installationsanleitung](https://github.com/SelinaWernike/MMAudioUndVideo/wiki/german-wiki#4-installationsanleitung)
 5. [Bedienungsanleitung](https://github.com/SelinaWernike/MMAudioUndVideo/wiki/german-wiki#5-bedienungsanleitung)
 6. [Technische Projektbeschreibung](https://github.com/SelinaWernike/MMAudioUndVideo/wiki/german-wiki#6-technische-projektbeschreibung)

## 1. Konzept
Wir wollten uns eher mit dem „Video“-Teil des Audio-Video-Kurses beschäftigen und haben uns dementsprechend für eine VJ-Anwendung entschieden. Unser Ziel war es, eine Anwendung zu entwickeln, mit der man mehrere Videos zusammenschneiden kann. Zudem sollte man sie mit Audio und Bildfiltern unterlegen können.

## 2. Prototypen
<details><summary>Papierprototyp</summary>
<img src="https://user-images.githubusercontent.com/40630721/100541714-f46f5000-3245-11eb-8856-b60269ffe670.jpg" width="800"/></details>
In diesem Papierprototypen sieht man oben in der Mitte das zentrale Videofeld, an dessen unteren Rand sich Icons zur Kontrolle des Videos befinden (Lautstärkeregler, zum Anfang, zurückspulen, Play/Pause, vorspulen, zum Ende des Videos springen, Wiederholung an/aus). Links vom Videofeld sieht man eine Liste der ausgewählten Audio- und Videodateien. Man kann weitere hochladen, indem man das „+“ neben „Dateien“ drückt und Dateien aus dem lokalen Speicher auswählt. Rechts vom Videofeld befindet sich die Liste der ausgewählten Farbfilter, die man ebenfalls per „+“ hinzufügen kann (das „+“ öffnet in diesem Fall eine vordefinierte Liste). Man kann die ausgewählten Audio/Video/Filter-Elemente per Drag&Drop in die entsprechenden Tracks in der unteren Hälfte des Bildes ziehen. Möchte man die Elemente nicht mehr auf dem aktuellen Track haben, kann man sie auf die Fläche mit dem Papierkorb-Icon ziehen und so löschen.

Dieser Papierprototyp hatte bereits viele der Ideen, die wir in die finale UI umgesetzt haben. Verworfen haben wir die „+“-Option der Filter, da dies einen Umweg darstellte – es befinden sich jetzt alle auswählbaren Filter direkt in der Filterliste und lassen sich auf den Effect-Track ziehen. Außerdem haben wir die Papierkorb-Fläche verworfen, da diese zu viel Platz wegnahm für eine Funktion, die man mit einem simplen „X“ am jeweilig zu löschendem Element darstellen kann.

<details><summary>Alternatives Mockup</summary><img src="https://user-images.githubusercontent.com/40630721/100541730-0cdf6a80-3246-11eb-96eb-5c7fc9297635.png" width="800"/></details>
Dieses alternative Mockup verfolgt einen früheren Ansatz, in dem nur zwei Videos zusammegeschnitten werden konnten. Die untere Hälfte des Layouts wird primär von den Videofeldern der beiden zusammenzuschneidenden Videos eingenommen. Außerdem gibt es nur einen Track, ganz unten, auf dem die Anteile der beiden Ausgangsvideos als farbige Balken dargestellt werden. Die Filter haben zwar die gleiche Position im Layout, verfolgen aber ein anderes Konzept: Sie werden als Graph dargestellt.

## 3. User Interface
<details><summary>User Interface</summary><img src="https://user-images.githubusercontent.com/40630721/105575195-25619200-5d6a-11eb-9833-0da20bc7f264.png" width="800"/></details>
<details><summary>User Interface - Zuschneiden</summary><img src="https://user-images.githubusercontent.com/40630721/105575196-2692bf00-5d6a-11eb-9845-4a2b307e03a5.png" width="800"/></details>
Beim User Interface steht das Video wortwörtlich im Mittelpunkt – das Videofeld befindet sich oben, mittig im Layout. Links und rechts daneben befinden sich die Datenquellen – die Audios und Videos (unterscheidbar durch ihre respektiven Icons) kann man selber hochladen, die Filter aus einer Liste auswählen. Während die obere Hälfte des Layouts damit eher der Ansicht der vorhandenen Elemente dient – als Liste oder als abspielbares Video -, dient die untere Hälfte primär zur Bearbeitung des Videos. Die drei Tracks werden je mit einer Filmrolle visualisiert. Man kann hier die Reihenfolge und Länge der Elemente anpassen und Elemente wieder vom jeweiligen Track entfernen. Das „Zuschneiden“-Menü klappt sich nur auf, wenn man ein Element aktiv bearbeiten will, so nimmt es nicht wie im Papierprototypen (dort noch als Papierkorb-Bereich) unnötig Platz weg.
Farblich wurde sich primär für dunkle Grautöne entschieden, mit hellem Grau für Schrift und gesättigtem Grün und Rot für Hervorhebungen.

## 4. Installationsanleitung
**Voraussetzung:** [node.js](https://nodejs.org/de/) muss installiert sein
1. Öffne ein command-Fenster und navigiere zu dem Ordner, in den du das Repository clonen willst.
2. `git clone https://github.com/SelinaWernike/MMAudioUndVideo.git`
3. `npm install`
4. `npm start`

Alternativ wurde die Website unter [https://vima-mm.herokuapp.com/](https://vima-mm.herokuapp.com/) bereitsgestellt.

## 5. Bedienungsanleitung
**Ausgangspunkt:** man hat die Anwendung mit „npm start“ gestartet.
1. Videos/Audios hochladen
<br/>Drücke auf den Text „+ Video/Audio hinzufügen:“ oben links, und wähle im sich öffnenden Auswahldialog eine beliebige Anzahl an Video- und Audiodateien aus. Diese erscheinen nach Bestätigung der Auswahl als Liste unter dem Textfeld.
2. Videos/Audios auf Track ziehen
<br/>Um ein Video- oder Audioelement auf einem Track zu platzieren, dragge&droppe es aus der Liste in den entsprechend beschrifteten Track (navigiere die Maus über ein Video- oder Audioelement und drücke die linke Maustaste. Halte die Maustaste gedrückt und ziehe das Element bis auf den Track in der unteren Hälfte des Bildschirmes. Lasse dann die Maustaste los). Die Position im Track wird durch die entgültige Drop Position bestimmt.
3. Effekt auf Track ziehen
<br/>Um einen Effekt auf einen Track zu ziehen, draggt&droppt man diesen aus der Effektliste auf den Effekttrack. Wenn man einen Farbfilter anwenden will, kann man vorher noch die entsprechende Farbe einstellen, indem man auf die Schaltfläche rechts neben dem Filter in der Liste klickt. Bei einem ChromaKeying-Filter kann man die Farbe, die transparent gemacht werden soll, einstellen und durch Klick auf den Icon rechts neben der Farbschaltfläche ein Bild auswählen, das als Hintergrund im transparent gemachten Bereich angezeigt werden soll.
4. Länge von Video und/oder Audio anpassen
<br/>Die Länge eines Video- oder Audioelementes passt man an, indem man auf den Scheren-Icon des Elements klickt. Dadurch öffnet sich das Zuschneiden-Menü, in dem man die neue Start- und/oder Endzeit eingeben kann. Mit „Ok“ bestätigt man die Änderung, mit „Abbrechen“ schließt sich die Anwendung ohne Verändern der Zeiten und mit „Zurücksetzen“ stellt man die originale Länge des Videos wieder her, ohne dass sich das Zuschneiden-Menü schließt.
5. Länge der Effektes anpassen
<br/>Die Länge eines Effektes kann man anpassen, indem man die rot hervorgehobenen Ränder unter Gedrückthalten der linken Maustaste nach links oder rechts verschiebt.
6. Reihenfolge ändern
<br/>Dragt man ein Element auf ein anderes (Beide müssen auf dem gleichen Track liegen), werden ihre Positionen vertauscht und somit ihre Reihenfolge geändert.
7. Zusammengestelltes Video angucken
<br/>Man kann das Video abspielen, indem man den dreieckigen Play-Button unter dem Videofeld drückt. Klickt man den Button noch einmal, pausiert das Video. Mit dem quadratischem Button links vom Play-Button stoppt man das Video und setzt es zum Anfang zurück. Die doppelten Dreiecke nach links beziehungsweise rechts dienen dem zurück und nach vorne springen um einige Sekunden. Die doppelten Dreiecke mit dem Strich springen je ein ganzes Videoelement vor oder zurück. Man kann zu spezifischen Video durch einen Klick auf bestimmte Videoelemente springen. Das Icon mit den zwei Pfeilen, die einen Kreis bilden, stellt das Looping des Videos an oder aus.
8. Speichern!
<br/>Ist man mit seiner Videokreation zufrieden, so kann man sie mit dem Disketten-Icon ganz links in der Icon-Reihe unter dem Videofeld speichern. Dies dauert eine Weile (genau so lange als würde man das Video normal anschauen)!

## 6. Technische Projektbeschreibung
**verwendete Technologien**: Die in diesem Projekt verwendeten Technologien sind JavaScript, HTML5 und CSS3.

Das zentrale Objekt der Architektur ist der trackController. Über ihn laufen alle Anfragen an die einzelnen Tracks, er kann die gewünschten Videos, Audios und Filter liefern (momentane, vorherige, nächste, erste) und die Wiedergabe an einen bestimmten Zeitpunkt springen lassen.
Für die Wiedergabe von Video und Audio gibt es entsprechend den video- und den audioController, die auf die mit der Medienwiedergabe verbundenen Events reagieren – also auf die Events, die von den Buttons unter dem Videofeld ausgelöst werden (Play, Pause, Stop, vor- und zurückspulen, ein Videoelement vor- oder zurückspringen, Looping – allerdings NICHT speichern!). Dabei wechseln sie auch die Video- und Audio-Sources und steuern die Lautstärke. Der trackController kennt die beiden anderen Controller, während diese nur den Trackcontroller kennen.
<br/>Jeder Track (Video, Audio, Effekt) hat sein eigenes editManager-Objekt. Dieses verwaltet die Informationen der sich auf den Tracks befindenden Elemente, befasst sich mit dem Hinzufügen und Entfernen von Objekten zum/vom Track und dem Reihenfolge ändern. Außerdem highlighted es die aktuell abgespielten Elemente und kann das richtige Element für ein Kriterium zurückgeben (Zeit, Index). Über den trackController können andere Elemente auf die einzelen editManager zugreifen.
<br/>Der fileManager stellt die File-Liste dar und hat Zugriff auf die FileMap, in der alle ausgewählten Video- und Audiodateien hinterlegt sind.
<br/>Der filterManager hat Zugriff auf die verfügbaren Filterarten (in der Oberfläche auch „Effekte“) und wendet den aktuellen Filter auf das aktuelle Video an.
<br/>Der settingsManager verarbeitet und validiert die Eingaben im Zuschneiden-Menü und gibt die veränderten Werte für das momentan bearbeitete <br/>Element weiter, wenn „OK“ oder „Zurücksetzen“ gedrückt wird.
Mithilfe des downloadManagers wird nach Klicken des Speicherbuttons das Herunterladen des gefilterten Videos angestoßen. Hierzu wird von den vorhandenen Objekten eine Kopie gemacht und im Hintergrund wird auf einem unsichtbaren Canvas das Video abgespielt und dabei aufgezeichnet. Nachdem dieser Prozess durchlaufen ist, erhält man eine herunterladbare Datei.
