* binding a view to a data class so that data is directly available to the view
* this simplifies code and sets things up to handle more complex cases later
* implementation:
   * create a data class to hold the data we want to bind

      ```
      data class MyName(var name: String = "", var nickname: String = "")
      ```
   * create a data block in the xml file that references the data class
   
      ```
      <data>
         <variable
            name="MyName"
            type="com.example.android.aboutme.MyName"/>
      </data>
      ```
   * 