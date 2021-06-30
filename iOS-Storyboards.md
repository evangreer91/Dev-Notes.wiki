* allows you to prototype and design multiple controller views within one file
* storyboards allows you to see an apps scenes and how they're related
## Storyboard Previews
* the storyboard is stored in the **main.storyboard** file
* we can change the scene size for different devices
* design the layout by dragging controls from the object library
* **Document outline** shows all items you have inside the open storyboard file as well as any view controller and any of the controls it includes
## Tab Bar Controller
* pre-configured with two additional view controllers
* **container view** controller since it contains one or more other view controller
* arrows between the tab bar controller and the views controllers represent the **container relationship**
* the relationship between the tab bar controller and the view controllers is an embed relationship
## Specifying the Initial View Controller
* we can set a scene as the initial view using the **attribute inspector**
* the initial view is indicated by a _gray arrow_ that can be dragged between view controllers
## Creating view relationships
* We can embed a controller inside another controller using **editor -> embed in**
* Add an embed relationship by **control-drag** between controllers and choose **relationship seque-view** controllers option
## Giving Tabs an Identity
* the controller defined the name and the image that should appear on the tab bar
* we can rename the item in the document outline using the attributes inspector to change the title
* we can also rename by double clicking the controller in the diagram
* adding images
   * we can drag images into the assets file
   * using the attributes inspector we can assign these images to the matching name
## Using Table Cells
* two ways a table view can operate
   * **dynamic prototypes** - allows you to build cells on the storyboard to create multiple copies of them, instantiated through code
   * **static cells** - appear exactly the way you designed them in the storyboard
## Adding Constraints
* views have no idea how to position themselves on initialization
* Without constraints, the views will **auto layout**
* we can add constraints to constraint **position** and **size**
## Connecting Scenes through Seques
* we can add a bar button item which has multiple system types
* the bar button will be used to open a new scene with a form to add a new user
   * we can add a new relationship from the bar button to a new navigation controller (**seque**)
   * selecting **show** will allow the form to come up as a popup