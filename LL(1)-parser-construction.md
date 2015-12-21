## Main flow of creating LL(1) Grammar

* Define a grammar G
* Eliminate left-recursion G
* Find out the FIRST(G) and FOLLOW(G) of G
* Using FIRST and FOLLOW to create a **parse table** of G (parse table is used to predict which production to use)
* Use 1) parse table 2) a stack containing `$` & `S` to create AST.