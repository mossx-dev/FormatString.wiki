# Dependencies 
- [CMake](https://cmake.org/install/)


# Instructions
## Building
<br>
On the terminal of your choice go to the source folder of the project. Create a folder where the build files will go. Then run this command:

```
cmake -S . -B path/to/your/build/directory
```

Replacing path/to/your/build/directory with the path to previously created build folder e.g. if the build folder is named `build` the command would be:

```
cmake -S . -B build
```

This runs CMake with the arguments for source directory(-S) as `.`, which means the current folder, and build directory(-B) as `build`.  <br>
<br>
To run the example code add the argument `-DBUILD_EXAMPLE_CODE=ON`. `-D` meaning option and `BUILD_EXAMPLE_CODE` being the option that tells CMake to compile the example code. <br>
<br>
After changing this option. Creating the library is done by rerunning CMake with `-DBUILD_EXAMPLE_CODE=OFF` specified.
<br>
<br>
After running the CMake command move to the build folder you created and run the command: 
```
make
```
This will create the file specified in the last section. <br> 
<br>
If compiling the library it will produce a file named `libFormatString` or similar depending on platform. <br>
If compiling the example code it will produce a file named `FormatStringExample` or similar depending on platform. <br>
<br>

Running CMake only ever needs to be done once*. After making changes to the code the project can be updated by rerunning the `make` command in the build directory. <br>
<br>
<br>
\* CMake needs to be run again when changing from compiling example code to compiling the library or visa versa.  