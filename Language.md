Glitch syntax is arithmetic expressions, most likely you still remember it from
the math class.

Arithmetics: `+` `-` `*` `/` `%` (modulo) `**` (power)

Bitwise: `&` `|` `^` (xor or bitwise not) `<<` `>>`

Compare: `==` `!=` `<` `<=` `>` `>=` (return 1 or 0)

Grouping: `(` `)` `,` (separates expressions or function arguments)

Conditional: `&&` `||` (short-circuit operators)

Assignment: `=` (left side must be a variable)

Numbers in Glitch use dot as a radix (not comma). All numbers are floating-point, single precision.

To convert floating-point number to a integer use bitwise operators, for example:

```
x = 3.14
y = x|0
# now y == 3
```

Comma is used to separate multiple parts of a formula, or to separate function arguments:

```
freq = 440, pwm = 0.2, sqr(freq, pwm)
```

Comma is optional at the end of line:

```
freq = 440
pwm = 0.2
sqr(freq, pwm)
```

Some functions return NaN (not-a-number) value. Use short-circuit operators to check of NaN or to elimitate NaN:

```
# Assign NaN to x
x = seq()
# If x is not NaN then assign "5" to y, otherwise assign NaN to y
y = x && 5
# If x is NaN then assign zero to z, otherwise assign x to z
z = x || 0
```

Assignment returns the assigned value so it can be propagated:

```
# Both x and y are set to "5"
x = y = 5
```

If multiple expressions are put in the parenthesis - the result of the last one becomes the result of the group.

```
# x becomes 42
x = (a=6, b=7, a*b)
```