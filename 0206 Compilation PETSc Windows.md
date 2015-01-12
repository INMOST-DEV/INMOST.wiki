Compilation Guide for INMOST with PETSc linear solvers
=====


Download PETSc from [http://www.mcs.anl.gov/petsc/download/index.html](http://www.mcs.anl.gov/petsc/download/index.html)


In order to compile PETSc you will need to obtain and install Cygwin with python and developer tools. You can obtain Cygwin from [https://www.cygwin.com/](https://www.cygwin.com/), search from setup-x86.exe, or setup-x86_64.exe.


Guides for compiling PETSc with Cygwin on Windows are available here:


[http://www.mcs.anl.gov/petsc/documentation/installation.html#windows](http://www.mcs.anl.gov/petsc/documentation/installation.html#windows)


[http://geuz.org/pipermail/gmsh/2012/007589.html](http://geuz.org/pipermail/gmsh/2012/007589.html)


[http://www.openchannelfoundation.org/project/view_user_defined_page.php?user_defined_page_id=72&group_id=3](http://www.openchannelfoundation.org/project/view_user_defined_page.php?user_defined_page_id=72&group_id=3)


[https://confluence.cornell.edu/display/mpdc/PETSc+and+BOOST+on+Windows+(cygwin)+and+Linux#PETScandBOOSTonWindows(cygwin)andLinux-InstallCygwin(Windowsonly)](https://confluence.cornell.edu/display/mpdc/PETSc+and+BOOST+on+Windows+(cygwin)+and+Linux#PETScandBOOSTonWindows(cygwin)andLinux-InstallCygwin(Windowsonly))


Given that you have followed some guide to build PETSc, you now should know two variables: PETSC_DIR and PETSC_ARCH, which should be told to you by PETSc build script at the end of configuration script.


Open cmake-gui, switch to INMOST build directory and activate USE_SOLVER_PETSC checkbox.


Then click "Add Entry" button and add following entries:


PETSC_DIR of type PATH path to the directory of petsc source code


[[pics/compile_petsc_1.png]]


PETSC_ARCH of type STRING describing platform for which PETSc was built


[[pics/compile_petsc_2.png]]



To be continued...