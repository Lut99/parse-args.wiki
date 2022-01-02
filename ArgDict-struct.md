A collection of parsed positional arguments and options returned by the [`parse()`](https://github.com/Lut99/parse-args/wiki/ArgParser-struct#parseargs-vecstring---argdict) function from the [ArgParser](https://github.com/Lut99/parse-args/wiki/ArgParser-struct). It provides convenient access to the parsed values, and also describes if any warnings or errors occurred.

## Signature
```rust
struct ArgDict
```
The ArgDict struct does not take any general types.

## Methods
### Static methods
The ArgDict struct does not provide any public static methods.

### Non-static methods
- #### `has_errors() -> bool`

  Returns whether or not any errors occurred during parsing. Strongly recommended to always check after parsing, and not continue your application if any errors did occur.

- #### `get_errors() -> &Vec<String>`

  Returns the string description of all occurred errors in a Vec. If no errors occurred, will return an empty list.

- #### `print_errors()`

  If called, prints the occurred errors to standard error.

- #### `has_warnings() -> bool`

  Returns whether or not any warnings occurred during parsing. Recommended to always check after parsing, and print them if there are any.

- #### `get_warnings() -> &Vec<String>`

  Returns the string description of all occurred warnings in a Vec. If no warnings occurred, will return an empty list.

- #### `print_warnings()`

  If called, prints the occurred warnings to standard error.

- #### `has_help() -> bool`

  Returns whether or not the user gave the `--help`-option. This will only return `true` if you also called [`add_help()`](https://github.com/Lut99/parse-args/wiki/ArgParser-struct#add_help) on the parent `ArgParser` before parsing.

- #### `has_pos(uid: &str) -> bool`

  Returns whether or not the user gave a value for the positional with the given `uid`.

- #### `has_opt(uid: &str) -> bool`

  Returns whether or not the user gave the option with the given `uid`. For options, this doesn't necessarily mean there is a value; just that the user gave the shortname or longname (useful for flags).

- #### `get_pos(uid: &str) -> std::option::Option<&str>`

  Returns the given value for the positional with the given `uid`. If the positional isn't given (i.e., [`has_pos()`](#has_posuid-str---bool) with the same identifier returns false), returns `None` instead.

- #### `get_opt(uid: &str) -> std::option::Option<&Vec<String>>`

  Returns the given value(s) for the option with the given `uid`. If the option isn't given at all (i.e., [`has_pos()`](#has_posuid-str---bool) with the same identifier returns false), returns `None` instead. Otherwise, returns the values in the list, where its length is guaranteed to not be lower than that option's `min_n_values` and not higher than that option's `max_n_values` (otherwise, parse errors are thrown before that).