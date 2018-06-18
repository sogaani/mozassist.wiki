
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