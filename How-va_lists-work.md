# Windows
In Windows va_lists are relatively simple. They're stored as a char** where each pointer points to a group of eight characters whose bytes together create a pointer to the desired argument. This means elements are accessed by adding offsets of 8 to the va_list.
<br>
<br>
For Example the visual studio implementation of va_arg is:
```
(*(t*)((ap += sizeof(__int64)) - sizeof(__int64)))
```
Where t is the type of the variable to be returned and ap is the va_list. (and __int64 is of size 8)

This increments the pointer by eight (size of the pointer) and then subtracts back the eight. This gives back the current argument but increments the pointer so next time the macro is called it's incremented by one argument.

Using this we can create a function to get a generic function to get the argument at any given index. My implementation looks like this:
```
*(t*)(ap + ((index) * sizeof(__int64)))
```





# Unix-like
In Unix-like systems va_lists are stored as a struct with four elements: reg_save_area, gp_offset, fp_offset, and overflow_arg_area. 
<br> 
<br>
### reg_save_area 
A pointer to where the value are stored. 
<br> 
<br>
### gp_offset 
An offset from the reg_save_area to the next element. This start at a value of 8 and is incremented by 8 each time the va_list is accessed by the builtin macro. This functions similarly to the Windows implementation of va_list with a major difference of how floating point numbers are stored.
<br>
<br>
### fp_offset 
A separate offset to floating point arguments. Unlike Windows where any argument of any type is stored in the gp_offset equivalent, on Unix-like systems anything that is **not** a floating point number is stored at the gp_offset. Floating numbers are stored at the fp_offset. This means that there is no way to get the first element of any type. This causes floating point detection to be completely broken on Unix-like systems and explicit declarations of floats and doubles is required. This can be done by adding an 'f' somewhere in the curly brackets. Starts at 48 and is incremented by 16.
<br> 
<br> 
### overflow_arg_area 
Having separate areas for floating numbers and other arguments in intersecting areas causes the overflow_arg_area to be necessary. Because fp_offset is a fixed distance away from gp_offset, having more than 5 regular type arguments will run into floating point storage. This means extra regular type will need to go somewhere else. They go to the overflow_arg_area. 
<br>
<br>
I genuinely have no idea why it is designed like this. It makes things more complicated and there is no advantage that I can see. I would love an explanation if anyone can give it to me. 
<br>
<br>
Using this very overly complicated information we can make a macro to get a regular type argument at any given index: 
```
*(t*)(((index < ((ap->gp_offset - ap->fp_offset)/ap->gp_offset)) ? ap->reg_save_area : ap->overflow_arg_area) + (((index) + 1) * args->gp_offset))
```
Where t is the type of the variable to be returned and ap is the va_list. 
The ternary operator can be removed with boolean multiplication: 
```
*(t*)(((((index < ((ap->gp_offset - ap->fp_offset)/ap->gp_offset))) * ap->reg_save_area) + (!((index < ((ap->gp_offset - ap->fp_offset)/ap->gp_offset))) * ap->overflow_arg_area)) + (((index) + 1) * ap->gp_offset))
```
This is faster because it removes a jump but it's pretty annoying to write with. To make it more manageable we can make macros that are replaced in the code at compile time. This has the added benefit of being able to take advantage of preprocessor if statements. This means we can use change the definition of the macro based on which platform the user is on. 
<br> 
<br>
The header files for Unix-like systems defines va_list as a builtin which means without digging through a bunch of compiler source code the definitions for the builtin macros are not available. This means I don't have a compiler implementation to use as an example and I had to reverse engineer it with nothing to work with except gdb which was painful. 