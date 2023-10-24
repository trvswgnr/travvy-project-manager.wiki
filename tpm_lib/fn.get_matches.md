<div class="main-heading"><h1>Function <a href="index.html">tpm_lib</a>::<wbr><a class="fn" href="#">get_matches</a><button id="copy-path" title="Copy item path to clipboard"><img height="18" width="19" alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg"></button></h1><span class="out-of-band"><a href="../src/tpm_lib/lib.rs.html#118-234" class="src">source</a> · <button title="collapse all docs" id="toggle-all-docs">[<span>−</span>]</button></span></div><pre class="rust item-decl"><code>pub fn get_matches&lt;I, T&gt;(args: I) -&gt; ArgMatches<span class="where fmt-newline">where
    I: <a href="https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html" title="trait core::iter::traits::collect::IntoIterator" class="trait">IntoIterator</a>&lt;Item = T&gt;,
    T: <a title="trait core::convert::Into" href="https://doc.rust-lang.org/nightly/core/convert/trait.Into.html" class="trait">Into</a>&lt;<a href="https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html" class="struct" title="struct std::ffi::os_str::OsString">OsString</a>&gt; + <a href="https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html" title="trait core::clone::Clone" class="trait">Clone</a>,</span></code></pre><details class="toggle top-doc" open=""><summary class="hideme"><span>Expand description</span></summary><div class="docblock"><p>Parses command line arguments and returns a struct containing the parsed values.</p>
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
</div></details>