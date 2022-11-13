### [Download Here](https://github.com/ngholson/g4BallTracker/archive/refs/heads/main.zip)

This is a companion product for the [g4ScoreBoard](https://obsproject.com/forum/resources/g4scoreboard-a-pool-billiards-score-board.1586/), but can also be used as a stand alone package.<br><br>

**USE:**<br>
* Choose which game `eight` `nine` or `ten` from the list and select overlay size.
* Click on balls in dock to remove them from overlay when balls are pocketed.
* ```Hide``` / ```Show``` Button will hide and display the ball tracker list.
* ```Reset``` button will reset ball icons in stream and dock.<br><br>

**SETUP:**<br>
* Open ```config.js``` in any text editor and change to suit your preferences.
* Add a new ```Custom Browser Dock``` in OBS, point this to the ```control-panel.html``` file in this download.
* Add a new ```Browser``` source to your scene. change the URL the the path of ```browser-source.html```.<br><br>

**NOTES:**<br><br>
If [g4ScoreBoard](https://obsproject.com/forum/resources/g4scoreboard-a-pool-billiards-score-board.1586/) is installed: 
* [g4BallTracker](https://github.com/ngholson/g4BallTracker) will auto reset when a players score is increased, or the reset button is clicked from the g4ScoreBoard control panel.
* Hiding the g4ScoreBoard with the opacity slider will hide the tracker as well. 
* If Hide is enabled on the [g4BallTracker](https://github.com/ngholson/g4BallTracker) it will ignore all reset and hide/show commands from the g4ScoreBoard.
 