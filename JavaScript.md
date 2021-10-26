# Syntax & Semantics

## Case sensitivity
JavaScript is case-sensitive. It is common to start the name of a constructor with a capitalized letter, and the name of a function or variable with a lower-case letter.

## Variables
Variables in standard JavaScript have no type attached, so any value can be stored in any variable. Starting with the 6th version of the language, variables could be declared with var for function scoped variables and let or const which are for block-level variables. Before ES6, variables could only be declared with a var statement. Values assigned to variables declared with const cannot be changed, but their properties can. A variable's identifier must start with a letter, underscore, or a dollar sign, while subsequent characters can also be digits (0-9). JavaScript is case sensitive, so the uppercase characters "A" through "Z" are different from the lowercase characters "a" through "z".

### Scoping & Hoisting
Variables declared with var are lexically scoped at a function level, while ones with let or const have a block level scope. Declarations are processed before any code is executed. This is referred to as hoisting, and it is equivalent to variables being forward declared at the top of the function or block.

With var, let, and const statements, only the declaration is hoisted; assignments are not hoisted. Thus a var x = 1 statement in the middle of the function is equivalent to a var x declaration statement at the top of the function, and an x = 1 assignment statement at that point in the middle of the function. This means that values cannot be accessed before they are declared; forward reference is not possible. With var, a variable's value is undefined until it is initialized. Variables declared with let or const cannot be accessed until it is initialized, so referencing the variable will cause an error.

Function declarations, which declare a variable and assign a function to it, are similar to variable statements, but in addition to hoisting the declaration, they also hoist the assignment – as if the entire statement appeared at the top of the containing function – and thus forward reference is also possible: the location of a function statement within an enclosing function is irrelevant. This is different from a function expression being assigned to a variable in a var, let, or const statement.

### Declaration and assignment
Variables declared outside a scope are global. If a variable is declared in a higher scope, it can be accessed by child scopes.

When JavaScript tries to resolve an identifier, it looks in the local scope. If this identifier is not found, it looks in the next outer scope, and so on along the scope chain until it reaches the global scope where global variables reside. If it is still not found, JavaScript will raise a ReferenceError exception.

When assigning an identifier, JavaScript goes through exactly the same process to retrieve this identifier, except that if it is not found in the global scope, it will create the "variable" in the scope where it was created. As a consequence, a variable never declared will be global, if assigned. Declaring a variable (with the keyword var) in the global scope (i.e. outside of any function body (or block in the case of let/const)), assigning a never declared identifier, or adding a property to the global object (usually window) will also create a new global variable.

Note that JavaScript's strict mode forbids the assignment of an undeclared variable, which avoids global namespace pollution.

# Supported Paradigms

Javascript is a multi-paradigm programming language that includes functional, object-oriented, procedural, and prototypal programming.

The most common and practical paradigms in javascript are Functional Programming and Object-Oriented Programming which both when mastered, give developers the ability to write robust code in a way that may seem efficient to a specific program.

## Functional Programming

Functional programming AKA Declarative programming is a programming pattern centered around functions, it involves closures and lambdas to execute some certain task.

### Characteristics
* You declare what you want to happen, not how it’s done.
* There are no loops or conditional statements (for a set-based language, like SQL, where you think of data in columns instead of in rows).
* There are plenty of filters and operations on the data as a whole, but the data is often considered immutable values (not changeable).

### Benefits of Functional Programming

#### It doesn’t have side effects and it’s immutable
One of the killer benefits of using Functional Programming is its ability to not show any side-effects in the code. It reduces the likelihood that the code will introduce some bugs since it’s not going to mutate and the bug is easy to spot since it’s within the scope of the function. Once a variable has a value assigned to it, it is no longer subject to change. 

#### It’s clean, straightforward, succinct
Functional Programming has always been straightforward so it’s easy to spot some inconsistencies and debug some bugs in the function. In fact, constructing functions are cleaner and easier to maintain than constructing a class as in OOP since you need to think in terms of imperative/procedural patterns such as designing class hierarchies, encapsulation, inheritance, methods, polymorphism.
However, being straightforward doesn’t mean it’s easier to adapt. 

## Object-Oriented Programming

Object-oriented programming AKA Imperative programming by the name implies it's a pattern of programming using objects, it consists of classes objects and prototypes.

One way to create an object is by using braces as an expression:

`let day1 = {`
  `squirrel: false,`
  `events: ["work", "touched tree", "pizza", "running"]`
`};`
`console.log(day1.squirrel);`
`// → false`
`console.log(day1.wolf);`
`// → undefined`
`day1.wolf = false;`
`console.log(day1.wolf);`
`// → false`

Inside the braces, there is a list of properties separated by commas. Each property has a name followed by a colon and a value. When an object is written over multiple lines, indenting it like in the example helps with readability. Properties whose names aren’t valid binding names or valid numbers have to be quoted.

`let descriptions = {`
  `work: "Went to work",`
  `"touched tree": "Touched a tree"`
`};`

This means that braces have two meanings in JavaScript. At the start of a statement, they start a block of statements. In any other position, they describe an object. Fortunately, it is rarely useful to start a statement with an object in braces, so the ambiguity between these two is not much of a problem.

### Characteristics

* You specify exactly how to do something, not just the desired outcome.
* Variables, pointers, and stored procedures are commonplace, and data is often considered mutable variables (changeable)
* Inheritance is commonplace and typically used as an example of reusable, clean code that helps future developers

# Data Structures and Libraries

## Arrays
Arrays are the most basic data structure. It is a group of similar types of elements stored together at contiguous memory locations and each cell has a corresponding numeric index used to select its data. Like all scripting languages​​, JavaScript has dynamic arrays i.e their size is not predetermined, nor the type of data.

## Linked Lists
The linked list is a linear data structure in which elements are not in contiguous memory locations. It consists of a group of nodes and each node has its own data and address to the next node. In an array, the elements are indexed and you can instantly get to an element but in a linked list, you have to start with the head and work your way through until you get to the desired element. The advantage of the linked list is that the insertion and deletion in linked lists are easier than with an array, as the elements in an array are stored in a consecutive location. Also, its memory consumption is efficient as the size of the linked list can grow or shrink according to our requirements.

### An advantage of Linked Lists
Nodes can easily be removed or added from a linked list without reorganizing the entire data structure. This is one advantage it has over arrays.

### Disadvantages of Linked Lists
Search operations are slow in linked lists. Unlike arrays, random access of data elements is not allowed. Nodes are accessed sequentially starting from the first node.
It uses more memory than arrays because of the storage of the pointers.

## Stack 
Stack is a linear data structure that follows the LIFO(Last In First Out) or FILO(First In Last Out) principle. It contains only one pointer the top pointer that points to the topmost element of the stack. Whenever we add an element to the stack, it is added at the top of the stack and also whenever we delete an element from the stack it is deleted from the top of the stack.

## Queues 
The queue is a linear data structure that follows the FIFO(First In First Out) principle. It contains two-pointers, 1) front pointer, 2) rear pointer. The front pointer contains the address of the starting element and the rear pointer contains the address of the last element of the queue. The two main methods used for the implementation of the queue are the enqueue and dequeue method. Enqueuing is the process of adding an element in the queue and dequeuing is the process of removing an element from the queue.

## Trees 
The tree is a non-linear hierarchical data structure consisting of nodes connected by edges. Each node contains some data and the link of other nodes that can be called children. The topmost node of the tree is known as a root node. Nodes with linked child nodes are called internal nodes while those without child nodes are external nodes(leaf nodes).

## Graph 
A graph is a common data structure consisting of a finite set of nodes and edges. A graph can be seen more like a network. The interconnected objects are represented by points known as vertices, and the links that connect the vertices are called edges. A vertex is just similar to the linked list nodes and the pair (x,y) is referred to as an edge which means that the x vertex connects to the y vertex. The graphs can be represented using an adjacency matrix or an adjacency list.

## HashTables

Hash Table is a data structure that stores the data in an associative manner using hashing. Hashing is the technique of mapping keys, values into the hash table by using a hash function. Here “key” is a searched string and the “value” is the data paired with that key. By using a good hash function, hashing can work well. In the hash table, the insertion and search operations are very fast irrespective of the size of the data. Hash tables are built using arrays.

# Under-the-hood

The JavaScript engine executes and compiles JavaScript into native machine code. Every major browser has developed its own JS engine: Google's Chrome uses V8, Safari uses JavaScriptCore, and Firefox  uses  SpiderMonkey.

Javascript is single-threaded, which means it can execute one thing at a time.

When you open a browser this single thread is responsible for everything that happens on that webpage. Scrolling, clicking events and listening to other events in DOM. And if that execution is blocked browser will stop doing anything and it will freeze or will just go unresponsive. A simple code to do that is endless while loop or recursion that never exits. Any code after this won’t be executed as the rest of the code will become unreachable as it will never end and the browser will continue to process the eternal while loop.

Thanks to modern browsers, not all open browser tabs rely on a single JavaScript thread. Instead, they use separate JavaScript threads per tab or per domain.

# Sources
https://www.freecodecamp.org/news/implementing-a-linked-list-in-javascript/
https://www.i-programmer.info/programming/javascript/1674-javascript-data-structures-stacks-queues-and-deques.html
https://adrianmejia.com/data-structures-for-beginners-trees-binary-search-tree-tutorial/
https://javascript.plainenglish.io
https://www.javascript.com
https://www.w3schools.com/js/
https://eloquentjavascript.net
https://blog.bitsrc.io/functional-programming-in-javascript-how-and-why-94e7a97343b
