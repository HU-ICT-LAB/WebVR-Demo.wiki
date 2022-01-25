_We, Ruben and Charlie, are Artificial Intelligence Students on the Utrecht University of Applied sciences. Our job is to introduce you to Artificial Intelligence with a minigame made by us. This minigame shows you how AI coding looks like and what it can do. The minigame is about fighting a robot that predicts and dodges your moves. This Wiki page will explain every code piece of the AI part detailed._

<img src="https://media.giphy.com/media/hb7eS1Tpml0f5sAyr8/giphy.gif" width="600" height="200" />

# Field of View
* [Description](#description)
* [AI-Representation](#ai)
* [Deployment](#deployment)
* [Environment](#environment)
> * [Scoreboard](#scoreboard)
> * [Sky](#sky)
> * [Arena](#arena)
> * [Floor](#floor)
* [Hitting and Moving](#hit)
* [Dodge Algoritm](#algoritm)
* [Databoard](#databoard)
* [Database](#database)
* [Extern Files](#externfiles)
* [Bugs](#bugs)
* [Version History](#versionshistory)

# Description
<a name="description"/>

In the Boxing Minigame you can fight an AI-bot which predicts your movements. The AI-bot won't fight back, but you can calculate how much punches you can hit within a minute. Eventually you get a score and your highscore will be presented in a Scoreboard. This scoreboard is updated everytime someone is in the top 10.

![Sketch boxing vs AI](https://cdn.discordapp.com/attachments/892410478570139710/907984855978110976/unknown.png)

# AI-Representation
<a name="ai"/>

During the game you will notice that Robot aka Bender is able to predict and dodge punches. This is complety done with AI algoritms, we will talk about this deeper in the [algoritm](#algoritm)  section.


# Deployment
<a name="deployment"/>

Run the server.py:
```sh
   python server.py
```
Let the highscorepublisher.py run in the background
```sh
   cd WebVR-Demo\scripts
   python highscorepublisher.py
```
Run the main file aka index.html, in the html ide or chrome. This main file can be found in the scripts folder

# Environment
<a name="scoreboard"/>

**Connected Issues:** [A-frame Basics ](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/25) & [Javascripts basics](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/14)
 
**Connected Sources:** [Learn A-frame](https://www.youtube.com/playlist?list=PL8MkBHej75fJD-HveDzm4xKrciC5VfYuV), [Controllers](https://aframe.io/docs/1.2.0/introduction/interactions-and-controllers.html),  [scorecounter](https://stackoverflow.com/questions/48216250/implementing-a-score-counter-in-a-frame) & [Timer](https://stackoverflow.com/questions/26271084/javascript-display-incrementing-number-every-second)

## Scoreboard
The scoreboard consists of 9 invidualy objects. 5 of them are blocks/boxes, which represents the construction itself, 1 is a unimportant decorative Circle, and the other 3 are text entities: score, timer, highscores. 
* The **score** has no function within itself, but can be called up during a use of a hit component to increase its value with 1 (for each hit). 
* The **timer** does has a function within itself. This function, timerdown, runs always and decreases it's value every second by 1, until it reaches zero. Then it wil call the score to put its value within the highscoreboard
* The **highscores** also has function within. This function, sethighscore, will be called once after the object has been placed in the world (automatically of course). This function/script will subcribe on a topic to receive every message with that topic within, in the code this topic is: "hbo_ict_vr_game_score" and will publish a empty ({0}) message on the topic: 'request_scoretopic'. Now this function will continue only when it has a message received from his subscribed topic: "hbo_ict_vr_game_score". If another (python) file, called highscorepublisher.py, is ran during this time, the file will simply receive the published empty message and send/publish a leaderboard string message on the "hbo_ict_vr_game_score" topic (more information on the [Extern Files(#externfiles) section), which our sethighscore function receives and uses to update the highscoretext value.

## Sky
<a name="sky"/>
The Sky is a simple panorama background called up with #sky from the assets, where it's loaded in from the textures folder.

## Arena
<a name="arena"/>
The arena is 1 yellow hollow cylinder that moves up with a position animation

## Floor
<a name="floor"/>
The Floor is a simple carpet texture called up with #floor from the assets, where it's loaded in from the textures folder.

# Hitting and Moving
**Connected Sources:** [Add scoring system ](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/47) & [Learning Receiving Data From VR sensors](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/17)

**Connected Sources:** [Box Collider](https://www.npmjs.com/package/aframe-aabb-collider-component),

<a name="hit"/>

Both the Camera and the VR Controllers are connected with the parent entity, rig. Each controller has a couple of functions within it: aabb-colider, oculus-touch-controls, thumbsticklogging & hit.
* Oculus-touch-controls makes sure that the controllers are visible in the game
* Thumbsticklogging logs the thumbsticks when pressed
* The aabb-colider gives complex True value back when the controller is collide with a other entity type, in our case a-box (hitbox)
* When the aabb-colider gives this true value, the function Hit is ran. This function wil increase the score value of the entity score with 1.

# Algoritm
<a name="algorithm"/>

![Sketch AI Algoritm](https://cdn.discordapp.com/attachments/892410478570139710/907561628764106812/unknown.png)

Seen on the picture above, to let the robot dodge an attack, we need to determine the next place of the controller. We do this by plotting 2 points and predicting the third point. If this third point is hit within the hitbox then the robot needs to move away from it. The direction and where is determined by the modeldodgemovement function. This will compare the hitpoint and the middlepoint. If the distance is low then the dodge amount is high.

As said above, our algorithm works by getting two positions and making a trajectory. When the opponent is in the trajectories path it will move to the side to dodge the punch. We did this in a few steps explained below:

## Obtaining coordinates from controllers
**Connected [User Story](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/15) and [Branch](https://github.com/HU-ICT-LAB/WebVR-Demo/tree/ai-game-hand-positions).**

To get two positions we need coordinates from the hands. This is done using the getPositions(element) function. The function needs one input and that is the rig. Then the controllers and headset are called. The position of the rig, the controllers, and the headset is called and these positions are summed up with the rig to get the right positions ([source](https://stackoverflow.com/questions/42488048/how-can-i-sum-properties-from-two-objects)). These positions are converted to the right format and returned in an array.

This block code below is how your rig setup should look like.
```
<a-entity id="rig">
    <a-entity id="camera"></a-entity>
    <a-entity id="left_controller" oculus-touch-controls="hand: left"></a-entity>
    <a-entity id="right_controller" oculus-touch-controls="hand: right"></a-entity>
</a-entity>
```

### Add delay
**Connected [commit](https://github.com/HU-ICT-LAB/WebVR-Demo/commit/34686b4fd8af4ea64d57122395c470c5dbac0365).**

The next thing to add was a delay that shows the coordinates every so often, for example, every 0.5 seconds. This is done by comparing the tick to the last tick that ran the code and if the difference is above 500 milliseconds then it is run again.

## The trajectory
**Connected [User Story](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/16) and [File](https://github.com/HU-ICT-LAB/WebVR-Demo/blob/ai-game-dodge-algorithm/ai-game/scripts/trajectory.js).**

Now we can obtain the hand positions, we could calculate the trajectory. How we did this is by calculating the difference between the two coordinates and dividing that by 10 to get small steps. These steps are added to the first measured position of the hand until it reached a length of 1 meter. 

To better understand what is done we have an array with only the first measured position of the hand. Then we take the last coordinate of the array and add the step to it and append that to the array until the difference ([source](https://stackoverflow.com/questions/3156765/javascript-function-to-get-the-difference-between-two-numbers/3156794)) between the first measured position and the last coordinate of the array is larger than 1 meter. Now we have an array with steps.

## Check if opponent is in the trajectory
**Connected [Issue](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/91).**

Bender has two hitboxes at the moment. They can be seen in the image above where they were transparent but now are invisible. To check if the opponent is in the trajectories path we need to know where the hitboxes are and how big they are. To do this we call the positionsOfBox() function. In this function, to get the right positions we call the positions of the hitboxes and the position of the parent, which is in this case bender. We calculate the world position of the hitboxes by adding the coordinates of the hitbox with the coordinates of the parent. This is also done with other attributes like scale, rotation, width, height, and depth. With these attributes, we can calculate the two outer corners of every hitbox.

Now that we know the coordinates of the opponent, we can filter the array with coordinates to only have coordinates that are inside of the opponent's hitboxes. This is done using the checkIfGonnaHit() function. This function runs through every item in the array, checks if the x, y, and z coordinates are inside the opponent's hitboxes, and returns these items.

## Dodging

Now that we know how to check if the opponent will be hit, it needs to dodge the hit. To calculate this we first need to know what way the opponent needs to be moved towards. To do this we use the array of hits (which was returned from the checkIfGonnaHit() function) and calculate which way the punch is going. Now that we know the direction we also know if the opponent needs to move left/right or backward. Then we calculate the distance between the first element of the hit array and the edge of the opponent so we know how far the opponent needs to move to dodge the punch. After we calculate that, we move the opponent.

# Databoard
<a name="databoard"/>
test test

# Database
<a name="database"/>
test test\
# Extern Files
**Connected Issues:** [Mqtt Client](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/49) & [Scoring System](https://github.com/HU-ICT-LAB/WebVR-Demo/issues/47)

**Connected Sources:** [Mqtt client tutorial](http://www.steves-internet-guide.com/publishing-messages-mqtt-client/) & [broker official site](https://www.emqx.com/en)

<a name="externfiles"/>

Javascript & Html have difficulties with reading other files so we use a python file for this, called Highscorepublisher.py .
Python can open/read/write txt files. To read a big dictionary of values (in this case a entire leaderboard), it's not very efficient to read multiple lines of dictionary. Instead we use a JSON string which we can convert later to a dictionary. 

To communicate the python file with javascript files and vicaversa, we use a mqtt client called Paho. To send messages to each other you need a broker and topics. A broker is a server with a IP and a port, which can be changed depending on the security level, where you can send your message temporarly to. They are a lot of free open source servers which you can use, I use broker.emqx.io . To send a message there are 2 parties, one receiver and one sender. The receiver, aka the subscriber, subscribes to a topic (with a while loop) and receives every message that is send. The sender, aka the publisher, publishes a message on a topic. If the python file is a publisher and the javascript file a subscriber, then they can communicate with each other. To make sure that our javascript file receives only the message when needed, we also need to have a request topic. The python file subscribes to the request topic and the javascripts publishes request messages. In the python code, it will on send the leaderboard message when the request topic message has been received, this will be further explained in the next paragraph.

The python file consists of 5 functions and a client connector which connects it to the broker and its port.
* on_publish: prints a check value if the data has been published
* on_connect: if connected to the broker, then subscribe to the topics
* updateleaderboard: changes the leaderboard txt with the new score input
* getleaderboard: reads the leaderboard txt and returns it
* on_message: determines which functions needs to be ran on the topic of the message

# Bugs
<a name="bugs"/>

- The walls of the arena arent uncollidable, which means you can walk through it. Try to make the VR guardian around it.
- The updatescore on the leaderboard with VR doesn't work and stops at 1 second.
- The dodge movement when testing moved forward and right instead of only right.

# Limitations
<a name="Limitations"/>

- The time between checking the position of the hand is (hardcoded) set to 0.5 seconds but eventually want to make it so you could give it as input of the component.


# Versions History
<a name="versionshistory"/>

## Environment Sketch Project
* **V1:** _26-10-21_ Created a Boxing environment using [Danilo's Tutorial](https://www.youtube.com/playlist?list=PL8MkBHej75fJD-HveDzm4xKrciC5VfYuV) with a [simple robot Model](https://sketchfab.com/3d-models/bender-bending-rodriguez-fc8de4f5db924365bc0bc3b4ba757629).
* **V2:** _1-11-21_ VR Controllers interacts with the Bender model 
* **V3:** _4-11-21_ Interactions now adds score + Scoreboard material and placement changed
* **V4:** _8-11-21_ Score gets saved in txt file and leaderboard gets updated with mqtt client and python



## Commands & AI-Movement
* **V1:** _29-10-21_ Added component that can move an entity on command.
* **V2:** _1-11-21_ Added component that shows the real-time coordinates of the VR gear.
* **V3:** _2-11-21_ Added component that shows the coordinates of the VR gear every 0.5 seconds.
* **V4:** _7-11-21_ Added component that can calculate the trajectory.
* **V5:** _10-11-21_ Added check if the opponent is in the trajectories path.
* **V6:** _10-11-21_ Added that the opponent moves away from the trajectory.