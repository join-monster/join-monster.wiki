Right now join-monster has no API functionality to perform one-on-one joins. To achieve equivalent functionality, a subquery must be used, for example:

```
Assuming a table posts with a foreign key of "statusId" to table "statusses", which contains the status of the post in text form

post:
{
    sqlTable: 'posts',
    uniqueKey: 'id',
    fields:
    {
        status:
        {
            sqlExpr: (table) => `(SELECT statusAsText FROM statusses WHERE statusses.id = ${table}.statusId)`
        }
    }
}
```

Thoughts on this approach:
1) subqueries might be detrimental to performance
2) the syntax must be appropriate for the SQL server being used: it does not leverage the defined dialects requiring the user to do this him/herself or risk losing portability


Related bug reports:
* [1-to-1 Join #311](https://github.com/acarl005/join-monster/issues/311),
* [Join field (instead of object) to schema #227](https://github.com/acarl005/join-monster/issues/227),
* [Joining on scalars rather than objects #57](https://github.com/acarl005/join-monster/issues/57)
* [How to include a data from a foreign column table? #198](https://github.com/acarl005/join-monster/issues/198)

Related pull requests:
* [feat: 1-to-1 join #338](https://github.com/acarl005/join-monster/pull/338)

Thoughts on a solution
1) Two types of joins can be used here: INNER JOIN and LEFT JOIN. The user should be able to specify which one it prefers for data consistency reasons. Default to LEFT JOIN with option to override?
2) What if we want multiple columns from the JOIN? How do we describe which field goes where? Do we make the AST processor smart and make it recognize that when two fields use the same join table and same join condition, it merges them into one final JOIN statement?

# API proposal
This proposal is incomplete. Based on the work in [PR#338](https://github.com/acarl005/join-monster/pull/338)

Add these properties to each object type:
* sqlForeignColumn: which column to fetch in the JOIN
* sqlForeignTable: which table to join on

A property indicating how the join conditions (ON clause in SQL), like sqlJoin?