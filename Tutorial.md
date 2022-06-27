# Tutorial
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