## The message object
The message object com.palm.message:1 looks like this. Some parts are resemblance of legacy and some information might not be 100% fleshed out, yet.

* conservations (array)
 * array of chatthread ids, this should be filled in, if chatthreads already exist, i.e. if the user is replying to a previous messages
* flags (object)
 * flags.visible = true should always be set for normal messages
 * flags.read = true field might be set by messaging app
* folder (string)
 * "outbox" for outgoing messages
 * "inbox" for incomming messages
* localTimestamp (integer)
 * timestamp this message was received / send
* messageText (string)
* serviceName (string)
 * "sms" for sms, "mms" for mms, every IM should also have its own distinct serviceName it looks for new messages in the com.palm.message:1 db to send them
* status (string)
 * transmission status, "pending" for new messages. Will be changed to "successful", when message was send
* timestamp (integer)
 * timestamp this was handled by the network or so?
* to (array)
 * ONLY for messages in outbox. Array of recepients, every recepient is an object with "addr" field where the IM-address or phonenumber goes and optionally a name field for display purposes
* from (array)
 * ONLY for messages in inbox, object with "addr" field with phonenumber/IM-address of sender

## The chatthread object
These objects will be created by the chatthreader service. They will be created for incomming and outgoing messages that do not have the conversations array filled.

* timestamp (integer)
 * chatthread creation time (unix timestamp)
* personId (string)
 * Id of the person object (from com.palm.person:1, aggregated person from single contacts) this chat happens with
* displayName (string)
 * String which will be used in thread list view (by default the name or number of the contact)
* replyAddress (string)
* normalizedAddress (string)
* replyService (string)
 * This should be interpreted as the default reply service. The user should be able to changes this for each message he sends (legacy phones had a Dropbox in the reply-scene for that)
* summary (string)
 * Summary of the thread. Normally the last message text.
* flags (object)
* flags.visible (boolean)
 * wether the chatthread should be displayed in the thread list view or not.
* flags.locked (boolean)
 * will be set to true, if no replies are possible anymore (probably because the person does not exist anymore, i.e. contact was deleted)
* unreadCount (integer)
 * number of unread messages 

## Sending a message in a new conversation
The messaging app only has to create message objects in com.palm.message:1 with folder set to "outbox" and the array "to" filled with objects which at least have an "addr" field where the target address goes. For multiple recepients the messaging app has to add multiple entries to the "to"-array of the message object. The chatthreader will assign the messages to the right chatthreads and handles creating chatthreads if none for the persons / addresses already exist.

## Replying in a conversation
Similar to the new conversation case the messaging app has to create a message object in com.palm.message:1 with folder set to "outbox" and fill the "to" array. For multiple recepients it can fill multiple entries there. 
Additionally the messaging app should fill the "conversations" array with the db8 ids of the chatthread in which the user replied.
