Query returns an array of the found triples.

<!--Current options are:
Array with objects
``` json
[
  {
    "subject": 12,
    "predicate": 2,
    "object": 23
  },
  ...
]
```-->
Array with arrays
``` json
[
  [
    12,
    2,
    23
  ],
  ...
]
```

Options for translating the ids to strings are:
- Using the methods supplied by the `Dictionary` class (`getSubjectById`, `getPredicateById` and `getOnjectById`).
- Creating three arrays for the subjects, predicates and objects, where the ids correspond to the index in the respective array.