# Expected Result Type
Joins will return triple, not just the possible results for the join-variable. This is the only interesting solution, because single elements (S,P,O) cannot be displayed by our frontend.

# Examples
## Shared across all queries
If you have a shared variable x all entries should be returned where an x exists that fulfills all conditions and all of those entries should be returned that fulfill at least a single condition.

## Shared across some queries and no other variable/unbound exists
If you have a shared variable x all entries should be returned where an x exists that fulfills all conditions and all of those entries should be returned that fulfill at least a single condition. The rest are ignored.

## Shared across some queries and another variable/unbound exists
For every shared variable x (or unbound in that case no conditions) all entries should be returned where an x exists that fulfills all conditions (needs to be phrased clearer) and **then** all of those entries should be returned that fulfill at least a single condition. The rest are ignored.

### About unbound and bound
A query
```
SELECT * WHERE 
{
 ?x somePredicate someObject .
}
```
is less limiting than:
```
SELECT * WHERE 
{
 SomeSubject somePredicate ?y .
 ?x somePredicate ?y .
}
```
because now the condition must hold for y and then for x, too.

# Ignore Queries for join if they do not contain unbounds or variables (unsure if this is correct. Brunsmann mentioned it)

# Check SPARQL
https://query.wikidata.org/