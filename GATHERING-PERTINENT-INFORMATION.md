# GATHERING PERTINENT INFORMATION:

## CYLINDRICAL DRAWING ROBOT.
   
##  Information:


This is the machine which can make varieties of designs on cylindrical tube.The components used are-
stepper motor, cylindrical objects, marker, nut and bolts,pen holder,PCB or bread board,power supply,servo motors,soldering wire,screw driver, drilling machine,software like-arduino IDE,dc motor

matlab with arduino.


# STEPPER MOTOR:


![stepper motor](https://upload.wikimedia.org/wikipedia/commons/thumb/8/83/Nema_17_Stepper_Motor.jpg/1200px-Nema_17_Stepper_Motor.jpg) 

FIG.1.-STEPPER MOTOR[1]


                     
A 'Stepper motor' or or 'Step motor' is a brushless DC electric motor that divides a full rotation into 
         
a number of equal steps.The motors position can then be commanded to move and hold at one of 

these steps without any position sensor for feedback (an open-loop controller)'as long as the 

motor is carefully sized to the application in respect to torque and speed.


Stepper motor is a specially designed DC motor that can be driven by giving excitation 

pulses to the phase vindings they cannot be driven by just connecting the positive and 

negative leads of the power supply the motor moves in steps according to this sequence.  
            
        
![stepper motor](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT5hJgr3bBvLQBUwAkAQPp7tX5amJEUzDylHCJCOOa_iNowaO7u)           
FIG.2.-STEPPER MOTOR[2]


A 'stepper motor' is an electromechanical device. It converts electrical power into mechanical power.

the motor's position can be controlled accurately without any feedback mechanism' as long as the 

motor is carefully sized to the application. Stepper motor's are similar to switched reluctance motors.


                                                 
# BREAD BOARD                                          

![bread board](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5a/Final_render_pic_on_breadboard.png/1200px-Final_render_pic_on_breadboard.png)
 

FIG.3.-BREAD BOARD[3]


A 'BREAD BOARD' is a construction base for prototyping of electronics. Originally it was literally a 

a bread board, a polished piece of wood used for slicing bread. In the 1970's the solderness bread 

board (a.k.a, plugboard,a terminal array board) became available and nowadays the term 

'breadboard' is commonly used to refer to these.Because the solderness bread board does 

not require soldering' it is reusable. This makes it easy to use for creating temporary 

prototypes and experimenting with the circuit design.For this reason, solderness breadboard 

types did not have this property. A strip board(veroboard) and similar prototyping printed 

circuitboards,which are used to build semi-permanent soldered prototypes or one -off's cannot 

easily be refused. A veriety of electronic systems maybe prototyped by using bread boards,from 

small analog and digital circuits to complete central processing units(cpu's).


'Bread board' is a great tool to design and test your circuits. You do not need to solder wires and 

components to make a circuit while using a bread board. It is easier to mount components and 

refuse them.Since,components are not soldered you can change your circuit design at any point 

without any hassle.


In electronics,prototyping is required'which can be done using the soldering procedure.But it is not 

economical, not reusable and causes loss of electrical and electronics components.Prototyping can 

be defined as creating a sample of a product or circuit for testing,analyzing which is used for 

enhancing original product or circuit.In this prototyping process'the components are connected  

together by melting or using filler metal which is having a low melting point compared to adjoining 

metals.

# DC MOTOR
   A DC MOTOR is any of a class of rotary electrical machines that converts direct current electrical energy into mechanical energy .The most common type rely on the forces produced by magnetic fields.

                    
# SERVO MOTOR

![servo motor](https://upload.wikimedia.org/wikipedia/commons/d/d2/Servomotor_01.jpg)                   
FIG.4.-SERVO MOTOR[5]                                              



A servo motor is a rotary actuator or linear actuator that allows for precise control of
 
angular or linear position ,velocity and acceleration.It consists of a suitable motor

coupled to a sensor for position feedback.Servo motors are used in application such as

robotics,CNC machinery or automated manufacture



 This error signals acts as the input for motor  and motor starts rotating .Now motor
 
 shaft is connected with potentiometer as the motor rotates so the potentiometer and
 
 it will generate a signal. So as the potentiometers angular position changes,its
 
 output feedback signal changes.



A servo motor is a close-loop servo mechanism that uses position feedback to control its motion
 
and final position.The input to its control its signal(either analogue or digital)representing 

the position commanded for the output shaft.The motor is paired with some type of encoder

to provide position and speed feedback.In the simplest case, only the position is measured.The

measured position of the output is compared to the command position, the external input to the 

controller.If the output position differs from that required,an error signal is generated which

then causes the motor to rotate in either direction ,as needed to bring the output shaft to the

appropriate position.As he position approach,the error signal reduces to zero and the motor
 
stops.The very simplest servomotors use position-only sensing via a potentiometer and bang-bang
 
control of their motor, the motor always rotates at full speed (or is stopped).This type of
 
servomotor is not widely used in industrial motion control but it forms the basis of the
 
simple and cheap servos used for radio-controlled models.More sophisticated servomotors use

optical rotary encoders to measure the speed of the output shaft and a variable-speed drive
 
to control the motor speed.Both of these enhancements,usually in combination with a PID 

control algorithm, allow the servomotor to be brought to its commanded position more quickly
 
and more precisely,with less overshooting.        
           

# ARDUINO DEVELOPMENT BOARD:

![arduino ide](https://upload.wikimedia.org/wikipedia/commons/thumb/1/16/Arduino_ftdi_chip-2.jpg/800px-Arduino_ftdi_chip-2.jpg)
FIG.5.-ARDUINO CHIP[7]
   
                                       
It consists of both a physical programmable circuit board(often referred to as 

microcontroller) and a piece of software, or IDE (INTEGRATED DEVELOPMENT
 
ENVIRONMENT)that runs on your computer,used to write and upload code to the physical 

board. 


THE ARDUINO INTEGRATED DEVELOPMENT ENVIRONMENT(IDE) is a cross-platform application (for
 
windows, macos,linux) that is written in the programming language JAVA.It originated from
 
the IDE for the languages PROCESSING and WIRING. It includes code editor with features
 
such as text cutting and pasting ,searching and replacing text ,automatic indenting,
 
brace matching ,and syntax highlighting, and provides simple one-click mechanism to 

compile and upload programs to an Arduino board. It also contains a message area , a text
 
console, a toolbar with buttons for common functions and a hierarchy of operation menus.

The source code for the IDE is released under the GNU, (GENERAL PUBLIC LICENSE ) 
                                 
The Arduino IDE supports the languages C and C++ using special rules of code

structuring.The Arduino IDE supplies a software liabary from the wiring project,which 

provides many common input and output procedures.User-written code only requires two 

basic functions,for starting the sketch and the main program loop,that are complied and
 
linked with a program stub main() into an executable cyclic executive program with the 

GNC TOOL CHAIN also included with the IDE distribution.The Arduino IDE employs the 

program arduino to convert the executable code into a text file in hexadecimal 

encoding that is loaded into the Arduino board by a loader program in the board's
 
firmware    
       

                                
 Arduino is an open-source electronics platform based on easy to use hardware and software
 
 Arduino boards are able to read inputs-light on a sensor, a finger on a button,or a
 
 twitter message-and turn it into an output-activating a motor, turning on an LED,public
 
 sheet something online     
 

# EGG BOT



As the name implies,the egg bot can create a graphic image,drawing or photograph on an 

cylindrical objects.You can create egg resembling the family members and have fun separating

"good eggs"from the bad eggs.Other holiday uses include decorating christmas ornaments

 and etching mini pumpkins .Advanced users can put designs on wine glasses substituting an 

engraving tool for pen,you can create designs in hard objects designs .

You may use  just any round or egg shape object between 1.25"  and 4.25"in diameter .

# RACK AND PINION MECHANISM

   A rack is a type of linear actuator that comprises a pair of gears which convert rotational motion into linear motion.


# PRINTING MECHANISM:-
The inked plate presses onto a soft  roller transferring the printed images onto it then the roller presses against the printing surface so instead of the press directly printing the surface the printed image is first offset to the roller and only then transferred across
![PRINTING MECHANISM](https://upload.wikimedia.org/wikipedia/en/9/96/Fab%40Home_Model_2_3D_printer.jpg)

# SENSORS
It is a device that detects and responds to some type of input to physical environment.the  specific input could be light ,heat, motion,moisture,pressure or any of great number of other environment phenomena the output is generally a signal that is converted to human readable display at the sensor location or transmitted electronically over anetwork for reading or further processing
![SENSORS](https://upload.wikimedia.org/wikipedia/commons/d/de/%D0%A0%D0%BE%D0%B1%D0%BE%D1%82%D0%B8%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D1%96_%D0%B4%D0%B0%D1%82%D1%87%D0%B8%D0%BA%D0%B8.jpg)

# TABLE.1. INFORMATION COLLECTED BY VARIOUS SOURCES.



|SL.NO|COMPONENTS OR PARTS USED| MECHANISM/WORKING PRINCIPLE IDENTIFIED|LINKS|
|-----|------------------------|---------------------------------------|-----|
|     |ELECTRONICS |MECHANICAL |                                       |     |
|-----|------------------------|---------------------------------------|-----|
|1.   |STEPPER MOTOR           | IT CONVERTS ELECTRICAL POWER INTO MECHANICAL POWER|(https://www.elprocus.com/stepper-motor-types-advantages-applications/)  |
|2.   |BREAD BOARD  | SOLDERING PROCEDURE |(https://www.elprocus.com/a-brief-on-breadboard-basics-and-connections/)|
|3.|SERVO MOTOR|A close-loop servo mechanism that uses position feedback to control its motion and final position|(https://en.wikipedia.org/wiki/Servomechanis|
|4.|AURDUINO IDE|SOFTWARE|(https://en.wikipedia.org/wiki/Arduino#IDE)|
|5.|EGG BOT|DRAWS DESIGN|(http://shop.emscdn.com/sites/eggbot/ebdlx_1600-2.jpg)|


# ESTIMATED RATES OF COMPONENTS:-


|SL.NO|COMPONENTS|ESTIMATED COST (RS)|
|-----|----------|-------------------|
|1.|STEPPER MOTOR|550|
|2.|BREAD BOARD|450|
|3.|SERVO MOTOR|325|
|4.|AURDUINO UNO|480|
|5.|CIRCUIT BOARD|450|
|6.|NUT AND BOALTS|100|
|7.|WIRES|100|
|8.|SOLDERING WIRE|80|
|9.|DRILLING MACHINE|314|
|10.|SCREW DRIVER|50|
|11.|MARKERS|20|


                

## REFERENCES :-

[1].INFORMATION ABOUT CYLINDRICAL ROBOT-THE LINK USED IS(https://www.instructables.com/id/Drawing-Robot/)

[2] STEPPER MOTOR-THE LINK USED IS(https://en.wikipedia.org/wiki/Stepper_motor)

[3] STEPPER MOTOR WORKING PRINCIPLE-THE LINK USED(https://embedjournal.com/stepper-motors-introduction-and-working-principle/)

[4] STEPPER MOTOR MECHANISM-THE LINK USED(https://www.elprocus.com/stepper-motor-types-advantages-applications/)

[5]  BREAD BOARD-THE LINK USED(https://en.wikipedia.org/wiki/Breadboard)

[6] BREAD BOARD WORKING PRINCIPLE-THE LINK USED(https://www.engineersgarage.com/insight/how-breadboard-works)

[7] BREAD BOARD MECHANISM-THE LINK USED(https://www.elprocus.com/a-brief-on-breadboard-basics-and-connections/)

[8] SERVO MOTOR-THE LINK USED(https://en.wikipedia.org/wiki/Servomotor)

[9] SERVO MOTOR WORKING PRINCIPLE-THE LINK USED(https://circuitdigest.com/article/servo-motor-basics)

[10] SERVO MOTOR MECHANISM-THE LINK USED(https://en.wikipedia.org/wiki/Servomechanism)[5].

[11] ARDUINO IDE-THE LINK USED(https://learn.sparkfun.com/tutorials/what-is-an-arduino)

[12] ARDUINO IDE WORKING PRINCIPLE-THE LINK USED(https://en.wikipedia.org/wiki/Arduino#IDE)

[13] ARDUINO IDE MECHANISM-THE LINK USED(https://www.arduino.cc/)

[14] EGG BOT-THE LINK USED(https://www.jameco.com/Jameco/workshop/productnews/egg-bot.html)

[15]  STEPPER MOTOR-THE LINK USED:-
(https://upload.wikimedia.org/wikipedia/commons/thumb/8/83/Nema_17_Stepper_Motor.jpg/1200px-Nema_17_Stepper_Motor.jpg) [1]

[16] STEPPER MOTOR DIAGRAM-THE LINK USED(https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT5hJgr3bBvLQBUwAkAQPp7tX5amJEUzDylHCJCOOa_iNowaO7u ) [2]

[17] BREAD BOARD-THE LINK USED
(https://upload.wikimedia.org/wikipedia/commons/thumb/5/5a/Final_render_pic_on_breadboard.png/1200px-Final_render_pic_on_breadboard.png) [3]

[18] BREAD BOARD DIAGRAM-THE LINK USED(https://cdn.pixabay.com/photo/2013/07/12/18/41/technology-153709_960_720.png) [4]

[19]  SERVO MOTOR-THE LINK USED(https://upload.wikimedia.org/wikipedia/commons/d/d2/Servomotor_01.jpg) [5]

[20] SERVO MOTOR DIAGRAM-THE LINK USED(https://upload.wikimedia.org/wikipedia/commons/3/3e/3D-Schnittmodell_einer_Motorspindel.png) [6]

[21]  ARDUINO IDE-THE LINK USED(https://upload.wikimedia.org/wikipedia/commons/thumb/1/16/Arduino_ftdi_chip-2.jpg/800px-Arduino_ftdi_chip-2.jpg) [7]

[22] ARDUINO IDE PROGRAMMING PRINCIPLE-THE LINK USED IS(https://upload.wikimedia.org/wikipedia/commons/7/7d/Arduino_Uno_Upload.png) [8]

[23] EGG BOT-THE LINK USED(http://shop.emscdn.com/sites/eggbot/ebdlx_1600-2.jpg) [9]

[24] PRINTING MECHANISM:- THE LINK USED IS(https://upload.wikimedia.org/wikipedia/en/9/96/Fab%40Home_Model_2_3D_printer.jpg)
(https://www.explainthatstuff.com/how-printing-works.html)

[25] SENSORS- THE LINK USED IS (https://whatis.techtarget.com/definition/sensor)(https://upload.wikimedia.org/wikipedia/commons/d/de/%D0%A0%D0%BE%D0%B1%D0%BE%D1%82%D0%B8%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D1%96_%D0%B4%D0%B0%D1%82%D1%87%D0%B8%D0%BA%D0%B8.jpg0_)

[26] Egg bot working on a pool :Leighton Jones: published on June 14,2012:- 
https://www.youtube.com/watch?v=YLS2vd2dFz0 : it shows all about how the egg bot works and also it helped
to gain knowledge about our upcoming model which can easily design on cylindrical tube.

[27] LATHE MACHINE OPERATION:-BY MmmutGorakhpur :-published onAug 26 2015 :-
https://www.youtube.com/watch?v=XXpOwsD0fWM :- this vedio provides us the knoeledge of loading and unloading of 
Cylindrical tubes and Marker.

[28] FLEXO PRINTING MACHINE:- By Eric meng:-Published on nov 24 2014 :-
https://www.youtube.com/watch?v=oghks2rv_Ik:- Tihs vedio provides us the informaton about rotating the shft or the 
Cylindrical tube:-

[29]  CONTROLLING STEPPER MOTOR WITH TIME SENSITIVE LOOPS :- BY PHILO MECH :- Published on Jan 26 2015 
https://www.youtube.com/watch?v=YGWSpHJcd6Q:-
this vedio helps us to gain knowledge on how to use stepper motor in our model, through which we can rotate the 
cylindrical tube when it is done designing on one side, moving to the next side of the tube.
 
[30] CONVERTING ROTATION TO ROTARY AND LINEAR RECIPROCATING MOTION- INSPIRE INKOGNITO-PUBLISHED ON-NOV 11 2015
(https://youtu.be/FnjQEXBqYdY)   







                                   
                  