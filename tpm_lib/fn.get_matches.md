I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = T\>, T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\> + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),<details class="toggle top-doc" open=""><summary class="hideme">Expand description</summary>

Parses command line arguments and returns a struct containing the parsed values.

[Arguments](#arguments)
----------

* `args` - Any value that can be converted into an iterator that yieldsvalues that can be converted to `OsString`.Usually this is `std::env::args()`.

[Examples](#examples)
----------

```
use clap::ArgMatches;use tpm_lib::get_matches;let args = vec!["tpm", "add", "foo", "bar"];let matches = get_matches(args);assert_eq!(matches.subcommand_name(), Some("add"));let add_matches = matches.subcommand_matches("add").unwrap();assert_eq!(add_matches.value_of("project_name"), Some("foo"));assert_eq!(add_matches.value_of("project_path"), Some("bar"));assert_eq!(add_matches.value_of("name"), None);
```

</details>