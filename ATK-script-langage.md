ATK test files are written in a simple script language. Here is a description
of each command script of this language.  
Please note that some commands may not be implemented on some device
platforms, so we indicate on which platform each command is supported. S60
phones use their own script language format.  
  
A command supported by all platforms, means is supported by Android, Mediatek,
Sony Ericsson and Samsung.  
  

B  D  I  K  L  R  S  T

**Beep**

    **Supported by platforms:** Sony Ericsson.  
    Ask phone to make "beep" sound.  
  

DisableUSBCharge

**Supported by platforms:** Sony Ericsson.  
Ask phone to disable USB charging mode.  
  

Include(STRING script_file_path)

**Parameter script_file_path:** path (relative from the current script, or absolute) of the script file to include. **Supported by platforms:** All. Include the commands of the specified script file into the current script. These commands will be executed by ATK as if they were inside the current script file.   
  

Key(STRING key_code)

**Parameter key_code:** phone key code (platform dependant). **Supported by platforms :** All.  
Ask phone to simulate a press on the specified key.  
  

Key(STRING key_code, INTEGER time_press)

**Parameter key_code:** phone key code (platform dependant). **Parameter time_press:** time (in ms) phone keep the key pressed. **Supported by platforms :** all.  
Ask phone to simulate a press on the specified key during the specified time.  
  

Key(STRING key_code, INTEGER press_time, INTEGER delay_time)

**Parameter key_code:** phone key code (platform dependant). **Parameter press_time:** time (in ms) phone keep the key pressed (limited to 25 s. on all platform except Android). **Parameter delay_time:** time (in ms) phone wait before performing next action after key press (limited to 25 s. on all platform except Android). **Supported by platforms:** Mediatek, Samsung, Sony Ericsson. Supported by Android, but delay parameter will be ignored.  
Ask phone to simulate a press on the specified key during the specified time,
then pause during the specified delay.  
We would recommend to keep delay parameter to 0, and use Sleep command
instead. If you set delay_time parameter in Key command, and use a Sleep
command after, keep in mind that the real pause time will be max(delay_time,
sleep_time).  
  

KeyDown(STRING key_code)

**Parameter key_code:** phone key code (platform dependant). **Supported by platforms:** Sony Ericsson, Android.  
Ask phone to simulate a press down on the specified key.  

KeyUp(STRING key_code)

**Parameter key_code:** phone key code (platform dependant). **Supported by platforms:** Sony Ericsson, Android.  
Ask phone to simulate a press up on the specified key.  

Kill(STRING application_id)

**Parameter application_id:**: application identifier (platform dependant). **Supported by platforms:** Sony Ericsson (application id = midlet name).  
Ask phone to stop or kill the specified application.  

Log(STRING label)

**Parameter label:** log trace label. **Supported by platforms:** All.  
Adds a log trace in test results. This log trace will appear in the test graph
result, when you select "Log" marker. See the "**[Graph
Analyzer](tool_graph_analyzer.html)**" section for more informations about
markers.  

Run(STRING application)

**Parameter application:** application identifier (platform dependant). **Supported by platforms:** Android (application id = activity identifier, for example com.google.android.contacts/.ContactsActivity), Samsung (application id = midlet name), Sony Ericsson (application id = midlet name).  
Ask phone to start the specified application.  

Screenshot

**Supported by platforms : all.**   
Ask phone to take a screenshot of its current screen display. The screenshot
is saved in a file named <timestamp>.jpg in the reference screenshot folder.  

Screenshot(STRING screenshot_id)

**Parameter screenshot_id:** screenshot identifier. **Supported by platforms :** All.   
Ask phone to take a screenshot of its current screen display. The screenshot
is saved in a file named screenshot_id_<timestamp>.jpg in the reference
screenshot folder.  
_**Note :** You can set a rotation option for the screenshots. In ATK, select
"Edit" > "Configuration menu" > "Screenshots", then choose rotation option
(90° left, 90° right, 180° or no rotation). All screenshots performed in ATK
or Script Recorder tests will apply configured rotation option._  

SendSMS(STRING phoneNumber, STRING message)

**Parameter phoneNumber:** message recipient's phone number. **Parameter message:** message content. **Supported by platforms : Sony Ericsson.**   
Ask phone to send a SMS containing the specified message to the specified
recipient.  

SetFlightMode(STRING mode)

**Parameter mode:** "on" to enable flight mode, "off" to disable flight mode. **Supported by platforms :** Android, Sony Ericsson.  
Ask phone to set flight mode ON or OFF.  

SetVar(STRING varName, INTEGER value)

**Parameter varName:** the variable name. **Parameter value:** the variable integer value. **Supported by platforms :** All.  
Defines a script variable. To use the variable in a script command, just
prefix its name by "_". For example : _SetVar(tempo,1000) Sleep(_tempo) //
_tempo will be replaced by 1000_  

SetVar(STRING varName, STRING value)

**Parameter varName:** the variable name. **Parameter value:** the variable string value. **Supported by platforms :** All.  
Defines a script variable. To use the variable in a script command, just
prefix its name by "_". For example : _SetVar(phoneNumber,+3306666666)
SendSMS(_phoneNumber, hello) // _phoneNumber will be replaced by +3306666666_  

Sleep(INTEGER time)

**Parameter time:** sleep time (in ms). **Supported by platforms :** All.  
Do nothing during the specified time (used to add delay between two script
commands).  

StartMainLog

**Supported by platforms :** All.   
Ask phone to start monitoring its ressources consumption. A measurment is done
every 500ms. See the "**[Graph Analyzer](tool_graph_analyzer.html)**" section
to know how minotoring results can be analyzed.  

StartMainLog(INTEGER sampling_time)

**Parameter sampling_time** time (in ms) between two measurment. **Supported by platforms :** All.   
Ask phone to start monitoring its ressources consumption, with the specified
time between two measurments. See the "**[Graph
Analyzer](tool_graph_analyzer.html)**" section to know how minotoring results
can be analyzed.  

StopMainLog

**Supported by platforms :** All.  
Ask phone to stop monitoring its ressources consumption. Results are stored in
a folder which has the same name as the test file.  

TouchScreenDragnDrop(TABLE({INTEGER x,INTEGER y,INTEGER time}))

**Parameter x:** x coordinate of a touch press action. **Parameter y:** y coordinate of a touch press action. **Parameter time:** time (in ms) of a touch press action. **Supported by platforms :** Android, Mediatek, Samsung  
Ask phone to perform a touchscreen drag & drop action, using the specified set
of touch press coordinates. It is recommended to use the ATK "**[Script
Recorder](tool_script_recorder.html)**" tool to generate automatically
TouchScreenDragnDrop script command.

TouchScreenPress(INTEGER x, INTEGER y, INTEGER time)

**Parameter x:** x coordinate of a touch press action. **Parameter y:** y coordinate of a touch press action. **Parameter time:** time (in ms) of a touch press action. **Supported by platforms :** Android, Mediatek, Samsung  
Ask phone to perform a touchscreen press action on the specified screen
coordinates during the specified time.

TouchScreenSlide(TABLE({INTEGER x,INTEGER y,INTEGER time}))

**Parameter x:** x coordinate of a touch press action. **Parameter y:** y coordinate of a touch press action. **Parameter time:** time (in ms) of a touch press action. **Supported by platforms :** Android, Mediatek, Samsung  
Ask phone to perform a touchscreen slide action, using the specified set of
touch press coordinates. It is recommended to use the ATK "**[Script
Recorder](tool_script_recorder.html)**" tool to generate automatically
TouchScreenDragnDrop script command.
