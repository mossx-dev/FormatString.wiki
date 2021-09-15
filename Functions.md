# va_get_num

## Syntax
```
double va_get_num(va_list args, int index, int num_of_non_floats, int num_of_floats, bool detection, bool* is_floating)

args is the va_list to pull numbers from.
index is the index of the number.
num_of_non_floats is the amount of non-floating argument already retrieved. 
```
num_of_non_floats and num_of_floats are needed for linux: [How va_lists work](https://github.com/mossx-dev/FormatString/wiki/How-va_lists-work)


## Double or Long Detection

### Fundamenals
64-bit Doubles are stored with 1 bit for sign and 10 bits for an exponent. The rest of the bits 53 bits are Mantissa.<br>
See also: How va_lists work

### Method
Nearly all doubles contain at least one exponent bit thus if we can detect the first 1 and a half bytes (12 bits) and any of them are set then we can assume it is a double. This falls apart with very high longs but in my tests it is 100% accurate up to at least 10,000,000 for longs and 10,000 for doubles (incremeted by 0.0001) <br> <br>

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

