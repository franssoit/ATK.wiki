The ATK Test Manager "Script Test" tab enables you to load different script
tests and launch them sequentially on the device.

Launch ATK Test Manager

Connect the device you want to test with USB cable. Then launch ATK Test
Manager : select Start > Programs > ATK > ATK. You may have to click on the
"**[Device detection](ATK_device_detection.html)**" button to select the
correct device. Select the "Script Test" tab.  
  
  
![ATK Script Test tab](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_script_test_tab.png)  
  

Adding scripts to the check-list

A **check-list** is a set of test scripts files that is managed by the ATK
Test Manager. This list is displayed in the tab window.  
There are different ways to add scripts into the current check-list :

  * Drag and drop your test script files from your explorer to the ATK tab window. 
  * Click on the ![](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_add_button.png) button and indicate the path to the test script you want to add (the script file can be either on your computer or on a web server). 
  * Open the File > Add directory... menu or click on the ![](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_add_dir_button.png) button. Indicate the path to a directory containing tests scripts files. All the tests files under this directory will be added to the current check-list.  
  

  * Open the File > Add check-list... menu. Indicate the path to an already saved .mcl check-list file. All the files defined in the check-list will be added to the current check-list. 

Saving and loading a check-list

In order to **save** the current check-list open the File > Save (or Save
as...) menu or click on the ![](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_save_button.png) (or
![](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_saveas_button.png)) button. Indicate the path and name of the
.mcl file where will be saved the current check-list description.  
  
In order to **load** a check-list, open the File > Open... menu or click on
the ![](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_open_checklist_button.png) button. Indicate the path to an
already saved .mcl check-list file. All the files defined in the check-list
will replace the current check-list.

Phone monitoring configuration

Once your check-list is ready, you must select a configuration for each test
script. This will define which resources (cpu, memory, storage ...) or process
will be measured during the test, and what will be displayed in the resulting
graphs.  
  
  
![Monitoring configuration](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_checklist_config.png)  
  
In the "Monitoring Config" column, click on a case to make the selection list
appear, and select the good configuration for your test. Some default
configuration files are proposed for specific phone platforms (android, se,
nokia, samsung), they might suits for most of the tests. But you can create
your own configuration by selecting "Create a new config file ..." in the
list. The configurations are saved into XML files.  
  
At any time, you can double-click on a .xml file name to make the
configuration wizard appear. It will enable you to modify the selected
configuration.  
  
See **[Monitoring configuration](ATK_test_configuration.html)** section to
understand how to configure your tests with the wizard.  

Running tests

In order to run the tests of the check-list, click on the
![](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_play_button.png) button. All the tests of the check-list will
be played on the connected phone, in the same order as they appear in the
list.  
If you want to run only a subset of the tests, select one ore more tests in
the check-list and click on the ![](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_play_sel_button.png) button.  
  
While a test is running, you can click on the ![](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_stop_button.png)
button, to stop the current test session.  
  
If you want to see the resulting resources measurement graphs appear in real-
time during the tests, open the Edit > Configuration... menu and select the
"Real Time Graph" radio button.  
  
  
![ATK script test passed](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_script_test_passed.png)  
  
You can see in the "Verdict" column a label "Passed" appear once the test has
been passed.

Viewing Tests results

The first time you'll run tests, ATK will ask you to indicate the path
<ATK_results_path> where the results will be stored. For each
<my_test_name>.tst test run, a new folder <ATK_results_path>/<my_test_name>,
containing the test results, will be created by ATK.  
  
If you want to change the path where ATK will store the tests results, open
the Edit > Configuration... menu and change the reports default directory
path.  
  
The resulting folder of a test contains :

  * The summary report of the test in pdf (report.pdf) and html (report.html) format.
  * The various resources measurement graph images (Cpu.png, Memory.png, etc ...).
  * The various resources measurement values in excel files (.csv), the actions logged (actions.xml) and the graph configuration file (confile.xml). All these files are used by the Graph Analyzer tool.
  * A "screenshots" folder containing all the screenshots taken during the test (if any). 
In order to view the results of a test, double-click on its "Verdict" case, or
select the test line and click on the ![](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_report_button.png)
button. This will open the summary report in a window :  
  
![ATK summary report window](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/ATK_report.png)  
  
You can launch the "Screenshot comparator" tool by double-click on the camera
image of a test. This will enable you to automatically compare the screenshots
taken during this test, with a set of reference screenshots.  
  
You can launch the "[Graph Analyzer](tool_graph_analyzer.html)" tool by
double-clicking on the graph image of a test. This will enable you to compare
and the various resources measurement graphs, together with the actions
performed.  
  