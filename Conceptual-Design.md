# Problem Definition

Design a sorting machine which is safe, cost-efficient, easy to use and rugged in nature.The size of the marble should be around 2 to 3 cm in diameter.The machine should be able to work for at least 3 hours continuously and sense 3-4 colors.The size of the machine should be around 50-60 cm. It should indicate the process of completion after each segregation and store them accordingly.Lastly,it should be able to count the number of marbles pertaining to each color after storing them. 

## Black Box

<img width="598" alt="dd" src="https://user-images.githubusercontent.com/46956616/52642985-14fbd800-2f02-11e9-92b1-df7968339017.PNG">

## Main Functions

1. Storing
2. Coding and Sensing
3. Sorting
4. Counting

## User Interaction-System Behaviour

### 1.Storing

User Interaction| System behaviour
-|-
-|Indicate container is empty
Load marbles|-
-|Processes to sorting area


### 2.Coding and Sensing

User Interaction| System Behaviour
-|-
-|Senses the color
-|Verifies the color

### 3.Sorting

User Interaction|System Behaviour
-|-
-|Sorts the marbles
-|Stores the sorted marbles

### 4.Counting

User Interaction|System behaviour
-|-
|-|Counts the number of sorted marbles based on color|
|-|Indicates the number of sorted marbles|
|-|Indicates the process of completion|
|Collects the sorted marbles|-|


![](https://user-images.githubusercontent.com/46930615/52632493-bcb7dc80-2ee7-11e9-961c-6cbb1d9cf16e.PNG)


#  Glass box

![glass box](https://user-images.githubusercontent.com/46948960/52631675-6b0e5280-2ee5-11e9-883f-9aa32daf2d8c.PNG)

## Morphological chart

|Main Funtions|Mean 1|Mean 2|Mean 3|Mean 4|
|-|-|-|-|-|
Storing|Box|Pipe|Bowl|Lanes|
Coding and Sensing| RGB color|OEM senser|Chromatic aberration|TCS34725
Sorting|Servo motors|Slider|Robotic arm| Manual|
Counting|Manual counting|LED display|Beep sound|Digital|

## Conceptual Design   

### Design 1

![img-20190220-wa0013](https://user-images.githubusercontent.com/46956616/53075517-6106d800-3513-11e9-80aa-0ec61de24100.jpg)



### Design 2

![img-20190220-wa0014 1](https://user-images.githubusercontent.com/46956616/53075523-63693200-3513-11e9-8083-58421dc0326b.jpg)
	

### Design 3


![img-20190220-wa0011](https://user-images.githubusercontent.com/46956616/53075526-67954f80-3513-11e9-92c1-59f37306da33.jpg)





### Design 4


![jsuhquhs](https://user-images.githubusercontent.com/46956616/53075508-59dfca00-3513-11e9-8bab-f51072d1342b.jpg)