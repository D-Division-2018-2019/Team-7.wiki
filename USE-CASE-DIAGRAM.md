# USE CASE DIAGRAM

## PROBLEM DEFINATION : 

"Design a cylindrical drawing robot which can make styles and patterns which are to be created on 
cylindrical tube. It should make the designs automatically, it should be safe to use, it should 
finish designing in given time, it should be portable to use, it should design the given pattern.
The size of the object given is 20 cm in length, 6 cm in diameter, the budget of the machine should 
not exceed Rs.4000,it should be portable,it should make designs with markers,it should work 
continuously for 3 hrs , and the machine should be small as possible.The machine should design 
the pattern which will take the input from the computer, it must work automatically based on 
given orders, it should move automatically , it must indicate the processes.

# Use case diagram 


![use case](https://user-images.githubusercontent.com/42585095/45038740-bb1fe980-b016-11e8-9bc7-1ce3dd3cc199.png)


                    
# USE CASE IDENTIFIED

1. LOADING OF CYLINDRICAL TUBE
2. LOADING OF MARKER
3. INPUT FROM THE COMPUTER
4. UNLOADING OF CYLINDRICAL TUBE
5. UNLOADING OF MARKER

INPUTS AND OUTPUTS


|INPUTS|OUTPUTS|
|------|-------|
|Marker|Marker| 
|cylindrical tube|designed cylindrical tube|
|data|data|
|ENERGY|HEAT|

# Black box for above input and outputs


![blackbox2](https://user-images.githubusercontent.com/42585095/45222283-f9144c00-b268-11e8-9bb5-6af6ee7eaaa6.png)



## List the task actions performed by user associated with each function.

|FUNCTION (1)|FUNCTION (2)|FUNCTION(3)|
|------------|------------|-----------|
|LOADING CYLINDRICAL TUBE|INPUT FROM THE COMPUTER|LOADING AND UNLOADING|
|UNLOADING OF CYLINDRICAL TUBE|SELECTING THE DESIGN|(a)LOADING THE MARKER AND (b)UNLOADING THE MARKER|
                                                  

# USE CASE:LOADING AND UNLOADING OF CYLINDRICAL TUBE

|USER ACTIONS|MACHINE ACTIONS|
|------------|---------------|
|SWITCH ON THE MACHINE|INDICATING READY TO LOAD
|LOADING OF THE CYLINDRICAL TUBE|ACCEPTING THE CYLINDRICAL TUBE
|****|INDICATING THE PROCESS OF COMPLETION
|UNLOADING OF CYLINDRICAL TUBE|****|

# USE CASE:INPUT FROM THE COMPUTER

|USER ACTION|MACHINE ACTION|
|-----------|--------------|
|SEND THE DESIGN|ACCEPTING OF DESIGN
|****|GIVING INPUT  TO THE COMPUTER
|****|MOVEMENT OF MACHINE
|****|MOVEMENT OF TUBE
|****|FEEDING BY THE MARKER
|COLLECTING DESIGNED TUBE|****

# USE CASE: LOADING AND UNLOADING OF MARKER

|USER ACTION|MACHINE ACTION|
|-----------|--------------|
|PLACING THE MARKER IN HOLDER|ACCEPTING THE MARKER
|****|INDICATING TO CHANGE THE MARKER
|UNLOADING THE MARKER|RELEASING MARKER FROM HOLDER


# LIST OF THE INPUTS AND OUTPUTS 

|INPUT|OUTPUT|
|-----|------|
|POWER|HEAT|
|MATERIAL|CYLINDRICAL TUBE AND MARKER|
|DESIGN|CYLINDRICAL TUBE DESIGN|


   
## GLASS BOX FOR THE ABOVE FUNCTION:

![glass box](https://user-images.githubusercontent.com/42585095/45207666-6b6f3700-b23d-11e8-813e-00a3bee7f795.png)


# Glass box with systems:

![glass box](https://user-images.githubusercontent.com/42585095/45227860-6084c880-b276-11e8-9212-90bc498572ec.png)

# MORPHOLOGICAL CHART:
|FUNCTION|MEAN 1|MEAN 2|MEAN 3|MEAN 4|MEAN 5
|--------|------|------|------|------|------|
|INDICATION|LED LIGHTS|SOUND SIGNALS|SCREEN DISPLAY|VIBRATIONS|*****|
|SENSORS|IR SENSOR|BODY SENSOR|PIEZO SENSOR|ARUDUINO SENSOR|HEAT AND PRESSURE SENSOR|
|MOVEMENT OF THE MARKER|SPRINGS|SYRINGES|DOOR HOLDERS|DIRECT CURRENT|*****|
|MOVEMENT OF THE CYLINDRICAL TUBE|GEAR|DC- MOTOR|PULLEYS|CONVEYOR BELT|STEERING MECHANISM|
|BASE OF THE MACHINE|WHEELS|RUBBER BUSHES|STAND|WOODEN LEGS|*****|
|FEEDING OF THE MARKER|GEAR|DIRECT CONNECTION|STEPPER MOTOR|******|*******|








![diagram](https://user-images.githubusercontent.com/42496070/45230318-1c311100-b2e6-11e8-8176-079a5c837e86.jpg)
[1] DIAGRAM:-CYLINDRICAL DRAWING ROBOT CROSS VIEW.


![img-20180907-wa0060](https://user-images.githubusercontent.com/42495858/45235337-2eb34680-b2f6-11e8-9609-89124c6b987f.jpg)
[2] DIAGRAM:CYLINDRICAL DRAWING ROBOT FRONT VIEW.

REFERENCES:-
(1)https://marineinsight.com

(2)https://khkgears.net>gear

(3)https://simple.m.wikipedia.org

(4)www.newworldencyclopedia.org

(5)https://www.explainthatstuff.com

(6)https://en.m.wikipedia.org

(7)www.nepcorp.com

(8)https://en.mwikipedia.org>wiki>piezosensor

(9)www.trossenrobotics.com

(10)

