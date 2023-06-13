# RDFCSA Edit Concepts

## General informations
- All IDs always include gaps, so that all subjects < predicates < objects and within subjects and objects SO < S or O
- The expression "get the range of..." results in an array consisting of the start and end index of a given ID in RDFCSA

## Add Triple

### Cases
1. Add a triple where every element is new
2. Add a triple where all elements already exist in the dictionary, without changing a S or O to a SO
3. Add a triple containing a mixture of new and existing elements, without changing a S or O to a SO
4. Add a triple where an existing element changes from an O to SO
5. Add a triple where an existing element changes from an S to SO

### Add elements to dictionary
Adding elements to the dictionary updates the arrays SO, S, P and O with the new elements.
Elements that already exist in the dictionary in the correct Array are ignored.
If an object is added as subject, it gets removed from O and added to SO.
If an subject is added as object, it gets removed from S and added to SO.
During the update of the dictionary following informations get collected and returned:
``` ts
subject: {
    id: number,             // ID auf the subject in the dictionary
    isNew: boolean          // true if subject was inserted in S, false if already existed
},
predicate: {
    id: number,             // ID auf the predicate in the dictionary
    isNew: boolean          // true if predicate was inserted in P, false if already existed
},
object: {
    id: number,             // ID auf the object in the dictionary
    isNew: boolean          // true if object was inserted in O, false if already existed
    },
soChange: {
    subjectGotSO: boolean,  // true if added object was in O
    oldSubjectId: number,   // original ID of the subject in S
    objectGotSO: boolean,   // true if added object was in S
    oldObjectId: number     // original ID of the object in O
}
```

### Case 1
Add a triple where every element is new
#### Concept
1. Add elements to dictionary
2. Get the ids of the new elements in the dictionary (as $s_{id},p_{id},o_{id}$)
3. Get the index of the positions to insert the elements
   * $s$ = select($s_{id}$)
   * $p$ = select($p_{id}-1$)
   * $o$ = select($o_{id}-2$)
4. For all subjects in $\psi$ (as $elem$):
   * If $elem$ <  $p$ : increment by 1
   * If $elem$ >= $p$ : increment by 2
5. For all predicates in psi (as $elem$):
   * If $elem$ <  $o$ : increment by 2
   * If $elem$ >= $o$ : increment by 3
6. For all objects in $\psi$ (as $elem$):
   * If $elem$ <  $s$ : do nothing
   * If $elem$ >= $s$ : increment by 1
7. Insert a 1 before $s$ , $p + 1$ and $o + 2$ into $D$
8. Insert the new elements
   * Insert before $s$   : $p+1$
   * Insert before $p+1$ : $o+2$
   * Insert before $o+2$ : $s$

### Case 2
Add a triple where all elements already exist in the dictionary, without changing a S or O to a SO
#### Problems
- Finding the correct index for inserting the elements into the corresponding ranges

#### Concept
1. Add elements to dictionary
2. Get the ids of the new elements in the dictionary (as $s_{id},p_{id},o_{id}$)
3. For all elements that already existed get the ranges in $D$ and $\psi$
   * $R_s$ = [select($s_{id}$), select($s_{id} + 1$) - 1]
   * $R_p$ = [select($p_{id}$), select($p_{id} + 1$) - 1]
   * $R_o$ = [select($o_{id}$), select($o_{id} + 1$) - 1]
4. Init target indizes, before which new elements will be inserted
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
8. Continue with 4.-6. from [Add-Case 1: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept)
9. Insert a 0 before $R_s[0] + 1$ , $R_p[0] + 1$ and $R_o[0] + 1$ into $D$ for elements that already existed
8. Continue with 8. from [Add-Case 1: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept)

### Case 3
Add a triple containing a mixture of new and existing elements, without changing an S or O to an SO
#### Problems
- Adding new elements to the dictionary can result in IDs for predicate and object not matching their old IDs

#### Concept
1. Start with steps 1. and 2. from [Add-Case 2: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept-1)
2. If subject is new: $p_{id} += 1 and o_{id} += 1 \
   If predicate is new: o_{id} += 1
3. If subject is new: init $s$ as in 3. from [Add-Case 1: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept) \
   Else: init and calculate $s$ as in 4. and 5. from [Add-Case 2: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept-1)
4. If predicate is new: init $p$ as in 3. from [Add-Case 1: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept) \
   Else: init and calculate $p$ as in 4. and 6. from [Add-Case 2: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept-1)
5. If predicate is new: init $o$ as in 3. from [Add-Case 1: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept) \
   Else: init and calculate $o$ as in 4. and 7. from [Add-Case 2: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept-1)
6. Continue with 5.-8. from [Add-Case 1: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept)
7. If subject is new: Insert 1 before $s$ in $D$ \
   Else: Insert 0 before $R_s[0] + 1$ in $D$
8. If predicate is new: Insert 1 before $p$ in $D$ \
   Else: Insert 0 before $R_p[0] + 1$ in $D$
9. If object is new: Insert 1 before $o$ in $D$ \
   Else: Insert 0 before $R_0[0] + 1$ in $D$
10. Continue with 8. from [Add-Case 1: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept)

### Case 4
Add a triple where an existing element changes from an O to SO
#### Problems
- In the RDFCSA already exist object-entries for the added subject.
    - Due to the change of the object to an subject-object it is moved from the O- to the SO-area in the RDFCSA
    - As a result a range of objects have to be moved to the left in RDFCSA
    - The references to moved entries have to be updated

#### Concept
1. Start with steps 1. - 10. from [Add-Case 3: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept-2)
2. Get the range that should be moved:
    - $o_{soId}$ = `soChange.oldObjectId` from [Add elements to dictionary](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#add-elements-to-dictionary)
    - $o_{soId}$ has to be incremented if new elements in dictionary were inserted before it
    - $R_{move}$ = [select($D$, $o_{soId}$), select(D, $o_{soId}$ + 1) -1]
3. Get the target index $R_{move}$ should be moved to
    - $target$ = select($D$, $s_{id}$ + $gaps[2]$)
4. Get range to move over and length of move
    - $length_{move}$ = $R_{move}[0]$ - $target$
    - $R_{moveOver}$ = $[target, R_{move}[0] - 1]$
5. Determine the changes that need to be made to $\Psi$ by filling the arrays $moves$ and $changes$
    - For all elements in $\Psi$ (as $elem$) at $index$ betweeen $R_{move}[0]$ and $R_{move}[1]$:
        - Add $(index, -length_{move})$ to $moves$
        - Add $(\Psi[elem], -length_{move})$ to $changes$
    - For all elements in $\Psi$ (as $elemOver$) at $index$ betweeen $R_{moveOver}[0]$ and $R_{moveOver}[1]$:
        - Add $(\Psi[elem], R_{move}[1] - R_{move}[0] + 1)$ to $changes$
6. For each $(index, change)$ in $changes$:
    - Set $\Psi[index] += change$
7. For each $(index, length)$ in $moves$:
    - for $i$ between $index$ and $index + length$:
        - exchange $\Psi[i-1]$ with $\Psi[i]$

### Case 5
Add a triple where an existing element changes from an S to SO

#### Problems
- In the RDFCSA already exist subject-entries for the added object.
    - Due to the change of the subject to an subject-object it is moved from the S- to the SO-area in the RDFCSA
    - As a result a range of subjects have to be moved to the left in RDFCSA and linked entries potentially also moved
    - The references to moved entries have to be updated

#### Concept
1. Start with steps 1. - 10. from [Add-Case 3: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept-2)
2. Get the range that should be moved:
    - $s_{soId}$ = `soChange.oldSubjectId` from [Add elements to dictionary](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#add-elements-to-dictionary)
    - $s_{soId}$ has to be incremented if new elements in dictionary were inserted before it
    - $R_{move}$ = [select($D$, $s_{soId}$), select(D, $s_{soId}$ + 1) -1]
3. Get the target index $R_{move}$ should be moved to
    - $target$ = select($D$, $o_{id}$ - $gaps[2]$)
4. Get range to move over and length of move
    - $length_{move}$ = $R_{move}[0]$ - $target$
    - $R_{moveOver}$ = $[target, R_{move}[0] - 1]$
5. Initialise the arrays $moves$ and $changes$ for storing the changes that need to be made to $\Psi$ 
6. For all elements in $\Psi$ (as $elem$) at $index$ betweeen $R_{move}[0]$ and $R_{move}[1]$:
    - Get the range $R_mp$ where $elem$ points into
    - Get the range $R_mo$ where $\Psi[elem]$ points into
    - For all elements in $\Psi$ (as $elemOver$) at $indexOver$ betweeen $R_{moveOver}[0]$ and $R_{moveOver}[1]$:
        - If $elemOver$ points into $R_mp$ and $elemOver$ < $elem$:
            - Add $(elem, -1)$ to $moves$
            - Add $(index, -1)$ to $changes$
            - Add $(indexOver, +1)$ to $changes$
        - If $\Psi[elemOver]$ points into $R_mo$ and $\Psi[elemOver]$ < $\Psi[elem]$:
            - Add $(\Psi[elem], -1)$ to $moves$
            - Add $(elem, -1)$ to $changes$
            - Add $(elemOver, +1)$ to $changes$
        - Add $(index, -length_{move})$ to $moves$
        - Add $(\psi[elem], -length_{move})$ to $changes$
7. For all elements in $\Psi$ (as $elem$) at $index$ betweeen $R_{moveOver}[0]$ and $R_{moveOver}[1]$:
    - Add $(\Psi[elem], R_{move}[1] - R_{move}[0] + 1)$ to $changes$
8. For each $(index, change)$ in $changes$:
    - Set $\Psi[index] += change$
9. If $R_{moveOver}[0] == 0$:
    - Set $D[0] = 1$
    - Set $D[R_{move}[0]]$ = 0$
10. For each $(index, length)$ in $moves$:
    - for $i$ between $index$ and $index + length$:
        - exchange $\Psi[i-1]$ with $\Psi[i]$

## Delete Triple

### Cases
1. Delete a triple where every element exists multiple times
2. Delete a triple where one or more elements get completely deleted
3. Delete a triple where one element is a SO before and changes to an object after delete
4. Delete a triple where one element is a SO before and changes to a subject after delete

### Delete elements from dictionary
Deleting elements from the dictionary removes the referenced entries from the SO, S, P or O.
Information whether an element is fully deleted gets supplied to the dictionary.
If a subject-object is deleted as subject, it gets removed from SO and added to O.
If a subject-object is deleted as object, it gets removed from SO and added to S.
During the update of the dictionary following informations get collected and returned:
``` ts
{
    subjectWasSO: boolean,  // true if subject was inserted in SO, false if in S
    objectWasSO: boolean,   // true if object was inserted in SO, false if in O
    newObjectId: number,    // ID auf the object in the dictionary after insertion into O
    newSubjectId: number    // ID auf the subject in the dictionary after insertion into S
}
```

### Case 1
Delete a triple where every element exists multiple times
#### Problems
- Finding the correct elements to delete from the $D$ and $Psi$

### Initial concept for cases 1. and 2.
1. Get the ranges $R_s$, $R_p$ and $R_o$ corresponding to the given $s_{id}$, $p_{id}$ and $o_{id}$
2. Find the positions $(s,p,o)$ of the triple elements in $D$ and $\psi$
3. For all subjects in $\psi$ (as $elem$):
   * If $elem$ < $\psi[s]$ : decrement by 1
   * If $elem$ > $\psi[s]$ : decrement by 2
4. For all predicates in psi (as $elem$):
   * If $elem$ < $\psi[p]$ : decrement by 2
   * If $elem$ > $\psi[p]$ : decrement by 3
5. For all objects in $\psi$ (as $elem$):
   * If $elem$ < $\psi[o]$ : do nothing
   * If $elem$ > $\psi[o]$ : decrement by 1
6. Delete the positions $R_s[1]$, $R_p[1]$ and $R_o[1]$ positions from $D$
7. Delete the positions $s$, $p$ and $o$ positions from $\Psi$

### Case 2
Delete a triple where one or more elements get completely deleted
#### Problems

#### Concept
1. Get the ranges $R_s$, $R_p$ and $R_o$ corresponding to the given $s_{id}$, $p_{id}$ and $o_{id}$
2. If $R_s[0] - R_s[1] == 0$:
    - $s_{deleted} = true$
    - Remove $s_{id}$ from dictionary
3. If $R_p[0] - R_p[1] == 0$:
    - $p_{deleted} = true$
    - Remove $p_{id}$ from dictionary
4. If $R_o[0] - R_o[1] == 0$:
    - $o_{deleted} = true$
    - Remove $o_{id}$ from dictionary
5. Delete elements from dictionary, supplied information: $s_{deleted}$
6. If $s_{deleted} == true$ and s == 0: Set D[0] = 0
7. Continue with 3.-7. from [Delete-Case 1: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept-5)

### Case 3
Delete a triple where one element is a SO before and changes to an object after delete
#### Problems
- After deleting the subject only object-entries in RDFCSA
    - Due to the change of the subject-object to an object it is moved from the SO- to the S-area in the RDFCSA
    - As a result a range of objects have to be moved to the right in RDFCSA
    - The references to moved entries have to be updated

#### Concept
1. Start with steps 1. - 7. from [Delete-Case 2: Concept](https://github.com/TheisNiklas/RDFMasterManager/wiki/Edit-Concept#concept-6)
2. Get the range to move over:
    - $o_{soId}$ = s + gaps[2]
    - $o_{soId}$ has to be incremented if new elements in dictionary were inserted before it
    - $R_{moveOver}$ = [select($D$, $s_{soId}$), select(D, $s_{soId}$ + 1) - 1]
3. Get the target index $R_{move}$ should be moved to
    - $target$ = select($D$, `newObjectId`)
4. Get range to move and length of move
    - $length_{move}$ = $R_{moveOver}[1]$ - $R_{moveOver}[0]$ + 1
    - $R_{moveOver}$ = $[R_{moveOver}[1] + 1, target - 1]$
5. Continue with 4. - 7. from [Add-Case 4: Concept](#concept-3)
