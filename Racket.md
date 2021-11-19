# Syntax & Semantics

The syntax of a Racket program is defined by a read pass that processes a character stream into a syntax object, and an expand pass that processes a syntax object to produce one that is fully parsed.

The expand pass recursively processes a syntax object to produce a complete parse of the program. Binding information in a syntax object drives the expansion process, and when the expansion process encounters a binding form, it extends syntax objects for sub-expressions with new binding information.

### Syntax Objects

A syntax object combines a simpler Racket value, such as a symbol or pair, with lexical information, source-location information, syntax properties, and tamper status. The lexical information of a syntax object comprises a set of scope sets, one for each phase level. In particular, an identifier is represented as a syntax object containing a symbol, and its lexical information can be combined with the global table of bindings to determine its binding (if any) at each phase level.

For example, a car identifier might have lexical information that designates it as the car from the racket/base language (i.e., the built-in car). Similarly, a lambda identifier’s lexical information may indicate that it represents a procedure form. Some other identifier’s lexical information may indicate that it references a top-level variable.

When a syntax object represents a more complex expression than an identifier or simple constant, its internal components can be extracted. Even for extracted identifiers, detailed information about binding is available mostly indirectly; two identifiers can be compared to determine whether they refer to the same binding (i.e., free-identifier=?), or whether the identifiers have the same scope set so that each identifier would bind the other if one were in a binding position and the other in an expression position (i.e., bound-identifier=?).

For example, when the program written as

(let ([x 5]) (+ x 6))

is represented as a syntax object, then two syntax objects can be extracted for the two xs. Both the free-identifier=? and bound-identifier=? predicates will indicate that the xs are the same. In contrast, the let identifier is not free-identifier=? or bound-identifier=? to either x.

The lexical information in a syntax object is independent of the rest of the syntax object, and it can be copied to a new syntax object in combination with an arbitrary other Racket value. Thus, identifier-binding information in a syntax object is predicated on the symbolic name of the identifier as well as the identifier’s lexical information; the same question with the same lexical information but different base value can produce a different answer.

For example, combining the lexical information from let in the program above to 'x would not produce an identifier that is free-identifier=? to either x, since it does not appear in the scope of the x binding. Combining the lexical context of the 6 with 'x, in contrast, would produce an identifier that is bound-identifier=? to both xs.

The quote-syntax form bridges the evaluation of a program and the representation of a program. Specifically, (quote-syntax datum #:local) produces a syntax object that preserves all of the lexical information that datum had when it was parsed as part of the quote-syntax form. Note that the (quote-syntax datum) form is similar, but it removes certain scopes from the datum’s scope sets; see quote-syntax for more information

### Defining the language

We define the language we are using by using:
`#lang racket;`

### Commenting

1) We comment by using semicolons (;) 

2) We can comment entire blocks of code by using **#|** and **|#** at the start and end of the code block, respectively.

3) S-expression (#;) comments discard the following expression, they can be useful to comment expressions when debugging

# Supported Paradigms

# Data Structures and Libraries

Racket’s data struc­tures have distinct char­ac­ter­is­tics that often recom­mend one over another for a partic­ular job:

Hash tables, vectors, and struc­ture types are avail­able in mutable (meaning, internal values can be changed) and immutable vari­ants. As a rule, unless you need a mutable struc­ture, choose an immutable one, because Racket can better opti­mize immutable struc­tures for speed.

### Pairs

A pair holds two values. A pair is made with cons, and the values can be retrieved with car and cdr. If you’ve got exactly two values, great. If you’ve got more, look else­where.

### Lists

A list holds any number of values. Because lists are made from a sequence of linked pairs, they’re opti­mized for sequen­tial access, and thus are the char­ac­ter­istic data struc­tures used in iter­a­tion and recur­sion. Random access (with list-ref) is feasible with short lists. For long lists, random access can be slow, so a vector is the better option.

### Vectors

A vector is an array of values, indexed by loca­tion and opti­mized for random access. Though vectors come in immutable and mutable vari­ants, the length of a vector is always fixed. 


A basic mutable vector can be made with vector. Values are retrieved with vector-ref, and changed with vector-set!:


Vectors and lists can be mutu­ally converted with vector->list and list->vector.

### Hash tables

A hash table is a mapping of keys to values, which can them­selves be any data type. Hash values can be retrieved with hash-ref:

By default, a hash table uses equal? to compare keys. Hash tables that use the faster equality func­tions (eq? and eqv?) are also avail­able. If your keys are only symbols, you can use hasheq or make-hasheq; if your keys are only symbols or numbers, you can use hasheqv or make-hasheqv.

A vector is faster than a hash table, so if you can use sequen­tial inte­gers for keys, a vector is the better choice.


### Asso­ci­a­tion lists

The humble asso­ci­a­tion list is often over­looked for small jobs. It’s not a distinct data struc­ture, but rather a list where every element is a pair that holds a key and value (aka an asso­ci­a­tion).

As lists, asso­ci­a­tion lists work with the usual list func­tions. They can also be used with assoc (and its vari­ants assv, assq, and assf) to find partic­ular element pairs. They can also be used in a hash-table-ish way with generic dictio­nary func­tions like dict-ref.

# Under-the-hood

# Sources
https://download.racket-lang.org/releases/8.2/doc/reference/syntax-model.html