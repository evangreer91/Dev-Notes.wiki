* **Activity**
   * single, focused thing that a user can do
   * typically has a layout associated with it that defines how UI elements appear on a screen
   * **activity_main.xml** - graphical rendition of the layout
   * **MainActivity.java** - code editor
* Gradle Scripts
   * Gradle build system makes it easy to include external binaries or other library modules to your build as dependencies
   * **settings.gradle (Project Settings)**
      * project-level repository settings and modules to include when building your app
      * dependencyResolutionManagement block configures the repositories and dependencies used by all modules in your project
      * when your dependency is something other than a local library or file tree, Gradle looks for the files in whichever online repositories are specified in this file
      

      ```
      dependencyResolutionManagement {
         repositories {
            google()
            mavenCentral()
         }
      }
      ```
 
