get\_current\_shell in tpm\_lib - Rust\<link rel="stylesheet" href="../static.files/noscript-5d8b3c7633ad77ba.css"\>☰[![logo](../static.files/rust-logo-151179464ae7ed46.svg)](../tpm_lib/index.html)[![logo](../static.files/rust-logo-151179464ae7ed46.svg)](../tpm_lib/index.html)

[In tpm\_lib](index.html)
----------

[?](../help.html)

[<img alt="Change settings" src="../static.files/wheel-7b819b6101059cd0.svg" height="22" width="22" />](../settings.html)

Function [tpm\_lib](index.html)::[get\_current\_shell](#)<img alt="Copy item path" src="../static.files/clipboard-7571035ce49a181d.svg" height="18" width="19" />
==========

[source](../src/tpm_lib/lib.rs.html#434-447) · [−]

```
pub fn get_current_shell() -> String
```

<details class="toggle top-doc" open=""><summary class="hideme">Expand description</summary>

gets the current shell from the SHELL environment variable

if shell is not in VALID\_SHELLS, exits with an error

</details>