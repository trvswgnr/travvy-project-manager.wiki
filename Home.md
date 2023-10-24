<div class="width-limiter"><nav class="sub"><form class="search-form"><span></span><input aria-label="Run search in the documentation" autocomplete="off" name="search" spellcheck="false" placeholder="Click or press ‘S’ to search, ‘?’ for more options…" type="search" class="search-input"><div tabindex="-1" id="help-button" title="help"><a href="./help">?</a></div><div id="settings-menu" tabindex="-1"><a href="./settings" title="settings"><img width="22" alt="Change settings" src="./static.files/wheel-7b819b6101059cd0.svg" height="22"></a></div></form></nav><section class="content" id="main-content"><div class="main-heading"><h1>Crate <a class="mod" href="#">tpm</a><button title="Copy item path to clipboard" id="copy-path"><img src="./static.files/clipboard-7571035ce49a181d.svg" height="18" alt="Copy item path" width="19"></button></h1><span class="out-of-band"><a href="./src/tpm/main.rs#1-172" class="src">source</a> · <button id="toggle-all-docs" title="collapse all docs">[<span>−</span>]</button></span></div><details open="" class="toggle top-doc"><summary class="hideme"><span>Expand description</span></summary><div class="docblock"><h2 id="travvys-project-manager-tpm"><a href="#travvys-project-manager-tpm">Travvy’s Project Manager (<code>tpm</code>)</a></h2>
<p><code>tpm</code> is a simple command-line project manager that I made to help me organize
and manage my projects efficiently. It provides a user-friendly interface for
adding, listing, editing, and deleting projects, as well as opening projects
in the terminal or your default editor.</p>
<p><img src="https://github.com/trvswgnr/travvy-project-manager/assets/8974888/119cc19f-4b4f-4d08-9bc0-fba8cc463707" alt="tpm-demo"></p>
<h3 id="features"><a href="#features">Features</a></h3>
<ul>
<li>
<p>Interactive mode: By default, <code>tpm</code> starts in interactive mode, which allows
you to perform actions on your projects using a simple command-line interface.</p>
</li>
<li>
<p>Add a new project: You can easily add a new project by providing a name and
path. <code>tpm</code> will create a project entry and save it for future reference.</p>
</li>
<li>
<p>List all projects: <code>tpm</code> allows you to view a list of all your projects.
You can select a project to perform various actions on it.</p>
</li>
<li>
<p>Edit a project: If you need to update the name or path of a project, <code>tpm</code>
provides an interface to edit the project details.</p>
</li>
<li>
<p>Delete a project: If a project is no longer needed, you can delete it from
<code>tpm</code>. You can select multiple projects to delete at once.</p>
</li>
<li>
<p>Open a project: <code>tpm</code> allows you to open a project in either the terminal
or your default editor. This makes it easy to navigate to the project
directory or open project files for editing.</p>
</li>
</ul>
<h3 id="installation"><a href="#installation">Installation</a></h3><h4 id="pre-built-binaries"><a href="#pre-built-binaries">Pre-built Binaries</a></h4>
<p>Pre-built binaries are available for Linux, macOS, and Windows. You can
download the latest release from the <a href="https://github.com/trvswgnr/travvy-project-manager/releases">releases page</a>.</p>
<h4 id="from-source"><a href="#from-source">From Source</a></h4>
<p>To install <code>tpm</code> from source, follow these steps:</p>
<ol>
<li>
<p>Make sure you have <a href="https://crablang.org">CrabLang</a> (or R*st) installed on your system. If not,
you can install it from the <a href="https://github.com/crablang/crab">official CrabLang repo</a>.</p>
</li>
<li>
<p>Install the <code>tpm</code> executable:</p>
<div class="example-wrap"><pre class="language-shell"><code>crabgo install --git https://github.com/trvswgnr/travvy-project-manager.git
</code></pre></div></li>
</ol>
<h3 id="usage"><a href="#usage">Usage</a></h3>
<p><code>tpm</code> provides a simple and intuitive command-line interface. You can start
it in interactive mode by running:</p>
<div class="example-wrap"><pre class="language-shell"><code>tpm
</code></pre></div>
<p>You can also pass in subcommands and arguments directly. Here are some
examples of how to use <code>tpm</code>:</p>
<ul>
<li>
<p>Add a project (from an existing directory):</p>
<div class="example-wrap"><pre class="language-shell"><code>tpm add # will prompt for name and path
# or
tpm add my-project path/to/my/project
# or
tpm add my-project # path will default to the current working directory
</code></pre></div>
<p><strong>Note:</strong> If you do not provide a path, <code>tpm</code> will default to the path of
the current working directory. If you do not provide a name, <code>tpm</code> will use
the name of the directory.</p>
</li>
<li>
<p>Open a project:</p>
<div class="example-wrap"><pre class="language-shell"><code>tpm open my-project
</code></pre></div></li>
<li>
<p>List all projects:</p>
<div class="example-wrap"><pre class="language-shell"><code>tpm list
</code></pre></div></li>
<li>
<p>Edit a project:</p>
<div class="example-wrap"><pre class="language-shell"><code>tpm edit my-project
</code></pre></div></li>
<li>
<p>Delete a project:</p>
<div class="example-wrap"><pre class="language-shell"><code>tpm delete my-project
</code></pre></div></li>
<li>
<p>Create a new project:</p>
<div class="example-wrap"><pre class="language-shell"><code>tpm new # will prompt for name and path
</code></pre></div>
<p><strong>Note:</strong> This will create a new project folder in the tpm config directory.
if you want to create a new project from an existing directory, use <code>tpm add</code>.</p>
</li>
</ul>
<p>For more information on available commands and options, you can use the <code>--help</code> flag:</p>
<div class="example-wrap"><pre class="language-shell"><code>tpm --help
</code></pre></div><h3 id="configuration"><a href="#configuration">Configuration</a></h3>
<p><code>tpm</code> stores project information in a JSON file located at
<code>~/.config/tpm/projects.json</code> (or the home directory if .config does not exist).
You can manually edit this file if needed, but it is recommended to use
<code>tpm</code>’s built-in commands for adding, editing, and deleting projects.</p>
<h3 id="contributing"><a href="#contributing">Contributing</a></h3>
<p>If you would like to contribute to <code>tpm</code>, feel free to fork the repository
and submit a pull request. You can also open issues for bug reports
or feature requests.</p>
<p>When contributing, please follow the existing code style and conventions.
Make sure to test your changes thoroughly and provide appropriate documentation.</p>
<h3 id="license"><a href="#license">License</a></h3>
<p><code>tpm</code> is licensed under the MIT License. See the <a href="https://github.com/trvswgnr/travvy-project-manager/blob/main/LICENSE">LICENSE</a> file
for more details.</p>
<h3 id="acknowledgements"><a href="#acknowledgements">Acknowledgements</a></h3>
<p><code>tpm</code> makes use of the following open-source libraries:</p>
<ul>
<li><a href="https://crates.io/crates/clap">clap</a> - Command-line argument parsing</li>
<li><a href="https://crates.io/crates/serde">serde</a> - Serialization and deserialization framework</li>
<li><a href="https://crates.io/crates/serde_json">serde_json</a> - JSON support for serde</li>
<li><a href="https://crates.io/crates/dialoguer">dialoguer</a>- User-friendly terminal user interface</li>
<li><a href="https://crates.io/crates/lazy_static">lazy_static</a> - Lazily evaluated statics for Rust</li>
</ul>
<h3 id="contact"><a href="#contact">Contact</a></h3>
<p>If you have any questions or suggestions regarding <code>tpm</code>, you can reach out
to the project maintainer at <a href="mailto:dev@travisaw.com">dev@travisaw.com</a>.</p>
<hr>
<p>Thanks for checking this out! I hope you find it useful for managing your
projects. If you have any feedback, please let me know.</p>
</div></details><h2 id="functions" class="small-section-header"><a href="#functions">Functions</a></h2><ul class="item-table"><li><div class="item-name"><a title="fn tpm::main" href="fn.main" class="fn">main</a><span title="Restricted Visibility">&nbsp;🔒</span> </div></li></ul></section></div>