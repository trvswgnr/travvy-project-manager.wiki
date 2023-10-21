`tpm_lib` serves as the core library for Travvy’s Project Manager (`tpm`),a command-line utility designed to streamline project management tasks suchas opening, creating, listing, editing, and deleting project entries.

This library provides abstractions and utility functions to facilitate userinteraction and data manipulation.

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

This library is primarily intended to be used by the `tpm` binary, but itexposes public interfaces that could be utilized in custom extensions orother binaries.

```
use tpm_lib::{load_projects, Action};let projects = load_projects();// Custom logic here
```

For more examples and usage guidelines, refer to the[README.md](https://github.com/trvswgnr/travvy-project-manager#readme).

### [Contribute](#contribute) ###

For contributing guidelines, please refer to the[README.md](https://github.com/trvswgnr/travvy-project-manager#contributing).

### [License](#license) ###

This project is licensed under the MIT License - see the[LICENSE](https://github.com/trvswgnr/travvy-project-manager/blob/main/LICENSE)file for details.