## Introduction
* UIKit - framework that allows you to built iOS apps from scratch
* public release in 2008
* SwiftUI was released in 2019
* vast majority of apps are built in UIKit
## View Controllers
* storyboard is the primary way of building an app visually in UIKit
* **view controllers** represent the screens for the application
* UIKit apps follow MVC architecture (model-view-controller)
* **lifecycle methods:**
   * **viewDidLoad** - called when view is created
   * **viewWillAppear** - called right before view appears
   * **viewDidAppear** - called right after view appears
   * **viewWillDisappear** - called right before view is removed
   * **viewDidDisappear** - called right after view is removed
   * **didReceiveMemoryWarning** - when app uses too much memory
* App files:
   * AppDelegate - responds to external events
   * SceneDelegate - called when screen or window is displayed
   * assets - catalog where we put all of our images
   * launchScreen - displayed when app launches
* Controls
   * subclass of a UI view - buttons, text entry, etc.
   * root UI view is composed of controls
   * UIButton, UILabel, UITextView, UITextField, UISlider, UISegmentedControl
   * check out human interface guidelines (Apple)
## Auto Layout
* uses constraints to position controls
* **stack view** automatically arranges controls vertically and horizontally
## IBActions and IBOutlets
* connections between controls and view controller
* editing the storyboard is done in **interface builder**
* **IBAction**
    * lets interface builder know that method can respond to events
    * reference the method inside interface builder
* **IBOutlet**
    * gives you access to properties and methods of a control
    * connects interface builder to view controller code
## Keyboard Control
* **responder chain** is the control that receives all events
* if a responder declines to respond, the event is passed to the next eligible control
* **first responder** is the control that receives all events
* keyboard acts as the first responder
   * first responder must resign its status to give up control (**resignFirstResponder**)
   * good place is in the delegate method **textFieldShouldReturn**
* we must connect the view controller as a **delegate** for the text input
## Images
* UIImageView
* we store images in an asset catalog
* we add the image to a **UIImageView**
* the most important thing is how images scale
   * **aspect fit** - scales image to fit the bounds of the image view
   * **aspect fill** - uses the image current size and fills up frame
   * **scale to fill** - fill up the image frame without regards to aspect ratio
* we can use **PHPicker** to set up user selected images
* **PHPicker** is imported from the PhotosUI library
## Alerting the User
* alerts allow us to inform the user or prompt a response
* **alert controller** - takes title of an alert, the message and the alert style
* **alert style** - alert or action sheet
* button style - default, cancel, destructive
## Creating a New Screen
* create a new view controller in storyboard and in code
   * view controller is a view controller object on the storyboard
   * view controller is a **cocoa touch class** in code
* we need to configure the view controller in the storyboard to reference code in the **identity inspector**
* common mistake is to add to code and not configure the storyboard
* use IBActions and IBOutlets to have the code interact with the view
## Navigation Controller
* **present** can be used to modally present a view controller
* we use a navigation controller to collect view controllers
   * navigation controller come with navigation bar
   * view controllers are organized in a **stack**
   * view controllers are connected by **segues**  