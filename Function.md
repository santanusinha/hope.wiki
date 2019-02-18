Hope provides supports for functions to be used to generate values, partial values or parameters of other functions in both LHS or RHS of a Hope expression.

A Hope function implementations follows the following rules:
- Derives from `HopeFunction` class
- Accepts zero or more parameters of [Value](https://github.com/santanusinha/hope/wiki/Value) type. What this means that core data types, arrays, json-paths and function calls can be passed as parameters to a function.
- Produces a core data type as response.
- All implementations need to provide a name for the function that can be used in an expression. This is acheived by annotating the implementation with `@FunctionImplmentation(name)`. Functions without this annotation cannot be registered to Hope.

```
    final ObjectMapper mapper = new ObjectMapper();
    final JsonNode node = mapper.readTree("{ \"a\" : 2, \"b\" : 3, \"c\" : 5 }");
    Assert.assertTrue(
        HopeLangEngine.builder()
            .build()
            .evaluate(""math.negate(math.sub(math.add(\"$.a\", \"$.b\", 7), 13)) == 1"", node));
```

> A function call is always evaluated during evaluation phase even if all parameters are resolved even during parse time. This means that all type checking etc is done done only during evaluation phase and never during parse phase.

```
