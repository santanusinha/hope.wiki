The `Value` base class is used to abstract out all expression components that can be placed in LHS and RHS of a Hope expression.

The following derived types are important:
- `NumericValue` - Represents the number type of Hope as discussed in [core data types](https://github.com/santanusinha/hope/wiki/Data-Types)
- `BooleanValue` - Represents the boolean type of Hope as discussed in [core data types](https://github.com/santanusinha/hope/wiki/Data-Types)
- `StringValue` - Represents the string type of Hope as discussed in [core data types](https://github.com/santanusinha/hope/wiki/Data-Types)
- `ArrayValue` - Represents arrays. This can be used only as function parameters.
- `JsonPathValue` - Represents a [json path](https://github.com/santanusinha/hope/wiki/Json-path) that will evaluate to a value of core type during evaluation phase.
- `FunctionValue` - Represents a [function](https://github.com/santanusinha/hope/wiki/Function) call that will evaluate to a value of core type during evaluation phase.