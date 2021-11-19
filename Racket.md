# Syntax & Semantics

The syntax of a Racket program is defined by a read pass that processes a character stream into a syntax object, and an expand pass that processes a syntax object to produce one that is fully parsed.

### Syntax Objects

A syntax object combines a simpler Racket value, such as a symbol or pair, with lexical information, source-location information, syntax properties, and tamper status. The lexical information of a syntax object comprises a set of scope sets, one for each phase level. In particular, an identifier is represented as a syntax object containing a symbol, and its lexical information can be combined with the global table of bindings to determine its binding (if any) at each phase level.

For example, a car identifier might have lexical information that designates it as the car from the racket/base language (i.e., the built-in car). Similarly, a lambda identifier’s lexical information may indicate that it represents a procedure form. Some other identifier’s lexical information may indicate that it references a top-level variable.

When a syntax object represents a more complex expression than an identifier or simple constant, its internal components can be extracted. Even for extracted identifiers, detailed information about binding is available mostly indirectly; two identifiers can be compared to determine whether they refer to the same binding, or whether the identifiers have the same scope set so that each identifier would bind the other if one were in a binding position and the other in an expression position 
The lexical information in a syntax object is independent of the rest of the syntax object, and it can be copied to a new syntax object in combination with an arbitrary other Racket value. Thus, identifier-binding information in a syntax object is predicated on the symbolic name of the identifier as well as the identifier’s lexical information; the same question with the same lexical information but different base value can produce a different answer.

### Commenting

1) We comment by using semicolons (;) 

2) We can comment entire blocks of code by using **#|** and **|#** at the start and end of the code block, respectively.

3) S-expression (#;) comments discard the following expression, they can be useful to comment expressions when debugging

### Equality

`> (equal? 'yes 'no)`
false

`> (equal? (* 6 7) 42)`
true

`> (equal? 1 #t)`
false

`> (equal? 1 1.0)`
true


### Booleans

`> (boolean? #f)`
`#t`
`> (boolean? #t)`
`#t`
`> (boolean? 'true)`
`#f`

`> (not #f)`
`#t`
`> (not #t)`
`#f`

Numbers

`> (number? 1)`
`#t`
`> (number? 2+3i)`
`#t`
`> (number? "hello")`
`#f`
`> (number? +nan.0)`
`#t`

`> (real? 1)`
`#t`
`> (real? 2+3i)`
`#f`
`> (integer? 1)`
`#t`
`> (integer? 2.3)`
`#f`

`> (positive? -10)`
`#f`
`> (positive? 0.0)`
`#f`
`> (negative? -10)`

Strings

A string is a fixed-length array of characters. Two strings are equal? when they have the same length and contain the same sequence of characters.

`> (string? "Apple")`
`#t`
`> (string? 'apple)`
`#f`

`> (string-length "Apple")`
`5`
`> (string-ref "Apple" 0)`
`#\A`
`> (string-upcase "abc!")`
`"ABC!"`

# Supported Paradigms

Racket supports both OOP and functional programming. For this assignment, we focused on the language's functional side, which took me a minute to get used to, as I had never coded using that paradigm before. I think I still prefer OOP over functional programming, mainly because the object metaphor is so drilled into my head that I find it hard to switch modes now. 

# Data Structures and Libraries

Racket’s data struc­tures include Pairs, Lists, Hash tables, Vectors, and Struc­ture Types. These are avail­able in mutable (meaning, internal values can be changed) and immutable vari­ants. 

### Pairs 

A pair holds two values, it is made with cons and the values can be accessed with car and cdr. 

### Lists
A list can hold any number of values, they are made from a sequence of linked pairs and they are optimized for sequential access. You can iterate and recurse through them. 

### Vectors
A vector is an array of values, with location indexes. They are optimized for random access. Their length is always fixed. 
Vector and lists can be converted to each other using vector->list & list->vector.

### Hash Tables 
A hash table is a mapping of keys to values. The values can be any data type and they can be retrieved with hash-ref. 
Hash tables can be both mutable and immutable. To create an immutable table, we use hash, and to create a mutable one we use make-hash.

By default, a hash table uses equal? to compare keys. Hash tables that use the faster equality func­tions (eq? and eqv?) are also avail­able. If your keys are only symbols, you can use hasheq or make-hasheq; if your keys are only symbols or numbers, you can use hasheqv or make-hasheqv.

### Note
For the third part of this assignment, we had to parse lists of XML values into numbers and do some calculations with them. To do this we had to research how to recurse through them, which was a bit confusing since I'm used to just iterating through list-like structures and leaving recursion for really niche problems. 

# Under-the-hood

### Defining the language

We define the language we are using by using:
`#lang racket;`

Every Racket source file begins with a #lang line, it spec­i­fies what language should be used to inter­pret the source code in the file.
There can be only one #lang line per source file and it always is the first line of code.

Under the hood, the #lang line works by discov­ering the reader for the language, which is a Racket func­tion. Racket passes all the source code after the #lang line to the reader func­tion, which returns code describing a module. Racket then replaces the source code with this new module code, and eval­u­a­tion continues from there.

# Sources
https://download.racket-lang.org/releases/8.2/doc/reference/syntax-model.html
https://beautifulracket.com/explainer/data-structures.html