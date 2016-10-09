<img src="https://eclipse.org/paho/images/paho_logo_400.png" align="left" width="200" height="60"  hspace="30" vspace="20">

## Moving to Eclipse Paho ###

**The project is being moved to Eclipse Paho - please use the new GitHub repo at https://github.com/eclipse/paho.mqtt-spy. Don't forget to star it too! This repo will only be kept as an archive/reference.**

## Project Info ##

<img src="http://baczkowicz.pl/mqtt-spy/images/mqtt-spy-logo.png" align="left" hspace="30" vspace="5">

mqtt-spy is an open source utility intended to help you with monitoring activity on MQTT topics. It's been designed to deal with high volumes of messages, as well as occasional publications.

mqtt-spy is a JavaFX application, so should work on any operating system with an appropriate version of Java 8 installed. It's been tried on various Linux distributions (Mint, Ubuntu, RedHat) and Windows 7/8.

mqtt-spy-daemon is a Java-based command line tool that does not require a GUI environment. Basic functionality works with Java 7, whereas some of the advanced features like scripting require Java 8 to be installed.

Both tools are still in development, so over the next couple of months more features should become available. For details on what's currently available see the wiki.

## Licensing and donations ##

<img src="http://baczkowicz.pl/mqtt-spy/images/unicef.png" align="right" hspace="30" vspace="5">

mqtt-spy is an open source project released under the Eclipse Public License (EPL).

Once you've had a chance to try it and wish to continue using it, please consider making a small donation to **UNICEF**. This is not enforced in any way and relies purely on you willing to contribute! :)

For personal use, it's totally up to you!

For commercial use, the suggested donation is £10 / €10 / $10 (per user per year).

You can make the donation directly on your local **UNICEF website** or via the fundraising page:

   * http://www.justgiving.com/mqtt-spy

## Getting in touch ##

If you have any suggestions, find any bugs, or would like to contribute to the project, please get in touch, either via this page or Twitter (@mqtt\_spy).

## Screenshots ##
#### Control panel (mqtt-spy) ####
![http://baczkowicz.pl/mqtt-spy/images/mqtt-spy_v0.4.0_control-panel.png](http://baczkowicz.pl/mqtt-spy/images/mqtt-spy_v0.4.0_control-panel.png)

#### Connection tab (mqtt-spy) ####
![http://baczkowicz.pl/mqtt-spy/images/mqtt-spy_v0.5.3_connection-tab.png](http://baczkowicz.pl/mqtt-spy/images/mqtt-spy_v0.5.3_connection-tab.png)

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
<td align='center'>Java 8 Update 60 or later</td>
</tr>

<tr>
<td>Supported MQTT protocol version</td>
<td align='center'>3.1 & 3.1.1</td>
<td align='center'>3.1 & 3.1.1</td>
</tr>

<tr>
<td>MQTT TLS/SSL support</td>
<td align='center'>Yes</td>
<td align='center'>Yes</td>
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
<td>Automated testing (test cases)</td>
<td align='center'>Yes</td>
<td align='center'>Yes</td>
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
decoding & formatting</td>
<td align='center'>Yes</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Topic summary,<br>
topic filtering & searching</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Creating message audit log </td>
<td align='center'>Yes</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Message audit log browsing</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Message audit log replay</td>
<td align='center'>Yes</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Charts / graphing</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Processing statistics</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

<tr>
<td>Checking for updates at start-up</td>
<td align='center'>-</td>
<td align='center'>Yes</td>
</tr>

</table>