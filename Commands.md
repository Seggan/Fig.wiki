char (arity) - desc

whitespace - nop
newline - Closes all functions and begins a new top level function. Return value can be accessed with Q
! - Take contextual input
#! - Take the program's input, irrespective of context
m! (1) - (num) factorial!
" - String literal
\# - Misc digraph char
$ (1) - (any) reverse
% (2) - (num, num) mod, (str, any) replace % in a with b
& (2) - (num, num) bitwise AND
m& (2) - (num, num) logical AND
' - Function ref
( - Loop forever
) - Close variadic operator
* (2) - (num, num) multiply, (any, num) repeat a b times, (num, any) repeat b a times
+ (2) - (num, num) add, (any, any) str(a) + str(b)
, (1) - (any) print with newline, returning the input
- (2) - (num, num) subtract, (str, str) a.replace(b, "")
. - Decimal literal
/ (2) - (num, num) divide, (any, any) split a on b
0 1 2 3 4 5 6 7 8 9 - number literals
: (1) - (any) return a list [a, a]
; (1) - (any) print without newline, returning the input
< = > (2) - comparison operators
#< #> (2) - less than or equal to, greater than or equal to
? (3) - (any, any, any) if a truthy, return b, else return c
#? (2) - (any, any) if a truthy, return b, else return a
@ - Opens a compressed string (closed by quotes)
#@ (1) - (str) compresses the input string
A (1) - (lst) all truthy? (num) absolute value, (str) to uppercase
B (2) - (any, num) a from base b, (any, str) a from base len(b) using chars in b
C (1) - (num) codepoint to char, (str) char(s) to codepoint(s)
D - Define variable
E (1) - (num) is even? (lst) pair each item with its index
F (2) - (any, fun) filter a by b, (any, any) filter out a from b
G (2) - (any/fun, fun/any) generate inf. list using initial terms a/b (wrapped in a list if not a list) and generator b/a, (any, any) max(a,b)
H (1) - (num) a / 2, (str) split a in half
I (1) - (any, any) is b in a?
J (2) - (lst, any) a.add(b), (lst, lst) a.addAll(b), (any, any) str(a) + str(b)
K (1) - (any) sort increasing
L (1) - (any) length of a
M (2) - (any, fun) map a using b, (fun, fun) map the outputs of b by a. basically returns a new function f(x) = a(b(x))
N (1) - (num) negate, (str) swap case
O (1) - (num) is a odd? 
P (3) - (any, lst, fun) apply c to the elements at indexes b in a, (any, num, fun) apply c to element b in a, (str, str, str) transliterate c using a -> b
Q (0) - Last value returned
R (2) - (any, fun) reduce a by b, (num, num) range [a, b)
S (1) - (lst) sum by the + operator, (num) digit sum, (str) sum of charcodes
T (1) - (lst) truthy indexes of a, (num) nth input
U (1) - (any) unpacks the argument without unwrapping it, equivalent to urW
V (1) - (any) set register to a, return input
W (1) - (any) wrap a in a singleton list
X (0) - Self function reference
Y (2) - (any, any) interleave
Z (2) - (any, any) zip
[ (1) - (num) decrement
\ - Single char literal
] (1) - (num) increment
^ (2) - (any, fun) sort a by b, (num, num) a to the power of b
_ (1) - (num) floor of input, (str) string to number
` (variadic) - List from arguments
a (1) - (lst) any truthy? (str) to lowercase, (num) range [1, a]
b (2) - (any, num) a to base b, (any, str) a to base len(b) using chars in b
c - Constant digraph char
d (0) - second input
e (1) - (num) 10**a, (lst) product
f (1) - (lst) flatten, (num) digits, (str) chars
g (2) - (any, fun) generate a finite list using intital terms a until b returns falsey, (any, any) min(a,b)
h (1) - (num) a * 2, (str) a + a
i (2) - (any, num) a[b], (any, fun) is a invariant when b is applied on it?
j - TBD
k (1) - (lst) prefixes, (num) factors
l (2) - (any, any) find b in a
#l (1) - (any) is list?
m - Math digraph char
n (0) - Special variable that increments every time it is accessed
#n (1) - (any) is number?
o (2) - (any, any) remove all b from a, (str, str) overwrite b with a (- exists for performing the former operation on strings)
p (1) - (any) discard the first element
mp (1) - (num) is prime? (lst) all combinations of
q (1) - (any) discard the last element
r (1) - (num) range [0, a), (lst) cycle i.e. repeat forever
#r (1) - (num) range [0, a]
s (2) - (any, num) discard the first b elements from a, (any, fun) apply b to the first b.arity elements of a, (str, str) equals ignore case
#s (1) - (any) is string?
t (2) - (any, num) take b elements from a, (any, fun) take from a while b(item) is truthy
u (1) - (any) unpacks its argument into the arguments of the function taking it, analagous to the spread operator in Python and Kotlin
v (0) - Get register
w (2) - (any, any) return list [a, b] (dyadic ':')
x (2) - (any, fun) call b with a
y (1) - (any) uninterleave (returns [a, b])
z (3) - (any, any, fun) map c over a, b, using vectorisation behavior
{ (1) - (any) first item/char/digit
| (2) - (num, num) bitwise OR
m| (2) - (num, num) logical OR
} (1) - (any) last item/char/digit
~ (1) - (any) bitwise NOT
m~ (1) - (num) logical NOT

cH - Hello, World!
cA - ABCDEFGHIJKLMNOPQRSTUVWXYZ
ca - abcdefghijklmnopqrstuvwxyz
cB - ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz
cC - BCDFGHJKLMNPQRSTVWXZ
cc - bcdfghjklmnpqrstvwxz
cb - BCDFGHJKLMNPQRSTVWXZbcdfghjklmnpqrstvwxz
cV - AEIOU
cv - aeiou
cO - AEIOUaeiou
cY - AEIOUY
cy - aeiouy
co - AEIOUYaeiouy
cD - 0123456789
cN - ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789
cz - reversed alphabet
cZ - reversed upperphabet

cP - Pi
cE - Euler's number
cG - Phi

mC - Counting numbers
mW - Whole numbers
mP - Prime numbers
mF - Fibonacci numbers

#### Example Programs ####
Fibonacci (no builtin) - Gr2'+
Iccanobif - Gr2'$+
Primes (no builtin) - FmC'mp
Cat - !
Factorial (no builtin) - Ra!'*
Hyperfactorial - Ra!'*^U
Sort input ascending (no builtin) - ^'G
Scream very loudly - (;\A
Laugh a lot - ;\L(;"ol
Count non-alphas - LFcB
Collatz - Lg!'?O!
Traverse linked list - G0'i#!
Abundant numbers: >Sk
All integers: ,n(,N,n
Backronymiser: z'