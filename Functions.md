# va_get_num

## Description 
Gets the argument at the given index in the va_list then detects whether its a double or long(See method below) and interpreters accordingly.

## Syntax
```
double va_get_num(va_list args, int index, int num_of_non_floats, int num_of_floats, bool detection, bool* is_floating)

args is the va_list to pull numbers from.
index is the index of the number.
num_of_non_floats is the amount of non-floating arguments already retrieved. 
num_of_floats is the amount of floating arguments already retrieved. 
detection takes the value from is_floating as absolute truth and doesn't attempt to detect types.
is_floating will be set to the value of double or long detection if the detection argument is false. Otherwise it's value is used instead of detection
```
num_of_non_floats and num_of_floats are needed for linux: [How va_lists work](https://github.com/mossx-dev/FormatString/wiki/How-va_lists-work)


## Double or Long Detection

### Fundamentals
64-bit Doubles are stored with 1 bit for sign and 10 bits for an exponent. The rest of the bits 53 bits are Mantissa.<br>
Also helpful to know: [How va_lists work](https://github.com/mossx-dev/FormatString/wiki/How-va_lists-work)

### Method
Nearly all doubles contain at least one exponent bit thus if we can detect the first 1 and a half bytes (12 bits) and any of them are set then we can assume it is a double. In the real implementation there are other checks for redundancy but this is the principle of the algorithm.  This method falls apart with very high longs but in my tests it is 100% accurate up to at least 10,000,000 for longs and 10,000 for doubles (incremeted by 0.0001) <br> Auto detection does not work on linux. To see why: [How va_lists work](https://github.com/mossx-dev/FormatString/wiki/How-va_lists-work) <br>

### Why is this necessary
va_lists store only the data of the argument pass not its type which is why printf and similar functions require the type to be specified. So, to remove this requirement from our function we must detect 

<br> <br>
# va_get_char

## Description
Gets the argument at the given index in the va_list then detects whether it's a char or string and interprets it accordingly.
				
## Syntax
```
char* va_get_char(va_list args, int index, int num_float_args);

args is the va_list to pull numbers from.
index is the index of the number.
num_float_args is the amount of floating arguments already retrieved. 
```
num_float_args is needed for linux compatibility

## Char or String Detection

### Fundamentals
[How va_lists work](https://github.com/mossx-dev/FormatString/wiki/How-va_lists-work)

### Method 
When C creates a va_list with character it sets the next bytes to null. Using this we can check the next byte after the char to be checked. If the byte is zero then the argument is either a character or a string of length one which for our purposes is equivalent. 


<br> <br>
# vformats

## Description 
vformats is the main function in this project. It is what actually detects the curly sets and replaces the variables in the Strings passed to it. <br>
All other non-internal functions simply wrap this one. <br>

## Syntax

```
void vformats(char** _BufferPtr, const char* _Format, va_list _Args) 

_BufferPtr is a pointer to a char* of any size.
_Format is the string that will be used as a the format.
_Args is the arguments list that were passed by a wrapper function.
```

## Function 
The functions is split into three steps. 

### Sorting Numbers
The first step of the algorithm is to create an array of mapped values of all of the curly sets in the format string.


### Getting Replacements
The next step is to run through the arrays of curly sets to get all the value that match the set's information.


### Writing the new string
The final step is to run through the format string replacing all the curly sets with their previously fetched information


<br> <br>
# formats 
## Description
Formats the given string and places it into the _BufferPtr argument. Uses variadic arguments and passes them to vformats. (Wraps vformats) <br>

## Syntax
```
void formats(char** _Buffer, char* _Format, ...)
_BufferPtr is a pointer to a char* of any size.
_Format is the string that will be used as a the format.
... is the variadic arguments that will be passed to vformats
```
<br> <br>
# vfprint_f 
## Description
Formats the given string with the vformats function then write it to the given file. (Wraps vformats) <br>

## Syntax
```
void vfprint_f(FILE* _Stream, char* _Format, va_list args)
_Stream is file that the output string will be placed into. (Typically stdout)
_Format is the string that will be used as a the format.
args is the variadic arguments that will be passed to vformats
```
<br> <br>


# print_f
## Description
Formats the given string with the vformats function then write it to the stdout file. (Wraps vfprint_f) <br>

## Syntax
```
void vfprint_f(char* _Format, va_list args)
_Format is the string that will be used as a the format.
args is the variadic arguments that will be passed to vformats
```
<br> <br>