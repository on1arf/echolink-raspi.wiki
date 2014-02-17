&nbsp;
<h2 style="text-align: center;">Installation procedure for setting up an echolink node on a raspberry pi using thelinkbox.</h2>
<p style="text-align: left;">This document is part of the "build a echolink linknode for less then 100 euro" project and is aimed at people who want to learn more about the raspberry pi or about setting up "infrastructure devices". For this reason, the installation guide considers a very specific hardware setup:</p>

<ul>
	<li>raspberry pi as computing device</li>
	<li>usb audio fob as external interfacing devices</li>
	<li>(optionally) a USB-to-serial adapter</li>
	<li>small interface circuit to electrically seperate the computer from the radio. This interface contains no more then 5 components.</li>
	<li>transceiver (2nd hand handheld)?</li>
</ul>
&nbsp;

With minimal changes, this procedure should also apply to other linux devices, like the pandaboard, the beagleboard, the beaglebone black, pcduino, cutieboard or others.

&nbsp;
<h4>Step 1: Basic configuration of the raspberry pi, based on "raspbian weezy" distribution</h4>
The installation starts with the basic installation of <a title="Raspbian Wheezy" href="http://www.raspberrypi.org/downloads" target="_blank">rasbian wheezy</a> linux distribution on the raspberry pi. This procedure is described on a number of places on the net, like on <a title="Raspberry Pi" href="http://www.youtube.com/watch?v=4WdiNQEkiFc" target="_blank">youtube</a><a title="Howto install rasbian wheezy on the raspberry pi" href="http://www.instructables.com/id/How-to-install-Rasbian-Wheezy-on-the-Raspberry-P/" target="_blank">, </a><a title="Howto install rasbian wheezy on the raspberry pi" href="http://www.instructables.com/id/How-to-install-Rasbian-Wheezy-on-the-Raspberry-P/" target="_blank">instructables</a> or <a title="How to Install Wheezy" href="http://simonthepiman.com/4-1-how_to_install_wheezy.php" target="_blank">Simon The Pi Man</a>.

&nbsp;

During the installation procedure ("raspiconfig"), make sure the following steps are done:
<ul>
	<li>Do "resize flashcard" to optimise the usage of the flashcard</li>
	<li>Set the amount of memory for the GPU to the minimum: 16 M</li>
	<li>change password (VERY important)</li>
</ul>
&nbsp;

Afterwards, upgrade the software and the pi to the latest version:
<ul>
	<li><strong><em>sudo apt-get update</em></strong></li>
	<li><strong><em>sudo apt-get upgrade</em></strong></li>
	<li><strong><em>sudo apt-get dist-upgrade</em></strong></li>
</ul>
Note that this process can take anything from two up to three hours depending on the speed of the SD cards used. So do make sure you have a good cup of coffee at hand! :-)
&nbsp;

&nbsp;

Then reboot to activate the updates:
<ul>
	<li><em><strong>sudo reboot</strong></em></li>
</ul>
&nbsp;

&nbsp;
<h4>Step 2: ALSA Sound</h4>
Linux -like most computer architectures- has a several different API software interfaces to allow applications to deal with audio. The most important ones are OSS (open sound system), ALSA (Advanced Linux Sound Architecture) and portaudio (cross-platform audio API). The "thelinkbox" application uses OSS.

As the raspian linux distribution that comes with the Raspberry pi by default only contains the ALSA API, the "alsa-oss" must be added to the system. This package is a emulation-layer that allows application to use the OSS API, although in the background the ALSA API is used.

&nbsp;

Alsa-oss includes some kernel-modules that must be loaded. This is done as follows:
<ul>
	<li>Install package:<br>
<strong><em>sudo apt-get install alsa-tools alsa-oss</em></strong></li>
</ul>
<ul>
	<li>Load kernel modules:<br>
<strong><em>sudo modprobe snd-pcm-oss</em></strong><br>
<strong><em> sudo modprobe snd-mixer-oss</em></strong></li>
</ul>
<ul>
	<li>Verify that the OSS audio-devices are found:<br>
<strong><em>ls -l /dev/dsp*</em></strong><br>
<br>
This should present two devices:<br>
/dev/dsp<br>
/dev/dsp1.<br>
<br>
These two interface are software interfaces pointing to particular hardware devices. /dev/dsp is the device of the onboard audio device of the bcm2835 chip of the raspberry pi. This device is playback only. <br>
/dev/dsp1 is the device interface for the external USB audio-fob.</li>
<br>
	<li>For the kernel-modules to be loaded at boottime of the raspberry pi, modify the file below:
<em><strong>sudo nano -w /etc/modules</strong></em> and add the following lines at the end of the file:
snd-mixer-oss<br>
snd-pcm-oss<br>
After editing, the file should look like this:</li>
</ul>
<pre> <em># /etc/modules: kernel modules to load at boot time.</em>
<em> #</em>
<em> # This file contains the names of kernel modules that should be loaded</em>
<em> # at boot time, one per line. Lines beginning with "#" are ignored.</em>
<em> # Parameters can be specified after the module name.</em>
<em> snd-bcm2835</em>
<em> snd-mixer-oss</em>
<em> snd-pcm-oss</em></pre>
<ul>
	<li>save file (<em><strong>control-o</strong></em>) and exit nano (<strong><em>control-x</em></strong>)</li>
	<li>Reboot the raspberry pi to verify that the modules are correctly loaded at boottime:
<em><strong>sudo reboot</strong></em></li>
	<li>After reboot do the following commands to verify that the OSS audio API has correctly detected the audio device:<br>
<em><strong>ls -l /dev/dsp*</strong></em><br>
Again, both /dev/dsp and /dev/dsp1 should be shown.</li>
</ul>
&nbsp;

&nbsp;
<h4><strong>Step 3: configuring a fixed ip-address and port forwarding</strong></h4>
An echolink node (both in link or a repeater setup) require ipv4 port forwarding to be configured on the router of your network. For that, it is required that the raspberry pi uses a fixed IP address on your LAN network.

The process to configure a fixed IP address on the raspberry pi requires modifying the file /etc/network/interfaces. The process is found on a number of places on the web like: <a title="pi static ip address" href="http://www.raspberryshake.com/raspberry-pistatic-ip-address/"> raspberryshake</a>, <a title="configuring linux / raspberry pi with a fixed ip address" href="http://www.penguintutor.com/blog/viewpost.php?id=wp6306">penguintutor</a> or <a title="configuring a static ip address on your raspberry pi" href="http://www.elinux.org/Configuring_a_Static_IP_address_on_your_Raspberry_Pi">elinux</a>.

Information on how to set up portforwarding for echolink can be found on the <a title="echolink firewall friendly" href="http://www.echolink.org/firewall-friendly.htm">echolink website</a> and on <a title="port forwarding echolink" href="http://portforward.com/english/applications/port_forwarding/Echolink/">portfward.com</a>

&nbsp;
<h4>Step 4: download source + compile + install "thelinkbox"</h4>
Execute the following commands:
<ul>
	<li><em><strong>wget http://download.thelinkbox.net/thelinkbox-latest.tgz</strong></em></li>
	<li><em><strong>tar zxvf thelinkbox-latest.tgz</strong></em></li>
</ul>
_<em>Erratum<em>_ added:
As reported by a number of people, the source-code on "download.thelinkbox.net" does not yet seams to contain the code-changes to add support for GPIO input/output.

For this reason, the following additional commands need to be added to change three files of the source-code of tlb.

<ul>
Go to the directory containing the source-code:
	<li><em><strong>cd /home/pi/thelinkbox*/linkbox</strong></em></li>
<br>
Make a copy of the original files:
<li><em><strong>mv configvars.cpp configvars.cpp.orig</strong></em></li>
<li><em><strong>mv ports.cpp ports.cpp.orig</strong></em></li>
<li><em><strong>mv ports.h ports.h.orig</strong></em></li>
<br>
Get the new files:<br>
<li><em><strong>wget http://villazeebries.krbonne.net/thelinkbox/configvars.cpp</strong></em></li>
<li><em><strong>wget http://villazeebries.krbonne.net/thelinkbox/ports.cpp</strong></em></li>
<li><em><strong>wget http://villazeebries.krbonne.net/thelinkbox/ports.h</strong></em></li>
</ul>

End of temporary quick-fix.

<ul>
	<li><em><strong>cd /home/pi/thelinkbox*</strong></em></li>
	<li><em><strong> ./configure</strong></em></li>
	<li><em><strong>make &amp;&amp; sudo make install</strong></em></li>
This process takes about 10 to 15 minutes;<br>
</ul>
&nbsp;
<h4>Step 5: Prepare thelinkbox</h4>
Execute the following commands:
<ul>
	<li>return to home directory:<br>
<em><strong>cd</strong></em></li>
</ul>
<ul>
	<li>create dedicated directory:<br>
<em><strong>mkdir tlb</strong></em><br>
<em><strong>cd tlb</strong></em></li><br>
</ul>
<ul>
	<li>copy three sample configuration files:<br>
<em><strong>cp ../thelinkbox-0.53/tlb.conf.sample tlb.conf</strong></em><br>
<em><strong>cp ../thelinkbox-0.53/port.conf.sample port0.conf</strong></em><br>
<em><strong>cp ../thelinkbox-0.53/tlb.cmds.sample tlb.cmds</strong></em></li><br>
</ul>
&nbsp;
<h4>Step 6: modify tlb.conf</h4>
Modify the configuration file "tlb.conf". This can be done using the text-editor tool nano:<br>
<em><strong>nano tlb.conf
</strong></em>

&nbsp;

The following lines need to be changed in the configuration file:
<ul>
	<li>look for the following lines:<br>
<strong>ConferenceCall = W1AW</strong><br>
Correct this with the correct value: (*)<br>
<strong><strong>;ConferenceCall = W1AW<br>
ConferenceCall = ON1ARF-L</strong></strong></li><br>
	<li>Line to change:<br>
<strong><strong>WorkingDir = /usr/home/tlb</strong></strong><br>
Correct line to:<br>
<strong>; WorkingDir = /usr/home/tlb</strong><br>
<strong><strong>WorkingDir = /home/pi/tlb</strong></strong></li><br>
	<li>Line to change:<br>
<strong>include /usr/home/tlb/port0.conf</strong><br>
<strong><strong>include /usr/home/tlb/port1.conf</strong></strong><br>
Replace as follows:<br>
<strong>; include /usr/home/tlb/port0.conf</strong><br>
<strong><strong>include /home/pi/tlb/port0.conf</strong></strong></li><br>
	<li>Line to change:<br>
<strong>;ConfEnable = 0</strong><br>
Remove ";" to activate this option: as we are a leafnode, there is no need to act as conference between users<br>
<strong>ConfEnable = 0</strong></li>
</ul>
<ul>
	<li>Line to change:<br>
<strong>ConferencePass = CW</strong><br>
Replace with your password:<br>
<strong>ConferencePass = MyEcholinkPassword</strong> (if that happens to be your password :-) )</li><br>
	<li>Line to change:<br>
<strong>ConferenceQth = Newington, Ct.</strong><br>
Replace with your location:<br>
<strong>ConferenceQth = MyQTH, MyCountry</strong></li><br>
</ul>
<ul>
	<li>Line to change:<br>
<strong>EmailAdr = w1aw@arrl.net</strong><br>
Replace with the email-address the Echolink administrators can use to contact you.<br>
<strong><strong>EmailAdr = on1arf@example.com</strong></strong></li><br>
	<li>Line to change:<br>
<strong>;RunAsUser = tlb</strong><br>
Change to:<br>
<strong>RunAsUser = pi</strong></li><br>
</ul>
<ul>
	<li>Line to change:<br>
<strong>;ConfAudioTimeout = 800</strong><br>
Replace with higher value (especially is the pi is connected behind a wireless lan network): <br>
<strong>ConfAudioTimeout = 3000</strong></li>
</ul>
<ul>
	<li>save file:<br>
do <strong>control-o control-x</strong></li>
</ul>
&nbsp;

(*) Methode to modify text using nano:<br>
use arrows to place cursor at correct line<br>
press "<strong>control-K</strong>" to delete the line<br>
press "<strong>control-U</strong>" TWICE to undelete the line + and create an additional line<br>
place cursor at the beginning of the first line<br>
type "<strong>;</strong>" to convert line into comment<br>
place cursor at 2nd line, replace value "W1AW" with correct value<br>
<br>
In the end, the line should look like this:<br>
<em>; ConferenceCall = W1AW</em><br>
<em> ConferenceCall = ON1ARF-L</em><br>
Although it is not strictly necessary, it is usually a good idea, when modifying a configuration file, to keep a copy of the lines for later reference. Adding a ';' in front of the linux will invalidate it.<br>

&nbsp;
<h4><strong>Step 7: modify port0.conf</strong></h4>
Modify the configuration file "port0.conf". This can be done using the text-editor tool nano:<br>
<em><strong>nano port0.conf<br>
</strong></em>
<br>
The following lines need to be changed in the configuration file:<br>
<ul>
	<li>Line to change:<br>
<strong>TxKeyMethod = 3</strong>Change to GPIO keying<strong> (*)<br>
TxKeyMethod = 7</strong> <strong></strong></li><br>
</ul>
<ul>
	<li>Add this line to select GPIO port 17 for PTT switching:<br>
<strong>GpioSysClassId = 17<br>
</strong></li>
</ul>
(*) for using a USB-to-serial adapter for PTT switching, see below. (bottom of the document).<br>
<ul>
	<li>Line to change<br>
<strong>RxCosMethod = 5</strong><br>
Change to "vox":<strong><br>
RxCosMethod = 0</strong></li><br>
</ul>
<ul>
	<li>Line to change:<br>
<strong>AudioDevice = /dev/dsp</strong><br>
Change to:<br>
<strong>AudioDevice = /dev/dsp1</strong></li><br>
</ul>
<ul>
	<li>Line to change:<br>
<strong>;PCMRate = 48000</strong><br>
Remove leading ';' to activate:<br>
<strong>PCMRate = 48000</strong></li>
</ul>
<ul>
	<li>Line to change:<br>
<strong>CWId = de w1aw</strong><br>
Change to the CW "id" message you would to be send, e.g. your callsign:<br>
<strong>CWId = ON1ARF</strong></li><br>
</ul>
<ul>
	<li>Line to change:<br>
<strong>;VoxThreshold = 4000</strong><br>
Change to:<strong>VoxThreshold = 500</strong></li><br>
</ul>
<ul>
	<li>Line to change:<br>
<strong>;VoxHoldTime = 1250</strong><br>
Change to:<br>
<strong>VoxHoldTime = 2250</strong></li><br>
</ul>
<ul>
	<li>Save file:<br>
do "<strong>control-o control-x</strong>"</li>
</ul>
&nbsp;

&nbsp;
<h4><strong>Step 8: starting thelinkbox</strong></h4>
To start thelinkbox in debug code:<br>
<strong>/usr/local/libexec/tlb -f /home/pi/tlb/tlb.conf -d -d</strong><br>
<br>
To start thelinkbox in normal (daemon) mode:<br>
<br>
<strong>/usr/local/libexec/tlb -f /home/pi/tlb/tlb.conf</strong><br>
<br>
&nbsp;
<br>
automatic start tlb after rebooting the raspberry pi:<br>
(to be written)<br>
<br>
&nbsp;

&nbsp;
<h4><strong>Step 9: controlling thelinkbox:</strong></h4>
Thelinkbox contains an application to issues commands to the tlb daemon process: <strong>tlbcmd</strong>. <br>Some commands that can be used are:<br>
<ul>
	<li>help</li>
	<li>connect CALLSIGN-R: connect to repeater via echolink</li>
	<li>connect CALLSIGN-L: connect to link</li>
	<li>connect *ECHOTEST*: connect to a echolink conference</li>
	<li>users: provide list of active connections</li>
	<li>disconnect CALLSIGN</li>
	<li>disconnect last</li>
	<li>disconnect all</li>
	<li>set TxKeyMethod=0: disable PTT switching.</li>
	<li>set TxKeyMethod=7: enable PTT switching</li>
	<li>shutdown (stop tlb)</li>
</ul>
&nbsp;

Thelinkbox can also be controlled using DTMF. See the file "tlb.cmds" for a list of commands as have been configured by default on thelinkbox.

&nbsp;

&nbsp;
<h4><strong>Step 10: setting audio-levels</strong></h4>
Setting the audio-levels of the echolink node is very important. It must be set sufficiently high for the vox-controlled carrier-sense mechanism to work correctly. Setting it too high will result in distorted audio.

&nbsp;

To allow linknodes to set the audio-level correctly, the echolink network provides the ECHOTEST conference.

This is the procedure to follow:
<ul>
	<li>start up thelinkbox (see above)</li>
	<li>Connect to the ECHOTEST conference:<br>
Either use tlbcmd: <strong>tlbcmd "connect *ECHOTEST*"</strong><br>
Or use <strong>DTMF</strong> code "<strong>9999</strong>" on your radio</li><br>
	<li>Use alsamixer to set audio volume correct:<br>
do <strong>alsamixer</strong><br>
press <strong>F6</strong> to select correct audio device<br>
press <strong>&lt;TAB&gt;</strong> twice to select both "capture" and "playback" in one screen<br>
use <strong>arrow-keys</strong> to select correct slider<br>
Transmit using a radio: listen to returned audio</li><br>
	<li>When the audio-level is correct, save audio-settings:<br>
press <strong>&lt;ESC&gt;</strong> to exit from alsamixer<br>
do "<strong>sudo alsactl store</strong>"</li><br>
	<li>Disconnect from the ECHOTEST conference:<br>
or using <strong>tlbcmd "disconnect *ECHOTEST*"</strong><br>
or via <strong>DTMF</strong> command "<strong>*</strong>"</li>
</ul>
&nbsp;

Using standard handheld radios and off-the-shelf USB audio-fob devices, it is not uncommon to have to set up gain and volume parameters very low. Tests using a wouxum handheld radio showed these values as good working parameters:
<ul>
	<li>volume setting on the radio set to 2 out of a scale of 1 to 10</li>
	<li>alsamixer capture gain set to to 5 (out of a scale of 0 to 100)</li>
	<li>alsamixer playback ("pcm") set to 25</li>
</ul>
&nbsp;

Especially DTMF decoding seams to require very sensitive to the volume settings of the radio and capture gain. Setting the volume of the transceiver too high can result in very bad performance for DTMF decoding.

&nbsp;

&nbsp;
<h4><strong>DONE!!!</strong></h4>
After all this, the link-node is read to use.

Some other things that might be interesting:
<ul>
	<li>Check the file "tlb.cmds" for DTMF commands that can be used. This file can be manually addapted to add, remove or change other commands. Don't forget to stop and restart thelinkbox to activate the changed</li>
	<li>Check the two configuration files (tlb.conf and port0.conf) for other options that can be set or changed. Some other interesting options include APRS to put your node on aprs.fi, using "speech-to-voice" application to play our messages, and others.</li>
	<li>Check the "hosts" file (/home/pi/hosts) that is created automatically when login into the echolink server. It contains a list of all echolink nodes. Especially interesting are the "converence-servers". Some of them are dedicated for discussions in a certain language, some are more generic chat / net-conferences and others are more technical oriented.</li>
</ul>
&nbsp;

For more information and discussions on thelinkbox or echolink in general, there are two mailinglists on yahoo that are quite interesting:
<ul>
	<li>http://groups.yahoo.com/group/thelinkbox/</li>
	<li>http://groups.yahoo.com/group/echolink/</li>
</ul>
&nbsp;

&nbsp;
<h4><strong>Hardware interface to connect Raspberry pi to the transceiver
</strong></h4>
Connecting the radio to the raspberry pi can be done in a number of different ways. Most of them are similar to the interfaces using for "digital mode" communication (RTTY, PSK, ...) on HF or for the "c2gmsk project".

&nbsp;

Different options are:
<ul>
	<li>The isolation of the audio-signal between the radio and the RPi can be done using capacitors or via coils</li>
	<li>Switching the PTT of the radio can be done via the serial interface or via a GPIO pin of the RPi.</li>
</ul>
&nbsp;

Find below an example of a basic interface-board using DC-blocking capacitors and the GPIO pins of the Raspberry pi. See <a title="RPi Low-Level Peripherals" href="http://elinux.org/RPi_Low-level_peripherals">here</a> for more info on the GPIO pins on the RPi.

&nbsp;

&nbsp;
<pre>-&gt; Audio in Dongle   -----||----- audio out radio -&gt;
                          C
-&gt; audio out dongle  -----||----- audio in  radio -&gt;
                          C

C = DC-blocking capacitor
RPi GND (P01-06)         ---------------- gnd

                                    / PTT radio
                                   /
RPi GPIO18 (P01-12)  --|&gt;|--|==|--|
                        D    R    T\
                                    &gt;---------- gnd
D = Diode
R = Resistor (33 K)
T = Transistor (NPN)</pre>
&nbsp;

&nbsp;

<strong>Using a USB-to-serial adapter</strong>

If switching the PTT of the transceiver is done via one of the control-signals of a serial adapter (an approach very common in commercial, the following changes need to be done:
<ul>
	<li>In the configuration file "<strong>port0.conf</strong>", "<strong>TxKeyMethod</strong>" must be set to <strong>3</strong> (RTS)</li>
	<li>In the configuration file "<strong>port0.conf</strong>", "<strong>DevName</strong>" must be set to the serial device used for PTT switching. When using a USB-to-serial adapter, that device will be called "<strong>/dev/ttyUSB0</strong>".</li>
	<li>In the hardware interface circuit mentioned above, the connection "RPi GND (P01-06)" should be replaced by "<strong>GND (RS232 DB9 pin 5)</strong>"</li>
	<li>In the hardware interface circuit mentioned above, the connection "RPi GPIO18 (P01-12)" should be replaced by "<strong>RTS (RS2332 DB9 pin 7)</strong>"</li>
</ul>
More information about the pin-layout of the DB9 connector for RS232 can be found <a title="DB9 pin layout" href="http://db9-pinout.com/">here</a>.

&nbsp;

Have fun!!!

73
Kristoff - ON1ARF

(document version 20130511)