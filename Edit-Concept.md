# Edit Concepts

## Delete Triple

### Cases
1. Delete a triple where every element exists multiple times
2. Delete a triple where one or more elements get completely deleted
3. Delete a triple where one element is a SO before and changes to an object after delete
4. Delete a triple where one element is a SO before and changes to an subject after delete

### Initial concept for cases 1. and 2.
1. Find the positions $(s,p,o)$ of the triple elements in $D$ and $\psi$
2. Delete those positions from $D$
3. For all subjects in $\psi$ (as $elem$):
   * If $elem$ < $\psi[s]$ : decrement by 1
   * If $elem$ > $\psi[s]$ : decrement by 2
4. For all predicates in psi (as $elem$):
   * If $elem$ < $\psi[p]$ : decrement by 2
   * If $elem$ > $\psi[p]$ : decrement by 3
5. For all objects in $\psi$ (as $elem$):
   * If $elem$ < $\psi[o]$ : do nothing
   * If $elem$ > $\psi[o]$ : decrement by 1

#### Special case
$s$ == 0 and the subject is completely deleted
=> set $D[0]$ = 0

### Notes for cases 3. and 4.
* Move new S or O inside the array to its new position
* Adjust the references on $\psi$ behind removed values


## Add Triple

### Cases
1. Add a triple where every element is new
2. Add a triple where all elements alerady exist in dictionary, without changing an S or O to an SO
3. Add a triple containing a mixture of new and existing elements
4. Add a triple where any amount of elements already exist in dictionary, without changing an S or O to an SO
5. Add a triple where an existing element changes from an S or O to and SO

### Initial concept for 1.
1. Add elements to dictionary
2. Get the ids of the new elements in the dictionary (as $s_{id},p_{id},o_{id}$)
3. Get the index of the positions to insert the elements
   * $s$ = select($s_{id}$)
   * $p$ = select($p_{id}-1$)
   * $o$ = select($o_{id}-2$)
4. Insert a 1 before $s$ , $p + 1$ and $o + 2$ into $D$
5. For all subjects in $\psi$ (as $elem$):
   * If $elem$ <  $p$ : increment by 1
   * If $elem$ >= $p$ : increment by 2
6. For all predicates in psi (as $elem$):
   * If $elem$ <  $o$ : increment by 2
   * If $elem$ >= $o$ : increment by 3
7. For all objects in $\psi$ (as $elem$):
   * If $elem$ <  $s$ : do nothing
   * If $elem$ >= $s$ : increment by 1
8. Insert the new elements
   * Insert before $s$   : $p+1$
   * Insert before $p+1$ : $o+2$
   * Insert before $o+2$ : $s$

### Initial concept for 2.
1. Add elements to dictionary
2. Get the ids of the new elements in the dictionary (as $s_{id},p_{id},o_{id}$)
3. For all elements that already existed get the ranges in $D$ and $\psi$
   * $R_s$ = [select($s_{id}$), select($s_{id} + 1$) - 1]
   * $R_p$ = [select($p_{id}$), select($p_{id} + 1$) - 1]
   * $R_o$ = [select($o_{id}$), select($o_{id} + 1$) - 1]
4. Init target indizes, before which elements will be inserted
   * $s$ = $R_p[1]+1$
   * $p$ = $R_o[1]+1$
   * $o$ = $R_s[1]+1$
5. For all subjects in range($R_s[0]$, $R_s[1]$) (as $elem$):
   * If $\psi[elem]$ < $R_p[0]$ : continue
   * If $\psi[elem]$ > $R_p[1]$ : $s$ = $elem$ and break
   * If $\psi[elem]$ > $R_p[0]$ & $\psi[elem]$ < $R_p[1]$ :
      * If $\psi[\psi[elem]]$ < $R_o[0]$: continue
      * If $\psi[\psi[elem]]$ > $R_o[1]$: $s$ = $elem$ and break
6. For all predicates in range($R_p[0]$, $R_p[1]$) (as $elem$):
   * If $\psi[elem]$ < $R_o[0]$ : continue
   * If $\psi[elem]$ > $R_o[1]$ : $p$ = $elem$ and break
   * If $\psi[elem]$ > $R_o[0]$ & $\psi[elem]$ < $R_o[1]$ :
      * If $\psi[\psi[elem]]$ < $R_s[0]$: continue
      * If $\psi[\psi[elem]]$ > $R_s[1]$: $p$ = $elem$ and break
7. For all objects in range($R_p[0]$, $R_p[1]$) (as $elem$):
   * If $\psi[elem]$ < $R_s[0]$ : continue
   * If $\psi[elem]$ > $R_s[1]$ : $o$ = $elem$ and break
   * If $\psi[elem]$ > $R_s[0]$ & $\psi[elem]$ < $R_s[1]$ : 
      * If $\psi[\psi[elem]]$ < $R_p[0]$: continue
      * If $\psi[\psi[elem]]$ > $R_p[1]$: $o$ = $elem$ and break
8. Insert a 0 before $R_s[0] + 1$ , $R_p[0] + 2$ and $R_o[0] + 3$ into $D$
9. Continue with 5.-8. from [Initial concept for 1.](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept/_edit#initial-concept-for-1)

### Initial concept for case 3.
1. Start with steps 1.-7. from [Initial concept for 2.](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept/_edit#initial-concept-for-2)
2. If subject is new: Insert 1 before $s$ in $D$ \
   Else insert 0 before $R_s[0] + 1$ in $D$
3. If predicate is new: Insert 1 before $p$ in $D$ \
   Else insert 0 before $R_p[0] + 1$ in $D$
4. If object is new: Insert 1 before $o$ in $D$ \
   Else insert 0 before $R_0[0] + 1$ in $D$
5. Continue with 5.-8. from [Initial concept for 1.](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept/_edit#initial-concept-for-1)

