# BASH

## Keyboard Shortcuts

- **CTRL-a** Goes to the beginning of the line
- **CTRL-e** Goes to the end of the line
- **CTRL-w** Deletes the word before the cursor
- **CTRL-u** Deletes from beginning of line to cursor position
- **CTRL-k** Deletes all text from the cursor to the end of line

## Strings

- to extract all characters in a string after a dot (.): `${string#*.}`
- get the length of a string: `${#string}`
- to replace characters (example a space ' ' with the url encoded version '%20') in the *TEST* variable: `"${TEST// /%20}"`. More complete example: `export TEST="a b c"; echo "${TEST// /%20}"`
- change the case of the string stored in the variable to lowercase: `echo ${string,,}`

## Debugging

- turn on shell debugging: `set -x`
- turn off shell debugging: `set +x`

## Change case

- converts text from cursor to the end of the word to uppercase: `Esc + u`
- converts text from cursor to the end of the word to lowercase: `Esc + l`
- converts letter under the cursor to uppercase, rest of the word to lowercase: `Esc + c`

## Variable substitution within quotes

```bash
foo=bar
echo $foo
# bar
echo "$foo"
# bar
# single quotes cause variables to not be expanded
echo '$foo'
# $foo
# single quotes within double quotes will not cancel expansion and will be part of the output
echo "'$foo'"
# 'bar'
# doubled single quotes act as double quotes making variables expand
echo ''$foo''
# bar
```

## Additional References:

- https://github.com/onceupon/Bash-Oneliner

