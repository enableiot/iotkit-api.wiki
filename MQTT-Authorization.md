What is AA using to identify / authenticate and authorize the sender? 

Using a client certificate shared by all devices is NOT enough (this only confirms the device is one of the millions of devices that have the client certificate - asymptotically close to useless). 

Given that we are assigning each device a token, it make no sense to also generate a unique client cert - agreed?

Could the token somehow be sent as the userid / password at MQTT connection time? We could then use a JAAS plugin to authenticate. Perhaps this could also be used to restrict the topics the client could publish (to those with the proper account/device).

Is the token also sent in the JSON document? 

If we can't check the token when the connection is established, we should check it in the actor for each message.
