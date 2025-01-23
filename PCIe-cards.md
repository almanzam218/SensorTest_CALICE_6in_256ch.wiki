First, the PCIE-GPIB card:

![image](https://github.com/user-attachments/assets/f417415b-e367-41a1-8093-350230327868)

Follow the next steps:

* Before installing the 82351B verify that the shipping container has the following items:
  * Keysight 82351B PCIe-GPIB Interface Card.
  * Low profile Bracket.
  * Quick Start Poster.
  * DVD with Keysight IO Libraries Suite.

* Install the Keysight IO Libraries Suite, insert the DVD and click on it, after the libraries are installed there should be an IO icon on the Windows taskbar notification area. On the Keysight website you can also find the libraries.

* Install the card in the PC
  * Turn off the PC.
  * Remove the PC cover and find the PCIe slots.
  * The card can be plugged in a x4 or x8 slot too.
  * Replace the standard profile bracket with the low profile bracket.
  * Plug the card.
  * Put the PC cover.

![image](https://github.com/user-attachments/assets/0a0ac030-5887-4c0f-9bee-cc3f8444acfa)

![image](https://github.com/user-attachments/assets/0addd022-c7af-4d5f-8dd0-236e89244558)

![image](https://github.com/user-attachments/assets/c87d757f-4808-427a-904d-8ffacf67a1df)


* Connect the GPIB Instruments.

  Check the cable connection [here](https://github.com/almanzam218/SensorTest_CALICE_6in_256ch/wiki/Cable-connection)

* Go to the taskbar notification area and click on the IO icon.

* The interface will open and there you can see the connection between the instrumentation.

* Refresh to check that every instrument is recognized. 

Then, PCIE Network Adapter:

![image](https://github.com/user-attachments/assets/4eec6965-cd3a-4739-816f-7bb6e0bb7831)

Unlike the other card, now we will start installing it in the pc:

We need to find other PCIE slots for the installation:

![image](https://github.com/user-attachments/assets/c075768f-f2c7-4968-bf73-a646a28ca3fb)

![image](https://github.com/user-attachments/assets/a9cd7109-6868-43ca-8a60-dd4730971404)

Now, with the card installed follow the next steps:

* Connect the LAN cable to the PCIE Network Adapter port.

* With the card's package there must be a small CD:

![image](https://github.com/user-attachments/assets/6a85df63-e032-481e-a6fd-f8f1c3d8b6ba)

* Open the device manager, click on Network Adapters, right-click on Realtek PCIe GBE Family Controller and click Update Driver.

* Select Browse my computer for driver software.

* Let me pick from a list of device drivers on my computer.

* Have disk.

* Click browse, computer, find your windows version and choose the .inf file, click ok.

* Select Realtek PCIe GBE Family Controller, not the (windows) one.

* Click next, finish and restart the pc.





