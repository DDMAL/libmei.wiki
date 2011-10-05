Compiling libmei should be fairly straightforward if you are on Mac OS X or Linux.

## Mac

On a Mac, open the attached libmei.xcodeproj file in XCode 4+. You will notice that there are a number of build targets. Select the MEI target to build the libmei Framework. You may also select the mei_test target to build and run the tests.

## Linux

Dependencies:

* libuuid
* libxml

Linux users can compile with CMake:

    $ mkdir build; cd build
    $ cmake ..
    $ make

You can run tests by calling the ```test``` target:

    $ make test