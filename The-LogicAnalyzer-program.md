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

### Basic parameters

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

This rule applies to the Multidevice the same but taking into account the device that uses the highest channel, so for example, if we have two devices we have 48 available channels, channels 1 to 24 are the first device channels, channels 25 to 48 are the second device channels that range from 1 to 24. Per example, if we choose channel 1 and channel 48 we are using channel 1 of the first device and channel 24 of the second device, so the choosen capture mode will be mode 2.

### Channels

Next we have the channel selector, this allows us to choose which channels we want to capture. You can choose randomly which channels to use, but bear in mind the rules applied by the mode selection. Besides enabling the channel for the capture we can also name the channel, this will be shown in the channel viewer after the channel number and also will be stored in any capture file that is saved (this is really useful to remember which signal is which if we store the capture for a later analysis).

### Triggers

Finally we have the trigger selector. It is divided in two differentiated sections, the Edge trigger section and the Pattern trigger section.

The edge trigger is the most simple but fastest of all, it will trigger when a channel takes a high or low value. If we select the "Edge" radio button we will be able to select one of the 24 channels which will be the trigger channel, and also we can choose if the edge is positive or negative (high or low). Beware that this trigger mode will not be available if we are using a multidevice, this can only work with pattern triggers.

The pattern trigger is a lot more complex, instead of a single channel we can use up to 16 channels and it will be met when all the specified channels form a concrete pattern, but this is also slower than the edge trigger and has some restrictions.
First, we must specify the base channel, this is the first channel used for the pattern. It can range from channel 1 to channel 16 and the pattern cannot exceed channel 16, so if we use channel 8 as the base channel we have 9 channels available for the pattern, if we choose channel 2 we have 15 channels available for the pattern, etc.

Also we can specify a "fast" mode, this mode is more restrictive but is also more precise, the pattern will only allow up to five channels but the trigger will run at 100Mhz. If we do not select the fast mode the trigger will run approximately at 66Mhz, so keep that in mind. This should not be a problem unless the trigger condition lasts less than a period, as we can choose how many samples we will capture before and affter the trigger we can set up it in a way that we are safe having for sure that we don't miss any important data. This is also compensated by the driver itself, so usually no matter which one we choose it will have approximatelly an error of +-1 sample.

The pattern trigger has these limitations because it uses a secondary PIO unit of the pico to check the trigger pattern wile the edge trigger uses the same program for capturing and detecting the trigger. This is why also we must tie together GPIO0 and GPIO1, the trigger program notifies the capture program of the trigger condition rising GPIO0 and the capture program reads it using GPIO1.