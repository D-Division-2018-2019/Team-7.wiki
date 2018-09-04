# USE CASE DIAGRAM

## _PROBLEM DEFINATION : 
"Design a cylindrical drawing robot which can make styles and patterns which are to be created on cylindrical tube. It should make the designs automatically, it should be safe to use, it should 
finish designing in given time, it should be portable to use, it should design the given pattern.
The size of the object given is 20 cm in length, 6 cm in diameter, the budget of the machine should 
not exceed Rs.4000,it should be portable,it should make designs with markers,it should work 
continuously for 3 hrs , and the machine should be small as possible.The machine should design 
the pattern which will take the input from the computer, it must work automatically based on 
given orders, it should move automatically , it must indicate the processes.

# Use case diagram 


![use case](https://user-images.githubusercontent.com/42585095/45021380-41700780-afe6-11e8-8061-a12a9c179eba.png)


                    
# USE CASE TABLE

USER NUMBER|PROCESS TO BE DONE|OUTPUT 
-----------|------------------|------
OPERATOR|LOADING OF CYLINDRICAL TUBE AND MARKER|****
USER|GIVING INPUT TO COMPUTER AS DESIGN|COLLECTING DESIGNED CYLINDRICAL TUBE
OPERATOR|UNLOADING OF CYLINDRICAL TUBE AND MARKER|DESIGNED CYLINDRICAL TUBE
## LOADING OF CYLINDRICAL TUBE AND MARKERS

SL.NO|USER|MACHINE
-----|----|-------
1|LOADING OF TUBE|ACCEPTS OR ADJUSTS THE TUBE IN HOLDER
2|LOADING OF MARKERS|HOLDS THE MARKER IN HOLDER


## INPUT TO COMPUTER

SL.NO|USER|MACHINE
-----|----|-------
1|GIVES INPUT TO COMPUTER|1. COMPUTER ACCEPTS THE DESIGN
*|                       |2. MACHINE TAKES THE INPUT FROM COMPUTER
*|                       |3. DESIGNS THE PATTERN ON CYLINDRICAL TUBE
*|COLLECTS THE DESIGNED CYLINDRICAL TUBE|

## UNLOADING OF CYLINDRICAL TUBE

SL.NO|USER|MACHINE
-----|----|-------
*|****|MACHINE UNLOADS THE TUBE
*|COLLECTING THE TUBE|****
*|****|MACHINE UNLOADS THE MARKER
*|COLLECTING THE MARKER|****

# INPUT AND OUTPUT OF THE SYSTEM REPRESENT IN BLACK BOX

INPUT|OUPUT
-----|-----
ENTERING THE INPUT DESIGN|TUBE WILL SELECT THE DESIGN
LOADING OF MARKER AND TUBE|MARK THE DESIGN ON TUBE OR DRAWS THE DESIGN AND GIVES THE RESULT

# THE OTHER FUNCTIONS OF THE SYSTEM ARE

* READING AND INPUT DESIGN(PATTERN)
* DESIGNING THE PATTERN ON TUBE WITH MARKER
* LOADING AND UNLOADING OF  CYLINDRICAL TUBE
* LOADING AND UNLOADING OF MARKER
* GIVES THE OUTPUT WITH DESIGN

# THE ACTIONS PERFORMED BY USERD WITH THE DIFFERENT FUNCTIONS

FUNCTION 1|FUNCTION 2|FUNCTION 3
----------|----------|----------
ACCEPTING THE DESIGN|HOLDING OF CYLINDRICAL TUBE|UNLOADING OF CYLINDRICAL TUBE
MACHINE ACCEPTING THE INPUT FROM THE COMPUTER|REVOLVING OF CYLINDRICAL TUNE OR ROTATING OF CYLINDRICAL TUBE|UNLOADING OF THE MARKER
DESIGNS THE PATTERN|HOLDING MARKER AND MOVEMENT OF THE MARKER|

# MORPHOLOGICAL CHART

FUNCTION|MEAN 1|MEAN 2|MEAN 3|MEAN 4
--------|------|------|------|------
DRAWING THE DESIGNS|COMPUTER|MOBILE|
 





