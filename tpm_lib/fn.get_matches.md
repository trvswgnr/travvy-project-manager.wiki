<div class="width-limiter"><nav class="sub"><form class="search-form"><span></span><input spellcheck="false" placeholder="Click or press ‘S’ to search, ‘?’ for more options…" type="search" name="search" class="search-input" aria-label="Run search in the documentation" autocomplete="off"><div id="help-button" tabindex="-1" title="help"><a href="../help.html">?</a></div><div id="settings-menu" tabindex="-1"><a href="../settings.html" title="settings"><img height="22" src="../static.files/wheel-7b819b6101059cd0.svg" width="22" alt="Change settings"></a></div></form></nav><section class="content" id="main-content"><div class="main-heading"><h1>Function <a href="index.html">tpm_lib</a>::<wbr><a class="fn" href="#">get_matches</a><button title="Copy item path to clipboard" id="copy-path"><img width="19" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" alt="Copy item path"></button></h1><span class="out-of-band"><a class="src" href="../src/tpm_lib/lib.rs.html#118-234">source</a> · <button id="toggle-all-docs" title="collapse all docs">[<span>−</span>]</button></span></div><pre class="rust item-decl"><code>pub fn get_matches&lt;I, T&gt;(args: I) -&gt; ArgMatches<span class="where fmt-newline">where
    I: <a class="trait" href="https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html" title="trait core::iter::traits::collect::IntoIterator">IntoIterator</a>&lt;Item = T&gt;,
    T: <a class="trait" href="https://doc.rust-lang.org/nightly/core/convert/trait.Into.html" title="trait core::convert::Into">Into</a>&lt;<a class="struct" href="https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html" title="struct std::ffi::os_str::OsString">OsString</a>&gt; + <a href="https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html" class="trait" title="trait core::clone::Clone">Clone</a>,</span></code></pre><details open="" class="toggle top-doc"><summary class="hideme"><span>Expand description</span></summary><div class="docblock"><p>Parses command line arguments and returns a struct containing the parsed values.</p>
<h2 id="arguments"><a href="#arguments">Arguments</a></h2>
<ul>
<li><code>args</code> - Any value that can be converted into an iterator that yields
values that can be converted to <code>OsString</code>.
Usually this is <code>std::env::args()</code>.</li>
</ul>
<h2 id="examples"><a href="#examples">Examples</a></h2>
<div class="example-wrap"><pre class="rust rust-example-rendered"><code><span class="kw">use </span>clap::ArgMatches;
<span class="kw">use </span>tpm_lib::get_matches;

<span class="kw">let </span>args = <span class="macro">vec!</span>[<span class="string">"tpm"</span>, <span class="string">"add"</span>, <span class="string">"foo"</span>, <span class="string">"bar"</span>];
<span class="kw">let </span>matches = get_matches(args);

<span class="macro">assert_eq!</span>(matches.subcommand_name(), <span class="prelude-val">Some</span>(<span class="string">"add"</span>));
<span class="kw">let </span>add_matches = matches.subcommand_matches(<span class="string">"add"</span>).unwrap();
<span class="macro">assert_eq!</span>(add_matches.value_of(<span class="string">"project_name"</span>), <span class="prelude-val">Some</span>(<span class="string">"foo"</span>));
<span class="macro">assert_eq!</span>(add_matches.value_of(<span class="string">"project_path"</span>), <span class="prelude-val">Some</span>(<span class="string">"bar"</span>));
<span class="macro">assert_eq!</span>(add_matches.value_of(<span class="string">"name"</span>), <span class="prelude-val">None</span>);</code></pre></div>
</div></details></section></div>