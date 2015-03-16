<img src="http://baczkowicz.pl/mqtt-spy/images/mqtt-spy-logo.png" align="left" hspace="10" vspace="6">

mqtt-spy is an open source utility intended to help you with monitoring activity on MQTT topics. It's been designed to deal with high volumes of messages, as well as occasional publications.

mqtt-spy is a JavaFX application, so in theory should work on any operating system with an appropriate version of Java 8 installed. Tried on Linux Mint 16/17 and Windows 7/8 (note: because of the ControlsFX dependency, versions prior to 0.1.0 are not fully compatible with JRE/JDK 8u20 & above).

mqtt-spy-daemon is a Java-based command line tool that does not require a GUI environment. Basic functionality works with Java 7, whereas some of the advanced features like scripting require Java 8 to be installed.

Both tools are still in development, so over the next couple of months more features should become available. For details on what's currently available see the wiki.

## Getting in touch ##

If you have any suggestions, find any bugs, or would like to contribute to the project, please get in touch, either via this page or Twitter (@mqtt\_spy).

## Screenshots ##
#### Control panel (mqtt-spy) ####
![http://baczkowicz.pl/mqtt-spy/images/mqtt-spy_v0.1.3_control-panel.png](http://baczkowicz.pl/mqtt-spy/images/mqtt-spy_v0.1.3_control-panel.png)

#### Connection tab (mqtt-spy) ####
![http://baczkowicz.pl/mqtt-spy/images/mqtt-spy_v0.1.3_connection-tab.png](http://baczkowicz.pl/mqtt-spy/images/mqtt-spy_v0.1.3_connection-tab.png)

#### Console output (mqtt-spy-daemon) ####
![http://baczkowicz.pl/mqtt-spy/images/mqtt-spy-daemon_v0.0.4.png](http://baczkowicz.pl/mqtt-spy/images/mqtt-spy-daemon_v0.0.4.png)

## Comparison ##

The following table shows a comparison of the key features between mqtt-spy-daemon and mqtt-spy (as seen on screenshots above).

<table cellpadding='5' border='1' cellspacing='0'>

<th>Feature</th><th>mqtt-spy-daemon</th><th>mqtt-spy</th>

<tr>
<td>User interface</td>
<td align='center'>Console</td>
<td align='center'>GUI</td>
</tr>

<tr>
<td>Required version of Java</td>
<td align='center'>Java 7 or later</td>
<td align='center'>Java 8 Update 20 or later</td>
</tr>

<tr>
<td>Supported MQTT protocol version</td>
<td align='center'>3.1 & 3.1.1</td>
<td align='center'>3.1 & 3.1.1</td>
</tr>

<tr>
<td>MQTT SSL/TSL support</td>
<td align='center'>-</td>
<td align='center'>-</td>
</tr>

<tr>
<td>Multiple connections<br>
& connection management</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>High availability (multiple server URIs, reconnection<br>
& resubscription)</td>
<td align='center'>Yes</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Configuration file driven</td>
<td align='center'>Yes</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Diagnostic logging</td>
<td align='center'>Yes</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Manual publications</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Scripted publications</td>
<td align='center'>Yes (started automatically)</td>
<td align='center'>Yes (started via GUI)</td>
</tr>

<tr>
<td>Predefined subscriptions</td>
<td align='center'>Yes</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Subscription scripts (e.g. auto-reply or payload reformatting)</td>
<td align='center'>Yes</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Subscription management</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Received message preview</td>
<td align='center'>Yes (basic - in the log)</td>
<td align='center'>Yes (advanced - GUI & log)</td>
</tr>

<tr>
<td>Message browsing & searching</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Message content<br>
formatting & conversions</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Topic summary,<br>
topic filtering & searching</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Charts / graphing</td>
<td align='center'>-</td>
<td align='center'>From version 0.1.8</td>
</tr>

<tr>
<td>Creating message log (audit)</td>
<td align='center'>Yes</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Message log browsing</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Message log replay</td>
<td align='center'>Yes</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Checking for updates at start-up</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

</table>

## Wiki ##

For more information on mqtt-spy see the following wiki pages:

  * [Getting started](GettingStarted.md) (a quick guide to starting with mqtt-spy)
  * [Overview](Overview.md) (key features & more screenshots)
  * [Configuration](Configuration.md) (brief description of all configuration parameters)
  * [Changelog](Changelog.md)
  * [Logging](Logging.md)

For information on mqtt-spy-daemon see the [Daemon](Daemon.md) wiki page and its [Changelog](DaemonChangelog.md).

For help on writing scripts for both mqtt-spy and mqtt-spy-daemon see the [Scripting](Scripting.md) wiki. For details on message logging functionality see the [Message log](MessageLog.md) wiki.

## Dependencies ##

The project makes use of the following projects and libraries:

  * Eclipse Paho's MQTT Client Java libraries (http://www.eclipse.org/paho/)
  * Moquette, for its topic matching functionality (https://code.google.com/p/moquette-mqtt/)
  * ControlsFX, for various dialogs (http://fxexperience.com/controlsfx/)
  * RichTextFX, for highlighting found text (https://github.com/TomasMikula/RichTextFX)
  * JFXUtils, for pan & zoom in charts (https://github.com/gillius/jfxutils)
  * Oxygen icons

## Donations ##

Of course you can use mqtt-spy for free and you don't need a licence for it. But if you find it helpful in your day to day work, and consider it being worth a few pennies or cents, please donate at http://fundraise.unicef.org.uk/MyPage/mqtt-spy or  http://www.justgiving.com/mqtt-spy. All money goes to **UNICEF**.

## Downloads ##

#### mqtt-spy ####

Compatible with JRE/JDK 8u20 & above:
  * 0.1.6 - http://tinyurl.com/mqtt-spy-download/mqtt-spy-0.1.6-jar-with-dependencies.jar
  * 0.1.7 - http://tinyurl.com/mqtt-spy-download/mqtt-spy-0.1.7-jar-with-dependencies.jar
  * 0.1.8 - http://tinyurl.com/mqtt-spy-download/mqtt-spy-0.1.8-jar-with-dependencies.jar
  * 0.1.9 beta (build 61) - http://tinyurl.com/mqtt-spy-download/mqtt-spy-0.1.9-beta-b61-jar-with-dependencies.jar

Compatible with JRE/JDK 8u5 & 8u11:
  * 0.0.11 - http://tinyurl.com/mqtt-spy-download/mqtt-spy-0.0.11-jar-with-dependencies.jar

#### mqtt-spy-daemon ####

  * 0.0.4 - http://tinyurl.com/mqtt-spy-download/mqtt-spy-daemon-0.0.4-jar-with-dependencies.jar

#### mqtt-spy & mqtt-spy-daemon archives ####
All versions are also available at https://drive.google.com/folderview?id=0B3K44MOFJ2-PTktfSGFPRVhzcEk&usp=sharing.