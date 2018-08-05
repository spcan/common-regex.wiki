# Numerical regex module

All regex in here belong to the `numbers` module

## `numbers::ALL`

This regex captures signed and unsigned integers and floats.
* ### Integers
It matches integers like `0`, `-1000`, `+1000`.

When using capturing regex, it captures the whole integer, as well as the sign and integer in separate captures e.g. `+1000` would yield the captures `+1000`, `+` and `1000`
* ### Floats
It matches floats with comma or dot like `1000.`, `.1000`, `0.0`, `1000,`, `,1000`, `0,0`.

When using capturing regex, captures the whole number, the sign (if there is one), and the natural and decimal parts e.g. `+1000.0001` would yield `+1000.0001`, `+`, `1000` and `0001`.

## `numbers::ALL_WITH_SEPARATORS`

Matches the same as `numbers::ALL` but admits the separator `_`.
* ### Integers
It matches strings such as `9_000`, `900_00` and `900_`.

* ### Floats
It matches strings such as `900_000.`, `900_000.900_000`, `900_.900_`, and `_._` (hey you can use it to match morse code :P) 