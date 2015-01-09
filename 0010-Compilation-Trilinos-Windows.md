Compilation guide for INMOST with Trilinos linear algebra packages on Windows
======


This guide requires you to have CMake and Microsoft Visual Stuido. Tested with Epetra, AztecOO, Ifpack, Belos and ML packages from Trilinos 11.12.1.


You can download Trilinos package from [http://trilinos.org/download/](http://trilinos.org/download/). Please note that in order to download it you have to provide some basic information about yourself.


In order to compile trilinos linear algebra packages you would need to provide it precompiled binaries of BLAS and LAPACK. If you fill lazy to compile them yourself you may search over internet for "blas_win32.lib" and "lapack_win32.lib". Here [https://code.google.com/p/ptam-gr/source/browse/trunk/src/PTAM/lib/?r=10](https://code.google.com/p/ptam-gr/source/browse/trunk/src/PTAM/lib/?r=10) are libraries that are known to work.


After you have downloaded and unarchived Trilinos into "trilinos_source_path" create "trilinos_build_path". Open cmake-gui application and enter trilinos_source_path into the field to the right from "Where is the source code" text and trilinos_build_path into the field to the right from "Where to build the binaries".


Then hit "Configure" button, after some time CMake will provide you all the options that Trilinos offers.


You will need to click "Add Entry" button and add two entries:


TPL_BLAS_LIBRARIES of type FILEPATH and provide path to blas_win32.lib


TPL_LAPACK_LIBRARIES of type FILEPATH and provide path to lapack_win32.lib


After that if you want to use Trilinos solver in parallel you should 
enter into search field TPL_ENABLE_MPI and set the checkbox. 


If your MPI library cannot be detected automatically by CMake you should also click "Add Entry" button and provide


MPI_INCLUDE_DIR of type PATH with path to include directory of your MPI library


By default usage of Fortran compiler should be prohibited, but for any case search for Trilinos_ENABLE_Fortran and unset checkbox if it is set.


Then you should search for the following fields and switch them to ON:


Trilinos_ENABLE_Epetra


Trilinos_ENABLE_AztecOO


Trilinos_ENABLE_Belos


Trilinos_ENABLE_ML


Trilinos_ENABLE_Epetra


Trilinos_ENABLE_Ifpack


Then click "Configure". After some time you should see that configuration completed successfully. 


[[pics/compile_trilinos_1.png]]


Then click "Generate" and look for Trilinos.sln file in trilinos_build_path.


[[pics/compile_trilinos_2.png]]


Open it, then go to "Build/Configuration Manager".


[[pics/compile_zoltan_9.png]]


And switch from "Debug" mode to "Release" mode.


[[pics/compile_zoltan_10.png]]


Then Hit F7 button to compile Trilinos libraries. 


After some time you should see that compilation was almost successful but one project have failed. 


[[pics/compile_trilinos_3.png]]


This may happen due to some bug in the tested version of Trilinos. Go to "View/Error List" in menu bar.


[[pics/compile_trilinos_4.png]]


Then double click on the first error illustrated on picture below (The second error does not prevent compilation, ignore it).


[[pics/compile_trilinos_5.png]]


Teuchos_as.hpp file should open up on line 614. Replace "t" variable with "in" variable and hit F7 again.


After some continuous time compilation will end successfully for all the projects.


[[pics/compile_trilinos_6.png]]


If you will look into trilinos_build_path/packages directory you will see a lot of libraries located separately.


[[pics/compile_trilinos_7.png]]


Since it wouldn't be comfortable to supply all this libraries one at a time, we should run installation script.


In order to do that create trilinos_build_path/install directory. Then open CMake and fill two fields


CMAKE_INSTALL_PREFIX of type PATH with trilinos_build_path/install


Trilinos_INSTALLATION_DIR of type PATH with trilinos_build_path/install


Then click "Configure" and "Generate".


Return to Visual Studio. There click "View/Solution Explorer".


[[pics/compile_trilinos_8.png]]


In "Solution Explorer" right click on "INSTALL" project and click "Build".


[[pics/compile_trilinos_9.png]]


In output you should see that all required header files and libraries were copied to trilinos_build_path/install directory.


[[pics/compile_trilinos_10.png]]


Now you have to provide information about Trilinos to INMOST library. Open CMake again and by clicking to black triangle at the right end of the field after "Where to build the binaries" and choose your build directory for INMOST.


[[pics/compile_trilinos_11.png]]


Find and activate USE_SOLVER_TRILINOS checkbox, then click "Add Entry" and enter the following:


TRILINOS_PATH of type PATH with trilinos_build_path/install


[[pics/compile_trilinos_12.png]]


Then when you click "Configure" CMake should provide you with information on Trilinos:


[[pics/compile_trilinos_13.png]]


Click "Generate" and now you can compile INMOST with Trilinos.
