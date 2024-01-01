**Java app Setup:**
* Open the project file (DRM Java Examlpe) 
* Navagate to the class "CheckKey"
* On line 45 find "drm.example.com" and replace it with your domain.
* Now on in the class "Main" on line 5 replace the key with one that is made from the web interface. 
* Run the code and you should get:
>     Error: The licence key 'mm109200oq1v97tvrd4hq9ngceo6zuf31aysao7q' is not valued because: HWID does not match. Go to https://drm.example.com/client to update you HWID. Your HWID is: 2CF05D9C8B7C00FFED77D94400155DB77DB5!" in the console.
* Note that you will not have the same HWID as it is diffenet for all devices. You get this error because the HWID is not what is in the mysql database.
* Open a browser and goto your domain/admin (drm.example.com/admin/) and click the key you want to edit. Then click the edit key button and in the field "HWID" paste in the HIWD for me it would be "2CF05D9C8B7C00FFED77D94400155DB77DB5" Hit submit.
* Rerun the program and you shoud see the more info about the actvation key. An example is:
>     Checking Licence Key please Wait...
>     Activation Id: 2CF05D9C8B7C00FFED77D94400155DB77DB5
>     Software Is licenced to: Demo
>     Program licence level: Basic
>     Program licence For Infinite Days
>     1
>     Hello world!