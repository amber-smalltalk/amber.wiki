Although not as straightforward as on Linux, it is possible to 'Make' the Amber examples on Windows. Here is one way to go about it:

1. Install [Cygwin](http://www.cygwin.com/install.html) using its Setup.exe (which will provide the Linux facilities). **NB:** _The Make utility of Cygwin is not installed by default - select it from the 'Devel' section of the Packages dialogue during setup_.
2. In the Cygwin Terminal (installed in step 1), navigate to the example directory and Make should run the build without a problem.

### Example
    Andrew@Andrew-THINK /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/examples/nodejs/hello
    $ make clean
    rm -f Program.js Hello.js

    Andrew@Andrew-THINK /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/examples/nodejs/hello
    $ dir
    hello  Hello.st  Makefile  README

    Andrew@Andrew-THINK /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/examples/nodejs/hello
    $ make
    ../../../bin/amberc -m Hello Hello.st Program
    Loading libraries /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/boot.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Kernel-Objects.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Kernel-Classes.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Kernel-Methods.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Kernel-Collections.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Kernel-Exceptions.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Kernel-Transcript.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/parser.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Compiler.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/init.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/bin/nodecompile.js and compiling ...
    The "sys" module is now called "util". It should have a similar interface.
    Reading file Hello.st
    Object class >> subclass:instanceVariableNames:category: is deprecated! (in BlockClosure >> value)
    Exporting (debug) category Hello as Hello.js
    Adding libraries  /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/boot.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Kernel-Objects.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Kernel-Classes.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Kernel-Methods.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Kernel-Collections.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Kernel-Exceptions.js /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/Kernel-Transcript.js  ...
    Adding Amber code Hello.js ...
    Adding initializer /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/js/init.js ...
    Adding call to Hello class >> main ...
    Writing Program.js ...
    Done.

    Andrew@Andrew-THINK /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/examples/nodejs/hello
    $ dir
    hello  Hello.js  Hello.st  Makefile  Program.js  README

    Andrew@Andrew-THINK /cygdrive/c/AmberOneClick-0.9.1.5.app/AmberOneClick-0.9.1.5.app/Contents/Resources/amber/examples/nodejs/hello
    $ node program.js
    Hello world from Amber in Node.js

(Captured from the news post: [My Windows 'Make' issue resolved](http://groups.google.com/group/amber-lang/browse_thread/thread/d517b25dca0b2a92/ee27001dc3258690?lnk=gst&q=cygwin#ee27001dc3258690))