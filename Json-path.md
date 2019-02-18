Values or part of values or parameters to functions in the LHS and RHS of expressions can be evaluated from json paths. The path is used to extract the actual values from the json node being passed to Hope during evaluation.

```
        final ObjectMapper mapper = new ObjectMapper();
        final JsonNode node = mapper.readTree("{ \"lhs\" : 94, \"rhs\" : 97 }");
        Assert.assertTrue(
            HopeLangParser.builder()
                .build()
                .evaluate(""\"$.lhs\" < \"$.rhs\"", node));
```
In the above example the hope expression `"$.lhs" < "$.rhs"` evaluates to true as `$.lhs` evaluates to 94 and `$.rhs` evaluates to 97 from the eval time json `{ "lhs" : 94, "rhs" : 97 }`.