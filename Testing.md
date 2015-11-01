This will document commands useful for testing the messaging stack

## Sending a SMS message

`luna-send -n 1 -a org.webosports.app.messaging luna://com.palm.db/put '{"objects":[{"_kind": "com.palm.smsmessage:1", "flags": {"visible": true}, "folder":"outbox","status":"pending","to": [{ "addr": "+491234567890" }], "localTimestamp":0,"messageText":"Message Text","serviceName": "sms","timestamp": 0}]}'`

This will create a new SMS message object which will be picked up shortly by the telephony service and send accross the mobile network to the recipient. If you want to inhibit sending the message but still let the telephony service mark it as successfully sent add the "inhibitNetworkSend" field to the object.

`luna-send -n 1 -a org.webosports.app.messaging luna://com.palm.db/put '{"objects":[{"_kind": "com.palm.smsmessage:1", "flags": {"visible": true}, "folder":"outbox","status":"pending","to": [{ "addr": "+491234567890" }], "localTimestamp":0,"messageText":"Message Text","serviceName": "sms","timestamp": 0,"inhibitNetworkSend":true}]}'`

## Emulating an incoming message

It is possible to emulate an incoming message by creating a db8 message object with the following command

`luna-send -n 1 -a org.webosports.app.messaging luna://com.palm.db/put '{"objects":[{"_kind": "com.palm.smsmessage:1","flags":{"read":false, "visible": true},"folder":"inbox","status":"successful","serviceName":"sms","messageText":"Message Text","localTimestamp":0,"timestamp":0,"from":{"addr":"+461234567890"}}]}'`

This will trigger the messaging service to put the new message into an existing chatthread or create a new one.