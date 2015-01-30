
The ATK Test Manager "Random Test" tab enables you to perform random testing
(also called "monkey" testing) of the applications installed on your phone.

Launch ATK Test Manager

Connect the device you want to test with USB cable. Then launch ATK Test
Manager : select Start > Programs > ATK > ATK. You may have to click on the
"**[Device detection](ATK_device_detection.html)**" button to select the
correct device. Select the "Random Test" tab.  
  
  
![ATK Random Test tab](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_random_test_tab.png)  
  

Adding scripts to the check-list

Click on the ![](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_add_button.png) button, to make appear the list of
avaible applications on your device. If ATK can't find any application
automatically, it will let user enter manually the application name. Select
one or multiple applications that you want to test :  
  
![ATK Random Test applications selection](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_random_test_apps.png)  
  
For more details on how to manage test check-lists and configurations see
**[ATK script tests](ATK_script_tests.html)** section, which is quite
analoguous (except we do not manipulate scripts files here).

Running random tests

  
  
![ATK Random Test running](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_random_test_checklist.png)  
  
The name of the tested applications is used as Random Test name. Select your
[Monitoring configuration](ATK_test_configuration.html) and indicate the
number of events to perform during the test (or time in sec for Nokia phones).
Click on ![](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_play_button.png) button to launch the random tests.

Viewing random tests results

In order to view the results of a test, double-click on its "Verdict" case, or
select the test line and click on the ![](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_report_button.png)
button.  
  
You can launch the [Graph analyzer](tool_graph_analyzer.html) tool, to view
the resource consumption graphs (the resulting graph datas are stored under
<result_folder>/<your_random_test_name_folder>).  
