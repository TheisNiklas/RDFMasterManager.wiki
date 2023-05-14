> :exclamation: WIP: all the complicated methods are still missing...

# RDFCSA method documentation
## Inputs
RDFCSA gets an array containing the triples as strings
<details>
<summary>Example</summary>

``` js
[
  ["Inception", "filmed in", "L.A."],
  ["L.A.", "city of", "USA"],
  ["E. Page", "appears in", "Inception"],
  ["L. DiCaprio", "appears in", "Inception"],
  ["J. Gordon", "appears in", "Inception"],
  ["J. Gordon", "born in", "USA"],
  ["J. Gordon", "lives in", "L.A."],
  ["E. Page", "born in", "Canada"],
  ["L. DiCaprio", "born in", "USA"],
  ["L. DiCaprio", "awarded", "Oscar 2015"]
]
```

</details>

## #constructTArrays
<details>
<summary>Source code</summary>

``` ts
/**
* Constructs the array Tid and T from the `tipleList`
* @param {string[][]} tripleList
* @returns {number[]} Array T
*/
#constructTArrays(tripleList) {
  tripleList.forEach((triple) => {
    triple[0] = this.dictionary.getIdBySubject(triple[0]);
    triple[1] = this.dictionary.getIdByPredicate(triple[1]);
    triple[2] = this.dictionary.getIdByObject(triple[2]);
  });
  tripleList.sort();

  return this.#constructT(JSON.parse(JSON.stringify(tripleList)));
}
```
</details>

Receives the TripleList and translates the strings into the corresponding ids.
Then calles `#constructT` and returns its value.

<details>
<summary>Intermediate Translation of the tripleList</summary>

``` js
[
  [0, 4, 1],
  [1, 3, 4],
  [2, 0, 0],
  [2, 2, 2],
  [3, 0, 0],
  [3, 2, 4],
  [3, 5, 1],
  [4, 0, 0],
  [4, 1, 3],
  [4, 2, 4]
]
```
</details>

## #constructT
<details>
<summary>Source code</summary>

``` ts showLineNumbers
1   const gaps = [
2    0,
3     this.dictionary.SO.length + this.dictionary.S.length,
4     this.dictionary.SO.length +
5       this.dictionary.S.length +
6      this.dictionary.P.length,
7   ];
8   this.gaps = gaps;
9   tripleList.forEach((triple) => {
10    triple[1] += gaps[1];
11    triple[2] += gaps[2];
12  });  
13  
14  var tArray = [];
15  tripleList.forEach((triple) => {
16    tArray.push(triple[0]);
17    tArray.push(triple[1]);
18    tArray.push(triple[2]);
19  });
20  
21  // 100 because it's a little big bigger (see paper; big number added at back)
22  tArray.push(this.gaps[2] + this.dictionary.O.length + 100);
23  
24  return tArray;
```
</details>

- Line 1-8
  - Calculates the gaps array, containing the offsets that need to be applied to the ids as they are used in the dictionary.
- Line 9-11
  - Applies the calculated gaps to the tripleList
- Line 21
  - Adds a value larger than any id at the end of the array (Currently this is not needed for our algorithm)

<details>
<summary>Result</summary>

``` js
[0, 9, 12, 1, 8, 15, 2, 5, 11, 2, 7, 13, 3, 5, 11, 3, 7, 15, 3, 10, 12, 4, 5, 11, 4, 6, 14, 4, 7, 15, 114]
```
</details>
