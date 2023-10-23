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

<details open="" class="toggle top-doc"><summary class="hideme">Expand description</summary>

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

</details>[?](../help.html)

[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)[?](../help.html)

[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)[?](../help.html)[?](../help.html)[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />
Function [tpm\_lib](index.html)::[get\_matches](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](../src/tpm_lib/lib.rs.html#118-234) · [−]

```
pub fn get_matches<I, T>(args: I) -> ArgMatcheswhere
    I: IntoIterator<Item = T>,
    T: Into<OsString> + Clone,
```

<details open="" class="toggle top-doc"><summary class="hideme">Expand description</summary>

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
Function [tpm\_lib](index.html)::[get\_matches](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](../src/tpm_lib/lib.rs.html#118-234) · [−]Function [tpm\_lib](index.html)::[get\_matches](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========[tpm\_lib](index.html)[get\_matches](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" /><img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />[source](../src/tpm_lib/lib.rs.html#118-234) · [−][source](../src/tpm_lib/lib.rs.html#118-234)[−]−```
pub fn get_matches<I, T>(args: I) -> ArgMatcheswhere
    I: IntoIterator<Item = T>,
    T: Into<OsString> + Clone,
````pub fn get_matches<I, T>(args: I) -> ArgMatcheswhere I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)<Item = T>, T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)> + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),`where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = T\>, T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\> + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),[IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)[Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)[Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html)<details open="" class="toggle top-doc"><summary class="hideme">Expand description</summary>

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

</details><summary class="hideme">Expand description</summary>Expand descriptionParses command line arguments and returns a struct containing the parsed values.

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
```Parses command line arguments and returns a struct containing the parsed values.[Arguments](#arguments)
----------[Arguments](#arguments)* `args` - Any value that can be converted into an iterator that yields
  values that can be converted to `OsString`.
  Usually this is `std::env::args()`.`args` - Any value that can be converted into an iterator that yields
    values that can be converted to `OsString`.
    Usually this is `std::env::args()`.`args``OsString``std::env::args()`[Examples](#examples)
----------[Examples](#examples)```
use clap::ArgMatches;
use tpm_lib::get_matches;

let args = vec!["tpm", "add", "foo", "bar"];
let matches = get_matches(args);

assert_eq!(matches.subcommand_name(), Some("add"));
let add_matches = matches.subcommand_matches("add").unwrap();
assert_eq!(add_matches.value_of("project_name"), Some("foo"));
assert_eq!(add_matches.value_of("project_path"), Some("bar"));
assert_eq!(add_matches.value_of("name"), None);
``````
use clap::ArgMatches;
use tpm_lib::get_matches;

let args = vec!["tpm", "add", "foo", "bar"];
let matches = get_matches(args);

assert_eq!(matches.subcommand_name(), Some("add"));
let add_matches = matches.subcommand_matches("add").unwrap();
assert_eq!(add_matches.value_of("project_name"), Some("foo"));
assert_eq!(add_matches.value_of("project_path"), Some("bar"));
assert_eq!(add_matches.value_of("name"), None);
````use clap::ArgMatches;use tpm_lib::get_matches; let args = vec!["tpm", "add", "foo", "bar"];let matches = get_matches(args); assert_eq!(matches.subcommand_name(), Some("add"));let add_matches = matches.subcommand_matches("add").unwrap();assert_eq!(add_matches.value_of("project_name"), Some("foo"));assert_eq!(add_matches.value_of("project_path"), Some("bar"));assert_eq!(add_matches.value_of("name"), None);`useuseletvec!"tpm""add""foo""bar"letassert\_eq!Some"add"let"add"assert\_eq!"project\_name"Some"foo"assert\_eq!"project\_path"Some"bar"assert\_eq!"name"None