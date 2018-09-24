### **Task 2.1: For the chosen need statement, write the Problem definition**

Design a machine to clean the Unkal lake without harming the fishes. It should be easy to handle and clean the lake ; It should work at-least for two hours continuously. The controlling radius of the machine should be at-least 15 feet . And it should be able to travel at-least at the speed of 3.m/min; It should cut the weeds and Automatically collect them and also collect the floating debris/wastes and store them. It should also have a mechanism of checking the pH value of the water in the Lake.

### Task 2.2: Write Use case diagram to represent the above system.

![capture](https://user-images.githubusercontent.com/42429012/45930379-104b7d00-bf7d-11e8-8bfe-b3305574c150.PNG)
                                                                        
### **Task 2.3: Functional Structure (Write detailed system sub functions for each Use-case)**

Use-case 1             |      Sub-functions list
------------------     |    ----------------------
Cleaning the lake      |        Detecting the Waste , Cutting Weeds , Measuring the pH , 
                      
Use-case 2             |     Sub-functions list
------------------     |   ----------------------
Collecting Mechanism   |      Conveyor belt , Collecting bucket  
 
Use-case 3             |     Sub-functions list
-------------------    |  -----------------------
Storing of wastes      |      Inside the machine               |       
 
Use-case 4             |     Sub-functions list
-------------------    |  -----------------------
Cutter                 |      Trimmer , Cutting bucket , Cutting roller , Chemicals
      
 Use-case 5            |     Sub-functions list
-------------------    |  -----------------------
Movement               |      Propellers , Tin cans with teeth , Conveyor belt with teeth , Blade roller


###  Task 2.4: List the inputs, outputs of the system and represent black box model

INPUT                  |  OUTPUT
-----------------------|------------------------------
Controlling program    |  Movement
Battery power	       |  Completion of work
Sensor	               |  Measures the pH of the water

### Writing black box

![balck box](https://user-images.githubusercontent.com/42429012/45930381-15103100-bf7d-11e8-8097-f6f8a3b76aaa.PNG)

### Writing glass box 

![glass box](https://user-images.githubusercontent.com/42429012/45930382-18a3b800-bf7d-11e8-8237-5b1d8401e0af.PNG)

### **Task 2.5: Conceptual Designs

> Design-1

Mechanism: It collects all the waste and debris by the roller and stores it in the waste space.

![img-20180921-wa0003](https://user-images.githubusercontent.com/42429012/45929955-49342380-bf76-11e8-971d-d86b2dcf7fb4.jpg)

> Design-2

Mechanism: It takes the waste by the conveyer belt and puts it at the back
                 in a container.

![img-20180921-wa0002](https://user-images.githubusercontent.com/42429012/45929959-55b87c00-bf76-11e8-9952-36c1b9dd8ea3.jpg)

> Design-3

Mechanism: It collects all the waste and debris in the collecting bucket and stores it.

![img-20180921-wa0001](https://user-images.githubusercontent.com/42429012/45929960-5a7d3000-bf76-11e8-8dc1-a763bb408474.jpg)

> Design-4

Mechanism: It takes in the waste materials by cutting the weeds and stores it in a container ;And in addition it has it consists of camera which help the user to detect the waste around the lake

![img-20180921-wa0000](https://user-images.githubusercontent.com/42429012/45929961-5ea94d80-bf76-11e8-8c3b-fac4272b8f20.jpg)

### Task 2.6: Complete the morphological chart by exploring the other alternative means of achieving the sub functions.

Function	   |  Mean-1	         |  Mean-2	        |  Mean-3	        |          Mean-4       |
-------------------|---------------------|----------------------|-----------------------|-----------------------|
1.Collecting waste | Hand picking        | Sabin’s	        | Canal cleaning device	| Port bin              |
2.Weed cutting	   | Cutter	         | Pluck weeds by hands | Weed removal devices	| Spray herbicide       |
3.Measuring pH	   | Using the pH paper  | pH meter	        | Using litmus paper	| Red cabbage juice     |
4.Detecting waste  | Sensors	         | Camera	        | Manually	        |                       |
5.Movement         | hand gesture        | remote control       | mobile app            | 

### Task 2.6: Assign weightage for the objectives

Objectives   |  Weightage
-----------  |  --------------
User-friendly|    9
Safety       | 	  8
Budget       | 	  7
Eco-friendly |	  8
Rugged       |    6
  
## Task 2.7: Pugh Chart

Objectives  | Design 1 |   Design 2 |	Design 3  |	Design 4
---------   | ---------| ---------- | ----------- | --------------
Userfriendly|    +     |     ++	    |     ++	  |     Datum
Safety      |	 -     |      +     |     +	  |     Datum    
Budget      |	 --    |      -	    |     --	  |     Datum
Eco-friendly|	 +     |      +	    |     +	  |     Datum
Rugged      |    ++    |      -     |	  ++	  |     Datum
Score +	    |    29    |      34    |     46	  |       0
Score -     |	 -22   |     -13    |    -14	  |       0
Total 	    |    07    |      21    |	  32	  |       0 





