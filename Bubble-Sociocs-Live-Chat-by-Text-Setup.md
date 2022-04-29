## Plugin Installation
* In the Bubble dashboard, go to "Plugins".
* Click on "+ Add Plugins".
* Search for 'Sociocs - "Live Chat" by Text'.
* Click on "Install".

## Plugin Configuration

### Twilio
* You can skip this step if you already have an account with Twilio.
* If you don't have an account with Twilio, you can sign up for a [free trial account](https://www.twilio.com/referral/ExBdSZ). (Once you sign up using our link, you should consider upgrading right away to receive a FREE $10 credit.)

### Sociocs
* Sign up or login on https://app.sociocs.com.
* Select "SMS (with Twilio)" in the "Connect a new channel" page. If you are an existing user, after logging in, click on "Channels" menu on the top, click on "+" button to go to the "Connect a new channel" page.
* Finish the channel setup by following the instructions.
* Go to "Connect a new channel" page again (click on "Channels" on the top menu, and click on "+" button), and select "Click to Chat by Text/SMS". Enter information and click "Next".
* You should see a code sample, find these values in the code sample: "data-channel", "data-primary-color", and "data-prompt-text". These fields are referred without "data-" prefix in the below step (e.g. "data-channel" is referred as "channel" etc.)

### Bubble Editor
* Go to the "Sociocs - Click to Chat by WhatsApp" plugin in the Bubble Editor.
* Add "channel", "primary-color", and "prompt-text" configuration parameters.
* Bubble also shows fields for adding dev keys (i.e. "channel - dev.", "primary-color - dev.", and "prompt-text - dev."). You can leave them blank.

That's it! Refresh your Bubble web app page, and you should see a chat bubble on bottom right.

User inquires can be seen and replied-to from https://app.sociocs.com or [mobile app](https://mobileapps.page.link/sociocs). **Don't forget to enable browser and mobile app notifications, so that you can reply to your users/customers right away.**