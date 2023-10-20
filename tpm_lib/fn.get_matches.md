get\_matches in tpm\_lib - Rust\<link rel="stylesheet" href="../static.files/noscript-5d8b3c7633ad77ba.css"\>☰[![logo](../static.files/rust-logo-151179464ae7ed46.svg)](../tpm_lib/index.html)[![logo](../static.files/rust-logo-151179464ae7ed46.svg)](../tpm_lib/index.html)

[In tpm\_lib](index.html)
----------

[?](../help.html)

[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)

Function [tpm\_lib](index.html)::[get\_matches](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](../src/tpm_lib/lib.rs.html#118-234) · [−]

```
pub fn get_matches<I, T>(args: I) -> ArgMatcheswhere
    I: IntoIterator<Item = T>,
    T: Into<OsString> + Clone,
```

<details class="toggle top-doc" open=""><summary class="hideme">Expand description</summary>

Parses command line arguments and returns a struct containing the parsed values.

[Arguments](#arguments)
----------

* `args` - Any value that can be converted into an iterator that yields
  values that can be converted to `OsString`.
  Usually this is `std::env::args()`.

[Examples](#examples)
----------

```
use clap::ArgMatches;
use tpm_lib::get_matches;

let args = vec!["tpm", "add", "foo", "bar"];
let matches = get_matches(args);

assert_eq!(matches.subcommand_name(), Some("add"));
let add_matches = matches.subcommand_matches("add").unwrap();
assert_eq!(add_matches.value_of("project_name"), Some("foo"));
assert_eq!(add_matches.value_of("project_path"), Some("bar"));
assert_eq!(add_matches.value_of("name"), None);
```

</details>