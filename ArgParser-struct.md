The entry struct to the library. It can be thought of as a collection of arguments (positional arguments and options) that is used to parse the command line arguments into those arguments.

## Signature
```rust
struct ArgParser
```
The ArgParser struct does not take any general types.

## Methods
### Static methods
- #### `new() -> ArgParser`

  The `new()` method is the constructor for the ArgParser struct, initializing it to an empty collection of arguments.

### Non-static methods
- #### `add_pos(uid: &str, name: &str, description: &str)`

  Adds a new Positional argument to a parser. It will be identifiable with the given `uid`, which must be unique across all previously specified positionals (but not options).  
Additionally, some command-line side `name` must be given that helps the user identify what this positional does. For example, when requiring a name, one could use `"name"`.  
Finally, the `description` is used when generating help strings for this collection (see [`get_pos_help()`]() or [`get_help()`]()).

  If adding the positional fails (which could be due to a duplicate `uid`), it will simply `panic!`.

- #### `add_opt(uid: &str, shortname: &str, longname: &str, min_n_values: usize, max_n_values: usize, param_description: &str, description: &str)`

  Adds a new Option to the parser. It will be identifiable with the given `uid`, which must be unique across all previously specified options (but not positionals).  
Each Option also requires a unique `longname`, which the user can give preceded by a double dash (`--`) to reference the option; for example, an Option with the longname `name` would be accessible using `--name`.  
Similarly, each Option can also get a unique `shortname`, which allows the user to reference it with a single dash (`-`) and a single character. The shortname must thus be a single character as well. For example, an option with the shortname `"a"` would be accessible using `-a`. Note, however, that shortnames are optional; to not use it, simply pass an empty string (`""`).  
An Option can also take some variable number of values. The lower bound is given by `min_n_values`, and the upper bound by `max_n_values`. Both are inclusive, allowing you to give only one possible number of values by setting them equal to each other.  
The `param_description` argument defines a short string that describes the option's values, that is used when generating help strings (see [`get_opt_help()`]() or [`get_help()`]()). By convention, it would be clear to describe it in terms of short names for each value; for example, a date with three values could take the param description `"<year> <month> <day>"`.  
Finally, the `description` is used when generating help strings for this collection (see [`get_opt_help()`]() or [`get_help()`]()).

  If adding the option fails (which could be due to a duplicate `uid`, for example), it will simply `panic!`.

- #### `add_double_dash()`

  When called, tells the parser that the user can use just a double dash (`"--"`) to indicate that it shouldn't parse anymore options, but only positionals or values from that point on. Without calling `add_double_dash()`, this behaviour is disabled, and the double dash is interpreted as an option with the shortname `-`.

- #### `add_help()`

  When called, tells the parser to add a special "help"-option that the user can call to see the possible command line arguments. The option will have the default uid, shortname, longname and description as given by the respective [constants](https://github.com/Lut99/parse-args/wiki/Overview#Constants).  
Mostly, this function is here to provide convenience; nearly the same behaviour can be replicated using [`add_opt()`](#add_optuid-str-shortname-str-longname-str-min_n_values-usize-max_n_values-usize-param_description-str-description-str) with the same arguments and printing the result of [`get_help()`]() when it is given. However, one important difference is that this way lets the parser ignore any errors that have occurred when `--help` is given, and instead immediately prints the help string. This provides a more smooth user experience when they don't understand how to use the arguments, and is recommended when you don't need to deviate from the standard help string and option.

- #### `get_index(uid: &str) -> usize`

  Returns the index of the positional with the given `uid`. Note that this function `panic!`s if it doesn't exist, so be sure to only correct and added identifiers.

- #### `get_name(uid: &str) -> &str`

  Returns the name of the positional with the given `uid`. Note that this function `panic!`s if it doesn't exist, so be sure to only correct and added identifiers.

- #### `get_shortname(uid: &str) -> &str`

  Returns the shortname of the option with the given `uid`. Note that this function `panic!`s if it doesn't exist, so be sure to only correct and added identifiers.

- #### `get_longname(uid: &str) -> &str`

  Returns the longname of the option with the given `uid`. Note that this function `panic!`s if it doesn't exist, so be sure to only correct and added identifiers.

- #### `get_usage(exec_name: &str) -> String`

  Returns a usage string that is automatically generated based on the given executable name (usually the first argument passed to your application) and the already added positionals to the ArgParser. For example, for an application that is called using `./example` and that has two positionals with names `pos1` and `pos2`, the function would return the usage string:
  ```
  "Usage: ./example <pos1> <pos2>"
  ```

- #### `get_help(exec_name: &str, indent_width: usize, line_width: usize) -> String`

  Returns a help string that is automatically generated based on the given executable name (usually the first argument passed to your application) and any already added positionals or options.  
The string is generated as a list of positionals and options. Each positional is shown with its name and the given description string. For options, the name is replaced with its shortname (if present) and its longname, and also shows the additional param_description if it has any parameters.  
The `indent_width` is the number of spaces that is used to indent each description string, and `line_width` is the number on characters on which the description strings will be linewrapped. Since it is automatically linewrapped, the resulting string can immediately be printed to stdout without any extra newlines or spaces.

- #### `parse(args: &Vec<String>) -> ArgDict`

  Tries to parse the given list of command line arguments as the defined positionals and options, and returns an ArgDict describing its results and how it went.  
The arguments are simply the list of arguments returned by the environment (see [`get_args_from_env!()`](https://github.com/Lut99/parse-args/wiki/Overview#get_args_from_env)). The parser expects the first argument to be the executable name, and will thus ignore it. It will only be used if the help string is printed.  
In case the parser fails due to erronous input from the user, it populates the ArgDict with only occurred warnings and errors, and **no** parsed positionals or options whatsoever. The only exception to this is if [`add_help()`](#add_help) is called; in that case, no warnings or errors are returned but only the help-option. This way, the user needn't worry about other errors in the input if they just want help.  
Note that the `parse()`-function does not alter the ArgParser in any way, and is thus safe to be called in parallel. Additionally, it can also safely be called multiple times without having to redefine the arguments.