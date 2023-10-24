<nav class="sub"><a href="../../tpm_lib/index.html" class="sub-logo-container"><img src="../../static.files/rust-logo-151179464ae7ed46.svg" class="rust-logo" alt="logo"></a><form class="search-form"><span></span><input placeholder="Click or press ‘S’ to search, ‘?’ for more options…" type="search" aria-label="Run search in the documentation" autocomplete="off" class="search-input" name="search" spellcheck="false"><div id="help-button" title="help" tabindex="-1"><a href="../../help.html">?</a></div><div id="settings-menu" tabindex="-1"><a href="../../settings.html" title="settings"><img height="22" alt="Change settings" src="../../static.files/wheel-7b819b6101059cd0.svg" width="22"></a></div></form></nav><section id="main-content" class="content"><div class="example-wrap"><div data-nosnippet=""><pre class="src-line-numbers"><a id="1" href="#1">1</a>
<a id="2" href="#2">2</a>
<a href="#3" id="3">3</a>
<a id="4" href="#4">4</a>
<a id="5" href="#5">5</a>
<a id="6" href="#6">6</a>
<a id="7" href="#7">7</a>
<a href="#8" id="8">8</a>
<a href="#9" id="9">9</a>
<a id="10" href="#10">10</a>
<a href="#11" id="11">11</a>
<a href="#12" id="12">12</a>
<a href="#13" id="13">13</a>
<a href="#14" id="14">14</a>
<a href="#15" id="15">15</a>
<a href="#16" id="16">16</a>
<a href="#17" id="17">17</a>
<a id="18" href="#18">18</a>
<a id="19" href="#19">19</a>
<a id="20" href="#20">20</a>
<a href="#21" id="21">21</a>
<a href="#22" id="22">22</a>
<a id="23" href="#23">23</a>
<a id="24" href="#24">24</a>
<a href="#25" id="25">25</a>
<a href="#26" id="26">26</a>
<a href="#27" id="27">27</a>
<a id="28" href="#28">28</a>
<a href="#29" id="29">29</a>
<a id="30" href="#30">30</a>
<a href="#31" id="31">31</a>
<a href="#32" id="32">32</a>
<a id="33" href="#33">33</a>
<a href="#34" id="34">34</a>
<a href="#35" id="35">35</a>
<a href="#36" id="36">36</a>
<a id="37" href="#37">37</a>
<a id="38" href="#38">38</a>
<a href="#39" id="39">39</a>
<a id="40" href="#40">40</a>
<a href="#41" id="41">41</a>
<a id="42" href="#42">42</a>
<a id="43" href="#43">43</a>
<a href="#44" id="44">44</a>
<a id="45" href="#45">45</a>
<a href="#46" id="46">46</a>
<a href="#47" id="47">47</a>
<a href="#48" id="48">48</a>
<a id="49" href="#49">49</a>
<a href="#50" id="50">50</a>
<a id="51" href="#51">51</a>
<a id="52" href="#52">52</a>
<a href="#53" id="53">53</a>
<a id="54" href="#54">54</a>
<a id="55" href="#55">55</a>
<a id="56" href="#56">56</a>
<a href="#57" id="57">57</a>
<a href="#58" id="58">58</a>
<a href="#59" id="59">59</a>
<a href="#60" id="60">60</a>
<a id="61" href="#61">61</a>
<a href="#62" id="62">62</a>
<a id="63" href="#63">63</a>
<a id="64" href="#64">64</a>
<a href="#65" id="65">65</a>
<a id="66" href="#66">66</a>
<a id="67" href="#67">67</a>
<a href="#68" id="68">68</a>
<a href="#69" id="69">69</a>
<a href="#70" id="70">70</a>
<a id="71" href="#71">71</a>
<a href="#72" id="72">72</a>
<a href="#73" id="73">73</a>
<a href="#74" id="74">74</a>
<a href="#75" id="75">75</a>
<a id="76" href="#76">76</a>
<a href="#77" id="77">77</a>
<a id="78" href="#78">78</a>
<a href="#79" id="79">79</a>
<a href="#80" id="80">80</a>
<a id="81" href="#81">81</a>
<a id="82" href="#82">82</a>
<a id="83" href="#83">83</a>
<a href="#84" id="84">84</a>
<a id="85" href="#85">85</a>
<a id="86" href="#86">86</a>
<a id="87" href="#87">87</a>
<a id="88" href="#88">88</a>
<a id="89" href="#89">89</a>
<a href="#90" id="90">90</a>
<a href="#91" id="91">91</a>
<a id="92" href="#92">92</a>
<a id="93" href="#93">93</a>
<a href="#94" id="94">94</a>
<a id="95" href="#95">95</a>
<a href="#96" id="96">96</a>
<a href="#97" id="97">97</a>
<a id="98" href="#98">98</a>
<a href="#99" id="99">99</a>
<a href="#100" id="100">100</a>
<a href="#101" id="101">101</a>
<a href="#102" id="102">102</a>
<a href="#103" id="103">103</a>
<a id="104" href="#104">104</a>
<a id="105" href="#105">105</a>
<a href="#106" id="106">106</a>
<a href="#107" id="107">107</a>
<a href="#108" id="108">108</a>
<a href="#109" id="109">109</a>
<a id="110" href="#110">110</a>
<a href="#111" id="111">111</a>
<a href="#112" id="112">112</a>
<a href="#113" id="113">113</a>
<a id="114" href="#114">114</a>
<a href="#115" id="115">115</a>
<a href="#116" id="116">116</a>
<a id="117" href="#117">117</a>
<a id="118" href="#118">118</a>
<a id="119" href="#119">119</a>
<a href="#120" id="120">120</a>
<a href="#121" id="121">121</a>
<a href="#122" id="122">122</a>
<a href="#123" id="123">123</a>
<a href="#124" id="124">124</a>
<a id="125" href="#125">125</a>
<a id="126" href="#126">126</a>
<a href="#127" id="127">127</a>
<a id="128" href="#128">128</a>
<a id="129" href="#129">129</a>
<a href="#130" id="130">130</a>
<a href="#131" id="131">131</a>
<a id="132" href="#132">132</a>
<a href="#133" id="133">133</a>
<a href="#134" id="134">134</a>
<a id="135" href="#135">135</a>
<a href="#136" id="136">136</a>
<a id="137" href="#137">137</a>
<a id="138" href="#138">138</a>
<a href="#139" id="139">139</a>
<a id="140" href="#140">140</a>
<a id="141" href="#141">141</a>
<a id="142" href="#142">142</a>
<a id="143" href="#143">143</a>
<a href="#144" id="144">144</a>
<a id="145" href="#145">145</a>
<a id="146" href="#146">146</a>
<a href="#147" id="147">147</a>
<a id="148" href="#148">148</a>
<a href="#149" id="149">149</a>
<a href="#150" id="150">150</a>
<a href="#151" id="151">151</a>
<a href="#152" id="152">152</a>
<a id="153" href="#153">153</a>
<a id="154" href="#154">154</a>
<a id="155" href="#155">155</a>
<a href="#156" id="156">156</a>
<a id="157" href="#157">157</a>
<a id="158" href="#158">158</a>
<a href="#159" id="159">159</a>
<a href="#160" id="160">160</a>
<a href="#161" id="161">161</a>
<a id="162" href="#162">162</a>
<a href="#163" id="163">163</a>
<a href="#164" id="164">164</a>
<a id="165" href="#165">165</a>
<a href="#166" id="166">166</a>
<a id="167" href="#167">167</a>
<a href="#168" id="168">168</a>
<a href="#169" id="169">169</a>
<a href="#170" id="170">170</a>
<a href="#171" id="171">171</a>
<a href="#172" id="172">172</a>
<a href="#173" id="173">173</a>
<a id="174" href="#174">174</a>
<a id="175" href="#175">175</a>
<a id="176" href="#176">176</a>
<a href="#177" id="177">177</a>
<a href="#178" id="178">178</a>
<a href="#179" id="179">179</a>
<a href="#180" id="180">180</a>
<a id="181" href="#181">181</a>
<a id="182" href="#182">182</a>
<a href="#183" id="183">183</a>
<a id="184" href="#184">184</a>
<a href="#185" id="185">185</a>
<a href="#186" id="186">186</a>
<a id="187" href="#187">187</a>
<a id="188" href="#188">188</a>
<a id="189" href="#189">189</a>
<a href="#190" id="190">190</a>
<a id="191" href="#191">191</a>
<a href="#192" id="192">192</a>
<a href="#193" id="193">193</a>
<a href="#194" id="194">194</a>
<a href="#195" id="195">195</a>
<a id="196" href="#196">196</a>
<a href="#197" id="197">197</a>
<a id="198" href="#198">198</a>
<a href="#199" id="199">199</a>
<a href="#200" id="200">200</a>
<a id="201" href="#201">201</a>
<a id="202" href="#202">202</a>
<a href="#203" id="203">203</a>
<a id="204" href="#204">204</a>
<a href="#205" id="205">205</a>
<a id="206" href="#206">206</a>
<a href="#207" id="207">207</a>
<a id="208" href="#208">208</a>
<a href="#209" id="209">209</a>
<a id="210" href="#210">210</a>
<a href="#211" id="211">211</a>
<a href="#212" id="212">212</a>
<a href="#213" id="213">213</a>
<a href="#214" id="214">214</a>
<a id="215" href="#215">215</a>
<a href="#216" id="216">216</a>
<a href="#217" id="217">217</a>
<a id="218" href="#218">218</a>
<a href="#219" id="219">219</a>
<a href="#220" id="220">220</a>
<a href="#221" id="221">221</a>
<a id="222" href="#222">222</a>
<a href="#223" id="223">223</a>
<a id="224" href="#224">224</a>
<a href="#225" id="225">225</a>
<a href="#226" id="226">226</a>
<a href="#227" id="227">227</a>
<a href="#228" id="228">228</a>
<a href="#229" id="229">229</a>
<a href="#230" id="230">230</a>
<a href="#231" id="231">231</a>
<a id="232" href="#232">232</a>
<a id="233" href="#233">233</a>
<a href="#234" id="234">234</a>
<a id="235" href="#235">235</a>
<a href="#236" id="236">236</a>
<a href="#237" id="237">237</a>
<a id="238" href="#238">238</a>
<a href="#239" id="239">239</a>
<a href="#240" id="240">240</a>
<a href="#241" id="241">241</a>
<a href="#242" id="242">242</a>
<a href="#243" id="243">243</a>
<a id="244" href="#244">244</a>
<a href="#245" id="245">245</a>
<a id="246" href="#246">246</a>
<a id="247" href="#247">247</a>
<a href="#248" id="248">248</a>
<a href="#249" id="249">249</a>
<a id="250" href="#250">250</a>
<a href="#251" id="251">251</a>
<a href="#252" id="252">252</a>
<a href="#253" id="253">253</a>
<a id="254" href="#254">254</a>
<a href="#255" id="255">255</a>
<a id="256" href="#256">256</a>
<a href="#257" id="257">257</a>
<a href="#258" id="258">258</a>
<a href="#259" id="259">259</a>
<a href="#260" id="260">260</a>
<a id="261" href="#261">261</a>
<a id="262" href="#262">262</a>
<a href="#263" id="263">263</a>
<a id="264" href="#264">264</a>
<a href="#265" id="265">265</a>
<a href="#266" id="266">266</a>
<a href="#267" id="267">267</a>
<a href="#268" id="268">268</a>
<a id="269" href="#269">269</a>
<a href="#270" id="270">270</a>
<a href="#271" id="271">271</a>
<a id="272" href="#272">272</a>
<a id="273" href="#273">273</a>
<a id="274" href="#274">274</a>
<a id="275" href="#275">275</a>
<a id="276" href="#276">276</a>
<a id="277" href="#277">277</a>
<a href="#278" id="278">278</a>
<a href="#279" id="279">279</a>
<a id="280" href="#280">280</a>
<a id="281" href="#281">281</a>
<a href="#282" id="282">282</a>
<a href="#283" id="283">283</a>
<a href="#284" id="284">284</a>
<a id="285" href="#285">285</a>
<a href="#286" id="286">286</a>
<a href="#287" id="287">287</a>
<a id="288" href="#288">288</a>
<a href="#289" id="289">289</a>
<a id="290" href="#290">290</a>
<a href="#291" id="291">291</a>
<a href="#292" id="292">292</a>
<a href="#293" id="293">293</a>
<a id="294" href="#294">294</a>
<a id="295" href="#295">295</a>
<a href="#296" id="296">296</a>
<a href="#297" id="297">297</a>
<a href="#298" id="298">298</a>
<a href="#299" id="299">299</a>
<a href="#300" id="300">300</a>
<a id="301" href="#301">301</a>
<a id="302" href="#302">302</a>
<a href="#303" id="303">303</a>
<a href="#304" id="304">304</a>
<a href="#305" id="305">305</a>
<a id="306" href="#306">306</a>
<a href="#307" id="307">307</a>
<a href="#308" id="308">308</a>
<a href="#309" id="309">309</a>
<a href="#310" id="310">310</a>
<a href="#311" id="311">311</a>
<a id="312" href="#312">312</a>
<a href="#313" id="313">313</a>
<a href="#314" id="314">314</a>
<a href="#315" id="315">315</a>
<a href="#316" id="316">316</a>
<a id="317" href="#317">317</a>
<a href="#318" id="318">318</a>
<a href="#319" id="319">319</a>
<a href="#320" id="320">320</a>
<a id="321" href="#321">321</a>
<a id="322" href="#322">322</a>
<a id="323" href="#323">323</a>
<a href="#324" id="324">324</a>
<a id="325" href="#325">325</a>
<a href="#326" id="326">326</a>
<a id="327" href="#327">327</a>
<a href="#328" id="328">328</a>
<a id="329" href="#329">329</a>
<a href="#330" id="330">330</a>
<a href="#331" id="331">331</a>
<a id="332" href="#332">332</a>
<a id="333" href="#333">333</a>
<a href="#334" id="334">334</a>
<a id="335" href="#335">335</a>
<a href="#336" id="336">336</a>
<a id="337" href="#337">337</a>
<a href="#338" id="338">338</a>
<a id="339" href="#339">339</a>
<a id="340" href="#340">340</a>
<a href="#341" id="341">341</a>
<a href="#342" id="342">342</a>
<a id="343" href="#343">343</a>
<a href="#344" id="344">344</a>
<a href="#345" id="345">345</a>
<a href="#346" id="346">346</a>
<a href="#347" id="347">347</a>
<a id="348" href="#348">348</a>
<a href="#349" id="349">349</a>
<a href="#350" id="350">350</a>
<a id="351" href="#351">351</a>
<a id="352" href="#352">352</a>
<a id="353" href="#353">353</a>
<a href="#354" id="354">354</a>
<a id="355" href="#355">355</a>
<a id="356" href="#356">356</a>
<a id="357" href="#357">357</a>
<a href="#358" id="358">358</a>
<a id="359" href="#359">359</a>
<a href="#360" id="360">360</a>
<a href="#361" id="361">361</a>
<a id="362" href="#362">362</a>
<a href="#363" id="363">363</a>
<a id="364" href="#364">364</a>
<a id="365" href="#365">365</a>
<a id="366" href="#366">366</a>
<a href="#367" id="367">367</a>
<a href="#368" id="368">368</a>
<a id="369" href="#369">369</a>
<a id="370" href="#370">370</a>
<a href="#371" id="371">371</a>
<a href="#372" id="372">372</a>
<a href="#373" id="373">373</a>
<a id="374" href="#374">374</a>
<a id="375" href="#375">375</a>
<a id="376" href="#376">376</a>
<a id="377" href="#377">377</a>
<a id="378" href="#378">378</a>
<a id="379" href="#379">379</a>
<a href="#380" id="380">380</a>
<a id="381" href="#381">381</a>
<a id="382" href="#382">382</a>
<a href="#383" id="383">383</a>
<a id="384" href="#384">384</a>
<a href="#385" id="385">385</a>
<a id="386" href="#386">386</a>
<a href="#387" id="387">387</a>
<a href="#388" id="388">388</a>
<a href="#389" id="389">389</a>
<a id="390" href="#390">390</a>
<a href="#391" id="391">391</a>
<a id="392" href="#392">392</a>
<a id="393" href="#393">393</a>
<a href="#394" id="394">394</a>
<a href="#395" id="395">395</a>
<a id="396" href="#396">396</a>
<a href="#397" id="397">397</a>
<a id="398" href="#398">398</a>
<a id="399" href="#399">399</a>
<a href="#400" id="400">400</a>
<a href="#401" id="401">401</a>
<a id="402" href="#402">402</a>
<a id="403" href="#403">403</a>
<a id="404" href="#404">404</a>
<a id="405" href="#405">405</a>
<a id="406" href="#406">406</a>
<a href="#407" id="407">407</a>
<a href="#408" id="408">408</a>
<a id="409" href="#409">409</a>
<a href="#410" id="410">410</a>
<a href="#411" id="411">411</a>
<a href="#412" id="412">412</a>
<a href="#413" id="413">413</a>
<a href="#414" id="414">414</a>
<a href="#415" id="415">415</a>
<a id="416" href="#416">416</a>
<a href="#417" id="417">417</a>
<a id="418" href="#418">418</a>
<a href="#419" id="419">419</a>
<a id="420" href="#420">420</a>
<a href="#421" id="421">421</a>
<a id="422" href="#422">422</a>
<a id="423" href="#423">423</a>
<a href="#424" id="424">424</a>
<a id="425" href="#425">425</a>
<a href="#426" id="426">426</a>
<a id="427" href="#427">427</a>
<a href="#428" id="428">428</a>
<a id="429" href="#429">429</a>
<a href="#430" id="430">430</a>
<a href="#431" id="431">431</a>
<a id="432" href="#432">432</a>
<a id="433" href="#433">433</a>
<a id="434" href="#434">434</a>
<a href="#435" id="435">435</a>
<a href="#436" id="436">436</a>
<a id="437" href="#437">437</a>
<a href="#438" id="438">438</a>
<a id="439" href="#439">439</a>
<a href="#440" id="440">440</a>
<a href="#441" id="441">441</a>
<a id="442" href="#442">442</a>
<a href="#443" id="443">443</a>
<a id="444" href="#444">444</a>
<a href="#445" id="445">445</a>
<a id="446" href="#446">446</a>
<a href="#447" id="447">447</a>
<a href="#448" id="448">448</a>
<a href="#449" id="449">449</a>
<a href="#450" id="450">450</a>
<a id="451" href="#451">451</a>
<a href="#452" id="452">452</a>
<a href="#453" id="453">453</a>
<a href="#454" id="454">454</a>
<a id="455" href="#455">455</a>
<a id="456" href="#456">456</a>
<a href="#457" id="457">457</a>
<a id="458" href="#458">458</a>
<a id="459" href="#459">459</a>
<a href="#460" id="460">460</a>
<a id="461" href="#461">461</a>
<a id="462" href="#462">462</a>
<a href="#463" id="463">463</a>
<a href="#464" id="464">464</a>
<a href="#465" id="465">465</a>
<a href="#466" id="466">466</a>
<a href="#467" id="467">467</a>
<a href="#468" id="468">468</a>
<a href="#469" id="469">469</a>
<a id="470" href="#470">470</a>
<a href="#471" id="471">471</a>
<a href="#472" id="472">472</a>
<a href="#473" id="473">473</a>
<a id="474" href="#474">474</a>
<a href="#475" id="475">475</a>
<a href="#476" id="476">476</a>
<a href="#477" id="477">477</a>
<a href="#478" id="478">478</a>
<a id="479" href="#479">479</a>
<a id="480" href="#480">480</a>
<a href="#481" id="481">481</a>
<a href="#482" id="482">482</a>
<a id="483" href="#483">483</a>
<a id="484" href="#484">484</a>
<a id="485" href="#485">485</a>
<a href="#486" id="486">486</a>
<a id="487" href="#487">487</a>
<a id="488" href="#488">488</a>
<a href="#489" id="489">489</a>
<a href="#490" id="490">490</a>
<a id="491" href="#491">491</a>
<a id="492" href="#492">492</a>
<a href="#493" id="493">493</a>
<a id="494" href="#494">494</a>
<a href="#495" id="495">495</a>
<a href="#496" id="496">496</a>
<a id="497" href="#497">497</a>
<a href="#498" id="498">498</a>
<a id="499" href="#499">499</a>
<a href="#500" id="500">500</a>
<a href="#501" id="501">501</a>
<a id="502" href="#502">502</a>
<a id="503" href="#503">503</a>
<a id="504" href="#504">504</a>
<a id="505" href="#505">505</a>
<a id="506" href="#506">506</a>
<a id="507" href="#507">507</a>
<a id="508" href="#508">508</a>
<a href="#509" id="509">509</a>
<a id="510" href="#510">510</a>
<a href="#511" id="511">511</a>
<a href="#512" id="512">512</a>
<a href="#513" id="513">513</a>
<a id="514" href="#514">514</a>
<a id="515" href="#515">515</a>
<a id="516" href="#516">516</a>
<a href="#517" id="517">517</a>
<a href="#518" id="518">518</a>
<a href="#519" id="519">519</a>
<a href="#520" id="520">520</a>
<a href="#521" id="521">521</a>
<a id="522" href="#522">522</a>
<a href="#523" id="523">523</a>
<a href="#524" id="524">524</a>
<a href="#525" id="525">525</a>
<a href="#526" id="526">526</a>
<a href="#527" id="527">527</a>
<a id="528" href="#528">528</a>
<a href="#529" id="529">529</a>
<a href="#530" id="530">530</a>
<a href="#531" id="531">531</a>
<a href="#532" id="532">532</a>
<a href="#533" id="533">533</a>
<a href="#534" id="534">534</a>
<a id="535" href="#535">535</a>
<a href="#536" id="536">536</a>
<a id="537" href="#537">537</a>
<a href="#538" id="538">538</a>
<a id="539" href="#539">539</a>
<a href="#540" id="540">540</a>
<a href="#541" id="541">541</a>
<a href="#542" id="542">542</a>
<a href="#543" id="543">543</a>
<a href="#544" id="544">544</a>
<a href="#545" id="545">545</a>
<a href="#546" id="546">546</a>
<a id="547" href="#547">547</a>
<a href="#548" id="548">548</a>
<a href="#549" id="549">549</a>
<a id="550" href="#550">550</a>
<a id="551" href="#551">551</a>
<a href="#552" id="552">552</a>
<a href="#553" id="553">553</a>
<a href="#554" id="554">554</a>
<a href="#555" id="555">555</a>
<a id="556" href="#556">556</a>
<a href="#557" id="557">557</a>
<a id="558" href="#558">558</a>
<a href="#559" id="559">559</a>
<a href="#560" id="560">560</a>
<a id="561" href="#561">561</a>
<a id="562" href="#562">562</a>
<a href="#563" id="563">563</a>
<a href="#564" id="564">564</a>
<a href="#565" id="565">565</a>
<a href="#566" id="566">566</a>
<a id="567" href="#567">567</a>
<a id="568" href="#568">568</a>
<a href="#569" id="569">569</a>
<a href="#570" id="570">570</a>
<a href="#571" id="571">571</a>
<a href="#572" id="572">572</a>
<a href="#573" id="573">573</a>
<a id="574" href="#574">574</a>
<a href="#575" id="575">575</a>
<a href="#576" id="576">576</a>
<a id="577" href="#577">577</a>
<a id="578" href="#578">578</a>
<a href="#579" id="579">579</a>
<a href="#580" id="580">580</a>
<a id="581" href="#581">581</a>
<a id="582" href="#582">582</a>
<a id="583" href="#583">583</a>
<a href="#584" id="584">584</a>
<a id="585" href="#585">585</a>
<a href="#586" id="586">586</a>
<a href="#587" id="587">587</a>
<a href="#588" id="588">588</a>
<a id="589" href="#589">589</a>
<a href="#590" id="590">590</a>
<a href="#591" id="591">591</a>
<a id="592" href="#592">592</a>
<a href="#593" id="593">593</a>
<a href="#594" id="594">594</a>
<a id="595" href="#595">595</a>
<a href="#596" id="596">596</a>
<a id="597" href="#597">597</a>
<a id="598" href="#598">598</a>
<a id="599" href="#599">599</a>
<a href="#600" id="600">600</a>
<a id="601" href="#601">601</a>
<a href="#602" id="602">602</a>
<a href="#603" id="603">603</a>
<a href="#604" id="604">604</a>
<a href="#605" id="605">605</a>
<a id="606" href="#606">606</a>
<a href="#607" id="607">607</a>
<a href="#608" id="608">608</a>
<a href="#609" id="609">609</a>
<a id="610" href="#610">610</a>
<a href="#611" id="611">611</a>
<a href="#612" id="612">612</a>
<a id="613" href="#613">613</a>
<a href="#614" id="614">614</a>
<a href="#615" id="615">615</a>
<a id="616" href="#616">616</a>
<a href="#617" id="617">617</a>
<a id="618" href="#618">618</a>
<a href="#619" id="619">619</a>
<a href="#620" id="620">620</a>
<a href="#621" id="621">621</a>
<a id="622" href="#622">622</a>
<a href="#623" id="623">623</a>
<a id="624" href="#624">624</a>
<a href="#625" id="625">625</a>
<a href="#626" id="626">626</a>
<a id="627" href="#627">627</a>
<a id="628" href="#628">628</a>
<a id="629" href="#629">629</a>
<a id="630" href="#630">630</a>
<a id="631" href="#631">631</a>
<a id="632" href="#632">632</a>
<a id="633" href="#633">633</a>
<a href="#634" id="634">634</a>
<a href="#635" id="635">635</a>
<a id="636" href="#636">636</a>
<a id="637" href="#637">637</a>
<a id="638" href="#638">638</a>
<a href="#639" id="639">639</a>
<a id="640" href="#640">640</a>
<a id="641" href="#641">641</a>
<a id="642" href="#642">642</a>
<a href="#643" id="643">643</a>
<a href="#644" id="644">644</a>
<a href="#645" id="645">645</a>
<a href="#646" id="646">646</a>
<a id="647" href="#647">647</a>
<a href="#648" id="648">648</a>
<a id="649" href="#649">649</a>
<a href="#650" id="650">650</a>
<a href="#651" id="651">651</a>
<a href="#652" id="652">652</a>
<a href="#653" id="653">653</a>
<a href="#654" id="654">654</a>
<a id="655" href="#655">655</a>
<a id="656" href="#656">656</a>
<a href="#657" id="657">657</a>
<a href="#658" id="658">658</a>
<a href="#659" id="659">659</a>
<a id="660" href="#660">660</a>
<a href="#661" id="661">661</a>
<a id="662" href="#662">662</a>
<a href="#663" id="663">663</a>
<a id="664" href="#664">664</a>
<a id="665" href="#665">665</a>
<a href="#666" id="666">666</a>
<a id="667" href="#667">667</a>
<a href="#668" id="668">668</a>
<a href="#669" id="669">669</a>
<a href="#670" id="670">670</a>
<a id="671" href="#671">671</a>
<a id="672" href="#672">672</a>
<a href="#673" id="673">673</a>
<a href="#674" id="674">674</a>
<a id="675" href="#675">675</a>
<a href="#676" id="676">676</a>
<a href="#677" id="677">677</a>
<a id="678" href="#678">678</a>
<a id="679" href="#679">679</a>
<a href="#680" id="680">680</a>
<a href="#681" id="681">681</a>
<a href="#682" id="682">682</a>
<a id="683" href="#683">683</a>
<a id="684" href="#684">684</a>
<a id="685" href="#685">685</a>
<a href="#686" id="686">686</a>
<a href="#687" id="687">687</a>
<a id="688" href="#688">688</a>
<a href="#689" id="689">689</a>
<a href="#690" id="690">690</a>
<a href="#691" id="691">691</a>
<a href="#692" id="692">692</a>
<a id="693" href="#693">693</a>
<a id="694" href="#694">694</a>
<a id="695" href="#695">695</a>
<a id="696" href="#696">696</a>
<a href="#697" id="697">697</a>
<a id="698" href="#698">698</a>
<a href="#699" id="699">699</a>
<a id="700" href="#700">700</a>
<a id="701" href="#701">701</a>
<a id="702" href="#702">702</a>
<a id="703" href="#703">703</a>
<a href="#704" id="704">704</a>
<a href="#705" id="705">705</a>
<a href="#706" id="706">706</a>
<a id="707" href="#707">707</a>
<a id="708" href="#708">708</a>
<a href="#709" id="709">709</a>
<a href="#710" id="710">710</a>
<a href="#711" id="711">711</a>
<a href="#712" id="712">712</a>
<a href="#713" id="713">713</a>
<a id="714" href="#714">714</a>
<a href="#715" id="715">715</a>
<a href="#716" id="716">716</a>
<a id="717" href="#717">717</a>
<a id="718" href="#718">718</a>
<a href="#719" id="719">719</a>
<a id="720" href="#720">720</a>
<a id="721" href="#721">721</a>
<a href="#722" id="722">722</a>
<a href="#723" id="723">723</a>
<a id="724" href="#724">724</a>
<a id="725" href="#725">725</a>
<a href="#726" id="726">726</a>
<a href="#727" id="727">727</a>
<a href="#728" id="728">728</a>
<a id="729" href="#729">729</a>
<a href="#730" id="730">730</a>
<a id="731" href="#731">731</a>
<a id="732" href="#732">732</a>
<a id="733" href="#733">733</a>
<a href="#734" id="734">734</a>
<a id="735" href="#735">735</a>
<a id="736" href="#736">736</a>
<a id="737" href="#737">737</a>
<a href="#738" id="738">738</a>
<a id="739" href="#739">739</a>
<a id="740" href="#740">740</a>
<a id="741" href="#741">741</a>
<a href="#742" id="742">742</a>
<a href="#743" id="743">743</a>
<a href="#744" id="744">744</a>
<a id="745" href="#745">745</a>
<a href="#746" id="746">746</a>
<a href="#747" id="747">747</a>
<a href="#748" id="748">748</a>
<a href="#749" id="749">749</a>
<a id="750" href="#750">750</a>
<a id="751" href="#751">751</a>
<a id="752" href="#752">752</a>
<a id="753" href="#753">753</a>
<a id="754" href="#754">754</a>
<a id="755" href="#755">755</a>
<a id="756" href="#756">756</a>
<a id="757" href="#757">757</a>
<a id="758" href="#758">758</a>
<a id="759" href="#759">759</a>
<a id="760" href="#760">760</a>
<a href="#761" id="761">761</a>
<a href="#762" id="762">762</a>
<a id="763" href="#763">763</a>
<a href="#764" id="764">764</a>
<a href="#765" id="765">765</a>
<a href="#766" id="766">766</a>
<a href="#767" id="767">767</a>
<a id="768" href="#768">768</a>
<a href="#769" id="769">769</a>
<a id="770" href="#770">770</a>
<a id="771" href="#771">771</a>
<a id="772" href="#772">772</a>
<a id="773" href="#773">773</a>
<a id="774" href="#774">774</a>
<a href="#775" id="775">775</a>
<a id="776" href="#776">776</a>
<a href="#777" id="777">777</a>
<a href="#778" id="778">778</a>
<a id="779" href="#779">779</a>
<a id="780" href="#780">780</a>
<a id="781" href="#781">781</a>
<a href="#782" id="782">782</a>
<a id="783" href="#783">783</a>
<a href="#784" id="784">784</a>
<a href="#785" id="785">785</a>
<a id="786" href="#786">786</a>
<a href="#787" id="787">787</a>
<a href="#788" id="788">788</a>
<a href="#789" id="789">789</a>
<a id="790" href="#790">790</a>
<a id="791" href="#791">791</a>
<a href="#792" id="792">792</a>
<a id="793" href="#793">793</a>
<a id="794" href="#794">794</a>
<a id="795" href="#795">795</a>
<a href="#796" id="796">796</a>
<a href="#797" id="797">797</a>
<a id="798" href="#798">798</a>
<a id="799" href="#799">799</a>
<a href="#800" id="800">800</a>
<a id="801" href="#801">801</a>
<a id="802" href="#802">802</a>
<a href="#803" id="803">803</a>
<a id="804" href="#804">804</a>
<a href="#805" id="805">805</a>
<a href="#806" id="806">806</a>
<a href="#807" id="807">807</a>
<a href="#808" id="808">808</a>
<a href="#809" id="809">809</a>
<a href="#810" id="810">810</a>
<a href="#811" id="811">811</a>
<a id="812" href="#812">812</a>
<a href="#813" id="813">813</a>
<a href="#814" id="814">814</a>
<a href="#815" id="815">815</a>
<a href="#816" id="816">816</a>
<a href="#817" id="817">817</a>
<a href="#818" id="818">818</a>
<a href="#819" id="819">819</a>
<a href="#820" id="820">820</a>
<a href="#821" id="821">821</a>
<a href="#822" id="822">822</a>
<a id="823" href="#823">823</a>
<a href="#824" id="824">824</a>
<a href="#825" id="825">825</a>
<a href="#826" id="826">826</a>
<a href="#827" id="827">827</a>
<a href="#828" id="828">828</a>
<a href="#829" id="829">829</a>
<a id="830" href="#830">830</a>
<a href="#831" id="831">831</a>
<a id="832" href="#832">832</a>
<a href="#833" id="833">833</a>
<a href="#834" id="834">834</a>
<a href="#835" id="835">835</a>
<a href="#836" id="836">836</a>
<a href="#837" id="837">837</a>
<a href="#838" id="838">838</a>
<a id="839" href="#839">839</a>
<a id="840" href="#840">840</a>
<a id="841" href="#841">841</a>
<a id="842" href="#842">842</a>
<a href="#843" id="843">843</a>
<a href="#844" id="844">844</a>
<a id="845" href="#845">845</a>
<a id="846" href="#846">846</a>
<a id="847" href="#847">847</a>
<a id="848" href="#848">848</a>
<a href="#849" id="849">849</a>
<a id="850" href="#850">850</a>
<a href="#851" id="851">851</a>
<a href="#852" id="852">852</a>
<a href="#853" id="853">853</a>
<a href="#854" id="854">854</a>
<a href="#855" id="855">855</a>
<a href="#856" id="856">856</a>
<a href="#857" id="857">857</a>
<a href="#858" id="858">858</a>
<a href="#859" id="859">859</a>
<a href="#860" id="860">860</a>
<a href="#861" id="861">861</a>
<a id="862" href="#862">862</a>
<a id="863" href="#863">863</a>
<a href="#864" id="864">864</a>
<a href="#865" id="865">865</a>
<a href="#866" id="866">866</a>
<a id="867" href="#867">867</a>
<a href="#868" id="868">868</a>
<a id="869" href="#869">869</a>
<a href="#870" id="870">870</a>
<a href="#871" id="871">871</a>
<a href="#872" id="872">872</a>
<a id="873" href="#873">873</a>
<a id="874" href="#874">874</a>
<a href="#875" id="875">875</a>
<a href="#876" id="876">876</a>
<a href="#877" id="877">877</a>
<a href="#878" id="878">878</a>
<a id="879" href="#879">879</a>
<a href="#880" id="880">880</a>
<a href="#881" id="881">881</a>
<a id="882" href="#882">882</a>
<a id="883" href="#883">883</a>
<a id="884" href="#884">884</a>
<a id="885" href="#885">885</a>
<a id="886" href="#886">886</a>
<a href="#887" id="887">887</a>
<a href="#888" id="888">888</a>
<a href="#889" id="889">889</a>
<a href="#890" id="890">890</a>
<a id="891" href="#891">891</a>
<a href="#892" id="892">892</a>
<a href="#893" id="893">893</a>
<a id="894" href="#894">894</a>
<a href="#895" id="895">895</a>
<a id="896" href="#896">896</a>
<a href="#897" id="897">897</a>
<a href="#898" id="898">898</a>
<a href="#899" id="899">899</a>
<a href="#900" id="900">900</a>
<a id="901" href="#901">901</a>
<a href="#902" id="902">902</a>
<a id="903" href="#903">903</a>
<a id="904" href="#904">904</a>
<a href="#905" id="905">905</a>
<a href="#906" id="906">906</a>
<a id="907" href="#907">907</a>
<a href="#908" id="908">908</a>
<a href="#909" id="909">909</a>
<a href="#910" id="910">910</a>
<a href="#911" id="911">911</a>
<a href="#912" id="912">912</a>
<a id="913" href="#913">913</a>
<a href="#914" id="914">914</a>
<a href="#915" id="915">915</a>
<a id="916" href="#916">916</a>
<a href="#917" id="917">917</a>
<a href="#918" id="918">918</a>
<a id="919" href="#919">919</a>
<a href="#920" id="920">920</a>
<a id="921" href="#921">921</a>
<a id="922" href="#922">922</a>
<a href="#923" id="923">923</a>
<a id="924" href="#924">924</a>
<a href="#925" id="925">925</a>
<a id="926" href="#926">926</a>
<a id="927" href="#927">927</a>
<a href="#928" id="928">928</a>
<a href="#929" id="929">929</a>
<a href="#930" id="930">930</a>
<a href="#931" id="931">931</a>
<a id="932" href="#932">932</a>
<a id="933" href="#933">933</a>
<a id="934" href="#934">934</a>
<a id="935" href="#935">935</a>
<a href="#936" id="936">936</a>
<a href="#937" id="937">937</a>
<a href="#938" id="938">938</a>
<a href="#939" id="939">939</a>
<a id="940" href="#940">940</a>
<a id="941" href="#941">941</a>
<a href="#942" id="942">942</a>
<a href="#943" id="943">943</a>
<a href="#944" id="944">944</a>
<a id="945" href="#945">945</a>
<a href="#946" id="946">946</a>
<a id="947" href="#947">947</a>
<a id="948" href="#948">948</a>
<a id="949" href="#949">949</a>
<a id="950" href="#950">950</a>
<a id="951" href="#951">951</a>
<a href="#952" id="952">952</a>
<a href="#953" id="953">953</a>
<a id="954" href="#954">954</a>
<a id="955" href="#955">955</a>
<a id="956" href="#956">956</a>
<a id="957" href="#957">957</a>
<a id="958" href="#958">958</a>
<a href="#959" id="959">959</a>
<a id="960" href="#960">960</a>
<a href="#961" id="961">961</a>
<a href="#962" id="962">962</a>
<a href="#963" id="963">963</a>
<a href="#964" id="964">964</a>
<a id="965" href="#965">965</a>
<a href="#966" id="966">966</a>
<a id="967" href="#967">967</a>
<a href="#968" id="968">968</a>
<a href="#969" id="969">969</a>
<a href="#970" id="970">970</a>
<a id="971" href="#971">971</a>
<a href="#972" id="972">972</a>
<a id="973" href="#973">973</a>
<a href="#974" id="974">974</a>
<a id="975" href="#975">975</a>
<a id="976" href="#976">976</a>
<a href="#977" id="977">977</a>
<a id="978" href="#978">978</a>
<a href="#979" id="979">979</a>
<a href="#980" id="980">980</a>
<a id="981" href="#981">981</a>
<a href="#982" id="982">982</a>
<a href="#983" id="983">983</a>
<a href="#984" id="984">984</a>
<a href="#985" id="985">985</a>
<a id="986" href="#986">986</a>
<a id="987" href="#987">987</a>
<a href="#988" id="988">988</a>
<a href="#989" id="989">989</a>
<a id="990" href="#990">990</a>
<a id="991" href="#991">991</a>
<a href="#992" id="992">992</a>
<a href="#993" id="993">993</a>
<a id="994" href="#994">994</a>
<a href="#995" id="995">995</a>
<a id="996" href="#996">996</a>
<a id="997" href="#997">997</a>
<a href="#998" id="998">998</a>
<a href="#999" id="999">999</a>
<a href="#1000" id="1000">1000</a>
<a id="1001" href="#1001">1001</a>
<a id="1002" href="#1002">1002</a>
<a id="1003" href="#1003">1003</a>
<a href="#1004" id="1004">1004</a>
<a id="1005" href="#1005">1005</a>
<a href="#1006" id="1006">1006</a>
<a id="1007" href="#1007">1007</a>
<a id="1008" href="#1008">1008</a>
<a id="1009" href="#1009">1009</a>
<a href="#1010" id="1010">1010</a>
<a id="1011" href="#1011">1011</a>
<a id="1012" href="#1012">1012</a>
<a href="#1013" id="1013">1013</a>
<a href="#1014" id="1014">1014</a>
<a href="#1015" id="1015">1015</a>
<a id="1016" href="#1016">1016</a>
<a href="#1017" id="1017">1017</a>
<a href="#1018" id="1018">1018</a>
<a href="#1019" id="1019">1019</a>
<a id="1020" href="#1020">1020</a>
<a href="#1021" id="1021">1021</a>
<a href="#1022" id="1022">1022</a>
<a id="1023" href="#1023">1023</a>
<a href="#1024" id="1024">1024</a>
<a href="#1025" id="1025">1025</a>
<a href="#1026" id="1026">1026</a>
<a href="#1027" id="1027">1027</a>
<a href="#1028" id="1028">1028</a>
<a href="#1029" id="1029">1029</a>
<a id="1030" href="#1030">1030</a>
<a id="1031" href="#1031">1031</a>
<a id="1032" href="#1032">1032</a>
<a href="#1033" id="1033">1033</a>
<a href="#1034" id="1034">1034</a>
<a id="1035" href="#1035">1035</a>
<a id="1036" href="#1036">1036</a>
<a id="1037" href="#1037">1037</a>
<a href="#1038" id="1038">1038</a>
<a href="#1039" id="1039">1039</a>
<a href="#1040" id="1040">1040</a>
<a id="1041" href="#1041">1041</a>
<a href="#1042" id="1042">1042</a>
<a href="#1043" id="1043">1043</a>
<a id="1044" href="#1044">1044</a>
<a href="#1045" id="1045">1045</a>
<a href="#1046" id="1046">1046</a>
<a href="#1047" id="1047">1047</a>
<a id="1048" href="#1048">1048</a>
<a href="#1049" id="1049">1049</a>
<a href="#1050" id="1050">1050</a>
<a id="1051" href="#1051">1051</a>
<a href="#1052" id="1052">1052</a>
<a href="#1053" id="1053">1053</a>
<a id="1054" href="#1054">1054</a>
<a id="1055" href="#1055">1055</a>
<a href="#1056" id="1056">1056</a>
<a id="1057" href="#1057">1057</a>
<a id="1058" href="#1058">1058</a>
<a href="#1059" id="1059">1059</a>
<a href="#1060" id="1060">1060</a>
<a id="1061" href="#1061">1061</a>
<a id="1062" href="#1062">1062</a>
<a id="1063" href="#1063">1063</a>
<a id="1064" href="#1064">1064</a>
<a href="#1065" id="1065">1065</a>
<a id="1066" href="#1066">1066</a>
<a id="1067" href="#1067">1067</a>
<a id="1068" href="#1068">1068</a>
<a id="1069" href="#1069">1069</a>
<a href="#1070" id="1070">1070</a>
<a href="#1071" id="1071">1071</a>
<a id="1072" href="#1072">1072</a>
<a href="#1073" id="1073">1073</a>
<a id="1074" href="#1074">1074</a>
<a id="1075" href="#1075">1075</a>
<a id="1076" href="#1076">1076</a>
<a id="1077" href="#1077">1077</a>
<a id="1078" href="#1078">1078</a>
<a id="1079" href="#1079">1079</a>
<a id="1080" href="#1080">1080</a>
<a href="#1081" id="1081">1081</a>
<a href="#1082" id="1082">1082</a>
<a id="1083" href="#1083">1083</a>
<a id="1084" href="#1084">1084</a>
<a id="1085" href="#1085">1085</a>
<a href="#1086" id="1086">1086</a>
<a id="1087" href="#1087">1087</a>
<a id="1088" href="#1088">1088</a>
<a href="#1089" id="1089">1089</a>
<a href="#1090" id="1090">1090</a>
<a id="1091" href="#1091">1091</a>
<a href="#1092" id="1092">1092</a>
<a href="#1093" id="1093">1093</a>
<a href="#1094" id="1094">1094</a>
<a id="1095" href="#1095">1095</a>
<a href="#1096" id="1096">1096</a>
<a id="1097" href="#1097">1097</a>
<a href="#1098" id="1098">1098</a>
<a href="#1099" id="1099">1099</a>
<a id="1100" href="#1100">1100</a>
<a id="1101" href="#1101">1101</a>
<a href="#1102" id="1102">1102</a>
<a href="#1103" id="1103">1103</a>
<a href="#1104" id="1104">1104</a>
<a href="#1105" id="1105">1105</a>
<a id="1106" href="#1106">1106</a>
<a href="#1107" id="1107">1107</a>
<a href="#1108" id="1108">1108</a>
<a href="#1109" id="1109">1109</a>
<a href="#1110" id="1110">1110</a>
<a id="1111" href="#1111">1111</a>
<a id="1112" href="#1112">1112</a>
<a id="1113" href="#1113">1113</a>
<a href="#1114" id="1114">1114</a>
<a id="1115" href="#1115">1115</a>
<a href="#1116" id="1116">1116</a>
<a href="#1117" id="1117">1117</a>
<a href="#1118" id="1118">1118</a>
<a id="1119" href="#1119">1119</a>
<a href="#1120" id="1120">1120</a>
<a id="1121" href="#1121">1121</a>
<a href="#1122" id="1122">1122</a>
<a id="1123" href="#1123">1123</a>
<a id="1124" href="#1124">1124</a>
<a id="1125" href="#1125">1125</a>
<a href="#1126" id="1126">1126</a>
<a id="1127" href="#1127">1127</a>
<a href="#1128" id="1128">1128</a>
</pre></div><pre class="rust"><code><span class="doccomment">//! # Travvy's Project Manager Library (`tpm_lib`)
//!
//! `tpm_lib` serves as the core library for Travvy's Project Manager (`tpm`),
//! a command-line utility designed to streamline project management tasks such
//! as opening, creating, listing, editing, and deleting project entries.
//!
//! This library provides abstractions and utility functions to facilitate user
//! interaction and data manipulation.
//!
//! ## Primary Entities
//!
//! - [`Project`]: Represents a single project with attributes like name and path.
//! - [`Action`]: Enumerates the different actions that can be performed on projects.
//! - [`DynErr`]: Represents dynamic errors that can occur within the application.
//! - [`Dialogue&lt;'a&gt;`]: Abstraction for handling interactive dialogues.
//!
//! ## Features
//!
//! - **Interactive Mode**: A command-line interface for interactively managing projects.
//! - **Project Management**: Functions for adding, editing, and deleting project entries.
//! - **File Operations**: Functions for loading and saving project data from and to disk.
//!
//! ## Dependencies
//!
//! - [clap]- For command-line argument parsing.
//! - [serde]
//! - [serde_json] - For serialization and deserialization.
//! - [dialoguer] - For constructing interactive command-line interfaces.
//! - [lazy_static] - For lazily-evaluated statics.
//!
//! ## Usage
//!
//! This library is primarily intended to be used by the `tpm` binary, but it
//! exposes public interfaces that could be utilized in custom extensions or
//! other binaries.
//!
//! ```no_run
//! use tpm_lib::{load_projects, Action};
//!
//! let projects = load_projects();
//! // Custom logic here
//! ```
//!
//! For more examples and usage guidelines, refer to the
//! [README.md](https://github.com/trvswgnr/travvy-project-manager#readme).
//!
//! ## Contribute
//!
//! For contributing guidelines, please refer to the
//! [README.md](https://github.com/trvswgnr/travvy-project-manager#contributing).
//!
//! ## License
//!
//! This project is licensed under the MIT License - see the
//! [LICENSE](https://github.com/trvswgnr/travvy-project-manager/blob/main/LICENSE)
//! file for details.
//!
//! [`Project`]: crate::Project
//! [`Action`]: crate::Action
//! [`DynErr`]: crate::DynErr
//! [`Dialogue&lt;'a&gt;`]: crate::Dialogue
//! [clap]: https://crates.io/crates/clap
//! [serde]: https://crates.io/crates/serde
//! [serde_json]: https://crates.io/crates/serde_json
//! [dialoguer]: https://crates.io/crates/dialoguer
//! [lazy_static]: https://crates.io/crates/lazy_static
//!

</span><span class="kw">use </span>clap::{App, Arg, ArgMatches, SubCommand, ValueHint};
<span class="kw">use </span>dialoguer::{console, theme::ColorfulTheme, Confirm, Input, MultiSelect, Select};
<span class="kw">use </span>lazy_static::lazy_static;
<span class="kw">use </span>serde::{Deserialize, Serialize};
<span class="kw">use </span>std::{
    collections::HashSet,
    env,
    error::Error,
    ffi::OsString,
    fmt,
    fs::{<span class="self">self</span>, File},
    io::{<span class="self">self</span>, Read, Write},
    path::{Path, PathBuf},
    process::{<span class="self">self</span>, Command},
    sync::Mutex,
    time::{Duration, SystemTime},
};

<span class="macro">lazy_static! </span>{
    <span class="doccomment">/// A thread-safe lazily-evaluated static variable that holds a list of projects.
    </span><span class="kw">static </span><span class="kw-2">ref </span>PROJECTS: Mutex&lt;Vec&lt;Project&gt;&gt; = Mutex::new(load_projects_from_disk());
}

<span class="doccomment">/// A shared resource that tracks the number of visits to the home interface.
</span><span class="kw">pub static </span><span class="kw-2">mut </span>HOME_INTERFACE_VISITS: Mutex&lt;usize&gt; = Mutex::new(<span class="number">0</span>);

<span class="doccomment">/// Parses command line arguments and returns a struct containing the parsed values.
///
/// # Arguments
///
/// * `args` - Any value that can be converted into an iterator that yields
///   values that can be converted to `OsString`.
///            Usually this is `std::env::args()`.
///
/// # Examples
///
/// ```
/// use clap::ArgMatches;
/// use tpm_lib::get_matches;
///
/// let args = vec!["tpm", "add", "foo", "bar"];
/// let matches = get_matches(args);
///
/// assert_eq!(matches.subcommand_name(), Some("add"));
/// let add_matches = matches.subcommand_matches("add").unwrap();
/// assert_eq!(add_matches.value_of("project_name"), Some("foo"));
/// assert_eq!(add_matches.value_of("project_path"), Some("bar"));
/// assert_eq!(add_matches.value_of("name"), None);
/// ```
</span><span class="kw">pub fn </span>get_matches&lt;I, T&gt;(args: I) -&gt; ArgMatches
<span class="kw">where
    </span>I: IntoIterator&lt;Item = T&gt;,
    T: Into&lt;OsString&gt; + Clone,
{
    <span class="kw">let </span>about = <span class="string">"\n"</span>.to_string() + ABOUT;
    <span class="kw">let </span>app = App::new(
        WELCOME_SCREEN
            .lines()
            .skip(<span class="number">1</span>)
            .collect::&lt;Vec&lt;<span class="kw">_</span>&gt;&gt;()
            .join(<span class="string">"\n"</span>),
    )
    .version(VERSION)
    .long_version(VERSION)
    .about(about.as_str())
    .arg(
        Arg::with_name(<span class="string">"completions"</span>)
            .long(<span class="string">"completions"</span>)
            .value_name(<span class="string">"SHELL"</span>)
            .help(<span class="string">"Installs shell completions for the current user"</span>)
            .forbid_empty_values(<span class="bool-val">false</span>)
            .min_values(<span class="number">0</span>)
            .possible_values(VALID_SHELLS)
            .value_hint(ValueHint::Other)
            .required(<span class="bool-val">false</span>),
    )
    .subcommand(
        SubCommand::with_name(<span class="string">"add"</span>)
            .about(<span class="string">"Add a new project"</span>)
            .arg(Arg::from_usage(<span class="string">"&lt;project_name&gt; 'Project name'"</span>).required(<span class="bool-val">false</span>))
            .arg(Arg::from_usage(<span class="string">"&lt;project_path&gt; 'Project path'"</span>).required(<span class="bool-val">false</span>))
            .arg(
                Arg::with_name(<span class="string">"name"</span>)
                    .short(<span class="string">'n'</span>)
                    .takes_value(<span class="bool-val">true</span>)
                    .required(<span class="bool-val">false</span>),
            )
            .arg(
                Arg::with_name(<span class="string">"path"</span>)
                    .short(<span class="string">'p'</span>)
                    .takes_value(<span class="bool-val">true</span>)
                    .required(<span class="bool-val">false</span>),
            ),
    )
    .subcommand(SubCommand::with_name(<span class="string">"list"</span>).about(<span class="string">"List all projects"</span>))
    .subcommand(
        SubCommand::with_name(<span class="string">"delete"</span>)
            .about(<span class="string">"Delete a project"</span>)
            .arg(Arg::from_usage(<span class="string">"&lt;project_name&gt; 'Project name'"</span>).required(<span class="bool-val">false</span>))
            .arg(
                Arg::with_name(<span class="string">"name"</span>)
                    .short(<span class="string">'n'</span>)
                    .takes_value(<span class="bool-val">true</span>)
                    .required(<span class="bool-val">false</span>),
            ),
    )
    .subcommand(
        SubCommand::with_name(<span class="string">"edit"</span>)
            .about(<span class="string">"Edit a project"</span>)
            .arg(Arg::from_usage(<span class="string">"&lt;project_name&gt; 'Project name'"</span>).required(<span class="bool-val">false</span>))
            .arg(
                Arg::with_name(<span class="string">"name"</span>)
                    .short(<span class="string">'n'</span>)
                    .takes_value(<span class="bool-val">true</span>)
                    .required(<span class="bool-val">false</span>),
            ),
    )
    .subcommand(
        SubCommand::with_name(<span class="string">"open"</span>)
            .about(<span class="string">"Open a project"</span>)
            .arg(
                Arg::from_usage(<span class="string">"&lt;project_name&gt; 'Project name'"</span>)
                    .required(<span class="bool-val">false</span>)
                    .value_hint(ValueHint::Other),
            )
            .arg(
                Arg::with_name(<span class="string">"name"</span>)
                    .short(<span class="string">'n'</span>)
                    .takes_value(<span class="bool-val">true</span>)
                    .required(<span class="bool-val">false</span>),
            )
            .arg(
                Arg::with_name(<span class="string">"editor"</span>)
                    .help(<span class="string">"Open in editor instead of terminal"</span>)
                    .short(<span class="string">'e'</span>)
                    .takes_value(<span class="bool-val">false</span>)
                    .required(<span class="bool-val">false</span>),
            )
            .arg(
                Arg::with_name(<span class="string">"replace"</span>)
                    .help(<span class="string">"Replace current editor with project, instead of opening in a new window"</span>)
                    .short(<span class="string">'r'</span>)
                    .takes_value(<span class="bool-val">false</span>)
                    .required(<span class="bool-val">false</span>)
                    .requires(<span class="string">"editor"</span>),
            ),
    )
    .subcommand(
        SubCommand::with_name(<span class="string">"new"</span>)
            .about(<span class="string">"Create a new project"</span>)
            .arg(Arg::from_usage(<span class="string">"&lt;project_name&gt; 'Project name'"</span>).required(<span class="bool-val">false</span>))
            .arg(
                Arg::with_name(<span class="string">"name"</span>)
                    .short(<span class="string">'n'</span>)
                    .takes_value(<span class="bool-val">true</span>)
                    .required(<span class="bool-val">false</span>),
            ),
    )
    .get_matches_from(args);

    <span class="kw">let </span>m = app.subcommand_name();
    <span class="macro">println!</span>(<span class="string">"m: {:?}"</span>, m);
    <span class="kw">let </span>name = app.subcommand().unwrap().<span class="number">1</span>.value_of(<span class="string">"project_name"</span>);
    <span class="macro">println!</span>(<span class="string">"name: {:?}"</span>, name);
    app
}

<span class="kw">pub fn </span>handler(matches: <span class="kw-2">&amp;</span>ArgMatches) {
    <span class="kw">if </span>matches.args_present() &amp;&amp; matches.contains_id(<span class="string">"completions"</span>) {
        <span class="kw">let </span>confirmed = Confirm::with_theme(<span class="kw-2">&amp;</span>ColorfulTheme::default())
            .with_prompt(<span class="string">"Install completions?"</span>)
            .default(<span class="bool-val">true</span>)
            .interact()
            .unwrap_or_else(|e| <span class="macro">panic!</span>(<span class="string">"Error: {}"</span>, e));
        <span class="kw">if </span>!confirmed {
            exit_with(<span class="prelude-val">Ok</span>(<span class="string">"Goodbye!"</span>));
        }
        <span class="kw">let </span>shell = matches
            .value_of(<span class="string">"completions"</span>)
            .map_or_else(get_current_shell, |s| s.to_string());
        gen_completions(<span class="kw-2">&amp;</span>shell);
    }

    <span class="kw">match </span>matches.subcommand().unwrap_or((<span class="string">""</span>, <span class="kw-2">&amp;</span>ArgMatches::default())) {
        (<span class="string">"add"</span>, add_matches) =&gt; {
            <span class="kw">let </span>name = add_matches
                .value_of(<span class="string">"name"</span>)
                .unwrap_or(add_matches.value_of(<span class="string">"project_name"</span>).unwrap_or(<span class="string">""</span>));
            <span class="kw">let </span>path = add_matches
                .value_of(<span class="string">"path"</span>)
                .unwrap_or(add_matches.value_of(<span class="string">"project_path"</span>).unwrap_or(<span class="string">""</span>));
            <span class="kw">if </span>name.is_empty() &amp;&amp; path.is_empty() {
                <span class="kw">return </span>show_add_project_interface();
            }
            add_project(name, path);
        }
        (<span class="string">"list"</span>, <span class="kw">_</span>) =&gt; {
            <span class="kw">let </span>projects = load_projects();
            <span class="kw">if </span>projects.is_empty() {
                <span class="kw">return </span>select_no_projects_found();
            }
            <span class="comment">// term height without using crates
            </span><span class="kw">let </span>term_height = console::Term::stdout().size().<span class="number">0</span>;
            Select::with_theme(<span class="kw-2">&amp;</span>ColorfulTheme::default())
                .with_prompt(<span class="string">"Your projects"</span>)
                .items(<span class="kw-2">&amp;</span>projects)
                .default(<span class="number">0</span>)
                .max_length(term_height <span class="kw">as </span>usize - <span class="number">1</span>)
                .interact_opt()
                .unwrap_or(<span class="prelude-val">None</span>);
        }
        (<span class="string">"delete"</span>, delete_matches) =&gt; {
            <span class="kw">let </span>name = delete_matches
                .value_of(<span class="string">"name"</span>)
                .unwrap_or(delete_matches.value_of(<span class="string">"project_name"</span>).unwrap_or(<span class="string">""</span>));
            <span class="kw">if </span>name.is_empty() {
                show_select_projects_interface(Action::Delete, <span class="prelude-val">Some</span>(<span class="string">"Select projects to delete"</span>));
                <span class="kw">return</span>;
            }
            delete_project(name);
        }
        (<span class="string">"edit"</span>, edit_matches) =&gt; {
            <span class="kw">let </span>name = edit_matches
                .value_of(<span class="string">"name"</span>)
                .unwrap_or(edit_matches.value_of(<span class="string">"project_name"</span>).unwrap_or(<span class="string">""</span>));

            <span class="kw">if </span>name.is_empty() {
                show_select_projects_interface(Action::Edit, <span class="prelude-val">Some</span>(<span class="string">"Select a project to edit"</span>));
                <span class="kw">return</span>;
            }
            edit_project(name);
        }
        (<span class="string">"open"</span>, open_matches) =&gt; {
            <span class="kw">let </span>name = open_matches
                .value_of(<span class="string">"name"</span>)
                .unwrap_or(open_matches.value_of(<span class="string">"project_name"</span>).unwrap_or(<span class="string">""</span>));
            <span class="kw">if </span>name.is_empty() {
                show_select_projects_interface(Action::Open, <span class="prelude-val">Some</span>(<span class="string">"Select a project to open"</span>));
                <span class="kw">return</span>;
            }

            <span class="kw">let </span>open_action = <span class="kw">if </span>open_matches.is_present(<span class="string">"editor"</span>) {
                OpenAction::OpenInEditor
            } <span class="kw">else </span>{
                OpenAction::OpenInTerminal
            };

            <span class="kw">let </span>replace_editor = open_matches.is_present(<span class="string">"replace"</span>);

            open_project(name, open_action, replace_editor);
        }
        (<span class="string">"new"</span>, new_matches) =&gt; {
            <span class="kw">let </span>name = new_matches
                .value_of(<span class="string">"name"</span>)
                .unwrap_or(new_matches.value_of(<span class="string">"project_name"</span>).unwrap_or(<span class="string">""</span>));
            <span class="kw">if </span>name.is_empty() {
                <span class="kw">return </span>show_new_project_interface();
            }
            new_project(name, <span class="string">""</span>);
        }
        <span class="kw">_ </span>=&gt; show_home_interface(<span class="string">"What would you like to do?"</span>),
    }
}

<span class="doccomment">/// Increments the number of visits to the home interface by one.
///
/// # Safety
///
/// This function uses unsafe code to access a shared resource (`HOME_INTERFACE_VISITS`)
/// without any form of synchronization. It is the caller's responsibility to ensure
/// that this function is only called from a single thread at a time, or to provide
/// appropriate synchronization mechanisms to prevent data races.
</span><span class="kw">pub fn </span>increment_visits() {
    <span class="kw">unsafe </span>{
        <span class="kw">let </span><span class="kw-2">mut </span>visits = HOME_INTERFACE_VISITS.lock().unwrap();
        <span class="kw-2">*</span>visits += <span class="number">1</span>;
    }
}

<span class="kw">pub fn </span>get_visits() -&gt; usize {
    <span class="kw">unsafe </span>{
        <span class="kw">let </span>visits = HOME_INTERFACE_VISITS.lock().unwrap();
        <span class="kw-2">*</span>visits
    }
}

<span class="doccomment">/// the app name, used everywhere
</span><span class="kw">pub const </span>APP_NAME: <span class="kw-2">&amp;</span>str = <span class="string">"tpm"</span>;
<span class="kw">pub const </span>VALID_SHELLS: [<span class="kw-2">&amp;</span>str; <span class="number">2</span>] = [<span class="string">"bash"</span>, <span class="string">"zsh"</span>];
<span class="kw">pub const </span>VERSION: <span class="kw-2">&amp;</span>str = <span class="macro">env!</span>(<span class="string">"CARGO_PKG_VERSION"</span>);
<span class="kw">pub const </span>ABOUT: <span class="kw-2">&amp;</span>str = <span class="macro">env!</span>(<span class="string">"CARGO_PKG_DESCRIPTION"</span>);

<span class="kw">pub const </span>WELCOME_SCREEN: <span class="kw-2">&amp;</span>str = <span class="string">r"
                                  __
    ____  _________  _____  _____/ /______
   / __ \/ ___/ __ \/ / _ \/ ___/ __/ ___/
  / /_/ / /  / /_/ / /  __/ /__/ /__\__ \
 / .___/_/   \____/ /\___/\___/\___/____/
/_/            /___/
"</span>;

<span class="kw">pub enum </span>DynErr {
    String(String),
    Io(io::Error),
    Serde(serde_json::Error),
    Std(Box&lt;<span class="kw">dyn </span>Error&gt;),
}

<span class="kw">impl </span>From&lt;String&gt; <span class="kw">for </span>DynErr {
    <span class="kw">fn </span>from(err: String) -&gt; <span class="self">Self </span>{
        DynErr::String(err)
    }
}

<span class="kw">impl </span>From&lt;<span class="kw-2">&amp;</span>str&gt; <span class="kw">for </span>DynErr {
    <span class="kw">fn </span>from(err: <span class="kw-2">&amp;</span>str) -&gt; <span class="self">Self </span>{
        DynErr::String(err.to_string())
    }
}

<span class="kw">impl </span>From&lt;OsString&gt; <span class="kw">for </span>DynErr {
    <span class="kw">fn </span>from(err: OsString) -&gt; <span class="self">Self </span>{
        DynErr::String(err.into_string().unwrap())
    }
}

<span class="kw">impl </span>From&lt;io::Error&gt; <span class="kw">for </span>DynErr {
    <span class="kw">fn </span>from(err: io::Error) -&gt; <span class="self">Self </span>{
        DynErr::Io(err)
    }
}

<span class="kw">impl </span>From&lt;serde_json::Error&gt; <span class="kw">for </span>DynErr {
    <span class="kw">fn </span>from(err: serde_json::Error) -&gt; <span class="self">Self </span>{
        DynErr::Serde(err)
    }
}

<span class="kw">impl </span>From&lt;Box&lt;<span class="kw">dyn </span>Error&gt;&gt; <span class="kw">for </span>DynErr {
    <span class="kw">fn </span>from(err: Box&lt;<span class="kw">dyn </span>Error&gt;) -&gt; <span class="self">Self </span>{
        DynErr::Std(err)
    }
}

<span class="kw">impl </span>fmt::Display <span class="kw">for </span>DynErr {
    <span class="kw">fn </span>fmt(<span class="kw-2">&amp;</span><span class="self">self</span>, f: <span class="kw-2">&amp;mut </span>fmt::Formatter) -&gt; fmt::Result {
        <span class="kw">match </span><span class="self">self </span>{
            DynErr::String(err) =&gt; <span class="macro">write!</span>(f, <span class="string">"{}"</span>, err),
            DynErr::Io(err) =&gt; <span class="macro">write!</span>(f, <span class="string">"{}"</span>, err),
            DynErr::Serde(err) =&gt; <span class="macro">write!</span>(f, <span class="string">"{}"</span>, err),
            DynErr::Std(err) =&gt; <span class="macro">write!</span>(f, <span class="string">"{}"</span>, err),
        }
    }
}

<span class="attr">#[derive(Debug, Clone, Copy, PartialEq)]
</span><span class="kw">pub enum </span>Action {
    Open,
    Delete,
    Edit,
}

<span class="doccomment">/// gets the current shell from the SHELL environment variable
///
/// if shell is not in VALID_SHELLS, exits with an error
</span><span class="kw">pub fn </span>get_current_shell() -&gt; String {
    <span class="kw">let </span>shell = env::var(<span class="string">"SHELL"</span>).unwrap_or_else(|<span class="kw">_</span>| <span class="string">"/bin/sh"</span>.to_string());
    <span class="kw">let </span>shell = shell.split(<span class="string">'/'</span>).last().unwrap_or(<span class="string">"sh"</span>);
    <span class="comment">// check if shell is in VALID_SHELLS
    </span><span class="kw">if </span>VALID_SHELLS.contains(<span class="kw-2">&amp;</span>shell) {
        <span class="macro">println!</span>(<span class="string">"Detected shell: {shell}"</span>);
        <span class="kw">return </span>shell.to_string();
    }
    <span class="kw">let </span>msg = <span class="macro">format!</span>(
        <span class="string">"Invalid shell: {shell}. Valid shells: {valid_shells}"</span>,
        valid_shells = VALID_SHELLS.join(<span class="string">", "</span>)
    );
    exit_with(<span class="prelude-val">Err</span>(msg.into()));
}

<span class="kw">pub fn </span>get_path_to_shell_profile(shell: <span class="kw-2">&amp;</span>str) -&gt; PathBuf {
    <span class="kw">let </span>home_dir = PathBuf::from(env::var(<span class="string">"HOME"</span>).unwrap_or(<span class="string">"/"</span>.to_string()));
    <span class="kw">match </span>shell {
        <span class="string">"bash" </span>=&gt; home_dir.join(<span class="string">".bash_profile"</span>),
        <span class="string">"zsh" </span>=&gt; home_dir.join(<span class="string">".zshrc"</span>),
        <span class="kw">_ </span>=&gt; exit_with(<span class="prelude-val">Err</span>(<span class="string">"Invalid shell"</span>.into())),
    }
}

<span class="kw">pub fn </span>gen_completions(shell: <span class="kw-2">&amp;</span>str) {
    <span class="kw">let </span>script = <span class="string">r#"
__tpm() {
    local cur
    local prev
    cur="${COMP_WORDS[COMP_CWORD]}"
    prev="${COMP_WORDS[COMP_CWORD-1]}"
    case ${COMP_CWORD} in
    1)
        COMPREPLY=($(compgen -W "open add edit delete new" -- ${cur}))
        ;;
    2)
        case ${prev} in
        open | edit | delete)
            COMPREPLY=($(compgen -W "$(cat {%config_dir%}/project_names.txt)" -- ${cur}))
            ;;
        *)
            ;;
        esac
        ;;
    esac
}

complete -F __tpm {%app_name%}
"#</span>;

    <span class="kw">let </span>config_dir = get_config_dir()
        .canonicalize()
        .unwrap_or_else(|e| exit_with(<span class="prelude-val">Err</span>(e.into())));
    <span class="kw">let </span>config_dir_str = config_dir
        .to_str()
        .unwrap_or_else(|| exit_with(<span class="prelude-val">Err</span>(<span class="string">"Problem converting config dir to string"</span>.into())));
    <span class="kw">let </span>script = script
        .replace(<span class="string">"{%app_name%}"</span>, APP_NAME)
        .replace(<span class="string">"{%config_dir%}"</span>, config_dir_str);

    <span class="kw">let </span>completions_filename = <span class="macro">format!</span>(<span class="string">"{}_completions.sh"</span>, APP_NAME);
    <span class="kw">let </span>completions_file = config_dir.join(<span class="kw-2">&amp;</span>completions_filename);
    <span class="kw">let </span><span class="kw-2">mut </span>file = File::create(<span class="kw-2">&amp;</span>completions_file).unwrap_or_else(|e| exit_with(<span class="prelude-val">Err</span>(e.into())));
    file.write_all(script.as_bytes())
        .unwrap_or_else(|e| exit_with(<span class="prelude-val">Err</span>(e.into())));

    <span class="kw">let </span>shell_profile = get_path_to_shell_profile(shell);
    <span class="kw">let </span><span class="kw-2">mut </span>file = fs::OpenOptions::new()
        .append(<span class="bool-val">true</span>)
        .open(<span class="kw-2">&amp;</span>shell_profile)
        .unwrap_or_else(|e| exit_with(<span class="prelude-val">Err</span>(e.into())));
    <span class="kw">let </span>script = <span class="macro">format!</span>(
        <span class="string">"\n# {} completions\nsource {}\n"</span>,
        APP_NAME,
        completions_file.to_str().unwrap()
    );

    <span class="comment">// check if the file already contains the script
    </span><span class="kw">let </span><span class="kw-2">mut </span>contents = String::new();
    <span class="kw">let </span><span class="kw-2">mut </span>read_file = File::open(<span class="kw-2">&amp;</span>shell_profile).unwrap_or_else(|e| exit_with(<span class="prelude-val">Err</span>(e.into())));
    read_file
        .read_to_string(<span class="kw-2">&amp;mut </span>contents)
        .unwrap_or_else(|e| exit_with(<span class="prelude-val">Err</span>(e.into())));

    <span class="comment">// check if contents contains `source path/to/{APP_NAME}_completions.sh`
    </span><span class="kw">if </span>contents
        .lines()
        .any(|line| line.contains(<span class="string">"source"</span>) &amp;&amp; line.contains(<span class="kw-2">&amp;</span>completions_filename))
    {
        <span class="kw">let </span>msg = <span class="macro">format!</span>(
            <span class="string">"Completions already installed for {:?} in {:?}"</span>,
            shell,
            shell_profile.to_str().unwrap()
        );
        exit_with(<span class="prelude-val">Ok</span>(<span class="kw-2">&amp;</span>msg));
    }

    file.write_all(script.as_bytes())
        .unwrap_or_else(|e| exit_with(<span class="prelude-val">Err</span>(e.into())));

    <span class="kw">let </span>msg = <span class="macro">format!</span>(
        <span class="string">"Completions installed for {} in {:?}"</span>,
        shell,
        shell_profile.to_str().unwrap()
    );
    exit_with(<span class="prelude-val">Ok</span>(<span class="kw-2">&amp;</span>msg));
}

<span class="kw">pub fn </span>exit_with(result: <span class="prelude-ty">Result</span>&lt;<span class="kw-2">&amp;</span>str, DynErr&gt;) -&gt; ! {
    <span class="kw">match </span>result {
        <span class="prelude-val">Ok</span>(msg) =&gt; {
            <span class="kw">if </span>!msg.is_empty() {
                <span class="macro">println!</span>(<span class="string">"{}"</span>, msg);
            }
            process::exit(<span class="number">0</span>);
        }
        <span class="prelude-val">Err</span>(msg) =&gt; {
            <span class="kw">if </span>!msg.to_string().is_empty() {
                <span class="macro">println!</span>(<span class="string">"{}"</span>, msg);
            }
            process::exit(<span class="number">1</span>);
        }
    }
}

<span class="kw">pub fn </span>show_new_project_interface() {
    <span class="kw">let </span>name = Input::&lt;String&gt;::new()
        .with_prompt(<span class="string">"Project name"</span>)
        .interact_text()
        .unwrap_or_default();

    <span class="kw">if </span>name.trim().is_empty() {
        <span class="macro">println!</span>(<span class="string">"Name cannot be empty"</span>);
        <span class="kw">return </span>show_new_project_interface();
    }

    <span class="kw">if </span>project_already_exists(name.trim()) {
        <span class="macro">println!</span>(<span class="string">"A project with that name already exists"</span>);
        <span class="kw">return </span>show_new_project_interface();
    }

    <span class="kw">let </span>home_dir = PathBuf::from(env::var(<span class="string">"HOME"</span>).unwrap_or(<span class="string">"/"</span>.to_string()));
    <span class="kw">let </span>project_folder = home_dir.join(<span class="string">"projects"</span>);
    <span class="kw">let </span>name_normalized = name
        .trim()
        .replace(<span class="string">' '</span>, <span class="string">"-"</span>)
        .chars()
        .filter(|c| c.is_alphanumeric())
        .collect::&lt;String&gt;();
    <span class="kw">let </span>default_path_string = project_folder
        .join(name_normalized)
        .to_str()
        .unwrap()
        .to_string();
    <span class="kw">let </span>path = Input::&lt;String&gt;::new()
        .with_prompt(<span class="string">"Project path"</span>)
        .default(default_path_string)
        .interact_text()
        .unwrap_or_default();

    <span class="kw">if </span>path.trim().is_empty() {
        <span class="macro">println!</span>(<span class="string">"Path cannot be empty"</span>);
        <span class="kw">return </span>show_new_project_interface();
    }

    <span class="kw">if </span>project_already_exists(path.trim()) {
        <span class="macro">println!</span>(<span class="string">"A project with that path already exists"</span>);
        <span class="kw">return </span>show_new_project_interface();
    }

    new_project(name.trim(), path.trim());
}

<span class="kw">pub fn </span>new_project(name: <span class="kw-2">&amp;</span>str, path: <span class="kw-2">&amp;</span>str) {
    <span class="kw">if </span>name.is_empty() {
        <span class="macro">println!</span>(<span class="string">"Name cannot be empty"</span>);
        <span class="kw">return </span>show_new_project_interface();
    }
    <span class="kw">let </span><span class="kw-2">mut </span>projects = load_projects();
    <span class="kw">let </span>name_normalized = name
        .replace(<span class="string">' '</span>, <span class="string">"-"</span>)
        .chars()
        .filter(|c| c.is_alphanumeric())
        .collect::&lt;String&gt;();
    <span class="kw">let </span>home_dir = PathBuf::from(env::var(<span class="string">"HOME"</span>).unwrap_or(<span class="string">"/"</span>.to_string()));
    <span class="kw">let </span>project_folder = home_dir.join(<span class="string">"projects"</span>);
    <span class="kw">let </span>default_path_string = project_folder
        .join(name_normalized)
        .to_str()
        .unwrap()
        .to_string();
    <span class="kw">let </span>path_string = <span class="kw">if </span>path.is_empty() {
        default_path_string
    } <span class="kw">else </span>{
        path.to_string()
    };
    <span class="kw">let </span>path = PathBuf::from(path_string.clone())
        .canonicalize()
        .unwrap_or_else(|<span class="kw">_</span>| create_path_with_parent_dirs(<span class="kw-2">&amp;</span>path_string));
    <span class="kw">if </span>path.exists() {
        <span class="macro">println!</span>(<span class="string">"A project with that path already exists"</span>);
        <span class="macro">println!</span>(<span class="string">"Path: {:?}"</span>, path);
        <span class="kw">return </span>show_new_project_interface();
    }
    fs::create_dir(<span class="kw-2">&amp;</span>path).unwrap();
    <span class="kw">let </span><span class="kw-2">mut </span>project = Project {
        name: name.to_string(),
        path: path.to_str().unwrap().to_string(),
        last_opened: Duration::from_secs(<span class="number">0</span>),
    };
    project.set_last_opened();
    <span class="kw">if </span>project_already_exists(<span class="kw-2">&amp;</span>project.name) {
        <span class="kw">return </span>show_overwrite_project_interface(<span class="kw-2">&amp;</span>project);
    }
    projects.push(project.clone());
    save_projects(<span class="kw-2">&amp;</span>projects);
    open_project(<span class="kw-2">&amp;</span>project.name, OpenAction::OpenInTerminal, <span class="bool-val">false</span>);
}

<span class="kw">pub fn </span>create_path_with_parent_dirs(path: <span class="kw-2">&amp;</span>str) -&gt; PathBuf {
    <span class="kw">let </span>path = PathBuf::from(path);
    <span class="kw">let </span>parent = path.parent();
    <span class="kw">if </span>parent.is_none() {
        <span class="kw">return </span>path;
    }
    <span class="kw">let </span>parent = parent.unwrap();
    <span class="kw">if </span>!parent.exists() {
        create_path_with_parent_dirs(parent.to_str().unwrap());
    }
    path
}

<span class="kw">pub fn </span>show_home_interface(prompt: <span class="kw-2">&amp;</span>str) {
    increment_visits();
    <span class="kw">let </span>projects = load_projects();
    <span class="kw">let </span><span class="kw-2">mut </span>project_names = Vec::new();
    <span class="kw">for </span>project <span class="kw">in </span>projects.iter() {
        project_names.push(project.name.as_str());
    }

    <span class="kw">let </span>prompt = <span class="kw">if </span>get_visits() == <span class="number">1 </span>{
        <span class="macro">format!</span>(<span class="string">"{}\n{}"</span>, WELCOME_SCREEN, <span class="string">"Press enter to continue"</span>)
    } <span class="kw">else </span>{
        prompt.to_string()
    };

    <span class="kw">let </span>selection = Select::with_theme(<span class="kw-2">&amp;</span>ColorfulTheme::default())
        .with_prompt(prompt)
        .items(<span class="kw-2">&amp;</span>[
            <span class="string">"Open project"</span>,
            <span class="string">"Add project"</span>,
            <span class="string">"Edit project"</span>,
            <span class="string">"Delete projects"</span>,
            <span class="string">"New project"</span>,
            <span class="string">"Quit (Esc)"</span>,
        ])
        .default(<span class="number">0</span>)
        .interact_opt()
        .unwrap_or(<span class="prelude-val">None</span>);

    <span class="kw">if </span>selection.is_none() {
        <span class="kw">return </span>quit();
    }

    <span class="kw">let </span>selection = selection.unwrap();

    <span class="kw">match </span>selection {
        <span class="number">0 </span>=&gt; show_select_projects_interface(Action::Open, <span class="prelude-val">Some</span>(<span class="string">"Select a project to open"</span>)),
        <span class="number">1 </span>=&gt; show_add_project_interface(),
        <span class="number">2 </span>=&gt; show_select_projects_interface(Action::Edit, <span class="prelude-val">Some</span>(<span class="string">"Select a project to edit"</span>)),
        <span class="number">3 </span>=&gt; show_select_projects_interface(Action::Delete, <span class="prelude-val">Some</span>(<span class="string">"Select projects to delete"</span>)),
        <span class="number">4 </span>=&gt; show_new_project_interface(),
        <span class="kw">_ </span>=&gt; quit(),
    }
}

<span class="kw">pub fn </span>select_no_projects_found() {
    <span class="kw">let </span>selection = Select::with_theme(<span class="kw-2">&amp;</span>ColorfulTheme::default())
        .with_prompt(<span class="string">"No projects found"</span>)
        .items(<span class="kw-2">&amp;</span>[<span class="string">"Add project"</span>, <span class="string">"Quit"</span>])
        .default(<span class="number">0</span>)
        .interact()
        .unwrap_or(<span class="number">1</span>);
    <span class="kw">match </span>selection {
        <span class="number">0 </span>=&gt; show_add_project_interface(),
        <span class="kw">_ </span>=&gt; quit(),
    }
}

<span class="kw">pub fn </span>quit&lt;T&gt;() -&gt; T {
    <span class="macro">println!</span>(<span class="string">"Goodbye!"</span>);
    process::exit(<span class="number">0</span>);
}

<span class="kw">trait </span>IntoString {
    <span class="kw">fn </span>into_string(<span class="self">self</span>) -&gt; <span class="prelude-ty">Result</span>&lt;String, DynErr&gt;;
}

<span class="kw">impl </span>IntoString <span class="kw">for </span>OsString {
    <span class="kw">fn </span>into_string(<span class="self">self</span>) -&gt; <span class="prelude-ty">Result</span>&lt;String, DynErr&gt; {
        <span class="self">self</span>.into_string().map_err(|err| err.into())
    }
}

<span class="kw">pub fn </span>show_add_project_interface() {
    <span class="kw">let </span>current_dir = env::current_dir().unwrap();
    <span class="kw">let </span>default_name = current_dir
        .file_name()
        .unwrap()
        .to_str()
        .unwrap()
        .to_string();
    <span class="kw">let </span>default_path = current_dir.to_str().unwrap().to_string();
    <span class="kw">let </span>name = Input::&lt;String&gt;::new()
        .with_prompt(<span class="string">"Project name"</span>)
        .default(default_name)
        .interact_text()
        .unwrap_or_default();
    <span class="kw">let </span>path = Input::&lt;String&gt;::new()
        .with_prompt(<span class="string">"Project path"</span>)
        .default(default_path)
        .interact_text()
        .unwrap_or_default();
    <span class="kw">if </span>name.is_empty() || path.is_empty() {
        <span class="macro">println!</span>(<span class="string">"Name and path cannot be empty"</span>);
        <span class="kw">return </span>show_add_project_interface();
    }
    add_project(name.as_str(), path.as_str());
}

<span class="kw">pub enum </span>Dialogue&lt;<span class="lifetime">'a</span>&gt; {
    Select(Select&lt;<span class="lifetime">'a</span>&gt;),
    MultiSelect(MultiSelect&lt;<span class="lifetime">'a</span>&gt;),
    <span class="comment">// Confirm(Confirm&lt;'a&gt;),
    // Input(Input&lt;'a, String&gt;),
</span>}

<span class="attr">#[derive(Debug, Clone, Serialize, Deserialize, Hash, Eq, PartialEq, Default)]
</span><span class="kw">pub struct </span>Project {
    name: String,
    path: String,
    last_opened: Duration,
}

<span class="kw">impl </span>Project {
    <span class="kw">fn </span>set_last_opened(<span class="kw-2">&amp;mut </span><span class="self">self</span>) {
        <span class="self">self</span>.last_opened = SystemTime::now()
            .duration_since(SystemTime::UNIX_EPOCH)
            .unwrap()
    }
}

<span class="kw">impl </span>fmt::Display <span class="kw">for </span>Project {
    <span class="kw">fn </span>fmt(<span class="kw-2">&amp;</span><span class="self">self</span>, f: <span class="kw-2">&amp;mut </span>fmt::Formatter) -&gt; fmt::Result {
        <span class="macro">write!</span>(f, <span class="string">"{} ({})"</span>, <span class="self">self</span>.name, <span class="self">self</span>.path)
    }
}

<span class="kw">pub fn </span>load_projects_from_disk() -&gt; Vec&lt;Project&gt; {
    <span class="kw">let </span><span class="kw-2">mut </span>file = open_projects_file(<span class="bool-val">true</span>, <span class="bool-val">false</span>, <span class="bool-val">false</span>);
    <span class="kw">let </span><span class="kw-2">mut </span>json = String::new();
    file.read_to_string(<span class="kw-2">&amp;mut </span>json).unwrap();
    <span class="kw">let </span>projects_set: HashSet&lt;Project&gt; = serde_json::from_str(<span class="kw-2">&amp;</span>json).unwrap_or_default();
    <span class="kw">let </span><span class="kw-2">mut </span>projects: Vec&lt;Project&gt; = projects_set.into_iter().collect();
    <span class="comment">// sort by last opened (most recent first)
    </span>projects.sort_by(|a, b| b.last_opened.cmp(<span class="kw-2">&amp;</span>a.last_opened));
    projects
}

<span class="kw">pub fn </span>load_projects() -&gt; Vec&lt;Project&gt; {
    <span class="kw">let </span>projects = PROJECTS.lock().unwrap();
    projects.to_vec()
}

<span class="kw">pub fn </span>save_projects(projects: <span class="kw-2">&amp;</span>[Project]) {
    <span class="kw">let </span><span class="kw-2">mut </span>file = File::create(get_config_dir().join(<span class="string">"projects.json"</span>)).unwrap();
    <span class="kw">let </span>json = serde_json::to_string_pretty(<span class="kw-2">&amp;</span>projects).unwrap();
    file.write_all(json.as_bytes()).unwrap();
    <span class="kw-2">*</span>PROJECTS.lock().unwrap() = projects.to_vec();

    <span class="comment">// also save a list of project names to a file for use in bash completion
    </span><span class="kw">let </span><span class="kw-2">mut </span>file = File::create(get_config_dir().join(<span class="string">"project_names.txt"</span>)).unwrap();
    <span class="kw">let </span><span class="kw-2">mut </span>names = Vec::new();
    <span class="kw">for </span>project <span class="kw">in </span>projects {
        names.push(project.name.as_str());
    }
    <span class="kw">let </span>names = names.join(<span class="string">"\n"</span>);
    file.write_all(names.as_bytes()).unwrap();
}

<span class="kw">pub fn </span>add_project(name: <span class="kw-2">&amp;</span>str, path: <span class="kw-2">&amp;</span>str) {
    <span class="kw">let </span><span class="kw-2">mut </span>projects = load_projects();
    <span class="kw">let </span>default_path = env::current_dir().unwrap();
    <span class="kw">let </span>default_name = default_path.file_name().unwrap().to_str().unwrap();
    <span class="kw">let </span>name = <span class="kw">if </span>name.is_empty() { default_name } <span class="kw">else </span>{ name };
    <span class="kw">let </span>path = <span class="kw">if </span>path.is_empty() {
        PathBuf::from(default_path.to_str().unwrap())
    } <span class="kw">else </span>{
        PathBuf::from(path).canonicalize().unwrap_or_else(|e| {
            exit_with(<span class="prelude-val">Err</span>(e.into()));
        })
    };
    <span class="kw">let </span><span class="kw-2">mut </span>project = Project {
        name: name.to_string(),
        path: path.to_str().unwrap().to_string(),
        last_opened: Duration::from_secs(<span class="number">0</span>),
    };
    project.set_last_opened();
    <span class="kw">if </span>project_already_exists(<span class="kw-2">&amp;</span>project.name) {
        <span class="kw">return </span>show_overwrite_project_interface(<span class="kw-2">&amp;</span>project);
    }
    projects.push(project.clone());
    save_projects(<span class="kw-2">&amp;</span>projects);
}

<span class="kw">pub fn </span>show_overwrite_project_interface(project: <span class="kw-2">&amp;</span>Project) {
    <span class="kw">let </span>selection = Select::with_theme(<span class="kw-2">&amp;</span>ColorfulTheme::default())
        .with_prompt(<span class="macro">format!</span>(
            <span class="string">"Project {} already exists. Overwrite?"</span>,
            project.name
        ))
        .items(<span class="kw-2">&amp;</span>[<span class="string">"Yes"</span>, <span class="string">"No"</span>, <span class="string">"Back"</span>, <span class="string">"Quit"</span>])
        .default(<span class="number">0</span>)
        .interact()
        .unwrap_or(<span class="number">1</span>);
    <span class="kw">match </span>selection {
        <span class="number">0 </span>=&gt; {
            <span class="comment">// confirm overwrite
            </span><span class="kw">let </span>selection = Confirm::with_theme(<span class="kw-2">&amp;</span>ColorfulTheme::default())
                .with_prompt(<span class="macro">format!</span>(<span class="string">"Overwrite project {}"</span>, project.name))
                .default(<span class="bool-val">false</span>)
                .interact()
                .unwrap();
            <span class="kw">if </span>selection {
                <span class="comment">// overwrite
                </span><span class="kw">let </span><span class="kw-2">mut </span>projects = load_projects();
                projects.retain(|p| p != project);
                projects.push(project.clone());
                save_projects(<span class="kw-2">&amp;</span>projects);
            }
            show_home_interface(<span class="string">"What would you like to do?"</span>);
        }
        <span class="number">1 </span>=&gt; show_add_project_interface(),
        <span class="number">2 </span>=&gt; show_home_interface(<span class="string">"What would you like to do?"</span>),
        <span class="kw">_ </span>=&gt; quit(),
    }
}

<span class="kw">pub fn </span>project_already_exists(name_or_path: <span class="kw-2">&amp;</span>str) -&gt; bool {
    <span class="kw">let </span>projects = load_projects();
    projects
        .iter()
        .any(|p| p.name == name_or_path || p.path == name_or_path)
}

<span class="kw">pub fn </span>show_select_projects_interface(action: Action, prompt: <span class="prelude-ty">Option</span>&lt;<span class="kw-2">&amp;</span>str&gt;) {
    <span class="kw">let </span>projects = load_projects();

    <span class="kw">if </span>projects.is_empty() {
        <span class="kw">return </span>select_no_projects_found();
    }

    <span class="kw">let </span>project_names = projects
        .iter()
        .map(|project| project.name.as_str())
        .collect::&lt;Vec&lt;<span class="kw">_</span>&gt;&gt;();

    <span class="kw">let </span>theme = ColorfulTheme::default();

    <span class="kw">let </span>dialogue = <span class="kw">match </span>action {
        Action::Delete =&gt; Dialogue::MultiSelect(
            MultiSelect::with_theme(<span class="kw-2">&amp;</span>theme)
                .with_prompt(prompt.unwrap_or(<span class="string">"Select a project"</span>))
                .items(<span class="kw-2">&amp;</span>project_names)
                .max_length(<span class="number">5</span>),
        ),
        <span class="kw">_ </span>=&gt; Dialogue::Select(
            Select::with_theme(<span class="kw-2">&amp;</span>theme)
                .with_prompt(prompt.unwrap_or(<span class="string">"Select a project"</span>))
                .items(<span class="kw-2">&amp;</span>project_names)
                .max_length(<span class="number">5</span>),
        ),
    };

    <span class="kw">let </span>selections = <span class="kw">match </span>dialogue {
        Dialogue::Select(select) =&gt; select
            .default(<span class="number">0</span>)
            .interact_opt()
            .unwrap_or_default()
            .map(|selection| <span class="macro">vec!</span>[selection]),
        Dialogue::MultiSelect(multi_select) =&gt; multi_select.interact_opt().unwrap_or_default(),
    };

    <span class="kw">if </span>selections.is_none() || selections.as_ref().unwrap().is_empty() {
        show_home_interface(<span class="string">"What would you like to do?"</span>);
        <span class="kw">return</span>;
    }

    <span class="kw">let </span>selections = selections.unwrap();

    <span class="kw">if </span>selections.is_empty() {
        <span class="macro">println!</span>(<span class="string">"No project selected"</span>);
        <span class="kw">return </span>quit();
    }

    <span class="kw">let </span><span class="kw-2">mut </span>selected_projects = Vec::new();
    <span class="kw">for </span>selection <span class="kw">in </span>selections {
        selected_projects.push(projects[selection].clone());
    }

    <span class="kw">match </span>action {
        Action::Open =&gt; {
            <span class="kw">let </span>selection = Select::with_theme(<span class="kw-2">&amp;</span>ColorfulTheme::default())
                .with_prompt(<span class="string">"Open project in"</span>)
                .items(<span class="kw-2">&amp;</span>[<span class="string">"Terminal"</span>, <span class="string">"Editor"</span>, <span class="string">"Back"</span>, <span class="string">"Quit"</span>])
                .default(<span class="number">0</span>)
                .interact_opt()
                .unwrap_or_else(|e| <span class="macro">panic!</span>(<span class="string">"Error: {}"</span>, e));

            <span class="kw">if </span>selection.is_none() {
                <span class="kw">return </span>show_select_projects_interface(Action::Open, <span class="prelude-val">None</span>);
            }

            <span class="kw">let </span>selection = selection.unwrap();
            <span class="kw">match </span>selection {
                <span class="number">0 </span>=&gt; {
                    <span class="kw">let </span>project = <span class="kw-2">&amp;</span>selected_projects[<span class="number">0</span>];
                    open_project(<span class="kw-2">&amp;</span>project.name, OpenAction::OpenInTerminal, <span class="bool-val">false</span>);
                }
                <span class="number">1 </span>=&gt; {
                    <span class="kw">for </span>project <span class="kw">in </span>selected_projects {
                        open_project(<span class="kw-2">&amp;</span>project.name, OpenAction::OpenInEditor, <span class="bool-val">false</span>);
                    }
                }
                <span class="number">2 </span>=&gt; {
                    show_select_projects_interface(Action::Open, <span class="prelude-val">None</span>);
                }
                <span class="number">3 </span>=&gt; quit(),
                <span class="kw">_ </span>=&gt; {}
            }
        }
        Action::Delete =&gt; {
            <span class="kw">let </span>also_delete_dir = Confirm::with_theme(<span class="kw-2">&amp;</span>ColorfulTheme::default())
                .with_prompt(<span class="string">"Also delete project directory?"</span>)
                .default(<span class="bool-val">false</span>)
                .interact()
                .unwrap();
            delete_projects(
                <span class="kw-2">&amp;</span>selected_projects
                    .iter()
                    .map(|project| project.name.as_str())
                    .collect::&lt;Vec&lt;<span class="kw">_</span>&gt;&gt;(),
                also_delete_dir,
            );
        }
        Action::Edit =&gt; {
            <span class="kw">for </span>project <span class="kw">in </span>selected_projects {
                edit_project(<span class="kw-2">&amp;</span>project.name);
            }
        }
    }
}

<span class="kw">pub fn </span>delete_project(name: <span class="kw-2">&amp;</span>str) {
    <span class="kw">let </span><span class="kw-2">mut </span>projects = load_projects();
    projects.retain(|project| project.name != name);
    save_projects(<span class="kw-2">&amp;</span>projects);
}

<span class="kw">pub fn </span>delete_projects(names: <span class="kw-2">&amp;</span>[<span class="kw-2">&amp;</span>str], also_delete_dir: bool) {
    <span class="kw">let </span><span class="kw-2">mut </span>projects = load_projects();
    <span class="kw">if </span>also_delete_dir {
        <span class="kw">for </span>name <span class="kw">in </span>names {
            <span class="kw">let </span>project = projects
                .iter()
                .find(|project| project.name == <span class="kw-2">*</span>name)
                .unwrap();
            fs::remove_dir_all(<span class="kw-2">&amp;</span>project.path).unwrap_or_else(|<span class="kw">_</span>| {
                <span class="macro">println!</span>(<span class="string">"Failed to delete project directory: {}"</span>, project.path)
            });
        }
    }
    projects.retain(|project| !names.contains(<span class="kw-2">&amp;</span>project.name.as_str()));
    save_projects(<span class="kw-2">&amp;</span>projects);
}

<span class="doccomment">/// Shows an interface for editing a project and saves the changes.
</span><span class="kw">pub fn </span>edit_project(name: <span class="kw-2">&amp;</span>str) {
    <span class="kw">let </span><span class="kw-2">mut </span>projects = load_projects();
    <span class="kw">if let </span><span class="prelude-val">Some</span>(project) = projects.iter_mut().find(|project| project.name == name) {
        <span class="kw">let </span>new_name = Input::&lt;String&gt;::new()
            .with_prompt(<span class="string">"Project name"</span>)
            .default(project.name.clone())
            .interact_text()
            .unwrap_or_default();
        <span class="kw">let </span>new_path = Input::&lt;String&gt;::new()
            .with_prompt(<span class="string">"Project path"</span>)
            .default(project.path.clone())
            .interact_text()
            .unwrap();
        project.name = new_name;
        project.path = new_path;
        save_projects(<span class="kw-2">&amp;</span>projects);
    }
}

<span class="attr">#[derive(Debug, Clone, Copy, PartialEq)]
</span><span class="kw">pub enum </span>OpenAction {
    <span class="doccomment">/// Open the project in the terminal (cd into the project folder)
    </span>OpenInTerminal,
    <span class="doccomment">/// Open the project in the default editor
    </span>OpenInEditor,
}

<span class="kw">pub fn </span>open_project(name: <span class="kw-2">&amp;</span>str, open_action: OpenAction, replace_editor: bool) {
    <span class="kw">let </span><span class="kw-2">mut </span>projects = load_projects();
    <span class="kw">if let </span><span class="prelude-val">Some</span>((i, project)) = projects
        .clone()
        .iter_mut()
        .enumerate()
        .find(|(<span class="kw">_</span>, project)| project.name == name)
    {
        projects[i].set_last_opened();
        save_projects(<span class="kw-2">&amp;</span>projects);
        <span class="kw">match </span>open_action {
            OpenAction::OpenInTerminal =&gt; {
                change_directory(<span class="kw-2">&amp;</span>project.path).unwrap();
            }
            OpenAction::OpenInEditor =&gt; {
                open_in_editor(<span class="kw-2">&amp;</span>project.path, replace_editor).unwrap();
            }
        }
    } <span class="kw">else </span>{
        <span class="macro">println!</span>(<span class="string">"Project not found"</span>);
    }
}

<span class="kw">pub fn </span>change_directory(new_dir: <span class="kw-2">&amp;</span>str) -&gt; io::Result&lt;()&gt; {
    <span class="kw">let </span>path = Path::new(<span class="kw-2">&amp;</span>new_dir);
    <span class="kw">if </span>path.exists() &amp;&amp; path.is_dir() {
        env::set_current_dir(path)<span class="question-mark">?</span>;
        <span class="kw">let </span>shell = env::var(<span class="string">"SHELL"</span>).unwrap_or_else(|<span class="kw">_</span>| <span class="string">"/bin/sh"</span>.to_string());
        Command::new(shell).status()<span class="question-mark">?</span>;
    } <span class="kw">else </span>{
        <span class="macro">eprintln!</span>(<span class="string">"cd: {}: No such file or directory"</span>, new_dir);
    }

    <span class="prelude-val">Ok</span>(())
}

<span class="kw">pub fn </span>open_in_editor(path: <span class="kw-2">&amp;</span>str, replace_editor: bool) -&gt; io::Result&lt;()&gt; {
    <span class="kw">let </span>editor = env::var(<span class="string">"EDITOR"</span>).unwrap_or_else(|<span class="kw">_</span>| <span class="string">"vim"</span>.to_string());
    Command::new(<span class="kw-2">&amp;</span>editor)
        .arg(path)
        .arg(<span class="kw">if </span>replace_editor &amp;&amp; editor == <span class="string">"code" </span>{
            <span class="string">"--reuse-window"
        </span>} <span class="kw">else </span>{
            <span class="string">""
        </span>})
        .status()<span class="question-mark">?</span>;
    <span class="prelude-val">Ok</span>(())
}

<span class="kw">pub fn </span>get_config_dir() -&gt; PathBuf {
    <span class="comment">// check if a .config folder exists in the home directory
    </span><span class="kw">let </span>home_dir = dirs::home_dir().unwrap();
    <span class="kw">let </span>xdg_config_dir = home_dir.join(<span class="string">".config"</span>);
    <span class="kw">let </span>base_dir = <span class="kw">if </span>xdg_config_dir.exists() {
        xdg_config_dir
    } <span class="kw">else </span>{
        <span class="comment">// use the home directory
        </span>home_dir
    };
    <span class="kw">let </span>config_dir = base_dir.join(APP_NAME);
    <span class="kw">if </span>!config_dir.exists() {
        fs::create_dir(<span class="kw-2">&amp;</span>config_dir).unwrap();
    }

    config_dir
}

<span class="kw">pub fn </span>open_projects_file(read: bool, write: bool, create: bool) -&gt; File {
    <span class="kw">let </span>config_dir = get_config_dir();
    <span class="kw">let </span>projects_file = config_dir.join(<span class="string">"projects.json"</span>);
    <span class="comment">// if the file doesn't exist, create it
    </span><span class="kw">if </span>!projects_file.exists() {
        File::create(<span class="kw-2">&amp;</span>projects_file).unwrap();
    }
    fs::OpenOptions::new()
        .read(read)
        .write(write)
        .create(create)
        .open(projects_file)
        .unwrap()
}
</code></pre></div></section>