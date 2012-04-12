This is a PhoneGap/Cordova adaptation of the Amber Hello World in [Writing my First App](https://github.com/NicolasPetton/amber/wiki/Writing-my-first-app), with a couple of additions to show Cordova accessing information about the mobile device.

**N.B.** These are the steps for an Android device with development under Eclipse, and are likely to vary for other combinations

1. Prepare PhoneGap according to the [set-up instructions for your device](http://phonegap.com/start)
2. Copy the Amber _js_ directory under the PhoneGap app's _assets_ directory
3. In this example, copy your HelloApp.deploy.js and HelloApp.js files into the copy of the _js_ directory now under PhoneGap app's _assets_ directory from step 2
4. Copy the files in the Amber _css_ directory into the PhoneGap app's _www_ directory
5. Update the Index.html file in _assets/www_ as below:

        <!DOCTYPE html>
        <html>
          <head>
            <title>My First Amber Project with PhoneGap</title>
    
        <!--Reference Amber-->
        <script src="../js/amber.js" type="text/javascript"></script>
        <script src="../js/lib/jQuery/jquery-1.6.4.min.js" type="text/javascript"></script>
        <script src="../js/lib/jQuery/jquery-ui-1.8.16.custom.min.js" type="text/javascript"></script>
        <script src="../js/lib/jQuery/jquery.textarea.js" type="text/javascript"></script>
        <script type="text/javascript"> loadAmber()</script>
	    <link rel="stylesheet" type="text/css" href='style.css' />
	    <link rel="stylesheet" type="text/css" href='amber.css' />
	
	    <!--Reference PhoneGap/Cordova-->
	     <script type="text/javascript" charset="utf-8" src="cordova-1.6.0.js"></script>
	
	    <script type="text/javascript">
		    	//Amber 'initialisation' 
		    	loadAmber({
			        files: ['HelloApp.js'],
		    	    prefix: '', // path for js files i think
		    	    ready: function() {
		    	      $(function() {
		    	        smalltalk.Hello._new()._begin();
		    	      });
		    	}}); 
		
		        // Wait for PhoneGap to load
		        //
		        document.addEventListener("deviceready", onDeviceReady, false);
		
		        // PhoneGap is ready
		        //
		        function onDeviceReady() {
		            // Empty
		        }
		
		        // alert dialog dismissed
		        function alertDismissed() {
		            // do something
		        }
		
		       // Show another custom alert
		        function showAlert() {
		            navigator.notification.alert(smalltalk.Hello._new()._helloFromSmalltalk() + ' on: ' + device.name);
		        }
		    
		        function onDeviceReady() {
        	    var element = document.getElementById('deviceProperties');

		        element.innerHTML = 'Device Name: '     + device.name     + '<br />' + 
		                            'Device PhoneGap: ' + device.phonegap + '<br />' + 
		                            'Device Platform: ' + device.platform + '<br />' + 
		                            'Device UUID: '     + device.uuid     + '<br />' + 
		                            'Device Version: '  + device.version  + '<br />';
		         }
		    
        </script>
    
    
          </head>
          <body>
             <article>
              <h1>My First Amber Project with PhoneGap</h1>
              <button onclick="smalltalk.Browser._open()">class browser</button>
              <button id="sayHello">say hello</button>
              <!--<button id="sayDeviceName">say device name</button>-->
             </article>
            <!--<script>document.write('Test Write')</script>-->
            <!--<script>document.write(device.name)</script>-->
            <!--<p><a href="#" onclick="device.name">Show Device Name</a></p>-->
            <p><a href="#" onclick="showAlert(); return false;">Show alert with text from Amber</a></p>
            <p id="deviceProperties">Loading device properties...</p>
          </body>
        </html>

6. Connect your device and, from the development environment, select the option to install and run the app.

Here are some screen shots from the Android device (HTC Sensation) showing the app running:

![Initial view (device in airplane mode to show app running locally)](http://img571.imageshack.us/img571/8163/20120406165756.jpg)
![Invoked 'say hello'](http://img842.imageshack.us/img842/7553/20120406165810.jpg)
![Show a dialog](http://img221.imageshack.us/img221/647/20120406165816.jpg)
![Open class browser](http://img189.imageshack.us/img189/1600/20120406165828.jpg)
![Select sUnit](http://img269.imageshack.us/img269/6516/20120406165844.jpg)
![95 tests run successfully!](http://img846.imageshack.us/img846/3315/20120406170821.jpg)