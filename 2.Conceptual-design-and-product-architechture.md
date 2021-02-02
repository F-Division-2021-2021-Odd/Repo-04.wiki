# Conceptual Design And Product Architechture

## 2.1 Establish Functions
Step 1: Prepare a list of design functions

          Table 5: Identified Functions
|SL NO.| FUNCTIONS |
|------|-----------|
|1|It should dispense nuts
|2|Indicate that process has been completed to the user
|3|Detect the exact types of nuts and bolts required
|4|Hold the nuts and bolts
|5|It should have a security system
|6|It should have a refill system
|7|It should have an on/off indicator
|8|Hold the dispensed nuts and bolts

### Problem Defination Version 2.2

  _Design an automated nuts and bolts dispenser which dispenses atleast 5 nuts and bolts per minute and should be friendly in nature. The machine should 
  be under 2 kg of weight and around 1.5 ft. x 1.5 ft. x 1.5 ft. It should be noted that the machine should be Semi-automatic,portable,hygenic,user 
  friendly,work for atleast 3 hours a day and should not cost more than Rs 4000.The machine should also come with security and a refill system. It should
  indicate if the it is switched on or off and hold the dispensed nuts and bolts_   


## 2.3 Basic components
|SL NO.|COMPONENTS| Image|
|------|----------|------|
|1|DC-DC LM2596 Buck Converter|<img src="https://5.imimg.com/data5/NU/WM/MY-2/lm2596-dc-dc-buck-converter-step-down-power-module-500x500.jpg" width="100">|
|2|16×2 LCD|<img src="https://www.elementzonline.com/image/cache/catalog/data/products/DISPLAY/LCD%20display/16x2%20LCD%20DISPLAY%20BLUE-500x500.jpeg" width="100">|
|3|360 Degree Continuous Rotation Servo Motor|<img src="https://images-na.ssl-images-amazon.com/images/I/519vOLnRQhL._SL1001_.jpg" width="100">
|4|Stepper Motor NEMA 17|<img src="https://www.diyelectronics.co.za/store/60/nema-17-stepper-motor-168a-42-kg-cm.jpg" width="100">
|5|A4988 Stepper Motor Driver|<img src="https://www.openimpulse.com/blog/wp-content/uploads/2017/01/Green-A4988-Stepper-Motor-Driver-1.jpg" width="100">
|6|IR Proximity Sensor|<img src="https://5.imimg.com/data5/JI/GC/LW/SELLER-5648863/ir-proximity-sensor-500x500.jpg" width="100">
|7|Buttons|<img src="https://www.proautocon.com/images/categories/electric_auto/machine_cont/switches&push_btns/ABD210N-Y%20Pushbutton.jpg" width="100">
|8|Micro Limit Switch|<img src="https://5.imimg.com/data5/VU/PH/MY-3881843/micro-limit-switch-500x500.jpg" width="100">
|9|Arduino Board|<img src="https://4.imimg.com/data4/XJ/BS/MY-15110710/arduino-original-board-uno-with-cable-500x500.jpg" width="100">



## 2.4 FUNCTION TREE

![](https://raw.githubusercontent.com/F-Division-2021-2021-Odd/Repo-04/main/Flow%20chart.png) 

## 1.8 FUNCTIONAL CLUSTERING
![](https://raw.githubusercontent.com/F-Division-2021-2021-Odd/Repo-04/main/Flow%20chart2.png)


## 2.5 SUB SYSTEM IDENTIFIED

   1. Dispensing Unit
   2. Storage Unit
   3. Indicating Unit

## ESTABLISHING MEANS-MORPHOLOGICAL CHART:

|SL NO.|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|------|---------|------|------|------|------|
|1|BASE|<img src="https://4.imimg.com/data4/CV/AB/MY-24740248/fiber-wheel-500x500.jpg" width="100">  Wheels|
|2|PASSAGE|<img src="https://raw.githubusercontent.com/F-Division-2021-2021-Odd/Repo-04/main/WhatsApp%20Image%202021-02-01%20at%207.19.20%20AM.jpeg" width="200">
|3|GATE|<img src="https://raw.githubusercontent.com/F-Division-2021-2021-Odd/Repo-04/main/WhatsApp%20Image%202021-02-01%20at%207.26.33%20AM.jpeg" width="200">|
|4|INDICATOR|<img src="https://www.elementzonline.com/image/cache/catalog/data/products/DISPLAY/LCD%20display/16x2%20LCD%20DISPLAY%20BLUE-500x500.jpeg" width="200">
|5|STORAGE|<img src="https://raw.githubusercontent.com/F-Division-2021-2021-Odd/Repo-04/main/WhatsApp%20Image%202021-02-01%20at%207.37.19%20AM.jpeg" width="200">|

## 2.6 Concept Designing

2.6.1 Concept A
   
<img src="https://raw.githubusercontent.com/F-Division-2021-2021-Odd/Repo-04/main/WhatsApp%20Image%202021-01-31%20at%208.33.23%20PM.jpeg" width="500">


2.6.2 Concept B