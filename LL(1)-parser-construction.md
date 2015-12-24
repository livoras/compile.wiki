## Main flow of creating LL(1) Grammar

* Define a grammar G
* Eliminate left-recursion G
* Find out the FIRST(G) and FOLLOW(G) of G
* Using FIRST and FOLLOW to create a **parse table** of G (parse table is used to predict which production to use)
* Use 1) parse table 2) a stack containing `$` & `S` to create an AST recursively.

## Formula to eliminate left-recursion of G

### 1. Direct left-recursion

Example grammar G:

```
S -> Sα1|Sα2|...Sαn|....|β1|β2|...|βn
```

`αn` and `βn` could be terminal or non-terminal symbols. `Sα1...Sαn` are productions that start with `S` but `β1...βn` do not. This kind of left-recursions can be rewritten by:

```
S -> β1S'|β2S'|....βn|S'
S'-> α1S'|...αnS'|ε (notice this ε)
```

This transform can be explained: `S` actually starts with `β1...βn`, so just use its starting points to represent it; and `S` can become `Sα1...α1...α1` for recursion, so `αn` is a repeated, so this can be represented by `S'->anS'`.

### 2. Indirect left-recursion

TODO

## Construction of parse table

Explanasion of FIRST & FOLLOW：

```
A -> 'final string of derivation of this production' 'string of next production'
      ^^^^^                                           ^^^^
      |-> Here is terminal of FIRST                   |-> Here is terminal of FOLLOW
```

FIRST is a set containing all starting terminals of derivation results of this production. And FOLLOW is a set that contains all starting terminals of derivations results of following production.

### 1. Find out FIRST set of every production of S
If you want o find out FIRST(A), you just need to focus on A production. And find out all non-terminal symbols it starts with.

```
S -> abc
   | Bcd
   | C
B -> e|ε
C -> d
```

First(S) is {a} + {e, c} + {d} = {a, e, e, d}.

{a}, for `S -> abc` alternative, `a` is always the starting point;

{e, c}, for `S -> Bcd`, start of B is a part of start of S, so {e} comes in. But B can be ε; in this circumstance, S -> cd, so {c} comes in;

{c}, because `S -> C`, `C -> d`.

### 2. Find out FOLLOW set of every production of S
1) If you want to find out FOLLOW(S), you have to look at productions except S. FOLLOW(S) if FIRST of the production directly follow S. For example:

```
S -> AB
A -> a
B -> c
```

In `S -> AB`, A is followed by B, FIRST of B is a part of FOLLOW of A. So FOLLOW(A) = FIRST(B) = {c}

2) If production A is followed by no production in a production S, which means A is placed in the final position in current alternative of S. FOLLOW(S) is a part of FOLLOW(A). For example:

```
S -> A
A -> a
B -> Ac
```

`S -> A`, A is in the final position, so FOLLOW(S) is a part of FOLLOW(A). FOLLOW(S) always has {$}, so FOLLOW(A) has {$}. And in `B -> Ac`, A is followed by c, so A has {c}. The final set of FOLLOW(A) is {c, $}.

3) If the following production of A can be empty, the FOLLOW(A) has FOLLOW set of the production A shown in. For example:

```
S -> AB
B -> b|ε
```

When `B -> b`, FOLLOW of A is {b}; When `B -> b`, it comes out that `S -> A`, A is in the final position, which is the same as case 2. So FOLLOW(A) has FOLLOW(S) which is {$}. The final FOLLOW of A is {$, b}.

### 3. Construct parse table
TODO

### 4. LL(1) Conflicts

If a grammar has no conflicts, it's a LL(1) grammar.

Conflicts types: FIRST/FIRST conflict and FIRST/FOLLOW conflict.

NOTE: Only production has more than one alternatives may have conflicts. Production with only one alternative has no conflicts:

```
S -> abA
```

#### 4.1 FIRST/FIRST Conflict

FIRST sets of different alternatives of the same production have common symbol(s). Example:

```
S -> Ab
   | ac
A -> ad|ε
```

FIRST set of `S -> Ab` is `{a, b}`; FIRST set of `S -> ac` is `{a}`. Two FIRST sets of the same production has a common non-terminal symbol `a`, as a result, the cell of `S` row and `a` Column of parse table has more than one alternative. Conflict happened.

#### 4.2 FIRST/FOLLOW Conflict

If a production has a `ε` alternative, and this production's FOLLOW set and its FIRST set have common symbol(s). Example:

```
S -> Aab
A -> abc
   | ε
```

A's FIRST set is `{a, ε}`, FOLLOW set is `{a}`. When `A -> ε`, the next symbol to predict this alternative is `a`, as the same as the alternative `A -> abc`. So, conflict happened.

## Recursive Descent Method with Predict Set (Pare Table)

## References

* Excellent online video: https://www.youtube.com/watch?v=R1ZlWEZWMKk
* Wikipedia: https://en.wikipedia.org/wiki/LL_parser