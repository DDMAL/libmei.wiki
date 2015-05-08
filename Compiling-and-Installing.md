Compiling libmei should be fairly straightforward.

## Mac

On a Mac, open the attached libmei.xcodeproj file in XCode 4+. You will notice that there are a number of build targets. Select the MEI target to build the libmei Framework. You may also select the mei_test target to build and run the tests.

You will need the Google Test Framework to run the tests. You can get it at [their Google Code project](http://code.google.com/p/googletest/) or if you have Homebrew installed you can run `brew install gtest`.

After compiling you should put the resulting `mei.framework` folder in your `/Library/Frameworks` folder so that it can be found by other software. You can find the products of your build by going to the Organizer (top-right corner), selecting your project, and clicking the arrow next to "Derived Data." Your compiled framework will be a folder in the Build directory, depending on what you built it for (Debug or Release).

## Linux

Dependencies:

* libuuid
* libxml

Linux users can compile with CMake:

    $ mkdir build; cd build
    $ cmake ..
    $ make && make install

You can run tests by calling the ```test``` target:

    $ make test

## Windows

Not yet. Please help us!