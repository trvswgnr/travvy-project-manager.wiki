<div class="example-wrap"><div data-nosnippet=""><pre class="src-line-numbers"><a href="#1" id="1">1</a>
<a id="2" href="#2">2</a>
<a href="#3" id="3">3</a>
<a id="4" href="#4">4</a>
<a href="#5" id="5">5</a>
<a href="#6" id="6">6</a>
<a href="#7" id="7">7</a>
<a href="#8" id="8">8</a>
<a id="9" href="#9">9</a>
<a href="#10" id="10">10</a>
<a href="#11" id="11">11</a>
<a id="12" href="#12">12</a>
<a id="13" href="#13">13</a>
<a id="14" href="#14">14</a>
<a href="#15" id="15">15</a>
<a href="#16" id="16">16</a>
<a href="#17" id="17">17</a>
<a id="18" href="#18">18</a>
<a href="#19" id="19">19</a>
<a id="20" href="#20">20</a>
<a id="21" href="#21">21</a>
<a id="22" href="#22">22</a>
<a href="#23" id="23">23</a>
<a href="#24" id="24">24</a>
<a id="25" href="#25">25</a>
<a href="#26" id="26">26</a>
<a href="#27" id="27">27</a>
<a id="28" href="#28">28</a>
<a href="#29" id="29">29</a>
<a id="30" href="#30">30</a>
<a id="31" href="#31">31</a>
<a href="#32" id="32">32</a>
<a id="33" href="#33">33</a>
<a href="#34" id="34">34</a>
<a href="#35" id="35">35</a>
<a id="36" href="#36">36</a>
<a id="37" href="#37">37</a>
<a href="#38" id="38">38</a>
<a id="39" href="#39">39</a>
<a id="40" href="#40">40</a>
<a href="#41" id="41">41</a>
<a href="#42" id="42">42</a>
<a href="#43" id="43">43</a>
<a id="44" href="#44">44</a>
<a href="#45" id="45">45</a>
<a href="#46" id="46">46</a>
<a id="47" href="#47">47</a>
<a id="48" href="#48">48</a>
<a id="49" href="#49">49</a>
<a href="#50" id="50">50</a>
<a href="#51" id="51">51</a>
<a href="#52" id="52">52</a>
<a href="#53" id="53">53</a>
<a href="#54" id="54">54</a>
<a href="#55" id="55">55</a>
<a id="56" href="#56">56</a>
<a href="#57" id="57">57</a>
<a href="#58" id="58">58</a>
<a id="59" href="#59">59</a>
<a href="#60" id="60">60</a>
<a href="#61" id="61">61</a>
<a id="62" href="#62">62</a>
<a href="#63" id="63">63</a>
<a id="64" href="#64">64</a>
<a id="65" href="#65">65</a>
<a href="#66" id="66">66</a>
<a id="67" href="#67">67</a>
<a id="68" href="#68">68</a>
<a href="#69" id="69">69</a>
<a href="#70" id="70">70</a>
<a href="#71" id="71">71</a>
<a href="#72" id="72">72</a>
<a href="#73" id="73">73</a>
<a id="74" href="#74">74</a>
<a id="75" href="#75">75</a>
<a href="#76" id="76">76</a>
<a href="#77" id="77">77</a>
<a href="#78" id="78">78</a>
<a href="#79" id="79">79</a>
<a id="80" href="#80">80</a>
<a href="#81" id="81">81</a>
<a id="82" href="#82">82</a>
<a href="#83" id="83">83</a>
<a id="84" href="#84">84</a>
<a id="85" href="#85">85</a>
<a href="#86" id="86">86</a>
<a id="87" href="#87">87</a>
<a href="#88" id="88">88</a>
<a id="89" href="#89">89</a>
<a href="#90" id="90">90</a>
<a id="91" href="#91">91</a>
<a href="#92" id="92">92</a>
<a id="93" href="#93">93</a>
<a href="#94" id="94">94</a>
<a href="#95" id="95">95</a>
<a href="#96" id="96">96</a>
<a href="#97" id="97">97</a>
<a href="#98" id="98">98</a>
<a id="99" href="#99">99</a>
<a href="#100" id="100">100</a>
<a href="#101" id="101">101</a>
<a id="102" href="#102">102</a>
<a id="103" href="#103">103</a>
<a href="#104" id="104">104</a>
<a href="#105" id="105">105</a>
<a href="#106" id="106">106</a>
<a id="107" href="#107">107</a>
<a href="#108" id="108">108</a>
<a id="109" href="#109">109</a>
<a href="#110" id="110">110</a>
<a href="#111" id="111">111</a>
<a id="112" href="#112">112</a>
<a href="#113" id="113">113</a>
<a href="#114" id="114">114</a>
<a href="#115" id="115">115</a>
<a href="#116" id="116">116</a>
<a id="117" href="#117">117</a>
<a href="#118" id="118">118</a>
<a id="119" href="#119">119</a>
<a href="#120" id="120">120</a>
<a id="121" href="#121">121</a>
<a href="#122" id="122">122</a>
<a href="#123" id="123">123</a>
<a href="#124" id="124">124</a>
<a id="125" href="#125">125</a>
<a href="#126" id="126">126</a>
<a href="#127" id="127">127</a>
<a href="#128" id="128">128</a>
<a id="129" href="#129">129</a>
<a id="130" href="#130">130</a>
<a href="#131" id="131">131</a>
<a id="132" href="#132">132</a>
<a id="133" href="#133">133</a>
<a id="134" href="#134">134</a>
<a href="#135" id="135">135</a>
<a href="#136" id="136">136</a>
<a id="137" href="#137">137</a>
<a href="#138" id="138">138</a>
<a id="139" href="#139">139</a>
<a href="#140" id="140">140</a>
<a id="141" href="#141">141</a>
<a id="142" href="#142">142</a>
<a href="#143" id="143">143</a>
<a id="144" href="#144">144</a>
<a href="#145" id="145">145</a>
<a href="#146" id="146">146</a>
<a id="147" href="#147">147</a>
<a href="#148" id="148">148</a>
<a href="#149" id="149">149</a>
<a href="#150" id="150">150</a>
<a id="151" href="#151">151</a>
<a href="#152" id="152">152</a>
<a href="#153" id="153">153</a>
<a href="#154" id="154">154</a>
<a id="155" href="#155">155</a>
<a id="156" href="#156">156</a>
<a id="157" href="#157">157</a>
<a href="#158" id="158">158</a>
<a href="#159" id="159">159</a>
<a href="#160" id="160">160</a>
<a href="#161" id="161">161</a>
<a href="#162" id="162">162</a>
<a href="#163" id="163">163</a>
<a id="164" href="#164">164</a>
<a id="165" href="#165">165</a>
<a href="#166" id="166">166</a>
<a href="#167" id="167">167</a>
<a href="#168" id="168">168</a>
<a href="#169" id="169">169</a>
<a href="#170" id="170">170</a>
<a href="#171" id="171">171</a>
<a href="#172" id="172">172</a>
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
</code></pre></div>