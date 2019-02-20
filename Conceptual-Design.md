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

![781f8569-af07-4415-958d-8c6482a5fcfe](https://user-images.githubusercontent.com/46948960/53085576-3293f780-3529-11e9-8b7f-edd5d9cdfea6.jpg)

### Design 3


![ii](https://user-images.githubusercontent.com/46956616/53079891-6ec15b00-351d-11e9-9931-1681b54244b4.jpg)




### Design 4
![uu](https://user-images.githubusercontent.com/46956616/53079903-73860f00-351d-11e9-823e-d217bf186c4b.jpg)

