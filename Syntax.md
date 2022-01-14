# BLACK input syntax

This page describes BLACK's syntax for formulas. The syntax is designed to be
quite straightforward, following common mathematical notation.

## Basic LTL syntax
LTL formulas are built on top of propositional symbols whose names can be any
sequence of lower-case and upper-case characters, numbers and the underscore
character ('`_`'), which are not the names of operators or other reserved
syntax. Propositions can be combined using logical and temporal operators
forming complex formulas.

```
F G (p && !q)
```

Logical connectives and temporal operators are listed in the following table,
ordered by precedence from higher to lower.

| Operator       | Syntax              | Precedence |
|----------------|---------------------|------------|
| Not            | `NOT`, `!`, `~`     | 60         |
| Tomorrow       | `X`                 | 60         |
| Weak tomorrow  | `wX`                | 60         |
| Yesterday      | `Y`                 | 60         |
| Weak yesterday | `Z`                 | 60         |
| Eventually     | `F`                 | 60         |
| Globally       | `G`                 | 60         |
| Once           | `O`                 | 60         |
| Historically   | `H`                 | 60         |
| Until          | `U`                 | 50         |
| Release        | `R`                 | 50         |
| Since          | `S`                 | 50         |
| Triggered      | `T`                 | 50         |
| Implication    | `THEN`, `->`, `=>`  | 40         |
| If and only if | `IFF`, `<->`, `<=>` | 40         |
| Conjunction    | `AND`, `&&`, `&`    | 30         |
| Disjunction    | `OR`, `\|\|`, `\|`  | 20         |
 
The above precedence values means that, for example, `p && q || r` is parsed as
`(p && q) || r` as expected, and `p & q <-> r` is parsed as `p & (q <-> r)`.
Unary operators and connectives have the higher precedence, so `F p && q` is
parsed as `(F p) && q`.

The Boolean constants `True` and `False` are also available.

## Syntax of LTLf Modulo Theory

The syntax of LTLf Modulo Theory is a bit more involved. LTLf<sup>MT</sup>
formulas are built on top of propositions, as above, and *variables*, whose
names follow the same rules as propositions. Syntactically, only the position
where the name is used tells whether the name refers to a proposition or a
variable. For example:

`p & x = 42`

In the above example, `p` is a proposition, and `x` is a variable. 

Terms are expressions denoting values. A variable is a term, a numeric constant
such as `42` or `3.14` is a term, and any combination of terms with unary or
binary operators form a term. Operators are listed in the following table, in
order of precedence from higher to lower.

| Operator    | Syntax | Precedence |
|-------------|--------|------------|
| Negation    | `-`    | 40         |
| Product     | `*`    | 30         |
| Division    | `/`    | 30         |
| Sum         | `+`    | 20         |
| Subtraction | `-`    | 20         |

These precedence values just encodes common mathematical notation, *e.g.* `-3 *
4 + 2` is parsed as `((-3) * 4) + 2`.

Another important way of composing terms is the `next` and `wnext` term
constructors, which allows formulas to refer to the value of a variable at the
next time step. For example, the following formula states that `x` forms an
increasing sequence.

```
G(wnext(x) > x)
```

The difference between `next` and `wnext` is that the former requires the
subsequent state to exist, while the latter does not. For example, while the
above formula is satisfiable by any model where `x` increases at each step, the
following formula is *unsatisfiable*, because `next(x)` requires the next state
to exist at every step and, remember, LTLf<sup>MT</sup> formulas are interpreted
over a finite-trace semantics.

```
G(next(x) > x)
```

In addition to built-in arithmetical operators and next-terms, BLACK supports
*uninterpreted* functions. A function is an identifier (again, same rules as
propositions and variables), which can be applied to a number of terms to form a
more complex term, for example:

```
G(f(x,y) = f(y,x))
```

Here, `f` is an uninterpreted function. The domain and range of the function is
determined by the sort selected with the `--domain` option (see [Usage][usage]).

Terms form formulas by being applied to *predicates*. Built-in arithmetical
comparison predicates are available, as shown below:

| Predicate             | Syntax |
|-----------------------|--------|
| Equal                 | `=`    |
| Not equal             | `!=`   |
| Less than             | `<`    |
| Less than or equal    | `<=`   |
| Greater than          | `>`    |
| Greater than or equal | `>=`   |

As an example:

```
G(x = y -> f(x) = f(y))
```

Similarly to uninterpreted functions, *uninterpreted predicates* are available,
such as in the following example:

```
F(x = y -> p(x,y))
```

First-order quantifiers are supported, currently only by the Z3 backend, in the
form of the `exists` and `forall` keywords. For example, the following formula
states that `x` is always an even number.

```
G(exists y . x = y + y)
```

More than one variable can be quantified in a single occurrence of the keywords,
for example:

```
G(forall x y . x + y = y + x)
```

Note that quantifiers can only be applied to first-order formulas. Temporal
operators cannot be nested inside quantifiers.

[usage]: https://github.com/black-sat/black/wiki/Usage