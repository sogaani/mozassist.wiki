
## Google Actions
Google Actions provide service to Google assistant clients(e.g. smartphone, speaker ...) as server.

### [DialogFlow](https://developers.google.com/actions/dialogflow/)
* Pros
* Cons
    * Users need to speak [action name](https://developers.google.com/actions/dialogflow/#define_actions) in addition to sentence which meanies device operation.
    * Need a server centralizing the Gateway.
    * If support multi languages, should define conversations per Languages.

### [Action SDK](https://developers.google.com/actions/sdk/)
* Pros
    * Getting a raw text from google assistant standardize conversation with devices, according to command API which implemented on the Gateway. User can same text
* Cons
    * Users need to speak [action name](https://developers.google.com/actions/dialogflow/#define_actions) in addition to sentence which meanies device operation.
    * Need a server centralizing the Gateway.
    * If support multi languages, should define conversations per Languages.

### [SmarthomeAction](https://developers.google.com/actions/smarthome/)
MozAssit uses SmarthomeAction.
* Pros
    * Support multi languages without implement conversation per languages.
    * Integrate operation with devices which the Gateway support and not support. For example, If an user has a light not supported and a light supported, the user can ask "Turn on the lights" to turn on both lights. 
* Cons
    * Restrict [Device Types](https://developers.google.com/actions/smarthome/guides/) and [Operations](https://developers.google.com/actions/smarthome/traits/). However, currently they have wider supporting than the Gateway other than sensor device type.
    * Need a server centralizing the Gateway.
    * When publish service, need to send devices for Google QA test.
```
Hello Smart Home Developer, 

Thank you for submitting your app for review, and congratulations on getting this far in the process. Your app "MozAssist" (with project ID "mozassist-8fb15 (ID: 73881426618)") has passed the first review and the next step is to get your smart home device ‘Works with Assistant’ certified. 

Please fill out this intake form that Allion USA requires to begin validating your Smart Home integration. The set of QA test cases that will be run are described here. 

We work with a third-party certification vendor called Allion USA for device testing and certification. Please complete the form, and follow their instructions to continue on your journey. 

Action Required - Submit the following:

    Send two sets of devices to the address in the intake form.
    Include two of each device type you’re supporting. Those devices will not be returned.
    Include setup instructions. If your app only works on certain versions of Android/iOS, include this information.
    If you are a hub or an integration provider, include your most popular devices that will be covered by the Smart Home app being validated.
    You should not have any special accounts that require whitelisting or other work done that is outside of what a typical consumer would experience.
    If you device requires a subscription to be operated and tested the subscription services should be provided to Allion USA for free.
    All servers must be in production prior to shipping devices to Allion USA. The app being verified will be considered as your production app.
    Do not submit a QA or Dev environment app to be tested.
    Make sure the icon is round @ 144x144 with a transparent background in png format.
    Ensure that the verbiage at the time of account linking says, “Google is requiring access …. ” and not “Google Assistant” or anything else.

Important Notes

    Allion USA’s email for this testing: allion-google-testing@googlegroups.com
    Google will cover only the first two rounds of certification testing. If your integration requires additional rounds of testing, you will be responsible for the cost of that work with Allion USA.

If you have questions here, please coordinate with Allion USA directly.
```

## Google Assistant SDK
Google Assistant SDK is embeded to Google assistant clients(e.g. smartphone, speaker ...) as client and enable to use Google assistant service.

### [Google Assistant Library for Python](https://developers.google.com/assistant/sdk/reference/library/python/)
Nothing reason use this library, because this is client library. We can use speakToMe other than this.

### [Google Assistant Device SDK](https://developers.google.com/assistant/sdk/reference/rpc/google.assistant.devices.v1alpha2)
* Pros
    * Support multi languages without implement conversation per languages.
* Cons
    * Other client devices can not operate the devices which defined by this SDK. They may support other clients operating devices in the future. See [here](https://developers.google.com/assistant/sdk/reference/rpc/google.assistant.devices.v1alpha2#executionmode).
    * Restrict [Device Types](https://developers.google.com/assistant/sdk/reference/device-registration/model-and-instance-schemas) and [Operations](https://developers.google.com/assistant/sdk/reference/device-registration/model-and-instance-schemas).