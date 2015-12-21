## Main flow of creating LL(1) Grammar

Excellent Online Resource: https://www.youtube.com/watch?v=R1ZlWEZWMKk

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

`αn` and `βn` could be terminal or non-terminal symbols. `Sα1...Sαn` are productions that start with `S` and `β1...βn` are not. This kind of left-recursions can be rewritten by:

```
S -> β1S'|β2S'|....βn|S'
S'-> α1S'|...αnS'
```

This transform can be explained: `S` actually starts with `β1...βn`, so just use its starting points to represent it; and `S` can become `Sα1...α1...α1` for recursion, so `αn` is a repeated, so this can be represented by `S'->anS'`.

### 2. Non-direct left-recursion

TODO

## Construction of parse table

### 1. Find out FIRST set of every production of S

### 2. Find out FOLLOW set of every production of S

### 3. Construct parse table