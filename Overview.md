This page contains an overview of what specifically the Parse Args library provides.

## Modules
The Parse Args library does not provide any nested modules.

## Structs
### [`ArgParser`](https://github.com/Lut99/parse-args/wiki/ArgParser-struct)
The main parser struct, which is a collection of arguments (positional arguments and options) to parse. Is in charge of converting the command line arguments to the given positionals and options, which are returned in terms of a [`ArgDict`](#ArgDict) struct.

See its [page](https://github.com/Lut99/parse-args/wiki/ArgParser-struct) for more information.

### [`ArgDict`](https://github.com/Lut99/parse-args/wiki/ArgDict-struct)
A struct that manages access to any parsed positional arguments and options, and can also be used to check for parse warnings and errors. Can only be acquired by being returned by the [`ArgParser`](#ArgParser) struct.

See its [page](https://github.com/Lut99/parse-args/wiki/ArgDict-struct) for more information.

## Macros
### `get_args_from_env!()`
Small macros that is shorthand for retrieving the environment arguments as a `Vec<String>`. Its result can directly be inputted in the [`parse()`](https://github.com/Lut99/parse-args/wiki/ArgParser-struct#parseargs-vecstring---argdict)-function of the [`ArgParser`](#ArgParser)

## Functions
There are no separate functions provided by the Parse Args library.

## Constants
### `HELP_UID: &str`
The UID which is used for the special 'help'-option. This is the value which you cannot use as UID for your own options if you intend to call [`add_help`](https://github.com/Lut99/parse-args/wiki/ArgParser-struct#add_help).  
Its value is `"help"`.

### `HELP_SHORTNAME: &str`
The shortname used for the special 'help'-option. You cannot use this shortname for your own options if you intend to call [`add_help`](https://github.com/Lut99/parse-args/wiki/ArgParser-struct#add_help).    
Its value is `"h"`.

### `HELP_LONGNAME: &str`
The longname used for the special 'help'-option. You cannot use this longname for your own options if you intend to call [`add_help`](https://github.com/Lut99/parse-args/wiki/ArgParser-struct#add_help).    
Its value is `"help"`.

### `HELP_DESCRIPTION: &str`
The description for the special `help`-option. Useful if you want to define a custom help-option, but are not interested in thinking up your own description.  
Its value is `"Shows this list of arguments, then quits."`.