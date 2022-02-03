Hope provides a bunch of functions by default for use in Hope expressions.

## Array functions
- `arr.contains_all([lhsArray], [rhsArray])` - `true` BooleanValue if lhsArray contains all elements of rhsArray.
- `arr.contains_any([lhsArray], [rhsArray])` - `true` BooleanValue if lhsArray contains any elements of rhsArray.
- `arr.in(lhs, [rhsArray])` - `true` BooleanValue if lhs (core type/object) is present in rhsArray.
- `arr.not_in(lhs, [rhsArray])` - `true` BooleanValue if lhs (core type/object) is not present in rhsArray.
- `arr.is_empty(array)` - `true` BooleanValue is array is empty
- `arr.len(array)` - NumericValue length of the array

## Math functions
- `math.add(num...)` - Sum NumericValue of all provdided numbers
- `math.sub(lhs, rhs)` - Result NumericValue after subtracting rhs from lhs
- `math.prod(num...)` - Product NumericValue of all provdided numbers
- `math.div(num, den)` - Quotient NumericValue of num divided by den
- `math.mod(num, den)` - Remainder NumericValue of num divided by den
- `math.abs(num)` - Absolute NumericValue of number
- `math.ceil(num)` - Ceiling NumericValue of number
- `math.floor(num)` - Floor NumericValue of number
- `math.neg(num)` - Negative NumericValue of number

## String functions
- `str.len(str)` - NumericValue length of provided string
- `str.lower(str)` - Lower case StringValue of provided string
- `str.upper(str)` - Upper case StringValue of provided string
- `str.substr(str, beginInclusive[, endExclusive])` - Substring StringValue of provided string that starts at beginInclusive and ends before endExclusive or the end of the string if endExclusive is not provided.
- `str.match(regex, str)` - `true` BooleanValue is regex matches str

# Json path functions
- `path.exists(path)` - `true` BooleanValue if field for the given path exists in provided json

# Json pointer functions
- `pointer.exists(pointer)` - `true` BooleanValue if field for the given pointer exists in provided json

# System functions
- `sys.epoch()` - Epoch value milliseconds as NumericValue
