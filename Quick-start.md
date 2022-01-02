This page contains a short guide on how to quickly start using the Parse Args library for most use cases.

For a complete overview of what you can do, check the [overview](https://github.com/Lut99/parse-args/wiki/Overview) page.

## Defining positionals and options
To parse arguments, start by creating an ArgParser instance:
```rust
let parser = ArgParser::new();
```
This instance is used to define the positionals and options that should be parsed. It can be thought of as a particular set of arguments which we want to parse from the CLI.

To add positionals or options to the parser, use [`add_pos()`]() or ['add_opt()']() respectively. They both require a number of arguments, shown below:
> `add_pos(uid: &str, name: &str, description: &str)`  
> - `uid`: A unique identifier that can be used to reference this positional later down the line.
> - `name`: The 'name' of the positional, as shown to the user in the help string.
> - `description`: A description of the positional and what it does for the help string.

> `add_opt(uid: &str, shortname: &str, longname: &str, min_n_values: usize, max_n_values: usize, param_description: &str, description: &st)`
> - `uid`: A unique identifier that can be used to reference this positional later down the line.
> - `shortname`: An optional one-character name so the option is useable with a single dash. If not used, pass an empty string.
> - `longname`: The name of the option as visible to the user. They use it with double dash + the long name.
> - `min_n_values`: The minimum number of values the option accepts. Use '0' to also accept no values.
> - `max_n_values`: The maximum number of values the option accepts. Use '0' to accept no values.
> - `param_description`: The string that describes the values of the option.
> - `description`: A description of the positional and what it does for the help string.

In our example, adding a positional for the user's name and an option for the age would look like:
```rust
// Add the name positional
parser.add_pos("user_name", "name", "Your own name.");

// Add the age option
parser.add_opt("user_age", "a", "age", 1, 1, "<number>", "The number of years since you've been born.");
```
You can add as many positionals and options as you like. Note that the order of positionals is the order in which you define them.

Additionally, for quick usage, it would be good to enable the double-dash argument and the help argument:
```rust
// Allows the user to specify '--', after which everything will be seen as a positional
parser.add_double_dash();

// Automatically adds the '--help' option, and treats it as special
parser.add_help();
```
The [`add_double_dash()`]() means the user can specify a double dash only (`--`), after which the parser will ignore any options and parse them as positionals or values instead. This is very useful for giving negative values.  
The [`add_help()`]() automatically adds a `--help` option with the default help values (see [here]()). Additionally, specifying it through this function and not manually means that the parser will automatically show the help string when the user specifies it.

After you've defined all the positionals and options you want, you can starts to parse the arguments.

## Parsing the command line arguments
The next step is parsing the command-line arguments. You can get them with ```std::env::args().collect::<Vec<String>>()```, or call the [`get_args_from_env()`]() macro defined in the Parse Args library:
```rust
let args = get_args_from_env!();
```
With the arguments in scope, call the [`parse()`]() function to convert the strings into the structure defined in the ArgParser instance:
```rust
let dict = parser.parse(args);
```
The `parse()`-fuction returns an [ArgDict](), which is a convenient interface to the resulting values.

Before you use the values, you have to make sure that no errors occurred during parsing:
```rust
if dict.has_errors() {
    dict.print_errors();
    // Quit the program in some way
}
```
If they have occurred, then the dict will contain no parsed positionals or options. Thus, we strongly recommend you application after printing the parse errors to make sure you program behaves as the user expects.  
Note that the same can be done with parse _warnings_, which can be checked and printed with [`has_warnings()`]() and [`print_warnings()`]() respectively. However, the dictionary will not be cleared if they occur, so you can resume your program safely.

One more check has to be done before we can retrieve the values:
```rust
if dict.has_help() {
    // Quit the program in some way
}
```
If the [`has_help()`]()-function returns true, that means that you called `use_help()` on the parser and that the user gave us `-h` or `--help`. In that case, the parser has already printed the help string, and the user expects the program to quit; which is what you have to do manually.

## Retrieving values
With the arguments parsed, it is now time to reap the fruits. 