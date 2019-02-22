##  Weights assigned to prioritized objectives

Below are the identified and prioritized objectives

1.Safety

2.Cost Efficient

3.Easy to use

4.Rugged

## Assign Weightage for the stated Objectives

Objectives|Weightage 
-|-
Safety|8|
Cost Efficient|7|
Easy to use|5|
Rugged|4|

## PUGH Chart

Objectives|Weightage|Design 1|Design 2|Design 3|Design 4|
-|-|-|-|-|-|
**Safety**|8|Datum|++|+|-|
**Cost efficient**|7|Datum|+|+|-|
**Easy to use**|5|Datum|++|++|--|
**Rugged**|4|Datum|+|+|+|
****+Score****|-|0|37|25|4|
****-Score****|-|0|0|8|25|
**Total**|-|0|37|-17|-21|



Design idea no.2|objective|Score given|Justification|
-|-|-|-
-|Safety|16|When compared to design 1 the parts of design 2 are visible and is externally easy to know the process taking place|
-|Cost efficient|7|Since there is no use of conveyer belt the cost is reduced|
-|Ease of use|10|In design 1 there are chances for two marbles to get stuck but in this design only one marble can enter at a time,also the process is faster compared to design 1|
-|Rugged|4|This machine is more stable when compared to design 1 and externally strong|

***

Design idea no.3|objective|Score given|Justification|
-|-|-|-
-|Safety|8|The materials are strong but the process of sorting is complicated|
-|Cost efficient|7|The cost is reduced as there is no use of conveyer belt|
-|Ease of use|10|The marbles can be easily collected and sensed|
-|Rugged|4|The design is externally strong and stable|

***

Design idea no.4|objective|Score given|Justification|
-|-|-|-
-|Safety|-8|The process of sorting is not visible and is complicated |
-|Cost efficient|-7|The materials are complex and are costly compared to design 1|
-|Ease of use|-10|There are many chances for the marbles to spill and to be collected in their respective boxes|
-|Rugged|4|It is easy to handle and is strong|

## Selected Design 

![781f8569-af07-4415-958d-8c6482a5fcfe](https://user-images.githubusercontent.com/46948960/53085576-3293f780-3529-11e9-8b7f-edd5d9cdfea6.jpg)

The best concept selected is design 2 we fell that it is easy to design this prototype compared to other prototypes. 
It's process is faster,the process is visible to the users and is cost effective.

## Clustering of functions and sub-Functions

![clustering 1](https://user-images.githubusercontent.com/46930615/53216772-af36eb00-367b-11e9-9065-f9a5ba496505.PNG)

## Identified Sub System List

Sl. No|Sub System|
-|-|
1.|Storing unit|
2.|Coding and Sensing unit|
3.|Sorting unit|
4.|Counting unit|

## Component Hierarchy

![capture](https://user-images.githubusercontent.com/46934086/53080342-75040700-351e-11e9-8f08-5b1d733413ce.PNG)

## Interaction details

                                  Sub System 1
-|Sub System 2|Sub System 3|Sub System 4
-|-|-|-|
Energy Interaction|Yes|Yes|Yes|
Data Interaction|No|No|No|
Material Interaction|Yes|No|No|
Spatial Interaction|Yes|no|no|

### Explanation

The electrical energy is required for driving the marbles from storing area to coding unit and also to transfer marbles to counting area.No data interaction is needed between storing and other three units. Marbles which are materials must be transferred to coding and sensing unit.There is translational movement of marbles from storing to sorting area.




                                 Sub System 2
-|Sub System 1|Sub System 3|Sub System 4
-|-|-|-|
Energy Interaction|Yes|Yes|No|
Data Interaction|No|Yes|No|
Material Interaction|Yes|Yes|No|
Spatial Interaction|No|Yes|no

### Explanation
Electrical energy is required for storing,coding sensing and counting.Data or code is required sense and sort the marbles.Marbles must be transferred from sub system 2 to 3 and 4 inorder to sort and count the number of marbles.There will be spatial interaction between sorting plane,sensors and display of number of marbles.The marbles are rotated and are placed in front of sensors for sensing.


                           Sub System 3
-|Sub System 1|Sub System 2|Sub System 4
-|-|-|-|
Energy Interaction|No|Yes|Yes|
Data Interaction|No|Yes|Yes|
Material Interaction|No|Yes|No|
Spatial Interaction|No|Yes|Yes|

### Explanation
Data on which marbles are sorted is even required for counting and storing based on color. Marbles has to transferred for sorting after sensing color.

       


                           Sub System 4
-|Sub System 1|Sub System 2|Sub System 3
-|-|-|-|
Energy Interaction|No|Yes|Yes|
Data Interaction|No|Yes|No|
Material Interaction|No|No|No|
Spatial Interaction|No|No|Yes|


### Explanation
Energy interaction is needed only between  2 and 3 and 3 sub units to sense,sort and display the number of marbles.Data interaction is needed between 2 and 4 sub unit tom display total count of marbles with respected to different colors.Spatial interaction will be there between 4 and 3 sub unit.