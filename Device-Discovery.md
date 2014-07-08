This API exists simply to allow a device to notify the cloud of it's existence and current IP address BEFORE it has been activated. This MAY allow a user to remotely access the device. For example, the user might SSH into the device to set its activation code, enabling it to be activated.

This solves the chicken/egg problem where one cannot SSH (over IP) without the IP address, but one cannot get the IP address without SSHing into the device. (of course there are many other ways to find the IP address, such as the ARP cache, but experience shows that many people are not familiar with these).

The id is any value which would enable a user to recognize the device, such as MAC address, serial number, etc.

The cloud will store this data and allow a user to search for recently discovered devices based on a partial match of the ID. It will display the last discovery time and the IP address. 

Of course the user must have the proper credentials to remotely access the device.

The data will be periodically garbage collected.

For registration and activation flow, see [[Device Management#wiki-explicit-device-registration]].

	PUT /discoveries/{id}
	
	Request (application/json)
	
	        { 
	          "on": 1354741967799,
	          "local_ip: "10.10.1.10"
	        }
	
	Response 204