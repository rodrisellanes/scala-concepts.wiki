Welcome to the scala-concepts wiki!

Programming Languages History (How Scala showed up)
---------------------------------------------------
C++,
Lisp,
Erlang,
Haskell,
Java,
Scala,
Clojure

IMPORTANT CONCEPTS
------------------
* Collections (mutable or immutable)
  |-> by default Scala always picks immutable collections
  |-> all collections classes are found in the package scala.collection

* Future (scala.concurrent) package
  |-> immutable
  |-> flatMap, map, filter, foreach, for... used to compose futures in a non-blocking way
  |-> If the computation of one Future depends on the result of another, you’ll 
      likely want to resort to flatMap to avoid a deeply nested structure of futures.

* Singleton Class
  In Scala a "Singleton Class" is object, just an instance of a class
  To create one >> Object Test { ... }

* Classes -> Properties
  In Scala the variable of an Object/Class are "properties" NOT atributs
  we defined by "var" it means that can change

* Objects everywhere!
  Functions are Objects as well! Function0 to Fuction22
  Careful not function types

* Parser
  Input -> (Translator, Interpreter, Reader, Generator) -> Output
  AST (Abstract Syntax Tree)


