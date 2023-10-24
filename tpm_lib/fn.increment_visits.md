<div class="main-heading"><h1>Function <a href="index.html">tpm_lib</a>::<wbr><a href="#" class="fn">increment_visits</a><button id="copy-path" title="Copy item path to clipboard"><img width="19" src="../static.files/clipboard-7571035ce49a181d.svg" alt="Copy item path" height="18"></button></h1><span class="out-of-band"><a class="src" href="../src/tpm_lib/lib.rs.html#341-346">source</a> · <button title="collapse all docs" id="toggle-all-docs">[<span>−</span>]</button></span></div><pre class="rust item-decl"><code>pub fn increment_visits()</code></pre><details open="" class="toggle top-doc"><summary class="hideme"><span>Expand description</span></summary><div class="docblock"><p>Increments the number of visits to the home interface by one.</p>
<h2 id="safety"><a href="#safety">Safety</a></h2>
<p>This function uses unsafe code to access a shared resource (<code>HOME_INTERFACE_VISITS</code>)
without any form of synchronization. It is the caller’s responsibility to ensure
that this function is only called from a single thread at a time, or to provide
appropriate synchronization mechanisms to prevent data races.</p>
</div></details>