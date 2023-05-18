This is a small sample how the communication of queries is planned.

$x is a variable

```
?s lives in $x
$x is in USA
```

``` json
[
  {
    "subject": null,
    "predicate": {
      "isVar": false,
      "id": 15
    },
    "object": {
      "isVar": true,
      "id": 0
    }
  },
  {
    "subject": 
    {
      "isVar": true,
      "id": 0
    },
    "predicate": {
      "isVar": false,
      "id": 14
    },
    "object": {
      "isVar": false,
      "id": 154
    }
  }
]
```

If a field is `null` it means that field is unbound.

If the field `isVar` is `false` in `id` is the id of a rdf element.

If the field `isVar` is `true` in `id` is the id of a variable.

All variables are numbered consecutively starting with 0.