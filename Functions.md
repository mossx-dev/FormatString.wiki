# va_get_num

## Syntax
```
double va_get_num(va_list args, int index, int num_of_non_floats, int num_of_floats, bool detection, bool* is_floating)

args is the va_list to pull numbers from.
index is the index of the number.
num_of_non_floats is the amount of non-floating argument already retrieved. For a more thorough explanation see: How va_lists work
```

## Double or Long Detection

### Fundamenals
64-bit Doubles are stored with 1 bit for sign and 10 bits for an exponent. The rest of the bits 53 bits are Mantissa.<br>
see also: How va_lists work

## Method
Nearly all doubles contain at least one exponent bit thus if we can detect the first 1 and a half bytes (12 bits) and any of them are set then we can assume it is a double. This falls apart with very high longs but in my tests it is 100% accurate up to at least 10,000,000 for longs and 10,000 for doubles (incremeted by 0.0001)

