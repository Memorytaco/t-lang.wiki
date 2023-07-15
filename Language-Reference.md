# EBNF rule

Some notes:
1. we use `:=` to denote a definition of a syntax item.
2. we use `{ ... }` to mean there are 0 or more items.
3. we use `[ ... ]` to mean there are 0 or 1 item.
4. we use `( ... )` to group things together.
5. we use `" ... "` to mean literal.
6. we use `` ` `` as another way to write literal.
7. we use `|` to denote an alternation.
8. we use ` ` (space) to denote a concatenation.
9. we use `*` postfix operator to denote 0 or more items.
10. we use `+` postfix operator to denote 1 or more items.
11. we use `?` postfix operator to denote 0 or 1 item.
12. we use normal identifier to denote a definition of syntax.
13. we use `< ... >` to mean a special groups of syntax item. It is usually clear by context.
14. we use `a ... b` to mean a sequence. e.g. `"1" ... "5"` to mean `("1"|"2"|"3"|"4"|"5")`.
15. we use `//` to mean a comment.

**NOTE NOTE**: Except note 12, `...` in notes means meta syntax item. e.g. from `[ ... ]` and `|`, we
can have `["a"|"b"]` to mean optional literal `a` or `b` in language syntax.

**NOTE NOTE**: Operators `*`, `+` and `?` are all unary operator and attached to its preceding item.

# Syntax

```text
// common identifier
name := ("_"|ascii_alphabet) {"_"|ascii_alphabet|digit}

literal := string | number | record

string := `"` <unicode>* `"`

number := integer | floating
integer := digit+
floating := integer ["." integer]

record := "{" record_field {"," record_field} "}"
record_field := name "=" expression

selector := "." name

expression := name | literal

// common syntax item
ascii_alphabet := ("a" ... "z")
                | ("A" ... "Z")
digit := "0" ... "9"
```

`<unicode>` is unicode sequence. e.g. "中文" or emoji "😊" or latin "Ʀ"

# Intuition

## Expr

- name: `name1`, `_name2`, `name_1_name3`, `___name4`
- literal: `"this is a string"`, `32`, `23.2`
