# Dependencies 
- [CMake](https://cmake.org/install/)


# Instructions
## CMake 

This step only ever needs to be done once. After making changes to the code the project can be updated in the next section [building](#Building) <br>
<br>
On the terminal of your choice got to the source folder of the project. Create a folder where the build files will go. Then run this command:
```
cmake -S . -B path/to/your/build/folder
```
Replacing path/to/your/build/folder with the path to your build folder e.g. if created a folder called `build` your command would be
```
cmake -S . -B build
```
This runs CMake with the arguments -S(source folder) of `.`, which means the current folder, and -B(build folder) of `build`.  <br>
<br>
If you would like to run the example code add the argument `-DBUILD_EXAMPLE_CODE=ON`. `-D` meaning option and `BUILD_EXAMPLE_CODE` being the option that creates build files for the example code. <br>
<br>
## Building
After running the CMake command from the previous section move to the build folder you created and run the command: 
```
make
```
This will create the file specified in the last section. <br> 
<br>
If compiling the library it will produce a file named `libFormatString` or similar depending on platform. <br>
If compiling the example code it will produce a file named `FormatStringExample` or similar depending on platform. <br>

<br>