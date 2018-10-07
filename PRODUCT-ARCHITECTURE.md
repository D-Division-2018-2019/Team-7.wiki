# PRODUCT ARCHITECTURE


# Clustering:

![use case 2](https://user-images.githubusercontent.com/42585095/46578480-48dc6380-ca1f-11e8-8c2d-7664abd1e0ec.png)





SUBSYSTEMS LIST

|Sr.no|Functions|Sub functions|
|-----|---------|------------|
|1.|MARKER MOVEMENT|Feeding the marker,Vertical movement of the marker|
|2.|CYLINDRICAL TUBE MOVEMENT| Clockwise and Anticlockwise Rotation and Horizontal movement|
|3.|INPUT FROM THE COMPUTER|Coding,Arduino with matlab|



INTERACTIONS

|ENERGY INTERACTIONS|                                  |
|------------------|-----------------------------------|
|                  |Movement of cylindrical tube,Power.
|                  |Movement of Marker,Motor.|
|                  |Feeding of marker,Motor.|
|                  |Preparing Design,Motor.| 
                    
                   

|DATA INTERACTIONS|                                       |
|----------------|---------------------------------------|  
|                |Indication,Loading of cylindrical tube.|               
|                |Indication,Loading of marker.|
|                |Input signal,Movement of marker|
|                |Input signal,Movement of cylindrical tube|

|MATERIAL INTERACTIONS|                           |
|--------------------|---------------------------|
|                    |Cylindircal tube, Holdings.|             
|                    |Marker,Holdings.|
|                    |Cylindrical tube,Marker|

# CYLINDRICAL UNIT :-
|FIXING THE CYLINDRICAL TUBE|CLOCKWISE AND ANTICLOCKWISE MOVEMENT OF CYLINDRICAL TUBE|HORIZONTAL MOVEMENT|
|---------------------------|--------------------------------------------------------|--------------------|
|MATERIAL|1|0|0|
|DESIGN|0|1|1|
|ENERGY|0|1|1|
|SPACIAL ARRANGEMENT|0|0|0|

# JUSTIFICATION :-
* CLOCKWISE AND ANTICLOCKWISE MOVEMENT
* DATA AND ENERGY INTERACTIONS
* DATA TRANSFER TAKES PLACE FROM CODING(INPUT)TO THE MACHINE
* POWER IS SUPPLIED THROUGH WHICH THE CYLINDRICAL TUBE IS ROTATING

# MARKER UNIT :-
|************|VERTICAL MOVEMENT|LINE|
|------------|-----------------|----|
|MATERIAL|0|0|
|DESIGN|1|1|
|ENERGY|1|1|
|SPECIAL ARRANGEMENT|0|0|

# JUSTIFICATION:-
DATA AND ENERGY INTERACTIONS ARE RESPONSIBLE FOR MOVEMENT OF THE MARKER

# INPUT UNIT:-
|***********|CODING|
|-----------|------|
|MATERIAL|0|
|DESIGN|1|
|ENERGY|1|
|SPECIAL ARRANGEMENT|0|

# JUSTIFICATION :-
DATA AND ENERGY INTERACTIONS USED FOR CODING













