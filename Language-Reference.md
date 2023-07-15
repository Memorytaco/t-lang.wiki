# EBNF rule

Some notes:
1. we use `:=` to denote a definition of a syntax item.
2. we use `{ ... }` to mean there are 0 or more items.
3. we use `[ ... ]` to mean there are 0 or 1 item.
4. we use `( ... )` to group things together.
5. we use `" ... "` to mean literal.
6. we use `|` to denote an alternation.
7. we use ` ` (space) to denote a concatenation.
8. we use `*` postfix operator to denote 0 or more items.
9. we use `+` postfix operator to denote 1 or more items.
10. we use `?` postfix operator to denote 0 or 1 item.
11. we use normal identifier to denote a definition of syntax.
12. we use `< ... >` to mean a special groups of syntax item. It is usually clear by context.
13. we use `a ... b` to mean a sequence. e.g. `"1" ... "5"` to mean `("1"|"2"|"3"|"4"|"5")`.

**NOTE NOTE**: Except note 12, `...` in notes means meta syntax item. e.g. from `[ ... ]` and `|`, we
can have `["a"|"b"]` to mean optional literal `a` or `b` in language syntax.

**NOTE NOTE**: Operators `*`, `+` and `?` are all unary operator and attached to its preceding item.

# Rule

```text
name := ("_"|ascii_alphabet) {"_"|ascii_alphabet|digit}

ascii_alphabet := ("a" ... "z")
                | ("A" ... "Z")
digit := "0" ... "9"
```
