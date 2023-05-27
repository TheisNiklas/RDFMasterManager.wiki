# Edit Concepts

## Delete Triple

### Cases
1. Delete a triple where every element exists multiple times
2. Delete a triple where one or more elements gets completely deleted
3. Delete a triple where one element is a SO before and changes to on an object after delete
4. Delete a triple where one element is a SO before and changes to on an subject after delete

### Initial concept for cases 1. and 2.
1. Find the positions $(s,p,o)$ of the triple elements in $D$ and $\psi$
2. Delete those positions from $D$
3. For all subjects in $\psi$ (as $elem$):
  * If $elem$ < $\psi[s]$ : decrement by 1
  * If $elem$ > $\psi[s]$: decrement by 2
4. For all predicates in psi (as $elem$):
  * If $elem$ < $\psi[p]$: decrement by 2
  * If $elem$ > $\psi[p]$: decrement by 3
5. For all objects in $\psi$ (as $elem$):
  * If $elem$ < $\psi[o]$: do nothing
  * If $elem$ > $\psi[o]$: decrement by 1

#### Special case
$s$ == 0 and the subject is completely deleted
=> set $D[0]$ = 0