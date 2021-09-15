# va_get_num

## Syntax
```
double va_get_num(va_list args, int index, int num_of_non_floats, int num_of_floats, bool detection, bool* is_floating)

args is the va_list to pull numbers from.
index is the index of the number.
num_of_non_floats is the amount of non-floating arguments already retrieved. 
num_of_non_floats is the amount of floating arguments already retrieved. 
detection takes the value from is_floating as absolute truth and doesn't attempt to detect types.
is_floating will be set to the value of double or long detection if the detection argument is false. Otherwise it's value is used instead of detection
```
num_of_non_floats and num_of_floats are needed for linux: [How va_lists work](https://github.com/mossx-dev/FormatString/wiki/How-va_lists-work)


## Double or Long Detection

### Fundamenals
64-bit Doubles are stored with 1 bit for sign and 10 bits for an exponent. The rest of the bits 53 bits are Mantissa.<br>
Also helpful to know: [How va_lists work](https://github.com/mossx-dev/FormatString/wiki/How-va_lists-work)

### Method
Nearly all doubles contain at least one exponent bit thus if we can detect the first 1 and a half bytes (12 bits) and any of them are set then we can assume it is a double. There are other checks for redundancy in the implementation but this is the principle of the algorithm. 
<br> This method falls apart with very high longs but in my tests it is 100% accurate up to at least 10,000,000 for longs and 10,000 for doubles (incremeted by 0.0001) <br> Auto detection does not work on linux. To see why: [How va_lists work](https://github.com/mossx-dev/FormatString/wiki/How-va_lists-work) <br>

### Why is this necessary
va_lists store only the data of the argument pass not its type which is why printf and similar functions require the type to be specified. So, to remove this requirement from our function we must detect 

# vformats
vformats is the main function. It is what actually dectects and replaces the variables in the Strings passed to it. <br>
All other api functions simply wrap this one. <br>

## Syntax

```
void vformats(char** _BufferPtr, const char* _Format, va_list _Args) 

_BufferPtr is a pointer to a char* of any size.
_Format is the string that will be used as a the format.
_Args is the arguments list that were passed by a wrapper function.
```
<br><br>

# formats 
formats is a wrapper function for vformats which takes variadic arguments instead of a va_list. <br>

## Syntax
```
void formats(char** _Buffer, char* _Format, ...)
_BufferPtr is a pointer to a char* of any size.
_Format is the string that will be used as a the format.
... is the variadic arguments that will be passed to vformats
```

# vfprint_f 
vfprint_f like the build in vfprintf function but using the vformats function to format the string.  <br>

## Syntax
```
void vfprint_f(FILE* _Stream, char* _Format, va_list args)
_Stream is file that the output string will be placed into. (Typically stdout)
_Format is the string that will be used as a the format.
args is the variadic arguments that will be passed to vformats
```

