# About the program

This program is only intended to be used by people that doesn't wants to use the LogicAnalyzer main software and use the device with PulseView. It captures the samples into a .CSV file that can be then imported into PulseView. Is not the best experience but at least it gives you the possibility to use the device without the main software. It also can be used if you have an OS that has no graphical interface, mostly Linux without a desktop manager.

# The command line.

The command line is divided into "verbs" and "values". A "verb" indicates which operation you want to perform and a "value" specifies a required parameter to execute the verb.

There are three main verbs: "capture" which starts a capture on a device, "netconfig" which configures the WiFi parameters of a W device (of course it must be connected through USB to do this) and "help" which will show the command line help.

# The capture verb

To capture