The **Accelerator Test Kit** is a software that emulates the user interaction with a phone, allowing
automatic testing of embedded applications.

During a test, ATK measures device resources consumption (cpu, power, memory etc ...) in real-time, and then provides graph report (pdf and html format) as a result. The ATK _Graph Analyzer_
tool enables you to map together different sources of data graph and events in order to perform correlation.

Connect the device you want to test with USB cable. You may have to click on the _Device detection_ button to select the correct device. 

There are 2 tabs in ATK Test Manager:
* Script Test tab, that enables you to load different script tests and launch them sequentially on the device.
* Random Test tab, that enables you to perform random test ("monkey" test) on the device.

![ATK main window](https://raw.githubusercontent.com/Orange-OpenSource/ATK/master/docs/help/images/ATK_main_ui.png)

The ATK _Script Recorder_ tool enables you to record actions performed on the mobile device 
(touch screen, key press ...). These actions are then translated into a script, and saved in a file. Other script commands can be manually added to the script to perform special actions such as taking 
screenshot, make a loop on a set of actions, including another script file etc...
	
![Script recorder](https://raw.githubusercontent.com/Orange-OpenSource/ATK/master/docs/help/images/tools_recorder_recording.png)

ATK now integrates with [ARO](http://developer.att.com/application-resource-optimizer?sid=29147&utm_source=Orange&utm_medium=PartnerLink&utm_Campaign=AROPartnership ). This lets you gather ARO trace files while running automatic tests and then analyze them with ARO directly from ATK.

As mentionned above, ATK is also able to take screenshots during a test. These screenshots are used to check the application behaviour or state during the test. To avoid fastidious manual check, the ATK _Screenshot comparator_ automatically compares the resulting set of screenshots with a set of reference screenshots, and points out the failing images.