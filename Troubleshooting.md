This page helps solve common troubleshooting issues.

### Fatal Error: C1047
This is caused when compiling with an incompatible version of Visual C++. Using [Visual C++ 2010 Express Edition](http://www.microsoft.com/visualstudio/eng/downloads#d-2010-express)
will solve the issue. See [this article](http://msdn.microsoft.com/en-us/library/ms173554%28v=vs.80%29.aspx) for details.

If you wish to use a different compiler, then due to compatibility issues involved with public tournament submissions, 
it is strongly recommended that you refer to the tutorial on using other compilers for an AI module (_NOT YET WRITTEN_).


### Error: This application has failed to start because the application configuration is incorrect. Reinstalling the application may fix this problem. (14001)
If you only wish to run BWAPI in `RELEASE` mode, then simply ignore this error. All required `RELEASE` runtime files are included with the BWAPI installer.

If you wish to run the `DEBUG` version, then you must install [Visual C++ 2010 Express Edition](http://www.microsoft.com/visualstudio/eng/downloads#d-2010-express).
