# Proposed API

Add the following properties to each object type:

* offset: control from which offset to fetch rows. Either a number or a function called with (args, context, sqlASTNode) and returns a number.
* limit: control how many rows to fetch. Either a number or a function called with (args, context, sqlASTNode) and returns a number.

For example:

```
Query:
{
    fields:
    {
        posts:
        {
            where: (...) => `...`,
            offset: 0,
            limit: (args, ctx) => args.limit || 50,
        }
    }
}
```