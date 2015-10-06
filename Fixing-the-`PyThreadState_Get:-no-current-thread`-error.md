Applies to the OSX operating system.

For a little while I was getting an error along the lines of:  

    Fatal Python error: PyThreadState_Get: no current thread

whenever I tried to start up PyMol. I traced this back to the `import Leap` statements in the OcuMol plugin. Apparently, the Leap Motion people build their libraries against OSX system Python, whereas I (and all of the other cool kids) use a version of Python installed by Homebrew. Normally this doesn't cause any issues, but importing the `Leap` package into PyMol running on top of Homebrew Python causes the above crash. The fix is to relink the LeapPython shared library against the Homebrew Python Framework. Thankfully this can be done with a single command:  

    install_name_tool -change /Library/Frameworks/Python.framework/Versions/2.7/Python /usr/local/Cellar/python/2.7.8_2/Frameworks/Python.framework/Versions/2.7/Python /usr/local/LeapSDK/lib/LeapPython.so

The first three tokens in the command should be the same for everyone, but you'll need to change the `usr/local/Cellar/python/2.7.8_2/Frameworks/Python.framework/Versions/2.7/Python` and `usr/local/LeapSDK/lib/LeapPython.so` paths.