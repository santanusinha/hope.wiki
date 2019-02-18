Hope provides the following data types:
### Number
This is equivalent to java `Number` class and can be used to hold an int, long or double value. Hope always uses double for internal calculations and matching.
#### Samples
```
2 + 3 == 5
3.0 > 1
```
##### Parsing
All numbers with dots outside of quotes are parsed to number on both LHS and RHS of an expression.
#### Comparison Operators
The following operators can be used to compare with a number:
```
==, !=, >, >=, <, <=
```
#### Stdlib functions
The following functions can be used to operate on functions
- math.add(...)
- math.sub(lhs, rhs)
- math.prod(...)
- math.div(lhs, rhs)
- math.mod(lhs, rhs)
- math.floor(val)
- math.ceil(val)
- math.abs(val)
- math. neg(val)

### Boolean
This is equivalent to the java `Boolean` class and represents a logical *true* or *false* value.
#### Samples
```
true != FALSE

#### Parsing
`true` or `false` without quotes ignoring case

#### Comparison Operators
The following operators can be used to compare with a boolean:
```
==, !=
```

#### Unary operator
The following `!` unary operator can be used exclusively with boolean type only.

```
true == !false
```
