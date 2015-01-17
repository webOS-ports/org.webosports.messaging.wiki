We need to implement a minimal set of features to get the messaging app and its service working for basic needs. These are

* App needs to be a nowindow app to allow us to create notifications on incoming messages
* Thread management
* SMS management (send and receive)
* Delete a chatthread or a single message from a messaging thread
* Associate messages with contacts from our contact database
* App layout needs to be portable from small to large screens without additional changes

Additional features are

* Emoticon support
* Selecting different SMS service providers (for example we want to be able to select a channel like WhatsApp/TextSecure or SMS for sending a message depending on what is possible from the perspective of network connectivity). Eventually this can be archived by using the "serviceName" field in the com.palm.smsmmessage:1 object
* IM messaging
* MMS message support (send and receive)

