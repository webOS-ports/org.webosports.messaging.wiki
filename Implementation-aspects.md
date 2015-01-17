## Starting a new conversation

When starting a new conversation the messaging app has to let the user select one or more persons to start the conversation with first. After that it can create a com.palm.chatthread:1 object with all the details. This object has the following fields:

* timestamp (integer)
 * chatthread creation time (unix timestamp)
* personId (integer)
 * Id of the person object (from com.palm.person:1, aggregated person from single contacts) this chat happens with
* displayName (string)
 * String which will be used in thread list view (by default the name or number of the contact)
* replyAddress (string)
* normalizedAddress (string)
* replyService (string)
* summary (string)
 * Summary of the thread. Normally the last message text.
* flags (object)
* flags.visible (boolean)
 * wether the chatthread should be displayed in the thread list view or not.

If the user starts typing a message but then cancel the action before sending the message the chatthread should be deleted again. However it needs to be present before the first outgoing message object (which should be directly assigned to the chatthread on creation by the messaging app) is created.

## Open questions

* How is a chatthread with multiple recipients handled when it only as a single personId field?