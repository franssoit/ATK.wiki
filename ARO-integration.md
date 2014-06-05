If you dont know yet what ARO is, I'd suggest you to read more about it [here](http://developer.att.com/application-resource-optimizer?sid=29147&utm_source=Orange&utm_medium=PartnerLink&utm_Campaign=AROPartnership )

When you are monitoring a phone or running a test suite, you can tell ATK to launch the _ARO Data Collector_.
This can be done through the monitoring configuration by checking "enable ARO".
![Enabling ARO](https://raw.githubusercontent.com/Orange-OpenSource/ATK/master/docs/help/images/ARO_enabled.png)

When your monitoring session or script has finished, ATK will pull the data collected by ARO from your phone and save them with its own measures (CPU,memory,...). 

Then, if you open an ATK result directory that contains ARO collected data, it will also launch ARO to let you analyze the traffic (at the moment this feature requires some tweak in ARO source code in order to make it work, see [this fork](https://github.com/pcrepieux/ARO)).

![ARO diagnostics](https://raw.githubusercontent.com/Orange-OpenSource/ATK/master/docs/help/images/ARO_diagnostics.png)