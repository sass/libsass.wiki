## Using XCode to develop/debug on OSX

If you are familiar with Xcode, and it's debugger this document outlines how you can use it to contribute to `libsass`.

Inside the `xcode` directory, you will find a `xcode.workspace` file, this is the project file we will be working from.

The workspace contains 2 projects:
* `static-library` - This project builds the sass library, and places it into `lib/libsass.a`, and should be no different than building from the Makefile.
* `dev` - A very simple project, which has a simple `main.cpp` (in fact its a [copy of this wiki entry](https://github.com/sass/libsass/wiki/API-Sass-Context-Example "this wiki entry")) with a breakpoint in it which will load `arg0` or `styles.scss` from `xcode/dev/build/Debug/`

Building from the workspace, will re-build the library (if required) and then build and launch `dev` stopping at the included breakpoint. 

If you are attempting to add a feature or debug a test case, the easiest way using this setup is place that specific test case in a file `styles.css` in `xcode/dev/build/Debug/`