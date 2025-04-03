
# Lab 8: There’s an App for That: App Development
-	By Noah Gallegos, Kyler Kromer
-	Submitted: 4/2/25
## Introduction
The aim of this lab is to develop a mobile application capable of remotely controlling the SparkFun Robot car built in lab 5 using a Bluetooth communication. Utilizing androids open app development and using the MIT App Inventor 2, we were tasked with making a user-friendly interface that allows us to control the car wirelessly as previously we were unable to.
Using our previous code from Lab 6, Developing code to enable the connection of Arduino IDE and MIT App Inventor to the RedBoard, we can than perform commands done in Arduino now on the MIT app.
## Materials
•Arduino IDE

•A smartphone running an Android OS with the MIT AI2 Companion app installed.

• SparkFun Inventor’s kit

• RedBoard

• Ultrasonic sensor

• Two motors

• Motor Driver

• Battery pack

• A cable/adaptor to connect the smartphone to the RedBoard.

• An HC-05 Bluetooth UART Module
## Methods
### Part 1: Assembling and Testing Robot
1.	Assemble the robot by securely adding the wheels to the motors and be aware of the alignment. The wheels are added to the same motors we used in lab 6. 
2.	Using the same code from lab 6 (reference the github report for full length code: https://github.com/NoahGallegosUKY/BAE305-SP25-Lab6.git. ). The code can also be found at the bottom of this document. We are putting it in the bottom since the code is long and will allow for easier access since it is code copied from the lab before. Test the serial communication and robot by inputting a direction and speed (ex: r medium) and verify that the car moves in the correct direction and speed. 

3.	Fasten the battery pack on the undercarriage of the RedBoard and install a binder clip so the battery pack does not touch the floor. A picture below shows the fully assembled car with the motors fastened to the bottom of the RedBoard using the sticky strips that came with the kit. 

![image](https://github.com/user-attachments/assets/be10bbe5-b6d0-4182-94e1-e465cb2a45dd)
 

Figure 1: Fully put together SparkFun car.


### Part 2: Develop the App

4.	First we developed an app in the MIT App Inventor desktop version that can be found with a simple google search (https://appinventor.mit.edu/.) . This will allow us to connect an Android cell phone to the robot and contrl it via serial communications.  We will make an interface that used our Lab 6 directional commands code. 
5.	Make sure to create an account on the website and log into your newly made account. Then, create a new project and name the project. Next, navigate to the designer environment and add a button to initialize the serial communications, and a label to display the received data. You can also add a serial component and a clock component. These can be found in the connectivity section. 

6.	Finally in the block environment we used code blocks to establish communication when the button is pressed. The below shows the blocks that should be first added. When using the variable names make sure to use the variable names you have chosen for your own components. 
 
![image](https://github.com/user-attachments/assets/9bb083a1-5d65-4da8-af59-811f0916930b)

Figure 2: Shown blocks that need to be added to the blocks of your app. These blocks establish the communications after the serial communications button is pressed. In this example shown, “Open_Serial” is the button name, “Serial1” is the name of the connectivity component and “ReadFromArduino” is the clock name. 

7.	Use the block "call serialObject.WriteSerial.data" block along with a regular “text” block to send commands to the RedBoard via serial communication, like using the Arduino IDE Serial Monitor. Then, build the app (Build > Android App (.apk)), install it on your phone using the QR code, connect your phone to the RedBoard with a USB-C to USB-A adapter and Arduino cable, attach the battery pack, and test the remote-control functionality.

### Part 3 – Wireless Remote
8.	Before moving on we want to check that the app commands are sent and received by the code. We did this by adding a direct connection between the mobile device and the RedBoard. Now we want to wire the HC-05 Bluetooth module on an unused part of the breadboard along with a 1kΩ-2kΩ voltage divider. Then connect the pins 2 and 3 for Rx and Tx. We then loaded the robot sketch made in previous labs and added the necessary code to receive and store data in variables. The schematic shown below shows wiring for the build. Figure 1 above shows the Bluetooth module integrated into the circuit.  

![image](https://github.com/user-attachments/assets/d3a58c2f-da45-4768-b2a9-331c0e720c89)

 
Figure 3:  schematic for wiring the HC-05 Bluetooth module found from: http://exploreembedded.com/wiki/Setting_up_Bluetooth_HC-05_with_Arduino

9.	Open the Arduino IDE andf open the code that was used in lab 6. Include the lines of code shown below that are sourced from Dr. Jarro’s Github account under the lab-template repositories. The code is also shown below that needs to be added: 

![image](https://github.com/user-attachments/assets/d9e13cda-2806-440a-8e03-f85f52215945)

 
Figure 4: Add these lines of code within the void setup. This code sets up the Baud rate for the serial communications. 

![image](https://github.com/user-attachments/assets/61372440-8bb7-4900-89c4-67c309f1a899)

 
Figure 5: Include these codes of line before the setup. This code stores the speed of the robot and initializes chars and arrays. 

![image](https://github.com/user-attachments/assets/8c8d9def-89cb-4e86-8b09-22c8b0cf22bc)
 

Figure 6: Include these code lines instead of the (Serial.available() > 0) conditional, inside of the loop function. These code lines set variables equal to values gathered and print out the direction and speed. 

![image](https://github.com/user-attachments/assets/97b5ac34-1949-40b2-8482-28587b8acb6c)

 
Figure 7: Include these code lines as functions at the very end of the sketch. These code lines send the speed as an integer in the end. 

Note: All these code snippets were sourced from the lab manual and since there is no link to an Arduino website that has these code lines, the code will be credited to Dr. Jarro. 

Citation: Jarro, Dr. (2025). Code used to run the MIT App. Retrieved from lab manual 8 (https://uk.instructure.com/courses/2113264/assignments/12044691?module_item_id=27990175. )

10.	This step involves opening the MIT App Inventor again. First, save a copy of the previous app, and in the designer environment, do the following additions:
 
a.	From connectivity, add the object BluetoothClient that allows us to send data by Bluetooth. 

b.	From the User Interface section, add a ListPicker object which is a button that will let us select the Bluetooth-paired device. 

c.	From the same User Interface section, add a Label object, to show the status of the Bluetooth connection. 

d.	Dowload the file GetApiLevel from Dr. Jarro’s Github Account and import the extension file. This thread explains how to do it (https://community.appinventor.mit.edu/t/how-i-find-getapilevel1/88431. )

e.	From the storage section add a TinyDB object which allows us to save the data . 

11.	 Next, go to the blocks environment and add the blocks shown below, with your own variable names: 
 
![image](https://github.com/user-attachments/assets/1b847b50-8f0f-41f0-90fb-cba78038214b)


Figure 8: The above needs to be added to your block environment, using the variable names you have chosen. BluetoothPicker is the ListPicker in this example and StatusLabel is the label. 

12.	 Lastly, for each of the buttons, you will have to replace the “call serialobject.WriteSerial” portion with a “callBluetoothClient.SendText” block that will be shown below (Note: We did not add this portion into our own code possibly due to running out of time finishing the lab):
  
![image](https://github.com/user-attachments/assets/2ac2bb94-b7a8-42b6-a35e-00fcc5fb1b44)


Figure 9: Shows the block that is added in step 12. Make sure to add the “\n” line which tells the Arduino that it is the end of the sent command. “Speed” is used to store the bot speed value. You may use your own variable or not use one. 

## Test Results
For this lab, the test results were done in front of the instructor, therefore, no values or pictures were taken of the results. Also, the code snippets that were to be added in the methods section were copied exactly, therefore there is no modified code in this section since the code was copied directly and added. We tested the app by using the QR code to connect the phone to the MIT App created and then we were prompted to type in a direction and speed (ex: f medium) to test the robot. In our experience, our Bluetooth robot worked successfully and allowed the user to control the direction and speed of the motor without a wired connection to the RedBoard. The only issues we ran into were that our motors were borrowed from the lab instructor, and therefore were not running at the same power so the directions were not as successful as they could have been, but overall, the robot still functioned properly. Provided below is our blocks that use the variables names we used. 
  
![image](https://github.com/user-attachments/assets/871d2126-7264-4b92-a33f-92bd2fb6a17e)


Figure 10: Shows the blocks created in step 6 using our specific variable names. 
 
![image](https://github.com/user-attachments/assets/9395dd8f-145f-4303-8e8a-01e5743673d1)


Figure 11: Shows our own blocks that were created in step 11 using our variable names. 

Note: Our block does not involve the block that is shown in figure 9. This is because our code was already successful in running using the app shown above in figure 11 and we did not choose to use the variable. There is also a possibility that this portion was to be added but due to time constraints during this lab, we ran out of time trying to add all the things. When we tested the app though, the robot successfully moved in the desired direction.  
Note: Our block does not involve the block that is shown in figure 9. This is because our code was already successful in running using the app shown above in figure 11 and we did not choose to use the variable. There is also a possibility that this portion was to be added but due to time constraints during this lab, we ran out of time trying to add all the things. When we tested the app though, the robot successfully moved in the desired direction.  

![image](https://github.com/user-attachments/assets/2fcaed07-ddb7-4e54-8709-2a0186d3a182)

 
Figure 12: Shows how to user will see the app on the Android phone. 



## Discussion
• In Lab 6 we found out what was the minimum speed that will move the motors. What is the minimum speed that will move the complete car:
-	In lab 6 the minimum speed was at a very low speed coming out to be around 34. In this case we have attached more components such as the wheels, battery pack, and now the whole board itself. The new minimum due to our motors being slightly different in terms of power output came to be around ~80 which is significantly higher than just the motors themselves.
## Conclusion
This lab provided hands-on experience in mobile app development for controlling embedded systems by creating an Android app to operate a robot car via serial and Bluetooth communication. We successfully utilized a previously developed Arduino code to control the robot through serial commands. The robot accurately responded to character inputs from the Serial Monitor and functioned correctly when directly connected. While we were able to establish a Bluetooth connection between the app and the robot using the HC-05 module, we struggled to implement as you aren’t allowed to have more than one user running a HC-05 modules. In addition, testing was not desirable due to time constraints in finishing the lab. 
This lab also provided us with learning how to implement hardware and software integration. By programming the RedBoard and connecting the MIT App code via Bluetooth, we were able to control the robot car. The hardware integration consists of the microcontroller, motors, and ultrasonic sensor and in Lab 6 we were able to move the car through a wire connection. This lab we were able to integrate software from the app developer and Arduino IDE to have the robot car move through in app controls.


Code From lab 6 to run the robot (Part of Methods step 1): 
 
![image](https://github.com/user-attachments/assets/3896a5fd-0e75-408b-b1f3-a930efceda4e)
![image](https://github.com/user-attachments/assets/1303d361-059a-45f0-b1fe-c8074f134709)
![image](https://github.com/user-attachments/assets/9d432770-f360-47f0-be24-9236a45582a8)
![image](https://github.com/user-attachments/assets/9e97ad8f-3d89-4558-882d-f3ab0501c78d)
![image](https://github.com/user-attachments/assets/e7be0ce8-ea4a-4869-a6a5-f21d59c5c996)
![image](https://github.com/user-attachments/assets/9bce4ff4-925e-443c-9602-adc32100a734)
![image](https://github.com/user-attachments/assets/b078028c-0242-43b2-b63d-b1abf68bdb17)
![image](https://github.com/user-attachments/assets/bd5b4af7-0271-4c6c-8eb8-f09496bc9ba7)

 
Figures 13-20: These are the code that is used from lab 6. We put this at the bottom of the document since this code was just added and not written during this lab. 

