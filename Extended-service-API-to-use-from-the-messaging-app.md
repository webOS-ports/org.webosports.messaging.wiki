The service now has some more methods that makes manipulating chatthreads much easier for the app.

## putMessage:
Parameters:
* message - full message object, including _kind field.

This method should be used to send messages, now. It requires a complete message object as argument, including the database kind. The app needs to derive the database kind for the message from the chat-provider used. For example com.palm.smsmessage:1 for SMS. The service will handle thread assignment, update the threads and store the message object in db.
The result of this call will be an array of threadIds to which the message was assigned and that are now updated in the db.

Example request:

<code>luna-send -n 1 -a org.webosports.app.messaging luna://org.webosports.service.messaging/putMessage '{"message":{"_kind": "com.palm.message:1", "flags": {"visible": true}, "folder":"outbox","status":"pending","to": [{ "addr": "+491234567890" }], "localTimestamp":0,"messageText":"Message Text13","serviceName": "sms","timestamp": 0}}'</code>


Reply:

<code>{"threadids":["JIlfE6n7ysB"],"returnValue":true}</code>

If the app knows the threadId already, because the message is an reply, it can fill the conversations-Array with that id. This will speed up processing a lot and should be done, if possible. Nonetheless it is currently advised to use this method for sending ALL messages, no matter if threadId is know or not.

## deleteChatthread:
Parameters:
* threadId - Id of the thread to be deleted

The app has no right to write into the chatthread db kind. So the service needs to handle deletion of chatthreads from DB. Also every message in the chatthread needs to be processed and either also be deleted or only the threadId needs to be removed from the conversations array. The service handles all this for the app, too. Requires parameter "threadId" with a valid threadId.

## updateThreadValues:
Parameters:
* message - message object to take the new values from
* threadId - Id of the thread to be updated

This method can be used if a chatthread should be updated with a certain message object. This will be required if a user deletes the last message of a chatthread. Then the chatthread will still display the old summary and also the old timeline. This similarly to putMessage requires a full message object and it requires the threadId.
Currently I would advise to call this method with the last message object in a chatthread, whenever the last message is deleted.