## Overview ##

mqtt-spy & mqtt-spy-daemon provide a mechanism to script message publications and processing of received messages. This is done by running a script written in JavaScript (that is compliant with the Java Nashorn specification).

## Publishing messages ##

All following sections apply to both mqtt-spy and mqtt-spy-daemon, unless stated otherwise.

### Interface between mqtt-spy/mqtt-spy-daemon and scripts ###

Most interaction between a script and mqtt-spy/mqtt-spy-daemon is done via the `mqttspy` object.

#### Publishing messages ####

In order to publish messages, the script must call an appropriate method on the `mqttspy` object. There are two methods available for publishing messages:

  * `mqttspy.publish(topic, messagePayload);`
  * `mqttspy.publish(topic, messagePayload, qos, retained);`

#### Publishing parametrised messages ####

_This feature is available from v0.1.3 of mqtt-spy._

mqtt-spy, apart from supporting standard manual publications, allows you to define your message parameters (i.e. topic, payload, QoS, retained) and then pass it to a chosen script for publication.

This allows you to enrich the message, e.g. by adding a timestamp, sequence number, digital signature, or defining your custom message envelope or encoding.

The defined message is available as a `message` object in your script, so for instance you can do:

`mqttspy.publish(message.getTopic(), message.getPayload() + i, 0, false);`, where 'i' is a loop parameter. For more details see the 'Interacting with message objects' section.

#### Supporting methods ####

The `mqttspy` object exposes additional helper methods:

  * `var result = mqttspy.execute(command);` - executes a command line command (e.g. call a system command)
  * `var success = mqttspy.instantiate(className);` - instantiates a class with the given package name and class name, e.g. by passing `com.test.MyClass`, the following object `com_test_MyClass` becomes available, e.g. `var myResult = com_test_MyClass.myCustomMethod();`

#### Message log replay ####

For details see the [Message Log Replay](MessageLogReplay) wiki.

#### Script health reporting ####

mqtt-spy keeps an eye on the running scripts, detecting whether the script is publishing messages or reporting it is not frozen. If the script is to perform regular long sleeps, use the `mqttspy.setScriptTimetout(timeoutInMilliseconds);` method to increase the default value of 5 seconds (5000ms).

If the script is to perform other actions than message publications, and they might take a long time, call `mqttspy.touch();` to inform mqtt-spy that the script is alive and running OK.

### Interacting with the script from the UI (mqtt-spy only) ###

Each script can be started from the UI. Once running, a request to stop the script can be issued. That request is only going to be handled if the script calls methods the react to the interrupted status of a thread they are running in. One of those methods is `Thread.sleep(timeToSleep);`.

### Samples ###

#### Simplest publication script ####

```
mqttspy.publish("/mqtt-spy/script/sample1/", "hello :)");
```

#### Handling stop requests (mqtt-spy only) ####

In order to stop a script after a stop request or an error, follow this example.

```
// Wrap the script in a method, so that you can do "return false;" in case of an error or stop request
function publish()
{
	var Thread = Java.type("java.lang.Thread");

	for (i = 0; i < 10; i++)
	{
		mqttspy.publish("/mqtt-spy/script/sample2/", "hello" + i);

		// Make sure you wrap the Thread.sleep in try/catch, and do return on exception
		try 
		{
			Thread.sleep(1000);
		}
		catch(err) 
		{
			return false;				
		}
	}

	// This means all OK, script has completed without any issues and as expected
	return true;
}

publish();
```

#### Publishing current time ####

```
function publishTime()
{
	var Thread = Java.type("java.lang.Thread");
	var Date = Java.type("java.util.Date");
	var SimpleDateFormat = Java.type("java.text.SimpleDateFormat");
	
	var TIME_FORMAT_WITH_SECONDS = "HH:mm:ss";
	var TIME_WITH_SECONDS_SDF = new SimpleDateFormat(TIME_FORMAT_WITH_SECONDS);

	while (true)
	{
		var currentTime = TIME_WITH_SECONDS_SDF.format(new Date());
		
		mqttspy.publish("/time/", currentTime, 0, false);

		// Sleep for 1 second and handle a stop request 
		try 
		{
			Thread.sleep(1000);				
		}
		catch(err) 
		{
			return false;				
		}
		
		// Keep mqtt-spy informed the script is still running
		mqttspy.touch();
	}

	return true;
}

publishTime();
```

#### Publishing an image ####
```
function publishImage()
{
	var Files = Java.type("java.nio.file.Files");
	var Paths = Java.type("java.nio.file.Paths");
	var Path = Java.type("java.nio.file.Path");

	var path = Paths.get("/home/user/Desktop/image.png");
	var data = Files.readAllBytes(path);
	
	mqttspy.publish("topicForImages", data, 0, false);

	return true;
}

publishImage();
```
## Processing received messages ##

_This feature is available from v0.0.4 of mqtt-spy-daemon and v0.1.3 of mqtt-spy._

There are three main uses for processing received messages with a script:

  * Auto-reply, based on the content of the received message
  * Reformatting the message before displaying it or logging it (e.g. removing custom message envelope or encoding)
  * Triggering other actions (e.g. diagnostic logging, executing system commands)

The script to run is configured per subscription, and passed to the message as `receivedMessage` object.

### Samples ###

#### Auto-reply ####

```
function publishReply()
{
	mqttspy.publish(
			"/reply", "<simpleReply><topic>" + receivedMessage.getTopic() + "</topic>" 
			+ "<payload><![CDATA[" + receivedMessage.getPayload() + "]]></payload>"
			+ "</simpleReply>", 0, false);
		
	return true;
}

publishReply();
```

#### Modify/reformat payload ####

```
function modify()
{
	receivedMessage.setPayload("<wrapped>" + receivedMessage.getPayload() + "- modified :)</wrapped>");
	
	return true;
}

modify();
```

## Search messages ##

For details see the [Message Search](MessageSearch) wiki.

## Interacting with message objects ##

_This feature is available from v0.0.4 of mqtt-spy-daemon and v0.1.3 of mqtt-spy._

Whether accessing message parameters before publication (`message` object), or processing a received message (`receivedMessage` object), the following methods are available:

  * `String getTopic();` - retrieves the message topic
  * `String getPayload();` - retrieves the message payload as string
  * `void setPayload(final String payload);` - sets the message payload (so that for instance you can reformat the message before displaying it or logging)
  * `int getQoS();` - gets the quality of service
  * `boolean isRetained();` - gets the retained flag

## Diagnostic logging ##

mqtt-spy & mqtt-spy-daemon also expose their logger (log4j) to their scripts. The object is simply called `logger`, and exposes all standard slf4j/log4j methods, e,g. `logger.info("Reading XML from a file...");`

## Help ##

If you need further help, search for "java nashorn" and you should get plenty of examples. If still struggling, tweet to @mqtt\_spy.