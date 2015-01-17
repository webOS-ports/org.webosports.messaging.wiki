We need to implement a minimal set of features to get the messaging app and its service working for basic needs. These are

* App needs to be a nowindow app to allow us to create notifications on incoming messages
* Thread management
* SMS management (send and receive)
* Delete a chatthread or a single message from a messaging thread
* Associate messages with contacts from our contact database
** the chatthreader already assigns a personId field when a corresponding contact is available in our database. We just have to use that one
** When creating new chatthreads we have to set the personId on our own.
* App layout needs to be portable from small to large screens without additional changes

Additional features are

* Emoticon support
* Selecting different service providers for sending, basically a person should have information of what IM / phone numbers are available. Legacy (on phones) had a dropbox on top of the compose / answer scene to select the right number or IM type (like Google Talk, AIM, Skype, back then). Something similar should be implemented.
* IM messaging
* MMS message support (send and receive)
* Groupchat support (especially for services with native support for that like WhatsApp, TextSecure). Assigning incoming messages to groupchats possibly also is the responsibility of chatthreader (in conjunction with the messaging connector).