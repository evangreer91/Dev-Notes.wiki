* use the RetroFit library to talk to the web service and display the raw JSON response
* add these gradle dependences in the dependencies block of the app gradle file

   ```
   implementation "com.squareup.retrofit2:retrofit:$version_retrofit"
   implementation "com.squareup.retrofit2:converter-scalars:$version_retrofit
   ```
* MarsApiService file will hold our network layer
   * API that the ViewModel uses to communicate with our web service

* RetroFit is a library that creates a network API based on the content from our web service
   * fetches data from our web service and routes it through a separate converter library
   * the converter decodes the data and returns it as useful objects
   * We can give RetroFit an annotated interface to our API
       * returns an implementation of that interface we can use to talk to our web service
       * ultimately creates most of the network layer for us

* Implementation:
   * create a RetroFit builder
      * pass in a scalars converter that supports returning strings and other primitive types
      * specify route web address of our server's endpoints
      * call build to create the RetroFit object 

      ```
      private val retrofit = RetroFit.Builder()
           .addConverterFactory(ScalarsConverterFactory.create())
           .baseUrl(BASE_URL)
           .build()
      ```
   * define an interface that explains how retrofit talks to our web server using HTTP requests
      * getProperties gets the JSON response
      * use the GET annotation and specify the endpoint
      * creates a call object which is used to start the request

      ```
      interface MarsApiService {
         @GET("realestate")
         fun getProperties():
            Call<String>
      }
      ```
   * To create a retrofit service
      * call retrofit.create
      * passing in the service interface API we just defined
      * expose retrofit service using a public object called **MarsApi** 
      * calling **MarsApi.retrofitService** will return a retrofit object implements MarsApiService

      ```
      object MarsApi {
         val retrofitService: MarsApiService by lazy {
            retrofit.create(MarsApiService::class.java)
         }
      }
      ```
   * call our retrofit service in the getMarsRealEstateProperties method
      * call enqueue on callback to start the network request on a background thread
      * enqueue takes a retrofit callback class as input that contains methods that will be called when the request is complete
      * callback has both success and failure methods which are called depending on if retrofit is successful in fetching the JSON
      
      ```
      MarsApi.retrofitService.getProperties().enqueue( object: Callback<String> {
         override fun onFailure(call: Call<String>, t: Throwable) {
            _response.value = "Failure: " + t.message
         }

         override fun onResponse(call: Call<String>, response: Response<String>) {
            _response.value = response.body()
         }
      })
      ```
   * We need to tell android that our app needs to access to the internet
   * We add the following tag to the android manifest file
 
      ```
      <uses-permission android:name="android.permission.INTERNET" />
      ```
 