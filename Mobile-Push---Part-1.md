* What is a push notification?
   * support portal
* create a push notification in the template editor
* we need to set up the flow of how to show the push notification on the customer's application
   * for iOS, once we send down the notification it is automatically rendered based on the payload that is passed down
   * for android, we have to specify the rendering in the SDK
* mobile app
   * contains the push integration
   * firebase - Android
      * API key
   * APNS - iOS
      * .p12 certificate (production/sandbox)
      * .p8 certificate (long lived cert)
* Amazon SNS - how we route notifications to the end user (APNS/firebase)
* How do I send a push notification to a customer?
   * directly through API - send push notification to user
   * user's device has to be registered
      * devices are listed under user profile
      * checks endpointEnabled
   * how does endpointEnabled get populated?
      * registerDeviceToken API 
      * when an app launches, this API gets called automatically
      * creates a new device under the list if not existing
      * disableDevice API will set endpointEnabled to false
* selective push
   * within campaigns, I can target specific applications
   * application can handle the logic
* types of notifications
   * interruption level - passive, active, time sensitive, critical (requires additional permissions)
   * relevance score - orders notifications on the user end
   * badge count - shown on application icon
   * wake up - wakes up the app in the background and checks for new content
   * data feeds - third party data
* Action buttons
   * performs a specific action as well as tracking which button was pressed on the SDK
   * base default action is opening the app
   * custom action - custom action handler is defined in the mobile app itself

  