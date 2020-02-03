# CONCEPTUAL DESIGN AND PRODUCT ARCHITECTURE


## Establishing Functions


|Sl. No.|Functions|
|-------|---------|
|1.|Store the drill bits properly according to their size|
|2.|Identification of the user|
|3.|Dispense the drill bits one by one|
|4.|Provision to take the size of the drill bit as the input|
|5.|Platform to hold the dispensed drill bits|
|6.|Warning when the drill bits are less in number|
|7.|It should be portable|
|8.|Should display the details of the user who has not returned the drill bits at the end of the day(closing hours)|
|9.|Proper provisions to refill the machine|
|10.|Provision to return the drill bits into the machine and notify that the product is returned| 
# Function Tree
![Screenshot (3)](https://user-images.githubusercontent.com/59868812/73515332-ed579580-441a-11ea-934e-2a86a2a99f39.png)
# Function Clustering
![Screenshot (5)](https://user-images.githubusercontent.com/59868812/73587617-450e0380-44e4-11ea-958a-bfae0e67861c.png)
# Sub systems identified
1. Identification information gathering unit.
1. Storing unit.
1. Dispensing unit.
1. Notifying unit.
![Screenshot (12)](https://user-images.githubusercontent.com/59868812/73649925-e2b13080-46a6-11ea-85ba-4495f73a8dda.png)
# Concept generation
## Concept 1
![](https://github.com/M-Division-2019-20-Even/Repo-15/blob/master/IMG_20200203_170856.jpg)
## Concept 2
![](https://github.com/M-Division-2019-20-Even/Repo-15/blob/master/IMG_20200203_170925.jpg)
## Concept 3
![](https://github.com/M-Division-2019-20-Even/Repo-15/blob/master/IMG_20200203_172838__01.jpg)
## Concept 4
![](https://github.com/M-Division-2019-20-Even/Repo-15/blob/master/IMG_20200203_175426__01.jpg)
# Concept selection
## Weitage to objectives
|Sl.no|Objectives|Weightages|
|-----|----------|----------|
|1.|Authentication|7|
|2.|Storing and dispensing|9|
|3.|Cost|6|
|4.|Notification|7|
|5.|Portability|4|
# Pugh chart
|Objectives|Concept 1|Concept 2|Concept 3|Concept 4|
|----------|---------|---------|---------|---------|
|Authentication|0|Datum|0|0|
|Storing and dispensing|+|Datum|+|++|
|Cost|+|Datum|-|+|
|Notification|0|Datum|0|0|
|Portability|+|Datum|+|++|
|+Score|19|0|13|32|
|-Score|0|0|6|0|
|Total|19|0|7|32|
## Justification
|Concepts|Objectives|Score Given|Justification|
|--------|----------|-----------|-------------|  
|Concept 1||||
||Authentication|0|When compared to datum it is having same weightage.|
||Storing and dispensing|+|It is easy to store and dispense.|
||Cost|+|It requires much expensive parts.|
||Notification|0|When compared to datum it is having same weightage.|
||Portability|+|It is easy to carry.|
|Concept 2||||
||Authentication|Datum||
||Storing and dispensing|Datum||
||Cost|Datum||
||Notification|Datum||
||Portability|Datum||
|Concept 3||||
||Authentication|0|When compared to datum it is having same weightage.|
||Storing and dispensing|+|It is easier than datum.|
||Cost|-|It does not requires costly materials.|
||Notification|0|When compared to datum it is having same weightage.|
||Portability|+|It is easy to carry.|
|Concept 4||||
||Authentication|0|When compared to datum it is having same weightage.|
||Storing and dispensing|++|It is simple to store and dispense than all the other alternatives.|
||Cost|+|It requires standard materials like piston.|
||Notification|0|When compared to datum it is having same weightage.|
||Portability|++|It is very easy to carry.|
## Selected design
![](https://github.com/M-Division-2019-20-Even/Repo-15/blob/master/IMG_20200203_175426__01.jpg)
