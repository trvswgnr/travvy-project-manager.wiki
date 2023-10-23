[?](./help)

[<img alt="Change settings" src="./static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](./settings)

Crate [tpm](#)<img alt="Copy item path" src="./static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](./src/tpm/main.rs#1-172) · [−]

<details class="toggle top-doc" open=""><summary class="hideme">Expand description</summary>

[Travvy’s Project Manager (`tpm`)](#travvys-project-manager-tpm)
----------

`tpm` is a simple command-line project manager that I made to help me organize
and manage my projects efficiently. It provides a user-friendly interface for
adding, listing, editing, and deleting projects, as well as opening projects
in the terminal or your default editor.

![tpm-demo](https://github.com/trvswgnr/travvy-project-manager/assets/8974888/119cc19f-4b4f-4d08-9bc0-fba8cc463707)

### [Features](#features) ###

* Interactive mode: By default, `tpm` starts in interactive mode, which allows
  you to perform actions on your projects using a simple command-line interface.

* Add a new project: You can easily add a new project by providing a name and
  path. `tpm` will create a project entry and save it for future reference.

* List all projects: `tpm` allows you to view a list of all your projects.
  You can select a project to perform various actions on it.

* Edit a project: If you need to update the name or path of a project, `tpm`provides an interface to edit the project details.

* Delete a project: If a project is no longer needed, you can delete it from`tpm`. You can select multiple projects to delete at once.

* Open a project: `tpm` allows you to open a project in either the terminal
  or your default editor. This makes it easy to navigate to the project
  directory or open project files for editing.

### [Installation](#installation) ###

#### [Pre-built Binaries](#pre-built-binaries) ####

Pre-built binaries are available for Linux, macOS, and Windows. You can
download the latest release from the [releases page](https://github.com/trvswgnr/travvy-project-manager/releases).

#### [From Source](#from-source) ####

To install `tpm` from source, follow these steps:

1. Make sure you have [CrabLang](https://crablang.org) (or R\*st) installed on your system. If not,
   you can install it from the [official CrabLang repo](https://github.com/crablang/crab).

2. Install the `tpm` executable:

   ```
   crabgo install --git https://github.com/trvswgnr/travvy-project-manager.git

   ```

### [Usage](#usage) ###

`tpm` provides a simple and intuitive command-line interface. You can start
it in interactive mode by running:

```
tpm

```

You can also pass in subcommands and arguments directly. Here are some
examples of how to use `tpm`:

* Add a project (from an existing directory):

  ```
  tpm add # will prompt for name and path
  # or
  tpm add my-project path/to/my/project
  # or
  tpm add my-project # path will default to the current working directory

  ```

  **Note:** If you do not provide a path, `tpm` will default to the path of
  the current working directory. If you do not provide a name, `tpm` will use
  the name of the directory.

* Open a project:

  ```
  tpm open my-project

  ```

* List all projects:

  ```
  tpm list

  ```

* Edit a project:

  ```
  tpm edit my-project

  ```

* Delete a project:

  ```
  tpm delete my-project

  ```

* Create a new project:

  ```
  tpm new # will prompt for name and path

  ```

  **Note:** This will create a new project folder in the tpm config directory.
  if you want to create a new project from an existing directory, use `tpm add`.

For more information on available commands and options, you can use the `--help` flag:

```
tpm --help

```

### [Configuration](#configuration) ###

`tpm` stores project information in a JSON file located at`~/.config/tpm/projects.json` (or the home directory if .config does not exist).
You can manually edit this file if needed, but it is recommended to use`tpm`’s built-in commands for adding, editing, and deleting projects.

### [Contributing](#contributing) ###

If you would like to contribute to `tpm`, feel free to fork the repository
and submit a pull request. You can also open issues for bug reports
or feature requests.

When contributing, please follow the existing code style and conventions.
Make sure to test your changes thoroughly and provide appropriate documentation.

### [License](#license) ###

`tpm` is licensed under the MIT License. See the [LICENSE](https://github.com/trvswgnr/travvy-project-manager/blob/main/LICENSE) file
for more details.

### [Acknowledgements](#acknowledgements) ###

`tpm` makes use of the following open-source libraries:

* [clap](https://crates.io/crates/clap) - Command-line argument parsing
* [serde](https://crates.io/crates/serde) - Serialization and deserialization framework
* [serde\_json](https://crates.io/crates/serde_json) - JSON support for serde
* [dialoguer](https://crates.io/crates/dialoguer)- User-friendly terminal user interface
* [lazy\_static](https://crates.io/crates/lazy_static) - Lazily evaluated statics for Rust

### [Contact](#contact) ###

If you have any questions or suggestions regarding `tpm`, you can reach out
to the project maintainer at [dev@travisaw.com](mailto:dev@travisaw.com).

---

Thanks for checking this out! I hope you find it useful for managing your
projects. If you have any feedback, please let me know.

</details>

[Functions](#functions)
----------

* [main](fn.main) 🔒[?](./help)

[<img alt="Change settings" src="./static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](./settings)[?](./help)

[<img alt="Change settings" src="./static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](./settings)[?](./help)[?](./help)[<img alt="Change settings" src="./static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](./settings)[<img alt="Change settings" src="./static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](./settings)<img alt="Change settings" src="./static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />
Crate [tpm](#)<img alt="Copy item path" src="./static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](./src/tpm/main.rs#1-172) · [−]

<details class="toggle top-doc" open=""><summary class="hideme">Expand description</summary>

[Travvy’s Project Manager (`tpm`)](#travvys-project-manager-tpm)
----------

`tpm` is a simple command-line project manager that I made to help me organize
and manage my projects efficiently. It provides a user-friendly interface for
adding, listing, editing, and deleting projects, as well as opening projects
in the terminal or your default editor.

![tpm-demo](https://github.com/trvswgnr/travvy-project-manager/assets/8974888/119cc19f-4b4f-4d08-9bc0-fba8cc463707)

### [Features](#features) ###

* Interactive mode: By default, `tpm` starts in interactive mode, which allows
  you to perform actions on your projects using a simple command-line interface.

* Add a new project: You can easily add a new project by providing a name and
  path. `tpm` will create a project entry and save it for future reference.

* List all projects: `tpm` allows you to view a list of all your projects.
  You can select a project to perform various actions on it.

* Edit a project: If you need to update the name or path of a project, `tpm`provides an interface to edit the project details.

* Delete a project: If a project is no longer needed, you can delete it from`tpm`. You can select multiple projects to delete at once.

* Open a project: `tpm` allows you to open a project in either the terminal
  or your default editor. This makes it easy to navigate to the project
  directory or open project files for editing.

### [Installation](#installation) ###

#### [Pre-built Binaries](#pre-built-binaries) ####

Pre-built binaries are available for Linux, macOS, and Windows. You can
download the latest release from the [releases page](https://github.com/trvswgnr/travvy-project-manager/releases).

#### [From Source](#from-source) ####

To install `tpm` from source, follow these steps:

1. Make sure you have [CrabLang](https://crablang.org) (or R\*st) installed on your system. If not,
   you can install it from the [official CrabLang repo](https://github.com/crablang/crab).

2. Install the `tpm` executable:

   ```
   crabgo install --git https://github.com/trvswgnr/travvy-project-manager.git

   ```

### [Usage](#usage) ###

`tpm` provides a simple and intuitive command-line interface. You can start
it in interactive mode by running:

```
tpm

```

You can also pass in subcommands and arguments directly. Here are some
examples of how to use `tpm`:

* Add a project (from an existing directory):

  ```
  tpm add # will prompt for name and path
  # or
  tpm add my-project path/to/my/project
  # or
  tpm add my-project # path will default to the current working directory

  ```

  **Note:** If you do not provide a path, `tpm` will default to the path of
  the current working directory. If you do not provide a name, `tpm` will use
  the name of the directory.

* Open a project:

  ```
  tpm open my-project

  ```

* List all projects:

  ```
  tpm list

  ```

* Edit a project:

  ```
  tpm edit my-project

  ```

* Delete a project:

  ```
  tpm delete my-project

  ```

* Create a new project:

  ```
  tpm new # will prompt for name and path

  ```

  **Note:** This will create a new project folder in the tpm config directory.
  if you want to create a new project from an existing directory, use `tpm add`.

For more information on available commands and options, you can use the `--help` flag:

```
tpm --help

```

### [Configuration](#configuration) ###

`tpm` stores project information in a JSON file located at`~/.config/tpm/projects.json` (or the home directory if .config does not exist).
You can manually edit this file if needed, but it is recommended to use`tpm`’s built-in commands for adding, editing, and deleting projects.

### [Contributing](#contributing) ###

If you would like to contribute to `tpm`, feel free to fork the repository
and submit a pull request. You can also open issues for bug reports
or feature requests.

When contributing, please follow the existing code style and conventions.
Make sure to test your changes thoroughly and provide appropriate documentation.

### [License](#license) ###

`tpm` is licensed under the MIT License. See the [LICENSE](https://github.com/trvswgnr/travvy-project-manager/blob/main/LICENSE) file
for more details.

### [Acknowledgements](#acknowledgements) ###

`tpm` makes use of the following open-source libraries:

* [clap](https://crates.io/crates/clap) - Command-line argument parsing
* [serde](https://crates.io/crates/serde) - Serialization and deserialization framework
* [serde\_json](https://crates.io/crates/serde_json) - JSON support for serde
* [dialoguer](https://crates.io/crates/dialoguer)- User-friendly terminal user interface
* [lazy\_static](https://crates.io/crates/lazy_static) - Lazily evaluated statics for Rust

### [Contact](#contact) ###

If you have any questions or suggestions regarding `tpm`, you can reach out
to the project maintainer at [dev@travisaw.com](mailto:dev@travisaw.com).

---

Thanks for checking this out! I hope you find it useful for managing your
projects. If you have any feedback, please let me know.

</details>

[Functions](#functions)
----------

* [main](fn.main) 🔒
Crate [tpm](#)<img alt="Copy item path" src="./static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](./src/tpm/main.rs#1-172) · [−]Crate [tpm](#)<img alt="Copy item path" src="./static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========[tpm](#)<img alt="Copy item path" src="./static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" /><img alt="Copy item path" src="./static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />[source](./src/tpm/main.rs#1-172) · [−][source](./src/tpm/main.rs#1-172)[−]−<details class="toggle top-doc" open=""><summary class="hideme">Expand description</summary>

[Travvy’s Project Manager (`tpm`)](#travvys-project-manager-tpm)
----------

`tpm` is a simple command-line project manager that I made to help me organize
and manage my projects efficiently. It provides a user-friendly interface for
adding, listing, editing, and deleting projects, as well as opening projects
in the terminal or your default editor.

![tpm-demo](https://github.com/trvswgnr/travvy-project-manager/assets/8974888/119cc19f-4b4f-4d08-9bc0-fba8cc463707)

### [Features](#features) ###

* Interactive mode: By default, `tpm` starts in interactive mode, which allows
  you to perform actions on your projects using a simple command-line interface.

* Add a new project: You can easily add a new project by providing a name and
  path. `tpm` will create a project entry and save it for future reference.

* List all projects: `tpm` allows you to view a list of all your projects.
  You can select a project to perform various actions on it.

* Edit a project: If you need to update the name or path of a project, `tpm`provides an interface to edit the project details.

* Delete a project: If a project is no longer needed, you can delete it from`tpm`. You can select multiple projects to delete at once.

* Open a project: `tpm` allows you to open a project in either the terminal
  or your default editor. This makes it easy to navigate to the project
  directory or open project files for editing.

### [Installation](#installation) ###

#### [Pre-built Binaries](#pre-built-binaries) ####

Pre-built binaries are available for Linux, macOS, and Windows. You can
download the latest release from the [releases page](https://github.com/trvswgnr/travvy-project-manager/releases).

#### [From Source](#from-source) ####

To install `tpm` from source, follow these steps:

1. Make sure you have [CrabLang](https://crablang.org) (or R\*st) installed on your system. If not,
   you can install it from the [official CrabLang repo](https://github.com/crablang/crab).

2. Install the `tpm` executable:

   ```
   crabgo install --git https://github.com/trvswgnr/travvy-project-manager.git

   ```

### [Usage](#usage) ###

`tpm` provides a simple and intuitive command-line interface. You can start
it in interactive mode by running:

```
tpm

```

You can also pass in subcommands and arguments directly. Here are some
examples of how to use `tpm`:

* Add a project (from an existing directory):

  ```
  tpm add # will prompt for name and path
  # or
  tpm add my-project path/to/my/project
  # or
  tpm add my-project # path will default to the current working directory

  ```

  **Note:** If you do not provide a path, `tpm` will default to the path of
  the current working directory. If you do not provide a name, `tpm` will use
  the name of the directory.

* Open a project:

  ```
  tpm open my-project

  ```

* List all projects:

  ```
  tpm list

  ```

* Edit a project:

  ```
  tpm edit my-project

  ```

* Delete a project:

  ```
  tpm delete my-project

  ```

* Create a new project:

  ```
  tpm new # will prompt for name and path

  ```

  **Note:** This will create a new project folder in the tpm config directory.
  if you want to create a new project from an existing directory, use `tpm add`.

For more information on available commands and options, you can use the `--help` flag:

```
tpm --help

```

### [Configuration](#configuration) ###

`tpm` stores project information in a JSON file located at`~/.config/tpm/projects.json` (or the home directory if .config does not exist).
You can manually edit this file if needed, but it is recommended to use`tpm`’s built-in commands for adding, editing, and deleting projects.

### [Contributing](#contributing) ###

If you would like to contribute to `tpm`, feel free to fork the repository
and submit a pull request. You can also open issues for bug reports
or feature requests.

When contributing, please follow the existing code style and conventions.
Make sure to test your changes thoroughly and provide appropriate documentation.

### [License](#license) ###

`tpm` is licensed under the MIT License. See the [LICENSE](https://github.com/trvswgnr/travvy-project-manager/blob/main/LICENSE) file
for more details.

### [Acknowledgements](#acknowledgements) ###

`tpm` makes use of the following open-source libraries:

* [clap](https://crates.io/crates/clap) - Command-line argument parsing
* [serde](https://crates.io/crates/serde) - Serialization and deserialization framework
* [serde\_json](https://crates.io/crates/serde_json) - JSON support for serde
* [dialoguer](https://crates.io/crates/dialoguer)- User-friendly terminal user interface
* [lazy\_static](https://crates.io/crates/lazy_static) - Lazily evaluated statics for Rust

### [Contact](#contact) ###

If you have any questions or suggestions regarding `tpm`, you can reach out
to the project maintainer at [dev@travisaw.com](mailto:dev@travisaw.com).

---

Thanks for checking this out! I hope you find it useful for managing your
projects. If you have any feedback, please let me know.

</details><summary class="hideme">Expand description</summary>Expand description[Travvy’s Project Manager (`tpm`)](#travvys-project-manager-tpm)
----------

`tpm` is a simple command-line project manager that I made to help me organize
and manage my projects efficiently. It provides a user-friendly interface for
adding, listing, editing, and deleting projects, as well as opening projects
in the terminal or your default editor.

![tpm-demo](https://github.com/trvswgnr/travvy-project-manager/assets/8974888/119cc19f-4b4f-4d08-9bc0-fba8cc463707)

### [Features](#features) ###

* Interactive mode: By default, `tpm` starts in interactive mode, which allows
  you to perform actions on your projects using a simple command-line interface.

* Add a new project: You can easily add a new project by providing a name and
  path. `tpm` will create a project entry and save it for future reference.

* List all projects: `tpm` allows you to view a list of all your projects.
  You can select a project to perform various actions on it.

* Edit a project: If you need to update the name or path of a project, `tpm`provides an interface to edit the project details.

* Delete a project: If a project is no longer needed, you can delete it from`tpm`. You can select multiple projects to delete at once.

* Open a project: `tpm` allows you to open a project in either the terminal
  or your default editor. This makes it easy to navigate to the project
  directory or open project files for editing.

### [Installation](#installation) ###

#### [Pre-built Binaries](#pre-built-binaries) ####

Pre-built binaries are available for Linux, macOS, and Windows. You can
download the latest release from the [releases page](https://github.com/trvswgnr/travvy-project-manager/releases).

#### [From Source](#from-source) ####

To install `tpm` from source, follow these steps:

1. Make sure you have [CrabLang](https://crablang.org) (or R\*st) installed on your system. If not,
   you can install it from the [official CrabLang repo](https://github.com/crablang/crab).

2. Install the `tpm` executable:

   ```
   crabgo install --git https://github.com/trvswgnr/travvy-project-manager.git

   ```

### [Usage](#usage) ###

`tpm` provides a simple and intuitive command-line interface. You can start
it in interactive mode by running:

```
tpm

```

You can also pass in subcommands and arguments directly. Here are some
examples of how to use `tpm`:

* Add a project (from an existing directory):

  ```
  tpm add # will prompt for name and path
  # or
  tpm add my-project path/to/my/project
  # or
  tpm add my-project # path will default to the current working directory

  ```

  **Note:** If you do not provide a path, `tpm` will default to the path of
  the current working directory. If you do not provide a name, `tpm` will use
  the name of the directory.

* Open a project:

  ```
  tpm open my-project

  ```

* List all projects:

  ```
  tpm list

  ```

* Edit a project:

  ```
  tpm edit my-project

  ```

* Delete a project:

  ```
  tpm delete my-project

  ```

* Create a new project:

  ```
  tpm new # will prompt for name and path

  ```

  **Note:** This will create a new project folder in the tpm config directory.
  if you want to create a new project from an existing directory, use `tpm add`.

For more information on available commands and options, you can use the `--help` flag:

```
tpm --help

```

### [Configuration](#configuration) ###

`tpm` stores project information in a JSON file located at`~/.config/tpm/projects.json` (or the home directory if .config does not exist).
You can manually edit this file if needed, but it is recommended to use`tpm`’s built-in commands for adding, editing, and deleting projects.

### [Contributing](#contributing) ###

If you would like to contribute to `tpm`, feel free to fork the repository
and submit a pull request. You can also open issues for bug reports
or feature requests.

When contributing, please follow the existing code style and conventions.
Make sure to test your changes thoroughly and provide appropriate documentation.

### [License](#license) ###

`tpm` is licensed under the MIT License. See the [LICENSE](https://github.com/trvswgnr/travvy-project-manager/blob/main/LICENSE) file
for more details.

### [Acknowledgements](#acknowledgements) ###

`tpm` makes use of the following open-source libraries:

* [clap](https://crates.io/crates/clap) - Command-line argument parsing
* [serde](https://crates.io/crates/serde) - Serialization and deserialization framework
* [serde\_json](https://crates.io/crates/serde_json) - JSON support for serde
* [dialoguer](https://crates.io/crates/dialoguer)- User-friendly terminal user interface
* [lazy\_static](https://crates.io/crates/lazy_static) - Lazily evaluated statics for Rust

### [Contact](#contact) ###

If you have any questions or suggestions regarding `tpm`, you can reach out
to the project maintainer at [dev@travisaw.com](mailto:dev@travisaw.com).

---

Thanks for checking this out! I hope you find it useful for managing your
projects. If you have any feedback, please let me know.[Travvy’s Project Manager (`tpm`)](#travvys-project-manager-tpm)
----------[Travvy’s Project Manager (`tpm`)](#travvys-project-manager-tpm)`tpm``tpm` is a simple command-line project manager that I made to help me organize
and manage my projects efficiently. It provides a user-friendly interface for
adding, listing, editing, and deleting projects, as well as opening projects
in the terminal or your default editor.`tpm`![tpm-demo](https://github.com/trvswgnr/travvy-project-manager/assets/8974888/119cc19f-4b4f-4d08-9bc0-fba8cc463707)![tpm-demo](https://github.com/trvswgnr/travvy-project-manager/assets/8974888/119cc19f-4b4f-4d08-9bc0-fba8cc463707)### [Features](#features) ###[Features](#features)* Interactive mode: By default, `tpm` starts in interactive mode, which allows
  you to perform actions on your projects using a simple command-line interface.

* Add a new project: You can easily add a new project by providing a name and
  path. `tpm` will create a project entry and save it for future reference.

* List all projects: `tpm` allows you to view a list of all your projects.
  You can select a project to perform various actions on it.

* Edit a project: If you need to update the name or path of a project, `tpm`provides an interface to edit the project details.

* Delete a project: If a project is no longer needed, you can delete it from`tpm`. You can select multiple projects to delete at once.

* Open a project: `tpm` allows you to open a project in either the terminal
  or your default editor. This makes it easy to navigate to the project
  directory or open project files for editing.Interactive mode: By default, `tpm` starts in interactive mode, which allows
    you to perform actions on your projects using a simple command-line interface.Interactive mode: By default, `tpm` starts in interactive mode, which allows
you to perform actions on your projects using a simple command-line interface.`tpm`Add a new project: You can easily add a new project by providing a name and
    path. `tpm` will create a project entry and save it for future reference.Add a new project: You can easily add a new project by providing a name and
path. `tpm` will create a project entry and save it for future reference.`tpm`List all projects: `tpm` allows you to view a list of all your projects.
    You can select a project to perform various actions on it.List all projects: `tpm` allows you to view a list of all your projects.
You can select a project to perform various actions on it.`tpm`Edit a project: If you need to update the name or path of a project, `tpm`provides an interface to edit the project details.Edit a project: If you need to update the name or path of a project, `tpm`provides an interface to edit the project details.`tpm`Delete a project: If a project is no longer needed, you can delete it from`tpm`. You can select multiple projects to delete at once.Delete a project: If a project is no longer needed, you can delete it from`tpm`. You can select multiple projects to delete at once.`tpm`Open a project: `tpm` allows you to open a project in either the terminal
    or your default editor. This makes it easy to navigate to the project
    directory or open project files for editing.Open a project: `tpm` allows you to open a project in either the terminal
or your default editor. This makes it easy to navigate to the project
directory or open project files for editing.`tpm`### [Installation](#installation) ###[Installation](#installation)#### [Pre-built Binaries](#pre-built-binaries) ####[Pre-built Binaries](#pre-built-binaries)Pre-built binaries are available for Linux, macOS, and Windows. You can
download the latest release from the [releases page](https://github.com/trvswgnr/travvy-project-manager/releases).[releases page](https://github.com/trvswgnr/travvy-project-manager/releases)#### [From Source](#from-source) ####[From Source](#from-source)To install `tpm` from source, follow these steps:`tpm`1. Make sure you have [CrabLang](https://crablang.org) (or R\*st) installed on your system. If not,
   you can install it from the [official CrabLang repo](https://github.com/crablang/crab).

2. Install the `tpm` executable:

   ```
   crabgo install --git https://github.com/trvswgnr/travvy-project-manager.git

   ```Make sure you have [CrabLang](https://crablang.org) (or R\*st) installed on your system. If not,
    you can install it from the [official CrabLang repo](https://github.com/crablang/crab).Make sure you have [CrabLang](https://crablang.org) (or R\*st) installed on your system. If not,
you can install it from the [official CrabLang repo](https://github.com/crablang/crab).[CrabLang](https://crablang.org)[official CrabLang repo](https://github.com/crablang/crab)Install the `tpm` executable:

    ```
    crabgo install --git https://github.com/trvswgnr/travvy-project-manager.git

    ```Install the `tpm` executable:`tpm````
crabgo install --git https://github.com/trvswgnr/travvy-project-manager.git

``````
crabgo install --git https://github.com/trvswgnr/travvy-project-manager.git

````crabgo install --git https://github.com/trvswgnr/travvy-project-manager.git`### [Usage](#usage) ###[Usage](#usage)`tpm` provides a simple and intuitive command-line interface. You can start
it in interactive mode by running:`tpm````
tpm

``````
tpm

````tpm`You can also pass in subcommands and arguments directly. Here are some
examples of how to use `tpm`:`tpm`* Add a project (from an existing directory):

  ```
  tpm add # will prompt for name and path
  # or
  tpm add my-project path/to/my/project
  # or
  tpm add my-project # path will default to the current working directory

  ```

  **Note:** If you do not provide a path, `tpm` will default to the path of
  the current working directory. If you do not provide a name, `tpm` will use
  the name of the directory.

* Open a project:

  ```
  tpm open my-project

  ```

* List all projects:

  ```
  tpm list

  ```

* Edit a project:

  ```
  tpm edit my-project

  ```

* Delete a project:

  ```
  tpm delete my-project

  ```

* Create a new project:

  ```
  tpm new # will prompt for name and path

  ```

  **Note:** This will create a new project folder in the tpm config directory.
  if you want to create a new project from an existing directory, use `tpm add`.Add a project (from an existing directory):

    ```
    tpm add # will prompt for name and path
    # or
    tpm add my-project path/to/my/project
    # or
    tpm add my-project # path will default to the current working directory

    ```

    **Note:** If you do not provide a path, `tpm` will default to the path of
    the current working directory. If you do not provide a name, `tpm` will use
    the name of the directory.Add a project (from an existing directory):```
tpm add # will prompt for name and path
# or
tpm add my-project path/to/my/project
# or
tpm add my-project # path will default to the current working directory

``````
tpm add # will prompt for name and path
# or
tpm add my-project path/to/my/project
# or
tpm add my-project # path will default to the current working directory

````tpm add # will prompt for name and path
# or
tpm add my-project path/to/my/project
# or
tpm add my-project # path will default to the current working directory`**Note:** If you do not provide a path, `tpm` will default to the path of
the current working directory. If you do not provide a name, `tpm` will use
the name of the directory.**Note:**`tpm``tpm`Open a project:

    ```
    tpm open my-project

    ```Open a project:```
tpm open my-project

``````
tpm open my-project

````tpm open my-project`List all projects:

    ```
    tpm list

    ```List all projects:```
tpm list

``````
tpm list

````tpm list`Edit a project:

    ```
    tpm edit my-project

    ```Edit a project:```
tpm edit my-project

``````
tpm edit my-project

````tpm edit my-project`Delete a project:

    ```
    tpm delete my-project

    ```Delete a project:```
tpm delete my-project

``````
tpm delete my-project

````tpm delete my-project`Create a new project:

    ```
    tpm new # will prompt for name and path

    ```

    **Note:** This will create a new project folder in the tpm config directory.
    if you want to create a new project from an existing directory, use `tpm add`.Create a new project:```
tpm new # will prompt for name and path

``````
tpm new # will prompt for name and path

````tpm new # will prompt for name and path`**Note:** This will create a new project folder in the tpm config directory.
if you want to create a new project from an existing directory, use `tpm add`.**Note:**`tpm add`For more information on available commands and options, you can use the `--help` flag:`--help````
tpm --help

``````
tpm --help

````tpm --help`### [Configuration](#configuration) ###[Configuration](#configuration)`tpm` stores project information in a JSON file located at`~/.config/tpm/projects.json` (or the home directory if .config does not exist).
You can manually edit this file if needed, but it is recommended to use`tpm`’s built-in commands for adding, editing, and deleting projects.`tpm``~/.config/tpm/projects.json``tpm`### [Contributing](#contributing) ###[Contributing](#contributing)If you would like to contribute to `tpm`, feel free to fork the repository
and submit a pull request. You can also open issues for bug reports
or feature requests.`tpm`When contributing, please follow the existing code style and conventions.
Make sure to test your changes thoroughly and provide appropriate documentation.### [License](#license) ###[License](#license)`tpm` is licensed under the MIT License. See the [LICENSE](https://github.com/trvswgnr/travvy-project-manager/blob/main/LICENSE) file
for more details.`tpm`[LICENSE](https://github.com/trvswgnr/travvy-project-manager/blob/main/LICENSE)### [Acknowledgements](#acknowledgements) ###[Acknowledgements](#acknowledgements)`tpm` makes use of the following open-source libraries:`tpm`* [clap](https://crates.io/crates/clap) - Command-line argument parsing
* [serde](https://crates.io/crates/serde) - Serialization and deserialization framework
* [serde\_json](https://crates.io/crates/serde_json) - JSON support for serde
* [dialoguer](https://crates.io/crates/dialoguer)- User-friendly terminal user interface
* [lazy\_static](https://crates.io/crates/lazy_static) - Lazily evaluated statics for Rust[clap](https://crates.io/crates/clap) - Command-line argument parsing[clap](https://crates.io/crates/clap)[serde](https://crates.io/crates/serde) - Serialization and deserialization framework[serde](https://crates.io/crates/serde)[serde\_json](https://crates.io/crates/serde_json) - JSON support for serde[serde\_json](https://crates.io/crates/serde_json)[dialoguer](https://crates.io/crates/dialoguer)- User-friendly terminal user interface[dialoguer](https://crates.io/crates/dialoguer)[lazy\_static](https://crates.io/crates/lazy_static) - Lazily evaluated statics for Rust[lazy\_static](https://crates.io/crates/lazy_static)### [Contact](#contact) ###[Contact](#contact)If you have any questions or suggestions regarding `tpm`, you can reach out
to the project maintainer at [dev@travisaw.com](mailto:dev@travisaw.com).`tpm`[dev@travisaw.com](mailto:dev@travisaw.com)---Thanks for checking this out! I hope you find it useful for managing your
projects. If you have any feedback, please let me know.[Functions](#functions)
----------[Functions](#functions)* [main](fn.main) 🔒[main](fn.main) 🔒[main](fn.main) 🔒[main](fn.main) 🔒