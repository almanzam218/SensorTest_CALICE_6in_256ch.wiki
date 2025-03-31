This page consists of a sequence of images with the proper cable connection between the instrumentation, the PC and the Probe Station.

* **IEEE-488 GPIB** 

There are two different cable types, the first one is used for the begining and the end of the connection (from the PC to I1 and from I3 to I4). The other type is for the connection between the instrumentation (from I1 to I2 and from I2 to I3). The connectors are called normal or inline, the normal is when it has a male on the right and a female on the left and vice versa in both connectors. The inline are when one connector is male and female but the other is only male.

Type 1 cable (2 different connectors):

![GPIB cable type 1](https://github.com/user-attachments/assets/c61f2ec1-035a-4832-843c-044139d6ad4b)

![Male connector 1_1](https://github.com/user-attachments/assets/06635896-6dc8-4662-802b-462fefcab60d)

![Male connector 1_1](https://github.com/user-attachments/assets/1c9434c8-b2f8-46f9-a373-f821b447bcbd)

![Male and female connector](https://github.com/user-attachments/assets/2955ec54-a926-4ace-ab27-a772406da562)

![Male connector 1_2](https://github.com/user-attachments/assets/29028ca4-8a4e-41e0-aa86-9a4431f15d19)

![Female connector 1_2](https://github.com/user-attachments/assets/5c9419e9-f503-4bfb-81bd-7c4902ae1ef1)

Type 2 cable (both same connectors):

![GPIB cable type 2](https://github.com/user-attachments/assets/3256a866-6337-4bd6-9973-390df68d3504)

From I1 to I2 connection.

![daisy connection](https://github.com/user-attachments/assets/6b717faa-c561-467e-89d4-997a50baf2d3)


* **Power cable**

![Power cable](https://github.com/user-attachments/assets/e0408d38-ceef-4b64-8840-651488c35fbf)

Every instrument and the PC need to be powered in order to work.


* **USB** 

To power the Probe Station.

![USB A-type to B-type](https://github.com/user-attachments/assets/e444b1e2-4d9d-430a-9aaa-ecf7f090065e)

![USB B-type port](https://github.com/user-attachments/assets/acb77b7a-70f2-4206-b450-012dcfa4e29e)

![USB B-type port connected](https://github.com/user-attachments/assets/cf4800c1-78ec-48d3-a855-db2a3f9079be)

The A-type part is connected to any of the PC A-type ports.


* **BNC cable**

![BNC cable](https://github.com/user-attachments/assets/a15fbd7e-a82c-4055-ad6e-9cd8aadd2580)

![BNC cable connectors](https://github.com/user-attachments/assets/301058f5-0c96-439a-8c55-9fe1387718db)

![Probe Station BNC ports](https://github.com/user-attachments/assets/b44e92a9-8cee-477b-a3e9-ca37937c5661)

The Probe Station has 6 BNC ports

![Probe Station BNC ports name](https://github.com/user-attachments/assets/1df91f93-3b61-468f-bda5-fca674d171cf)

The first one is called ampmeter, it makes the connection between the Probe Station and the 6482 thanks to an adapter from BNC to triaxial: 

![BNC adapter](https://github.com/user-attachments/assets/3ed0ab12-b79e-4f90-ab99-05343a6b4548)

Triaxial connection:

![triaxial](https://github.com/user-attachments/assets/256a5885-e3a0-4a1f-bab2-1c39fe227e0c)

Coaxial connection (BNC):

![coaxcial](https://github.com/user-attachments/assets/0879aced-aac6-4953-b75e-f215cd6a9f65)

The connection is made in KEITHLEY 6482 DUAL-CHANNEL PICOAMMETER/VOLTAGE SOURCE rear panel (input channel 1):

![image](https://github.com/user-attachments/assets/632b10e9-b821-4b08-9473-574f18017909)

Now we have the connection to the KEYSIGHT E4980AL LCR Meter 20Hz-300KHz:

![image](https://github.com/user-attachments/assets/7a211a4e-80a1-42b9-be5a-45fe6e7ec5f7)

The 4 BNC cables called LC, LP, HP, HC are connected to the LCR Meter, the cable name must match with the connector.

Finally, there is a cable called voltmeter that makes the connection between the probe station and the dut (distribution box):

![dut](https://github.com/user-attachments/assets/3be3d984-bbb6-4ea1-8e0a-5f0f68c7f9aa)

We also have other connections:

The distribution box has an other 4 connections:

![image](https://github.com/user-attachments/assets/18f068ab-54ea-438c-a1de-b47f6015450c)

The current reading is made with the KEITHLEY 6482 DUAL-CHANNEL PICOAMMETER/VOLTAGE SOURCE rear panel (input channel 2):

![image](https://github.com/user-attachments/assets/a61b3d49-4335-4114-9128-148601f3f7fa)

Very close to the reading current cable we can see a banana cable that makes the grounding connection between the distribution box and the LCR Meter ground (front panel) which is then connected to the KEITHLEY 6487 PICOAMMETER/VOLTAGE SOURCE ground (rear panel).

![image](https://github.com/user-attachments/assets/9fe381ef-2bc5-4a7a-bf0b-64473a431e4b)

![image](https://github.com/user-attachments/assets/680ab6d8-f069-43e2-bf2a-f56ff6d4cd64)

![6487 rear panel ground](https://github.com/user-attachments/assets/0b1a5bf7-eef5-4682-aac6-88068ba227d2)

There is also a very small cable connected to the distribution box banana cable, this is the main grounding cable that must be connected to the faraday box.

![image](https://github.com/user-attachments/assets/949716f0-6aad-48c3-921d-2e4d42f59905)


Finally, the distribution box's last connection is called source, we connect it to the KEITHLEY 6487 PICOAMMETER/VOLTAGE SOURCE:

![image](https://github.com/user-attachments/assets/0822b1fd-b8b3-4f34-bd96-c42e949aa473)

![image](https://github.com/user-attachments/assets/a2255f8c-d2ad-443d-9c24-74ce46aa2bc5)

Note: We are now not using the 6487, so we don't need to put grounding there. Only using 3 instruments.