The LabView program is used to control input parameters and visualize the type of measurements we want to take. This short tutorial explains how to parameterize depending on our preferences. First, there is an explanation of every general aspect of the LabView program involved in the measurement progress. At the end of this page (below the hex maps) are provided the specific steps to take a measurement for one channel and one voltage compared to all channels and all voltages.

To find the program we must open the .ivproj showed bellow, this is our program's operator screen.

When we open the LabView program we see a we see a lot of data, options, and graphs distributed across a large screen. This is the Front Panel, and on top left we see some icons, but the important ones are the arrow and the red button.

![imagen](https://github.com/user-attachments/assets/2c337b79-1624-4abe-a172-22a477b07dca)

Now there are 2 push buttons called Start and Abort, these are used to start and stop the measurement process. We also notice 4 counters:
- Estimated remaining time until the process ends.
- Elapsed time from the start to the end. 
- Current source voltage is the voltage at which our sensor is being tested.
- Current channel is the channel number of our sensor, we have 256 channels.

![imagen](https://github.com/user-attachments/assets/a7ec4d77-28fe-4cb4-a144-2e76aead9c35)

The next part is where we choose the different measurement settings, starting with the measurement type: CV, IV, CV+IV, debug and test contact. The first 3 options are the most important, if you want to do only an IV test just select the IV option. The debug mode runs the program without taking any measurements or generating files; it is only used to check that the program is working correctly. And, the test contact utility is to check that all the pins are making contact with the sensor.

![imagen](https://github.com/user-attachments/assets/d57aa659-99bf-4274-9734-743086c21a3d)


The polarity section will be affected when generating the .txt file.

The display needle will only be used if we use a probe tip on the probe card.

In the custom pads we need to put the numbers of the channels that we want to apper on the map, if we don't put any number it will make the map for every channel.

The last part is the voltage at which the probe station will operate, if we are going to test only a few voltages we should use the custom voltage, but if we need to sweep through multiple voltages we should use the voltage file. Some examples:
- Voltages: 1, 5, 25, 50, 100 ⮕ Custom voltage.
- Voltages: From 1 to 100, 1 voltage step ⮕ Voltage file.
Notice that you only need to set the voltages depending on the type of test you are going to perform (IV and CV if you are doing a CV+IV test, only IV if you are doing an IV test and only CV if you are doing a CV test. 


![imagen](https://github.com/user-attachments/assets/35240530-2b2a-437e-b708-574cb381b314)

The book keeping options are the that help us to name the file we are going to save, the order in which it is going to be named is the next one:
Sensor type ⮕ Identifier ⮕ Date ⮕ Test ⮕ Measurement type ⮕ Voltage imput.

The measurement type means CV, IV, CV+IV, debug and test contact. (It was selected before)
The Voltage imput means voltage file or custom voltage. (It was selected before)

![imagen](https://github.com/user-attachments/assets/c7df8743-c882-4220-a179-ba3b466d6e29)

This part was the last to implement. When we were doing long tests (From 1 to 200, 1 voltage steps), we noticed that the curves did not have the desired appearance for a few voltages starting from 100 volts, instead of following the curve, they became straight lines. So we tried to stop the program at 100 volts for 2 hours and the problem disappeared. Then, we concluded that maybe the program needed some stabilization for long tests. 

Basically, there is a switch that allows the stabilization, and then we can put we voltage at which we are going to stabilize and the time that the program is going to be stopped. 

For example, if we allow the stabilization at 100 volts for 120 minutes (2 hours), the program will slowly ramp up voltage until it reaches 100 volts, it will stop there for 2 hours, then it will slowly ramp down voltage to 0 volts. This part is the one related to stabilization, when this finishes it starts again from 0 to the voltaje that we selected to do the test (not the stabilization) and we will see that now we don't have any problem at 100 volts.

![imagen](https://github.com/user-attachments/assets/2eb8c5d4-a759-49dd-a9f9-625b570647e5)

The timing settings are used to set the time the program is going to wait between voltages or channels. The voltage delay is the delay when the voltage changes, and the switch delay is the delay each time the channel changes.

![imagen](https://github.com/user-attachments/assets/47ca9cfc-4e93-4c49-9324-1ca8449be56d)

The Total Current/Voltage Every X Pads setting means it will display the values at every specified number of pads. If we set it to 1, it will show the total current for each voltage.
The interlock must be enabled for the program to run; otherwise, an error will occur because the voltage is restricted.

![imagen](https://github.com/user-attachments/assets/6aa39f38-2ecc-4102-bef1-7a031bc34df2)

The VISA settings is where we choose the intrumentation that we are using, at the bottom, under I/O, we need to enter the assigned name of the selected instrument, this can be seen on the Keysight IO Libraries Suite.

![imagen](https://github.com/user-attachments/assets/91b91653-8633-4cfb-82c7-1230d98ee196)

In this part we say where we want the data to be saved, also, if we want to save the plots and the hex map.

![imagen](https://github.com/user-attachments/assets/96a10870-3ea3-489c-95e9-673195163bcd)

The temperature and humidity are being measured in real-time, we have 2 temperatures and 2 humidities because we have the switch card and the probe card. The switch card is hotter just because it includes every integrated circuit and the micro controller, these components release so much heat than any other. In the image we can notice that there is section where humidity drops while temperature rises. This means these variables are inversely proportional, and if the clean room dehumidifier does not work properly, the temperature is affected.

![imagen](https://github.com/user-attachments/assets/4f421498-98ad-4a30-80e6-e0007d02a219)

The following four images correspond to where the data is stored and what data is saved. If we want CV+IV curves, there will be more data.

![imagen](https://github.com/user-attachments/assets/43c9f1f2-57d9-40ba-b714-2922cb887d10)


![imagen](https://github.com/user-attachments/assets/ecd3ed65-2119-42bc-9da7-cb9003081882)


![imagen](https://github.com/user-attachments/assets/a043252d-ea7e-4c02-a69e-80a8c732b77e)


![imagen](https://github.com/user-attachments/assets/69214de4-f7e5-4e39-a0c8-b0dad8566cd9)

Finally, we can observe the saved channel map. The first one corresponds to specific channels we selected in the custom pads section, while the second one includes all 256 sensor channels. To achieve this, we left custom pads empty, allowing the program to interpret it as applying to all channels.

![imagen](https://github.com/user-attachments/assets/3a73eff8-4649-42b1-9ef4-4feee904f999)


![imagen](https://github.com/user-attachments/assets/e14f2294-30d5-486c-9e49-f8a5598c344d)


***

Now, a short tutorial on how to take a measurement of a single channel with a single voltage compared to all channels with multiple voltages.

First of all, we must ensure that the sensor is in the correct position inside the probe station. To do this, we can use the microscope connected to the PC to check that the cross is centered. We also need to verify that all pins are making contact with the sensor. Then, using the Keysight IO Libraries Suite, we confirm that the instrumentation is being detected.

![imagen](https://github.com/user-attachments/assets/b1753f11-143d-4fe3-859d-e02b6305ffd4)

![imagen](https://github.com/user-attachments/assets/46ea911a-cbd6-455c-99e6-e58a542fab9b)


Next, we open the LabView program (.ivproj), and we should see the screen we discussed earlier. We adjust the VISA settings so that it matches our instrumentation code. These steps are always the same, regardless of the type of measurement we are going to perform. 

### Measurement of 1 Channel with 1 Voltage

- Measurement Type, select the type of test to be performed.
- Custom Pads, enter the desired channel (in this case, channel 65).
- Custom Voltage, set the voltage value. If CV+IV is selected, enter the same voltage in both custom voltage fields.
- Go to Bookkeeping Settings and fill it out according to the test, adding necessary comments for clarity.
- Stabilization will not be used, as this is a short test.
- At the top left, below Edit, click the white arrow pointing to the right.
- Click the button with a green checkmark labeled START.

The program will start running, and once completed, a message will appear confirming that the measurement has finished. Click OK, and you will notice that temperature and humidity are still being monitored, but no longer recorded since the run has ended. If we click ABORT, the program will fully stop.

### Measurement of All Channels with Multiple Voltages

The initial steps are the same as before. The difference comes next:

- In Measurement Settings, leave Custom Pads empty. This tells the program to measure all 256 channels.
- We will use Voltage Files instead of a single voltage. Click the folder icon next to the input field to browse for a .txt file that we have previously prepared. The file should contain the voltage values we want to use. Custom Voltages must remain empty; otherwise, the program will take voltages from there instead of the file. Example: If we want values from 1 to 200 in steps of 1, the file should be formatted as:

1  
2  
3  
4  
...  
200  

- In this case, we will use stabilization. Enable the stabilization switch. Set the desired voltage and time (e.g., 100V and 120 minutes). 
- Adjust Bookkeeping Settings accordingly. 
- At the top left, click the arrow, then click START, just like before.
- When the message appears indicating the test has finished, click ABORT to fully stop the program.

The total test duration depends on the measurement type, the voltage range and the number of channels selected.


 








