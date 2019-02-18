Hope provides supports for functions to be used to generate values, partial values or parameters of other functions in both LHS or RHS of a Hope expression.

A Hope function implementations follows the following rules:
- Derives from `HopeFunction` class
- Accepts zero or more parameters that evaluate to [core data types](https://github.com/santanusinha/hope/wiki/Data-Types). What this means that json-paths and function calls can also be passed as parameters to a function.
- Produces a core data type as response.
- All implementations need to provide a name for the function that can be used in an expression. This is acheived by annotating the implementation with `@FunctionImplmentation(name)`. Functions without this annotation cannot be registered to Hope.
