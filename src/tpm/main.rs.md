<nav class="sub"><a href="../../tpm/index.html" class="sub-logo-container"><img alt="logo" class="rust-logo" src="../../static.files/rust-logo-151179464ae7ed46.svg"></a><form class="search-form"><span></span><input type="search" placeholder="Click or press ‘S’ to search, ‘?’ for more options…" name="search" class="search-input" autocomplete="off" aria-label="Run search in the documentation" spellcheck="false"><div tabindex="-1" id="help-button" title="help"><a href="../../help.html">?</a></div><div tabindex="-1" id="settings-menu"><a title="settings" href="../../settings.html"><img height="22" src="../../static.files/wheel-7b819b6101059cd0.svg" width="22" alt="Change settings"></a></div></form></nav><section id="main-content" class="content"><div class="example-wrap"><div data-nosnippet=""><pre class="src-line-numbers"><a href="#1" id="1">1</a>
<a href="#2" id="2">2</a>
<a id="3" href="#3">3</a>
<a href="#4" id="4">4</a>
<a id="5" href="#5">5</a>
<a href="#6" id="6">6</a>
<a id="7" href="#7">7</a>
<a href="#8" id="8">8</a>
<a href="#9" id="9">9</a>
<a href="#10" id="10">10</a>
<a href="#11" id="11">11</a>
<a href="#12" id="12">12</a>
<a href="#13" id="13">13</a>
<a href="#14" id="14">14</a>
<a href="#15" id="15">15</a>
<a id="16" href="#16">16</a>
<a id="17" href="#17">17</a>
<a href="#18" id="18">18</a>
<a id="19" href="#19">19</a>
<a href="#20" id="20">20</a>
<a href="#21" id="21">21</a>
<a href="#22" id="22">22</a>
<a href="#23" id="23">23</a>
<a id="24" href="#24">24</a>
<a href="#25" id="25">25</a>
<a href="#26" id="26">26</a>
<a href="#27" id="27">27</a>
<a href="#28" id="28">28</a>
<a id="29" href="#29">29</a>
<a href="#30" id="30">30</a>
<a id="31" href="#31">31</a>
<a id="32" href="#32">32</a>
<a href="#33" id="33">33</a>
<a id="34" href="#34">34</a>
<a id="35" href="#35">35</a>
<a id="36" href="#36">36</a>
<a href="#37" id="37">37</a>
<a id="38" href="#38">38</a>
<a id="39" href="#39">39</a>
<a id="40" href="#40">40</a>
<a id="41" href="#41">41</a>
<a href="#42" id="42">42</a>
<a id="43" href="#43">43</a>
<a href="#44" id="44">44</a>
<a href="#45" id="45">45</a>
<a href="#46" id="46">46</a>
<a id="47" href="#47">47</a>
<a id="48" href="#48">48</a>
<a id="49" href="#49">49</a>
<a href="#50" id="50">50</a>
<a href="#51" id="51">51</a>
<a id="52" href="#52">52</a>
<a id="53" href="#53">53</a>
<a href="#54" id="54">54</a>
<a href="#55" id="55">55</a>
<a href="#56" id="56">56</a>
<a href="#57" id="57">57</a>
<a id="58" href="#58">58</a>
<a href="#59" id="59">59</a>
<a href="#60" id="60">60</a>
<a href="#61" id="61">61</a>
<a href="#62" id="62">62</a>
<a id="63" href="#63">63</a>
<a href="#64" id="64">64</a>
<a href="#65" id="65">65</a>
<a id="66" href="#66">66</a>
<a id="67" href="#67">67</a>
<a href="#68" id="68">68</a>
<a href="#69" id="69">69</a>
<a href="#70" id="70">70</a>
<a id="71" href="#71">71</a>
<a href="#72" id="72">72</a>
<a id="73" href="#73">73</a>
<a href="#74" id="74">74</a>
<a id="75" href="#75">75</a>
<a id="76" href="#76">76</a>
<a id="77" href="#77">77</a>
<a href="#78" id="78">78</a>
<a href="#79" id="79">79</a>
<a id="80" href="#80">80</a>
<a id="81" href="#81">81</a>
<a id="82" href="#82">82</a>
<a id="83" href="#83">83</a>
<a id="84" href="#84">84</a>
<a id="85" href="#85">85</a>
<a href="#86" id="86">86</a>
<a href="#87" id="87">87</a>
<a id="88" href="#88">88</a>
<a href="#89" id="89">89</a>
<a id="90" href="#90">90</a>
<a href="#91" id="91">91</a>
<a href="#92" id="92">92</a>
<a href="#93" id="93">93</a>
<a id="94" href="#94">94</a>
<a href="#95" id="95">95</a>
<a href="#96" id="96">96</a>
<a id="97" href="#97">97</a>
<a id="98" href="#98">98</a>
<a href="#99" id="99">99</a>
<a href="#100" id="100">100</a>
<a id="101" href="#101">101</a>
<a id="102" href="#102">102</a>
<a id="103" href="#103">103</a>
<a href="#104" id="104">104</a>
<a href="#105" id="105">105</a>
<a href="#106" id="106">106</a>
<a id="107" href="#107">107</a>
<a href="#108" id="108">108</a>
<a href="#109" id="109">109</a>
<a href="#110" id="110">110</a>
<a href="#111" id="111">111</a>
<a href="#112" id="112">112</a>
<a href="#113" id="113">113</a>
<a href="#114" id="114">114</a>
<a href="#115" id="115">115</a>
<a href="#116" id="116">116</a>
<a href="#117" id="117">117</a>
<a href="#118" id="118">118</a>
<a href="#119" id="119">119</a>
<a href="#120" id="120">120</a>
<a id="121" href="#121">121</a>
<a href="#122" id="122">122</a>
<a id="123" href="#123">123</a>
<a id="124" href="#124">124</a>
<a href="#125" id="125">125</a>
<a id="126" href="#126">126</a>
<a href="#127" id="127">127</a>
<a href="#128" id="128">128</a>
<a href="#129" id="129">129</a>
<a href="#130" id="130">130</a>
<a id="131" href="#131">131</a>
<a href="#132" id="132">132</a>
<a href="#133" id="133">133</a>
<a href="#134" id="134">134</a>
<a href="#135" id="135">135</a>
<a href="#136" id="136">136</a>
<a id="137" href="#137">137</a>
<a id="138" href="#138">138</a>
<a id="139" href="#139">139</a>
<a href="#140" id="140">140</a>
<a href="#141" id="141">141</a>
<a id="142" href="#142">142</a>
<a id="143" href="#143">143</a>
<a href="#144" id="144">144</a>
<a href="#145" id="145">145</a>
<a href="#146" id="146">146</a>
<a id="147" href="#147">147</a>
<a id="148" href="#148">148</a>
<a href="#149" id="149">149</a>
<a href="#150" id="150">150</a>
<a href="#151" id="151">151</a>
<a href="#152" id="152">152</a>
<a href="#153" id="153">153</a>
<a href="#154" id="154">154</a>
<a id="155" href="#155">155</a>
<a id="156" href="#156">156</a>
<a id="157" href="#157">157</a>
<a href="#158" id="158">158</a>
<a id="159" href="#159">159</a>
<a id="160" href="#160">160</a>
<a href="#161" id="161">161</a>
<a href="#162" id="162">162</a>
<a id="163" href="#163">163</a>
<a href="#164" id="164">164</a>
<a href="#165" id="165">165</a>
<a href="#166" id="166">166</a>
<a href="#167" id="167">167</a>
<a href="#168" id="168">168</a>
<a id="169" href="#169">169</a>
<a href="#170" id="170">170</a>
<a href="#171" id="171">171</a>
<a id="172" href="#172">172</a>
</pre></div><pre class="rust"><code><span class="doccomment">//! # Travvy's Project Manager (`tpm`)
//!
//! `tpm` is a simple command-line project manager that I made to help me organize
//! and manage my projects efficiently. It provides a user-friendly interface for
//! adding, listing, editing, and deleting projects, as well as opening projects
//! in the terminal or your default editor.
//!
//! ![tpm-demo]
//!
//! ## Features
//!
//! - Interactive mode: By default, `tpm` starts in interactive mode, which allows
//!   you to perform actions on your projects using a simple command-line interface.
//!
//! - Add a new project: You can easily add a new project by providing a name and
//!   path. `tpm` will create a project entry and save it for future reference.
//!
//! - List all projects: `tpm` allows you to view a list of all your projects.
//!   You can select a project to perform various actions on it.
//!
//! - Edit a project: If you need to update the name or path of a project, `tpm`
//!   provides an interface to edit the project details.
//!
//! - Delete a project: If a project is no longer needed, you can delete it from
//!   `tpm`. You can select multiple projects to delete at once.
//!
//! - Open a project: `tpm` allows you to open a project in either the terminal
//!   or your default editor. This makes it easy to navigate to the project
//!   directory or open project files for editing.
//!
//! ## Installation
//!
//! ### Pre-built Binaries
//!
//! Pre-built binaries are available for Linux, macOS, and Windows. You can
//! download the latest release from the [releases page].
//!
//! ### From Source
//!
//! To install `tpm` from source, follow these steps:
//!
//! 1. Make sure you have [CrabLang] (or R\*st) installed on your system. If not,
//!    you can install it from the [official CrabLang repo].
//!
//! 2. Install the `tpm` executable:
//!
//!    ```shell
//!    crabgo install --git https://github.com/trvswgnr/travvy-project-manager.git
//!    ```
//!
//! ## Usage
//!
//! `tpm` provides a simple and intuitive command-line interface. You can start
//! it in interactive mode by running:
//!
//! ```shell
//! tpm
//! ```
//!
//! You can also pass in subcommands and arguments directly. Here are some
//! examples of how to use `tpm`:
//!
//! - Add a project (from an existing directory):
//!
//!   ```shell
//!   tpm add # will prompt for name and path
//!   # or
//!   tpm add my-project path/to/my/project
//!   # or
//!   tpm add my-project # path will default to the current working directory
//!   ```
//!
//!   **Note:** If you do not provide a path, `tpm` will default to the path of
//!   the current working directory. If you do not provide a name, `tpm` will use
//!   the name of the directory.
//!
//! - Open a project:
//!
//!   ```shell
//!   tpm open my-project
//!   ```
//!
//! - List all projects:
//!
//!   ```shell
//!   tpm list
//!   ```
//!
//! - Edit a project:
//!
//!   ```shell
//!   tpm edit my-project
//!   ```
//!
//! - Delete a project:
//!
//!   ```shell
//!   tpm delete my-project
//!   ```
//!
//! - Create a new project:
//!
//!   ```shell
//!   tpm new # will prompt for name and path
//!   ```
//!   **Note:** This will create a new project folder in the tpm config directory.
//!   if you want to create a new project from an existing directory, use `tpm add`.
//!
//! For more information on available commands and options, you can use the `--help` flag:
//!
//! ```shell
//! tpm --help
//! ```
//!
//! ## Configuration
//!
//! `tpm` stores project information in a JSON file located at
//! `~/.config/tpm/projects.json` (or the home directory if .config does not exist).
//! You can manually edit this file if needed, but it is recommended to use
//! `tpm`'s built-in commands for adding, editing, and deleting projects.
//!
//! ## Contributing
//!
//! If you would like to contribute to `tpm`, feel free to fork the repository
//! and submit a pull request. You can also open issues for bug reports
//! or feature requests.
//!
//! When contributing, please follow the existing code style and conventions.
//! Make sure to test your changes thoroughly and provide appropriate documentation.
//!
//! ## License
//!
//! `tpm` is licensed under the MIT License. See the [LICENSE] file
//! for more details.
//!
//! ## Acknowledgements
//!
//! `tpm` makes use of the following open-source libraries:
//!
//! - [clap] - Command-line argument parsing
//! - [serde] - Serialization and deserialization framework
//! - [serde_json] - JSON support for serde
//! - [dialoguer]- User-friendly terminal user interface
//! - [lazy_static] - Lazily evaluated statics for Rust
//!
//! ## Contact
//!
//! If you have any questions or suggestions regarding `tpm`, you can reach out
//! to the project maintainer at [dev@travisaw.com](mailto:dev@travisaw.com).
//!
//! ---
//!
//! Thanks for checking this out! I hope you find it useful for managing your
//! projects. If you have any feedback, please let me know.
//!
//! [clap]: https://crates.io/crates/clap
//! [serde]: https://crates.io/crates/serde
//! [serde_json]: https://crates.io/crates/serde_json
//! [dialoguer]: https://crates.io/crates/dialoguer
//! [lazy_static]: https://crates.io/crates/lazy_static
//! [CrabLang]: https://crablang.org
//! [official CrabLang repo]: https://github.com/crablang/crab
//! [tpm-demo]: https://github.com/trvswgnr/travvy-project-manager/assets/8974888/119cc19f-4b4f-4d08-9bc0-fba8cc463707
//! [releases page]: https://github.com/trvswgnr/travvy-project-manager/releases
//! [LICENSE]: https://github.com/trvswgnr/travvy-project-manager/blob/main/LICENSE
</span><span class="kw">use </span>tpm_lib::{get_matches, handler};

<span class="kw">fn </span>main() {
    <span class="kw">let </span>args = std::env::args();
    <span class="kw">let </span>matches = get_matches(args);
    handler(<span class="kw-2">&amp;</span>matches);
}
</code></pre></div></section>