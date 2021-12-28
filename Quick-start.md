This page contains a short guide on how to quickly start using the Parse Args library for most use cases.

For a complete overview of what you can do, check the [overview](https://github.com/Lut99/parse-args/wiki/Overview) page.

## Defining positionals and options
To parse arguments, start by creating an ArgParser instance:
```rust
let parser = ArgParser::new();
```
This instance is used to define the positionals and options that should be parsed. The instance is then responsible for parsing, allowing a user to define separate rule parsing arguments as separate instances.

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
The next step is parsing the argument the user specified. This can be done easily by giving them as a vector of strings (`Vec<String>`) to the [`parse()`]() function, which then handles the rest.
```
let args = vec!([String::from("./test")])
```