tpm\_lib - Rust\<link rel="stylesheet" href="../static.files/noscript-5d8b3c7633ad77ba.css"\>☰[![logo](../static.files/rust-logo-151179464ae7ed46.svg)](../tpm_lib/index.html)[![logo](../static.files/rust-logo-151179464ae7ed46.svg)](../tpm_lib/index.html)

[Crate tpm\_lib](#)
----------

* Version 0.1.4
* [All Items](all.html)

* [Structs](#structs)
* [Enums](#enums)
* [Constants](#constants)
* [Statics](#statics)
* [Functions](#functions)

[?](../help.html)

[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)

Crate [tpm\_lib](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](../src/tpm_lib/lib.rs.html#1-1128) · [−]

<details class="toggle top-doc" open=""><summary class="hideme">Expand description</summary>

[Travvy’s Project Manager Library (`tpm_lib`)](#travvys-project-manager-library-tpm_lib)
----------

`tpm_lib` serves as the core library for Travvy’s Project Manager (`tpm`),
a command-line utility designed to streamline project management tasks such
as opening, creating, listing, editing, and deleting project entries.

This library provides abstractions and utility functions to facilitate user
interaction and data manipulation.

### [Primary Entities](#primary-entities) ###

* [`Project`](struct.Project.html): Represents a single project with attributes like name and path.
* [`Action`](enum.Action.html): Enumerates the different actions that can be performed on projects.
* [`DynErr`](enum.DynErr.html): Represents dynamic errors that can occur within the application.
* [`Dialogue<'a>`](enum.Dialogue.html): Abstraction for handling interactive dialogues.

### [Features](#features) ###

* **Interactive Mode**: A command-line interface for interactively managing projects.
* **Project Management**: Functions for adding, editing, and deleting project entries.
* **File Operations**: Functions for loading and saving project data from and to disk.

### [Dependencies](#dependencies) ###

* [clap](https://crates.io/crates/clap)- For command-line argument parsing.
* [serde](https://crates.io/crates/serde)
* [serde\_json](https://crates.io/crates/serde_json) - For serialization and deserialization.
* [dialoguer](https://crates.io/crates/dialoguer) - For constructing interactive command-line interfaces.
* [lazy\_static](https://crates.io/crates/lazy_static) - For lazily-evaluated statics.

### [Usage](#usage) ###

This library is primarily intended to be used by the `tpm` binary, but it
exposes public interfaces that could be utilized in custom extensions or
other binaries.

```
use tpm_lib::{load_projects, Action};

let projects = load_projects();
// Custom logic here
```

For more examples and usage guidelines, refer to the[README.md](https://github.com/trvswgnr/travvy-project-manager#readme).

### [Contribute](#contribute) ###

For contributing guidelines, please refer to the[README.md](https://github.com/trvswgnr/travvy-project-manager#contributing).

### [License](#license) ###

This project is licensed under the MIT License - see the[LICENSE](https://github.com/trvswgnr/travvy-project-manager/blob/main/LICENSE)file for details.

</details>

[Structs](#structs)
----------

* [Project](struct.Project.html)

[Enums](#enums)
----------

* [Action](enum.Action.html)

* [Dialogue](enum.Dialogue.html)

* [DynErr](enum.DynErr.html)

* [OpenAction](enum.OpenAction.html)

[Constants](#constants)
----------

* [ABOUT](constant.ABOUT.html)

* [APP\_NAME](constant.APP_NAME.html)

  the app name, used everywhere

* [VALID\_SHELLS](constant.VALID_SHELLS.html)

* [VERSION](constant.VERSION.html)

* [WELCOME\_SCREEN](constant.WELCOME_SCREEN.html)

[Statics](#statics)
----------

* [HOME\_INTERFACE\_VISITS](static.HOME_INTERFACE_VISITS.html)

  A shared resource that tracks the number of visits to the home interface.

[Functions](#functions)
----------

* [add\_project](fn.add_project.html)

* [change\_directory](fn.change_directory.html)

* [create\_path\_with\_parent\_dirs](fn.create_path_with_parent_dirs.html)

* [delete\_project](fn.delete_project.html)

* [delete\_projects](fn.delete_projects.html)

* [edit\_project](fn.edit_project.html)

  Shows an interface for editing a project and saves the changes.

* [exit\_with](fn.exit_with.html)

* [gen\_completions](fn.gen_completions.html)

* [get\_config\_dir](fn.get_config_dir.html)

* [get\_current\_shell](fn.get_current_shell.html)

  gets the current shell from the SHELL environment variable

* [get\_matches](fn.get_matches.html)

  Parses command line arguments and returns a struct containing the parsed values.

* [get\_path\_to\_shell\_profile](fn.get_path_to_shell_profile.html)

* [get\_visits](fn.get_visits.html)

* [handler](fn.handler.html)

* [increment\_visits](fn.increment_visits.html)

  Increments the number of visits to the home interface by one.

* [load\_projects](fn.load_projects.html)

* [load\_projects\_from\_disk](fn.load_projects_from_disk.html)

* [new\_project](fn.new_project.html)

* [open\_in\_editor](fn.open_in_editor.html)

* [open\_project](fn.open_project.html)

* [open\_projects\_file](fn.open_projects_file.html)

* [project\_already\_exists](fn.project_already_exists.html)

* [quit](fn.quit.html)

* [save\_projects](fn.save_projects.html)

* [select\_no\_projects\_found](fn.select_no_projects_found.html)

* [show\_add\_project\_interface](fn.show_add_project_interface.html)

* [show\_home\_interface](fn.show_home_interface.html)

* [show\_new\_project\_interface](fn.show_new_project_interface.html)

* [show\_overwrite\_project\_interface](fn.show_overwrite_project_interface.html)

* [show\_select\_projects\_interface](fn.show_select_projects_interface.html)