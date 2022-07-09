* Gradle determines:
   * what devices run your app
   * compiling to executable
   * dependency management
   * app signing for Google Play
   * automated tests

* a series of Gradle commands compiles source code, your dependencies, and any associated resources into an Android Application Package or APK
* an APK is the format used to distribute and install Android applications
* two types of Gradle files:
   * build.gradle (Project) - project wide build settings
      * **Repository** - remote server where external code is downloaded from
      * **dependencies** - external code, such as libraries, that a project depends on
         * gradle is a generic build tool that requires packages to know how to build android 
         projects
      
   * build.gradle (Module:app) - specific for each module
      * compileSdkVersion - version app is compiled against
      * minSdkVersion - minimum supported version
      * targetSdkVersion
         * does not actually affect anything about how the app is compiled
         * implies what versions you have tested on
      * applicationId - unique identifier that Android and Google Play both use to identify your app
         * applicationId will match the package of our app
      * dependencies - all the dependencies that are needed for our app 



