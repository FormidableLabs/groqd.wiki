# Request For Comments
We are considering implementing a new Version 2 of GroqD, based on the PoC work done in #201, #202.

## Goals
Currently, GroqD is unaware of the Sanity Scheam; it only validates the results.  
It's up to the developer to know what fields can be queried, what their types are, and how to navigate nested structures.

The goal of this new version is to **improve the developer workflow**. We want GroqD to be aware of the Sanity Schema, so that it can provide developers with **code completion**, **type-inferrance** and **type-checking** for all queries.

As a side-effect, "client-side validation" becomes redundant, so we'd like to make it optional.  This will reduce bundle size and improve performance.

## Implementation

### Schema Generation
The `@sanity-typed/types` package can be used to infer strong TypeScript types from a Sanity schema.  
However, for most scenarios, the Sanity schema will be defined in a separate project/repo than the client that is using GroqD.  So, it will usually be necessary to compile the sanity schema into a `.d.ts` file, and then copy that into the client project.

Unfortunately, the `@sanity-typed/types` package is VERY slow to infer the schema.  Even if we used the TypeScript compiler to generate the `.d.ts` file, it would still need to infer the types, which causes major compiler issues and IDE issues.
In order for this solution to be realistic and achievable, we need to solve this problem first.

One possible solution is to create a CLI tool that can be used to generate the required "flattened" type definition from the Sanity schema.  This would be very similar to `graphql-codegen`.

Another solution would be to allow developers to manually specify the types, by hand-editing each document type.  While this could be prone to errors, it would allow developers to strongly-type their schema, and could be a worthwhile tradeoff.

### Query Builder
The majority of GroqD's API will be intact, but now with strong types.  Eg. `q.order('_createdAt', 'desc')` or `q.filterByType("product")`.

A few of the important API changes:
- The `.grab` function will be replaced by `.projection`, which mostly shares the same API, but with some important improvements:
  - You can query fields by simply passing `true`, like `.projection({ name: true })`.  Result types are inferred from the source schema.
  - `.grabOne("name")` will become `.projection("name")`, since this can be overloaded.
- For client-side validation, instead of passing `true` you can pass a "parser" function, like `.projection({ name: (n) => n.toUpperCase() })`.  
  - The parser is allowed to throw runtime errors, or can cast/parse to a different output type.  Like `.projection({ name: (n) => n.split(' ') })`
  - The parser can be a Zod parser, like `.projection({ name: zod.string() })`



## Additional Considerations

- Syntax should be similar to current GroqD - chainable, immutable, composable
- Some method names might be changed to better match GROQ terminology
  - Eg. `projection` instead of `grab`
- Predominately TypeScript, but with loosely-typed strings when necessary
  - We will provide an "escape hatch" for manually specifying types with string queries
  - Perhaps we should have a naming convention to identify loose-types, like `filter$(string)` vs `filter(TypedExpression)`
- We might want to give this new version a new name, like `groq-builder`