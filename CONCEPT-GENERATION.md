#  CONCEPT GENERATION

## PROBLEM DEFINITION : 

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
|DATA|DATA|


   
## GLASS BOX FOR THE ABOVE FUNCTION:

![glass box](https://user-images.githubusercontent.com/42585095/45207666-6b6f3700-b23d-11e8-813e-00a3bee7f795.png)


# Glass box with systems:

![glass box](https://user-images.githubusercontent.com/42585095/45227860-6084c880-b276-11e8-9212-90bc498572ec.png)

# MORPHOLOGICAL CHART:
|FUNCTION|MEAN 1|MEAN 2|MEAN 3|MEAN 4|MEAN 5
|--------|------|------|------|------|------|
|INDICATION|![2018-09-07 11](https://user-images.githubusercontent.com/42504948/45253037-f8b9a500-b37d-11e8-9e2c-98e2cd3d7a4c.png) led lights|![2018-09-07 10](https://user-images.githubusercontent.com/42504948/45253015-716c3180-b37d-11e8-973d-9e409c7730d2.png) sound|![2018-09-07 9](https://user-images.githubusercontent.com/42504948/45252910-e0e12180-b37b-11e8-9f89-7b0a8c0506f1.png) screen display|![2018-09-07 6](https://user-images.githubusercontent.com/42504948/45252973-a4fa8c00-b37c-11e8-8aa9-7b3c1dd88ebd.png) vibrations|***|
|SENSORS|![2018-09-07 12](https://user-images.githubusercontent.com/42504948/45253095-e7bd6380-b37e-11e8-94a4-d5d49cccc09a.png) IR SENSOR|![2018-09-07 13](https://user-images.githubusercontent.com/42504948/45253153-230c6200-b380-11e8-84ea-ad661317de44.png) BODY SENSOR|![2018-09-07 14](https://user-images.githubusercontent.com/42504948/45253172-6c5cb180-b380-11e8-82e5-c4b2a6409403.png) PIEZO SENSOR|![2018-09-07 15](https://user-images.githubusercontent.com/42504948/45253181-b3e33d80-b380-11e8-9995-afaea0064bd9.png) ARUDUINO SENSOR|![2018-09-07 16](https://user-images.githubusercontent.com/42504948/45253193-f147cb00-b380-11e8-9610-2afc2fb1e9fe.png) HEAT AND PRESSURE SENSOR|
|MOVEMENT OF THE MARKER|![2018-09-07 17](https://user-images.githubusercontent.com/42504948/45256251-abefc180-b3b1-11e8-89a0-e449b58ba715.png) SPRINGS|![2018-09-07 18](https://user-images.githubusercontent.com/42504948/45256281-199bed80-b3b2-11e8-8f1a-781d2020bb63.png) SYRINGES|![2018-09-07 19](https://user-images.githubusercontent.com/42504948/45256316-58ca3e80-b3b2-11e8-8d1b-26aaa2703c3e.png) DOOR HOLDERS|![2018-09-07 20](https://user-images.githubusercontent.com/42504948/45256333-96c76280-b3b2-11e8-8e34-095686a27138.png) DIRECT CURRENT|*****|
|MOVEMENT OF THE CYLINDRICAL TUBE|![2018-09-07 21](https://user-images.githubusercontent.com/42504948/45256435-1d307400-b3b4-11e8-8318-a08a4e26578c.png) GEAR|![2018-09-07 22](https://user-images.githubusercontent.com/42504948/45256491-916b1780-b3b4-11e8-84ca-3d3028ee891d.png) DC- MOTOR|![2018-09-07 23](https://user-images.githubusercontent.com/42504948/45256507-d0996880-b3b4-11e8-84df-e30b5304355a.png) PULLEYS|![2018-09-07 24](https://user-images.githubusercontent.com/42504948/45256521-0b030580-b3b5-11e8-808d-d1e892735c95.png) STEERING MECHANISM|******|
|BASE OF THE MACHINE|![2018-09-07 25](https://user-images.githubusercontent.com/42504948/45256533-40a7ee80-b3b5-11e8-99ea-9773ee5b2e24.png) WHEELS|![2018-09-07 26](https://user-images.githubusercontent.com/42504948/45256551-76e56e00-b3b5-11e8-932b-5034c1ab566e.png) RUBBER BUSHES|![2018-09-07 27](https://user-images.githubusercontent.com/42504948/45256562-ae541a80-b3b5-11e8-9922-4f41da9959c6.png) STAND|![2018-09-07 28](https://user-images.githubusercontent.com/42504948/45256571-d8a5d800-b3b5-11e8-898e-741e79ce912b.png) WOODEN LEGS|*****|
|FEEDING OF THE MARKER|GEAR|DIRECT CONNECTION|STEPPER MOTOR|SPRING|******|
|HOLDINGS|![2018-09-07 29](https://user-images.githubusercontent.com/42504948/45256675-71892300-b3b7-11e8-8291-ba40fbf81273.png) HOOK|![2018-09-07 30](https://user-images.githubusercontent.com/42504948/45256690-a301ee80-b3b7-11e8-8f22-862828330981.png) CLIP|
![2018-09-07 31](https://user-images.githubusercontent.com/42504948/45256711-02f89500-b3b8-11e8-98e5-398f4fac0232.png) NUTS AND BOLTS|![2018-09-07 32](https://user-images.githubusercontent.com/42504948/45256726-39ceab00-b3b8-11e8-9b52-3d661b99b7f1.png) RING SHAPE HOLDER|![2018-09-07 33](https://user-images.githubusercontent.com/42504948/45256742-77cbcf00-b3b8-11e8-8bae-858ea584be2e.png) CAPS AND PLUGS|
 
# HOOK-![HOOK FOR CYLINDRICAL TUBE](https://cdn7.bigcommerce.com/s-ohhhz46/images/stencil/2048x2048/products/1357/5630/lacingeye-9508br__39192.1527094815.jpg?c=2)[12]
![HOOK FOR MARKER](https://sc02.alicdn.com/kf/HTB1.kY5IpXXXXbHXFXXq6xXFXXXj/New-2015-shoes-eyelets-and-hooks-for.jpg)[3]  
[fig no.-1-hook for cylindrical tunbe]
[fig no.-2-hook for marker]
# CLIPS
![CLIPS](https://upload.wikimedia.org/wikipedia/commons/9/9a/Binder_clip_-_1.jpg)[14]

# NUTS AND BOLTS
![NUTS AND BOLTS](https://cdn.pixabay.com/photo/2015/05/06/12/34/screw-755183_1280.jpg)[15]
# RING SHAPED HOLDER
![RING SHAPED HOLDER](https://upload.wikimedia.org/wikipedia/commons/thumb/4/42/Lens-ring-gaskets-01.jpg/1200px-Lens-ring-gaskets-01.jpg)[16]
# CUPS AND PLUGS
![CUPS AND PLUGS](https://upload.wikimedia.org/wikipedia/commons/thumb/1/14/Compression_fitting_isolating_valve_15mm_screwdriver_turn.jpg/1920px-Compression_fitting_isolating_valve_15mm_screwdriver_turn.jpg)[17]
![CUPS AND PLUGS]
![diagram](https://user-images.githubusercontent.com/42496070/45230318-1c311100-b2e6-11e8-8176-079a5c837e86.jpg)[18]
[1] DIAGRAM:-CYLINDRICAL DRAWING ROBOT CROSS VIEW. Design [1]


![scanner_20180908_085845](https://user-images.githubusercontent.com/42504948/45249935-942f2380-b346-11e8-923f-bc136832db69.jpg)
[2]design 2

![scanner_20180908_090206](https://user-images.githubusercontent.com/42504948/45249963-1881a680-b347-11e8-91f2-751cfa8825ee.jpg)
[3]design 3


![scanner_20180908_094611](https://user-images.githubusercontent.com/42504948/45250243-aad87900-b34c-11e8-9fa5-4ad8ae5da6c3.jpg)
DESIGN 4

REFERENCES:-
[1]https://marineinsight.com

[2]https://khkgears.net>gear

[3]https://simple.m.wikipedia.org

[4]https://www.newworldencyclopedia.org

[5]https://www.explainthatstuff.com

[6]https://en.m.wikipedia.org

[7]https://www.nepcorp.com

[8]https://en.mwikipedia.org>wiki>piezosensor

[9]https://www.trossenrobotics.com

[10]https://www.google.co.in/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&ved=2ahUKEwicjYygwardAhXCdisKHZnkCQMQjxx6BAgBEAI&url=https%3A%2F%2Fwww.jjrobots.com%2Fsphere-o-bot-assembly-and-user-guide%2F&psig=AOvVaw0bXu2mLYSwN1QVg3ZswBF0&ust=1536465215178047

[11]http://www.genesisventures.us/cylindrical-robot-diagram.html

[12]https://cdn7.bigcommerce.com/s-ohhhz46/images/stencil/2048x2048/products/1357/5630/lacingeye-9508br__39192.1527094815.jpg?c=2

[13]https://sc02.alicdn.com/kf/HTB1.kY5IpXXXXbHXFXXq6xXFXXXj/New-2015-shoes-eyelets-and-hooks-for.jpg

[14]https://upload.wikimedia.org/wikipedia/commons/9/9a/Binder_clip_-_1jpg

[15]https://cdn.pixabay.com/photo/2015/05/06/12/34/screw-755183_1280.jpg

[16]https://upload.wikimedia.org/wikipedia/commons/thumb/4/42/Lens-ring-gaskets-01.jpg/1200px-Lens-ring-gaskets-01.jpg

[17]https://upload.wikimedia.org/wikipedia/commons/thumb/1/14/Compression_fitting_isolating_valve_15mm_screwdriver_turn.jpg/1920px-Compression_fitting_isolating_valve_15mm_screwdriver_turn.jpg

[18]https://user-images.githubusercontent.com/42496070/45230318-1c311100-b2e6-11e8-8176-079a5c837e86.jpg

