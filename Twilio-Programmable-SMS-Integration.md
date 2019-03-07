Twilio integration is there to text in a site and its overall score. There is little verification at this point on this module (and already limited in the others). 

## How to use the SMS endpoint
**/sms** is the webhook URL and accepts either POST or GET. It is for Twilio and using the Twilio Python packages.

## Setup in Twilio
Obtain your API codes and provide them to your runtime by exporting them in environment variables (detailed in the readme).

In the Twilio console, create a new messaging service.
You can give the option for "mixed" usage.
Allow to process inbound messages, and for the Request URL specify the /sms endpoint for your running instance of FS.

FS will process messages in the format of `sitename int` where a space is the identifier. For the site name, spaces are removed. In the case a sitename includes numbers this is fine, and in the case of forgetting a space this is also in fact fine since the score is read by taking the last character of the SMS body.

You can also use the free version of Twilio SMS for this.