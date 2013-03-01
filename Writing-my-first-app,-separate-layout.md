[This is clone of "Writing my first app", but having different directory layout and loader parameters.

Let's make Hello World in Amber.

First, you need a place for your new project. Have amber in amber directory and you app in myapp directory.
Create `amber` and `myapp` as siblings.

    amber
      ... and the whole amber subtree ...
    myapp/code/st
    myapp/code/js

To get started, add a new index.html file to the folder `myapp`.

Your index.html can be really basic. The most important thing it does is include amber.js and run loadAmber. Here is a basic index.html you can use:


    <!DOCTYPE html>
    <html>
      <head>
        <title>My First Amber Project</title>
        <script src="../amber/js/amber.js" type="text/javascript"></script>
        <script type="text/javascript">
          loadAmber({
            packages: [],
            packageHome: 'code/',
            ready: function() {
              
            }}); 
        </script>
      </head>
      <body>
        <article>
          <h1>My First Amber Project</h1>
          <button onclick="smalltalk.Browser._open()">class browser</button>
          <button id="sayHello">say hello</button>
        </article>
      </body>
    </html>

Now start up amber (if you don't know how read [[Getting-started]] first), but be sure to have the parent od `amber` and `myapp` as actual directory while doing it, and navigate to  http://localhost:4000/myapp/

It's boring so far, so lets write some code. Click the button to open the class browser. Find an existing class and change its name to Hello and its package to HelloApp. Then click save. This creates a new class and leaves the old one intact, it doesn't overwrite it. Your class will look like this:

    Object subclass: #Hello
        instanceVariableNames: ''
        package: 'HelloApp'

Now click save and navigate to your new class in its new package. Then click 'commit package'. You just created a new class and saved your work. On your file system check out your js and st folders. Your new class is now saved in both JavaScript and Smalltalk. If it isn't, something is set up wrong, go back to [[Getting-started]] to figure it out.

Now, refresh your browser page and reopen the class browser. Oh no, your new class is gone! To load your new class automatically, you have to add it in index.html. Make your JavaScript look like this:


    loadAmber({
        packages: ['HelloApp'],
        packageHome: 'code/',
        ready: function() {      
    }}); 

Save and refresh again. Now your class is loaded and shows up in the class browser.

Now, let's make this class do something. Create a new message in the class browser by navigating to your class, then clicking 'not yet classified' and fill in a simple message. Try this for example:

    begin
	"Makes me say hello to the user."

	| msg button |
	msg := 'Hello world!'.
	button := '#sayHello' asJQuery.
	button click: [button after: '<p>' , msg , '</p>'].

Your message isn't too helpful if it doesn't get called. Save it, commit the package, then edit index.html again. You can write JavaScript code that sends a message to Smalltalk:

    loadAmber({
        packages: ['HelloApp'],
        packageHome: 'code/',
        ready: function() {
          $(function() {
            smalltalk.Hello._new()._begin();
          });
    }}); 

From there, you can create new Smalltalk classes and messages to build up your app. Enjoy!