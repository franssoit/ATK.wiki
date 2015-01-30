
If your [Android settings](settings-android
) are correct, but your phone
is still not detected by ATK, it may be because your phone model has not been
configured yet. In that case the Android wizard should appear and help you to
generate a template configuration file or your phone (see Android wizard
section). You can also create it manually by following all the steps below
Android wizard section.  
  

Android wizard

Android Wizard will help you to generate a configuration file template for
your phone. It will help you detect the distinct (touchscreen and keyboards)
channels of your phone, and also the various keyboards key codes. Just follow
the wizard instructions. At any step, you can close the wizard : the template
won't be generated and you will have to create it manually (see next section).
At the end of the wizard, the configuration file template will be generated.
But the work is not finished. You still have to configure the Touchscreen
section of your file manually (it requires human analysis). See Find the
touchscreen patterns section to configure the Touchscreen section of your
template file. Once you've completed the configuration, just rename the file
by removing "_template" and restart ATK.

Check the Android configuration file

First of all, check if a configuration file is present for your phone model :

  * Connect your Android phone with USB cable. No other Android phone must be connected, and no Android emulator must be running. 
  * Open a command window and type  **> adb shell getprop**
  * Note the values of the properties **ro.product.manufacturer** and **ro.build.product**. Let's call them respectively \<manufacturer\> and \<product\> values. 
  * Look in the \<ATK_install\>/AndroidTools/conf folder : if a file named \<manufacturer\>_\<product\>.xml exists, then your phone should be detected by ATK. If not, you will have to create it, as follow. 

Create the Android configuration file

Create a new empty \<manufacturer\>_\<product\>.xml file in the
\<ATK_install\>/AndroidTools/conf folder.  
Edit the new config file and insert the lines :  
  
  \<Android-config\>  
      \<KeyMapping\>  
      \</KeyMapping\>  
      \<CanalPattern\>  
      \</CanalPattern\>  
      \<Touchscreen\>  
      \</Touchscreen\>  
  \</Android-config\>  

Find the event channels

In a command window, type  **\> adb shell getevent** (then CTRL+C to exit). This
will list the distinct event channels of your phone. You will have to find the
**keyboard** and **touchscreen** event channels (be careful, for some devices
there are two channels for keyboard events). ATK will use these channels to
send/receive keypress and touch events. The names indicated in the list may
help you to find the good channels :  
  
![adb shell getevent example](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/Config_adb_shell_getevent.png)  
Then check that you have really found the keyboard (resp. touchscreen)
channel. Type  **\> adb shell getevent \<channel_id\>** (channel id begins with
/dev/input/event...) in your command window, and perform keypress (resp.
touch) events on your phone. If you see event traces appear in your window (in
the same time that you perform actions on your phone), it means that you've
found the good channel. Here is the example of traces you get with previous
keyboard channel :  
  
![adb shell getevent on a keyboard channel
example](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/Config_adb_shell_keypad.png)  
Now edit your config file, and indicate the corresponding channel names (not
channel ids) in the <CanalPattern> section. For the same example :  
  
      <CanalPattern>  
        <Pattern canal="keyboard" value="bravo-keypad" />  
        <!-- <Pattern canal="keyboard2" value="" /> \-->  
        <Pattern canal="touchscreen" value="synaptic-rmi-touchscreen" />  
      </CanalPattern>  
  
Replace red values with your own channel names. If your phone has two keyboard
channels, uncomment the second line and indicate the second keyboard channel
name value. In that case, you will have two KeyMapping sections :  

      <KeyMapping canal="keyboard">  
        Keys handled by the first keyboard canal ...   
      </KeyMapping\>  
      <KeyMapping canal="keyboard2">  
        Keys handled by the second keyboard canal ...   
      </KeyMapping>  
  
If your phone has three keyboard channels, you can specify a keyboard3 canal.

**Find the key codes**

Now you'll have to find the codes corresponding to each key of your phone.  
  
Type  **\> adb shell getevent \<keyboard_channel_id\>** (channel id begins with
/dev/input/event...) in your command window.  

Press a key on your phone and look at the event traces in your command window,
it should look like :  

    0001 <hexa_key_code> 00000001  
    0001 <hexa_key_code> 00000000  
  
For example :  
  
![findind key codes](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/Config_adb_shell_keypad.png)  
  
  
Convert in decimal the hexa key code indicated. Then for each key code found,
insert a line in the <KeyMapping> section of your config file. For the same
example :  
  
      <KeyMapping>  
        <name="MENU" code="139" />  
        <name="BACK" code="158" />  
        <name="HOME" code="102" />  
        etc...  
      </KeyMapping>  

You are free to indicate the name that you want for a keycode, but for a
better readability, try to use (as far as you can) the same names than the
other devices. Look at the other configurations file to see the name already
used for other Android phone keys.  
  

**Special case : touch soft keys**

It can happen that your device has touch soft keys on its screen. When you
type adb shell getevent \<touch_channel_id\> and press these softkeys, you'll
just get touch events traces (no hexa_key_code). In that special case, you'll
need to define these keys by using their X Y position on the screen :  
  
      <SoftKeyMapping>  
        <name="MENU" avgX="102" avgY="800" />  
        <name="BACK" avgX="240" avgY="800" />  
        <name="HOME" avgX="320" avgY="800" />  
        etc...  
      </SoftKeyMapping>  

Any touch press which coordinates match (more or less 20 pixels) with one of
the defined avgX and avgY values, will be considered as a key press.  
  

Find the touchscreen patterns

Type  **\> adb shell getevent \<touchscreen_channel_id\>** (channel id begins with
/dev/input/event... see Find event channels above) in your command window.
Touch your phone screen quickly (for not getting too much traces) and take
care to perform only one press on the screen. Then look **carefully** at the
event traces obtained. Please remember that the event traces values are always
in hexadecimal, but must be converted in decimal in the config file.  
  
Now edit your config file, and indicate the touchscreen event patterns in the
<Touchscreen> section.  
  

* Identify the **flush** event, which is always "0000 0000 00000000". Insert the following line in your config file :  

        <Pattern name="flush" value="0 0 0" />  
  
For the next steps, it is important to notice that between two flush events,
there is always the same sequence of events types. So in the following, we
will call a **sequence** the set of events between two flush events. Looking
at the other configuration files might also help you a lot, because you'll
find often the same touchscreen patterns from a device to another.  
  
![An example of sequence](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/Config_adb_shell_sequence.png)  

* If the **flush** event line is always preceded by the same event (for example "0000 0002 00000000"), add the following line in your config file :  

        <Pattern name="flush2" value="0 2 0" />  
  

* In a sequence of events, identify the **X** and **Y** event lines. They often look like :  

      0003 <X_hexa_code> <X_position_code>  
      0003 <Y_hexa_code> <Y_position_code>  

with Y_hexa_code = X_hexa_code + 1, and X_position_code & Y_position_code
values varriing. Add the the following lines in your config file :  

       <Pattern name="X" value="3 <X_hexa_code>" />  
       <Pattern name="Y" value="3 <Y_hexa_code>" />  
  

* Type  **\> adb shell getevent -p** in your command window, and look at the min and max values corresponding to the X_hexa_code. Look at the technical documentation of your phone, and find its X resolution value. Now calculate the ratio : **ratio_value = (X_max_value - X_min_value) / X_resolution_value** (ratio value is generally between 1 and 10).The ratio value can be a float value (for example 2.875). Add a line in your config file :  

        <Pattern name="ratio" value="\<ratio_value\>" />  
  
Perform the analoguous calcul to find Y ratio. If X and Y ratio are different,
replace the ratio line by the following lines : 

        <Pattern name="ratioX" value="<X_ratio_value>" >  
        <Pattern name="ratioY" value="<Y_ratio_value>" >  
  
![An example of min and max
values](https://github.com/Orange-OpenSource/ATK/blob/master/docs/help/images/Config_adb_shell_min_max_values.png)  

* In all the sequences of events, identify the the touch **down** and **up** event lines. Generally, the up event is only in the last sequence. And the down event is either present in all the other sequences, or only in the first sequence. They have the same hexa code, and can't be both in the same sequence of events. They often look like :  

       <0003_or_0001> <hexa_code> <greater_than_zero_code> (down event)  
       <0003_or_0001> <hexa_code> 00000000 (up event)  
  
Once you've found the down and up hexa code, add the the following lines in
your config file :  

        <Pattern name="down" value="<1_or_3> <hexa_code> 1" />  
        <Pattern name="up" value="<1_or_3> <hexa_code> 0" />  
  
Now type  > adb shell getevent -p in your command window, and look at the min
and max values corresponding to the down event hexa code. If the max value is
greater than 1, then add the following line :  

        <Pattern name="downmax" value="<1_or_3> <hexa_code> <max_value>" >  
  

* Finally add the following line :  

        <Threshold name="move" value="15" />  
  
this value indicate the X or Y minimum variation to consider that the user
touch action has moved. Try with the proposed value and change it if the
script recorder tool does not detect correctly touch actions.

Various configuration options

* If the down event was present in all the sequences (except the last), add this line : 
 
        <Option name="sendMouseDownForMove" value="true" /\>  
  

* In a sequence, look at the order of the events. If the touch down event is sent before the X and Y events, then add the following line :  

        <Option name="sendMouseEventFirst" value="true" /\>  
  

* If you can't find any relevant mouse up code, and that a sequence always ends with two sequential flush events, try adding the following option:  

        <Option name="sendFlushTwiceForMouseUp" value="true" />  
  

* If you can't find any relevant mouse up or mouse down event code in the sequences, try adding the following option:  

        <Option name="useSmartTouchDetection" value="true" />  
  

* If touch Press events are correctly recorded, but not well replayed, try adding the following option:  

        <Option name="useMonkeyForPress" value="true" />  
  

* If touch events are correctly recorded, but not well replayed, try adding the following option:  

        <Option name="dontUseMonkey" value="true" />  
  

Congratulations, you've finished to configure your new Android phone !

Now test it with the ATK script recorder tool ...  
  
**_Please note _** that a correct Android configuration may not guarantee that the phone will perfectly work with ATK, because of some variations in phones implementations of the communication protocol. For any issue, please contact the ATK development team.  
  