So you want to learn Fig? That's great! This tutorial is still incomplete, as the language itself is incomplete, but it should give you a beginning of a grasp on it.

## Hello, World!
Here is Fig's version of the customary `Hello, World!`:
```
"Hello, World!"
```
This is simple, right? Right. This is the golfiest solution, right? Wrong. There are at least two things you can do to this to make it shorter:
1. Closing quotes are not required if they are at the end of a line. The code now becomes `"Hello, World!`
2. As in many other golfing languages, there is a method of string compression. Unlike normal strings, compressed strings start with an `@` (they still end with a quote).

The final form of the Hello, World! program becomes:
```
@&\wP^S`d
```
where the `@` begins the string, ``&\wP^S`d`` is the compressed form of `Hello, World!`, and the closing quote is omitted. There *is* a third way of making this shorter, but that I will leave until we get to the niladic operator section.

## A Primer on Functional Programming
Fig uses a functional, prefix code paradigm. Prefix is easy to understand: all operators come before their arguments. For example, instead of saying `1 + 1 = 2`, you would say `= 2 + 1 1`. Simple, right? Functional is slightly harder to understand. In this section I will attemp to explain the functional programming paradigm.

The functional programming paradigm is defined by Wikipedia as:
```
Functional programming is a programming paradigm where programs are constructed by applying and composing functions. It is a declarative programming paradigm in which function definitions are trees of expressions that map values to other values, rather than a sequence of imperative statements which update the running state of the program.
```
Basically, instead of writing 
```
a = int(input("Type a number:"))
a = a + 3
print("You number plus three is:", a)
```
you would write
```
print("Your number plus three is:", int(input("Type a number:")) + 3)
```
In the syntax of most functional languages, the above statement would become
```
(print "Your number plus three is:" (+ (int (input "Type a number:")) 3))
```
Note how the names are the functions are moved into the parentheses, and spaces replace commas. Note also how the `+` operator has been demoted (promoted? :P) to a function, like everything else. This is the style used by most derivatives of The One Functional Programming Language That Started It All™, Lisp.

Fig is basically a heavily shortened Lisplike. First, I removed all the spaces I could. This is actually perfectly legal in most Lisplikes. Then I shortened the function names to one character:
```
(p"Your number plus three is:"(+(i(?"Type a number:"))3))
```
This is basically [tinylisp](https://github.com/dloscutoff/tinylisp2). As I did not want to make a language identical to another, I went further. Just how much parenthesization can be removed? As I found out, the following can still be correctly parsed:
```
p"Your number plus three is:"+i?"Type a number:"3
```
*This*, is what the syntax of Fig is all about.