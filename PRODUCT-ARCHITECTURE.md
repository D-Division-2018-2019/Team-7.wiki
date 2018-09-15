# PRODUCT ARCHITECTURE

# Clustring:
![glass box](https://user-images.githubusercontent.com/42585095/45227860-6084c880-b276-11e8-9212-90bc498572ec.png)

Function 1:
![function 1](https://user-images.githubusercontent.com/42504948/45581536-900e8300-b8bd-11e8-9bc2-41d79f688898.png)

Function 2:
![function 2](https://user-images.githubusercontent.com/42504948/45581545-b2a09c00-b8bd-11e8-9918-11f3d6a1e3af.png)

Function 3:
![function 3](https://user-images.githubusercontent.com/42504948/45581554-d8c63c00-b8bd-11e8-8266-df4620fb9ac1.png)

SUBSYSTEMS LIST

|Sr.no|Functions|Subfunctions|
|-----|---------|------------|
|!.|Loading of cylindrical tube|Indication, accepted by the machine|
|2.|Input design from computer|Accepting the design,Flow of design|
|3.|Marker|Indication,Loading of marker accepted by machine|
|4.|Designing process system|Movement of cylindrical tube,Movement of marker,Feeding the marker,Preparing the design|

INTERACTIONS

|Energy interaction|Movement of cylindrical tube,Power.|
|------------------|-----------------------------------|
|                   |Movement of Marker,Motor.|
|                   |Feeding of marker,Motor.|
|                    |Preparing Design,Motor.| 
                    
                   

|DATA INTERACTION|Indication,Loading of cylindrical tube.|
|----------------|---------------------------------------|                 
|                |Indication,Loading of marker.|
|                |Input signal,Movement of marker|
|                |Input signal,Movement of cylindrical tube|

|MATERIAL INTERACTION|Cylindircal tube, Holdings.|
|--------------------|---------------------------|
|                     |Marker,Holdings.|
|                    |Cylindrical tube,Marker|

# JUSTIFICATION CHART:-
|DESIGN NO|OBJECTIVES|SCORE GIVEN|JUSTIFICATIONS|
|---------|----------|-----------|---------------|
|1|SAFETY|++|IT IS MUCH SAFER THAN OTHER DESIGNS|
|--|SIZE OF THE MACHINE|++|IT IS MUCH EASIER TO PORTABLE THE MACHINE AND IT IS SMALLER THAN OTHER MODELS|
|--|COST|++|IT IS MUCH CHEAPER THAN OTHER OTHER DESIGNS AS IT REQURIES LESS COMPONENTS|
|--|TIME OF PREPARING DESIGN|++|IT IS EASY TO ROTATE THE CYLINDRICAL TUBE HORIZONTALLY|
|2|SAFETY|DATUM|----|
|--|SIZE OF THE MACHINE|--|---|
|--|COST|---|---|
|3|SAFETY|+|IT IS SAFER THAN THE DATUM|
|--|SIZE OF THE MACHINE|-|IT OCCPIES MORE SPACE THAN OTHER DESIGNS
|--|COST|+|IT IS MUCH CHEAPER THEN DATUM
|--|TIME OF PREPARING DESIGN|IT IS A DIFFICULT TO MOVE THE MARKER WITH PLATE VERTICALLY
|4|SAFETY|+|IT IS SAFER THAN THE DATUM
|--|SIZE OF THE MACHINE|+|IT OCCUPIES LESS SPACE THAN DATUM
|--|COST|-|IT IS MUCH COSTLY THAN DATUM
|--|TIME OF PREPARING DESIGN|-|IT TAKES MUCH TIME TO ROTATE THE TUBE
