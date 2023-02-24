<p align="center"><img src="https://user-images.githubusercontent.com/4086913/221263290-0e8598d1-3c6e-4d85-b33a-16c73146cd27.png" width="60%" height="60%" style="display: block; margin: 0 auto" /></p>

This is the main software, the LogicAnalyzer way to use the device.

# Main window

Let's take a look to the main window of the software and its sections.

<img src="https://user-images.githubusercontent.com/4086913/221268584-503ccbbd-e2f5-4146-9538-f4a750292b78.png" width="60%" height="60%" />

* 1: File menu, allows to manage capture files.
* 2: Protocol analyzers menu, allows to invoke installed protocol analyzers.
* 3: Network settings, allows to configure a WiFi device network settings.
* 4: Refresh button, refreshes the list of available COM ports.
* 5: Port selector, selects the device to connect to.
* 6: Open/Close device button, connects or disconnects to a device.
* 7: Device identification, shows which device type is connected to the software.
* 8: Repeat capture button, repeats the last capture with the same parameters.
* 9: Capture button, opens the capture dialog.
* 10: Abort button, cancels a running capture.
* 11: Channel viewer, shows the info of the captured channels.
* 12: Sample viewer, shows the captured samples.
* 13: Sample viewer position, slides the sample viewer.
* 14: Sample marker, shows which samples are displayed and is used to perform operations over the samples.
* 15: Analyzed protocol data, this is how data of a protocol analyzer is shown.
* 16: Sample viewer selector, selects how many samples are displayed in screen.
* 17: Capture info, shows information about how the current capture was realized.

Everything is mostly straight forward, the most basic usage would be to connect to a device, press over "capture", configure the capture dialog and accpet it, the device will start the capture and once the capture finishes the samples will be displayed in the sample viewer. But of course, this is the most basic usage, the software allows to do a lot more things so we're going to explore it section by section.

Now we're going to take a look to all the menus of the application to see to which functionalities we can access and then we will see how to use all the functions of the device.

## File menu

![File menu](https://user-images.githubusercontent.com/4086913/221271866-6120c791-be5c-4b26-bd29-a275d4efb10b.png)

The file menu allows to manage capture files. LogicAnalyzer allows you to store captures with all the information about the capture, this is very useful to share or compare captures, and for managing these files we use the "File" menu.

The file menu has these options:

* 1: New..., creates a new capture file. It is created using the "Signal Description Language" (from now on SDL), more info on the edit section.
* 2: Open..., opens an existing capture file.
* 3: Save..., saves the current capture, storing all the info about it and the created regions (more info on the Sample Marker section).
* 4: Export..., exports the current capture to a CSV file compatible with other programs like PulseView.
* 5: Exit, closes the application.

## Protocol Analyzers menu

![Protocols menu](https://user-images.githubusercontent.com/4086913/221272819-13497e6d-caa2-40c3-8584-708426357e57.png)

The protocol analyzers menu allows to invoke a protocol analyzer or clear the overlayed information from the sample viewer. Keep in mind that this menu is dynamic, it will show the analyzers that are installed in the "analyzers" folder, you can create your own analyzers (more info on the "protocol plugins" section)and they will be shown here. Also, this menu may change its order as it's populated based on the order that the files are found. For now lets see the ones preinstalled as default.

* 1: I2C, allows analyze the I2C protocol.
* 2: SPI, allows to analyze the SPI protocol.
* 3: Serial: allows to analyze the RS-232 protocol
* 4: Clear analysis data: clears any data that has been overlayed over the sample viewer by the protocol analyzers.

## Network settings menu

![Network menu](https://user-images.githubusercontent.com/4086913/221274712-5d324228-f04d-4e14-8609-daebda016bd8.png)

This menu has a single option, "Update network settings" and will be only enabled if the software is connected to a Pico-W analyzer through USB.
As its name implies it updates the network settings of the device.

# Connecting to devices

The connection to a single device through USB is straightforward, just select the device from the drop down and press "Open", that's it.

But there are two other device types, the "Network" device and the "Multidevice" device.

## The network device

This is used to connect to the Pico-W through WiFi. Once we select it and press "Open", this will present us with the network settings dialog.

![Network settings](https://user-images.githubusercontent.com/4086913/221276167-f4c8b5de-d591-4b90-94e6-d9e865f2b4ce.png)

This dialog is very simple, we introduce the IP address of the device (we must have configured it prior using the Network settings menu), the port and we press "Accept", if the device is available it will get connected.

## The Multidevice device

This is used to connect to up to five devices that are connected in daisy chain, the first one will act as master and will be the one responsible of detecting the trigger condition (only complex and fast triggers allowed, more info on the "Capture" section), the other four will act as slaves and will capture once the master has detected the trigger.

![Multidevice connection](https://user-images.githubusercontent.com/4086913/221277047-dccae975-ab8c-4cd9-9d39-7edbcb344218.png)

First we must select the master device, and then enable as much devices as we have connected in daisy-chain and configure their settings.
If we choose a Network device we will be presented with the network settings dialog and the introduced settings will be displayed next to the drop-down menu of the device.

Once we have all the devices set-up se can press on "Accept" and if everything works ok we will see the device comming up as "MULTI_ANALYZER_(version)". Beware that all the devices must share the same device version, if you have different versions programmed in the devices the driver will refuse to connect to them as a multidevice chain.

![Connected multidevice](https://user-images.githubusercontent.com/4086913/221278224-0e64a768-9621-433f-9031-9e6b4b3c08d6.png)

# Capture

Now that we are familiar with the connection process let's go to the real deal, capturing.

Once we press the "Capture" button we will be presented with the Capture dialog.

![Capture settings](https://user-images.githubusercontent.com/4086913/221279281-5abe0a5e-7ead-4242-8703-36d6bef0d882.png)

On the first row of the dialog we will see the basic parameters of the capture: frequency (samples per second), pre-trigger samples and post-trigger samples.

The frequency selector allows to choose the ammount of samples per second that we will capture, this can range from 3100 (3.1Khz) to 100000000 (100Mhz).

Next we have the ammount of samples that will be stored *before* the trigger happens, this is really useful to verify the state of the channels before our trigger condition has been met.

Finally we have the ammount of samples that will be stored *after* the trigger happens, that will be our main captured data.

The quantity of samples that we can capture will depend on how many and which channels we capture. These limits are:

* Up to channel 8 (Mode 0)
  * Minimum of 2 pre-trigger samples
  * Maximum of 98303 pre-trigger samples
  * Minimum of 512 post-trigger samples
  * Maximum of 131069 post-trigger samples
* Up to channel 16 (Mode 1)
  * Minimum of 2 pre-trigger samples
  * Maximum of 49151 pre-trigger samples
  * Minimum of 512 post-trigger samples
  * Maximum of 65533 post-trigger samples
* Up to channel 24 (Mode 2)
  * Minimum of 2 pre-trigger samples
  * Maximum of 24576 pre-trigger samples
  * Minimum of 512 post-trigger samples
  * Maximum of 32765 post-trigger samples