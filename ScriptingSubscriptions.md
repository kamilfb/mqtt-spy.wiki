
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