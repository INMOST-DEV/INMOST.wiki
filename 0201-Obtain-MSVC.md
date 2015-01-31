Obtain Microsoft Visual Studio Express
======


INMOST library was successfully compiled with Express versions of Microsoft Visual Studio 2005, 2008, 2010. If you have compiled INMOST library with prior or newer versions of Visual Studio, please update the information here.


##Troubleshooting


If you compile with Visual Studio prior to version 2010 you have to add `stdint.h` header file. Please download it from [http://msinttypes.googlecode.com/svn/trunk/stdint.h](http://msinttypes.googlecode.com/svn/trunk/stdint.h) and put it to `VC\include` directory of Visual Studio. (For Visual Studio 2008 Express by default it is `C:\Program Files (x86)\Microsoft Visual Studio 9.0\VC\include`)


With Visual Studio 2005 Express if CMake reports that it cannot compile simple problem because it cannot find `user32.lib` please follow the steps 1 and 2 at [https://msdn.microsoft.com/en-us/library/ms235626(VS.80).aspx](https://msdn.microsoft.com/en-us/library/ms235626(VS.80).aspx).


##Features


Step by step debugging in parallel environment is possible with Microsoft Visual Studio
2010 Proffesional edition with MPI Cluster Debugger extension.


##Download

* Visual Studio 2010-2013 Express: [http://www.visualstudio.com/en-us/products/visual-studio-express-vs.aspx](http://www.visualstudio.com/en-us/products/visual-studio-express-vs.aspx](http://www.visualstudio.com/en-us/products/visual-studio-express-vs.aspx](http://www.visualstudio.com/en-us/products/visual-studio-express-vs.aspx)
* Visual Studio 2008 Express: [go.microsoft.com/?linkid=7729279](go.microsoft.com/?linkid=7729279)
* Visual Studio 2005 Express: [go.microsoft.com/fwlink/?LinkId=51410&clcid=0x409](go.microsoft.com/fwlink/?LinkId=51410&clcid=0x409)
