Welcome to the MMAudioUndVideo wiki!

This wiki provides information about the semester project of group 2 of the course "Audio-Video-Technik" during winter semester 2020/2021. This page is also available in [German](https://github.com/SelinaWernike/MMAudioUndVideo/wiki/german-wiki).

## content
 1. [concept](https://github.com/SelinaWernike/MMAudioUndVideo/wiki#1-concept) 
 2. [prototypes](https://github.com/SelinaWernike/MMAudioUndVideo/wiki#2-prototypes)
 3. [user interface](https://github.com/SelinaWernike/MMAudioUndVideo/wiki#3-user-interface)
 4. [installation guide](https://github.com/SelinaWernike/MMAudioUndVideo/wiki#4-installation-guide)
 5. [user manual](https://github.com/SelinaWernike/MMAudioUndVideo/wiki#5-user-manual)
 6. [technical project description](https://github.com/SelinaWernike/MMAudioUndVideo/wiki#6-technical-project-description)
 
## 1. concept 
We wanted to deal more with the "video" part of the audio-video course and thus decided to create a VJ application. Our goal was to develop an application that allows you to combine and cut multiple videos into one end result. In addition, you should be able to underlay them with audio and image filters.

## 2. prototypes
<details><summary>paper prototype</summary>
<img src="https://user-images.githubusercontent.com/40630721/100541714-f46f5000-3245-11eb-8856-b60269ffe670.jpg" width="800"/></details>
In this paper prototype you can see the central video field at the top center, at the bottom of which there are icons to control the video (volume control, go to the beginning, rewind, play/pause, fast forward, go to the end of the video, repeat on/off). To the left of the video field you can see the list of selected audio and video files. You can upload more by pressing the "+" next to "Files" and selecting files from the local storage. To the right of the video field there is the list of selected color filters that you can also add by pressing "+" (the "+" in this case opens a predefined list). You can drag and drop the selected audio/video/filter elements to the corresponding tracks in the lower half of the image. If you don't want the elements on the current track anymore, you can drag them to the area with the trash can icon and delete them that way.

This paper prototype already had many of the ideas that we included in the final UI. We discarded the "+" option for the filters, as this was an unnecessary extra step - now, all selectable filters are directly inside the filter list and drag&drop-able into the effect track. We also discarded the trash can area, as it took up too much space for a function that can be displayed with a simple "X" at the respective element to be deleted.

<details><summary>alternate mockup</summary><img src="https://user-images.githubusercontent.com/40630721/100541730-0cdf6a80-3246-11eb-96eb-5c7fc9297635.png" width="800"/></details>
This alternate mockup follows an earlier approach in which only two videos could be cut together. The bottom half of the layout is primarily taken up by the video fields of the two videos to be cut together, and there is only one track at the very bottom, where the parts of the two source videos are shown as colored bars. The filters have the same position in the layout, but follow a different concept, they are displayed as a graph.

## 3. user interface
<details><summary>user interface</summary><img src="https://user-images.githubusercontent.com/40630721/105575195-25619200-5d6a-11eb-9833-0da20bc7f264.png" width="800"/></details>
<details><summary>user inferface - cutting menu</summary><img src="https://user-images.githubusercontent.com/40630721/105575196-2692bf00-5d6a-11eb-9845-4a2b307e03a5.png" width="800"/></details>
In the user interface, the video is literally the center of attention - the video field is located at the top center of the layout. To the left and right of it are the data sources - the audios and videos (distinguishable by their respective icons) can be uploaded by the user, and the filters can be selected from a list. While the upper half of the layout is used to view the available elements - as a list or as a playable video - the lower half is primarily used to edit the result. The three tracks are each visualized with a film reel. Here you can adjust the order and length of the elements and remove elements from tracks. The "Zuschneiden" (cutting) menu only opens when you want to actively edit an element, so it doesn't take up unnecessary space as it did in the paper prototype (in the form of the trash can area).
<br/>The color scheme is primarily dark gray, with light gray for text and saturated green and red for highlights.

## 4. installation guide
**Requirement:** [node.js](https://nodejs.org/en/) needs to be installed
1. open a command window and navigate to a folder you want to clone the repository to.
2. `git clone https://github.com/SelinaWernike/MMAudioUndVideo.git`
3. `npm install`
4. `npm start`

Alternatively, just can visit the deployed website at [https://vima-mm.herokuapp.com/](https://vima-mm.herokuapp.com/).

## 5. user manual
**Starting point:** you started the application with "npm start".
1. uploading videos/audios
<br/>Press the text "+ Video/Audio hinzufügen:" (add video/audio) in the upper left corner, and select any number of video and audio files in the selection dialog that opens. These will appear as a list below the text field after confirming the selection.
2. dragging videos/audios onto track
<br/>To place a video or audio element on a track, drag&drop it from the list to the correspondingly labeled track (navigate the mouse over a video or audio element and press the left mouse button. Hold down the mouse button and drag the element to the track in the lower half of the screen. Then release the mouse button). The insert position is determined by the drop position on the track.
3. dragging effect onto track
<br/>To drag an effect onto a track, drag&drop it from the effect list onto the effect track. If you want to apply a color filter, you can set the color beforehand by clicking on the button to the right of the filter in the list. In case of a ChromaKeying filter you can set the color to be made transparent and select an image to be displayed as a background in the transparent area by clicking the icon to the right of the color button.
4. adjusting length of video and/or audio
<br/>You can adjust the length of a video or audio element by clicking on the scissors icon of the element. This opens the cutting menu where you can enter the new start and/or end time. Click "Ok" to confirm the change, "Abbrechen" (cancel) to close the application without changing the times and "Zurücksetzen" (reset) to restore the original length of the video without closing the cutting menu.
5. adjusting the effect length
<br/>You can adjust the length of an effect element by moving the red highlighted borders to the left or right while holding down the left mouse button.
6. Change position
<br/> Dragging a trackelement over another trackelement (thex have to be on the same track) will swap there position.
7. watching the compiled video
<br/>You can play the video by pressing the triangular Play button below the video field. If you click the button again, the video will pause. The square button to the left of the play button stops the video and resets it to the beginning. The double triangles to the left and right respectively are used to jump back and forward a few seconds. The double triangles with a line are used to jump forward or back by a whole video element. You can also jump to specific videos by clicking on the videos on the track. The icon with the two arrows forming a circle turns on or off the looping of the video.
8. saving!
<br/>If you are satisfied with your video creation, you can save it with the floppy disk icon on the far left in the icon row below the video field. This will take a while (same time as watching it normally)!

## 6. technical project description
**technologies used:** The technologies used for this project are JavaScript, HTML5 and CSS3.

The central object of the architecture is the trackController. All requests to the individual tracks run through it, it can deliver the desired videos, audios and filters (current, previous, next, first) and let the playback jump to a specific point in time.
<br/>For video and audio playback, there are the video and audio controllers, which respond to the events associated with media playback - that is, to the events fired by the buttons under the video field (play, pause, stop, fast-forward, rewind, skip forward or backward a video element, loop - but NOT save!). In addition, they also change the video and audio sources and control the volume. The trackController knows the other Controllers, while they only know the TrackController.
<br/>Each track (video, audio, effect) has its own editManager object. This manages the information of the elements located on the tracks, deals with adding and removing objects to/from the track and changing the order. It also highlights the currently played items and can return the correct item for certain criteria (time, index). Other Controller acces the editManager over the trackController.
<br/>The fileManager represents the file list and has access to the FileMap where all selected video and audio files are stored.
The filterManager has access to the available filter types (know as "effects" on the user interface) and applies the current filter to the current video.
<br/>The settingsManager processes and validates the entries in the crop menu and passes on the changed values for the currently edited element when "OK" or "Zurücksetzen" (reset) is pressed.
<br/>The downloadManager triggers the download of the filtered video after clicking the save button. To do this, it makes a copy of the existing objects and the video is played back in the background on an invisible canvas and recorded in the process. After this process has been completed, a downloadable file is obtained.

