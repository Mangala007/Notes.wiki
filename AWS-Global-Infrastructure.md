<html>
<body>
<!--StartFragment--><h1 data-start="353" data-end="389"><strong data-start="355" data-end="384">AWS Global Infrastructure</strong> 🌍</h1>
<p data-start="391" data-end="546">AWS (Amazon Web Services) has a <strong data-start="423" data-end="441">global network</strong> designed for <strong data-start="455" data-end="504">speed, reliability, security, and scalability</strong>.<br data-start="505" data-end="508">
It consists of four main components:</p>
<ol data-start="548" data-end="689">
<li data-start="548" data-end="571">
<p data-start="551" data-end="571"><strong data-start="551" data-end="566">AWS Regions</strong> 🌎</p>
</li>
<li data-start="572" data-end="608">
<p data-start="575" data-end="608"><strong data-start="575" data-end="603">Availability Zones (AZs)</strong> 🏢</p>
</li>
<li data-start="609" data-end="634">
<p data-start="612" data-end="634"><strong data-start="612" data-end="628">Data Centers</strong> 🖥️</p>
</li>
<li data-start="635" data-end="689">
<p data-start="638" data-end="689"><strong data-start="638" data-end="684">Edge Locations / Points of Presence (PoPs)</strong> 🚀</p>
</li>
</ol>
<p data-start="691" data-end="712">Let's dive into each.</p>
<hr data-start="714" data-end="717">
<h2 data-start="719" data-end="745"><strong data-start="722" data-end="740">1. AWS Regions</strong> 🌎</h2>
<h3 data-start="747" data-end="764"><strong data-start="751" data-end="762">Meaning</strong></h3>
<p data-start="765" data-end="887">An <strong data-start="768" data-end="782">AWS Region</strong> is a <strong data-start="788" data-end="811">geographic location</strong> where AWS has <strong data-start="826" data-end="863">multiple Availability Zones (AZs)</strong> and <strong data-start="868" data-end="884">data centers</strong>.</p>
<h3 data-start="889" data-end="923"><strong data-start="893" data-end="906">Key Facts</strong> <em data-start="907" data-end="921">(as of 2025)</em></h3>
<ul data-start="924" data-end="1068">
<li data-start="924" data-end="953">
<p data-start="926" data-end="953"><strong data-start="926" data-end="944">Total Regions:</strong> <strong data-start="945" data-end="951">36</strong></p>
</li>
<li data-start="954" data-end="1008">
<p data-start="956" data-end="1008">Each Region has <strong data-start="972" data-end="1005">at least 3 Availability Zones</strong>.</p>
</li>
<li data-start="1009" data-end="1068">
<p data-start="1011" data-end="1068">Regions are <strong data-start="1023" data-end="1049">completely independent</strong> from each other.</p>
</li>
</ul>
<h3 data-start="1070" data-end="1097"><strong data-start="1074" data-end="1095">Naming Convention</strong></h3>
<p data-start="1098" data-end="1134">AWS Regions have <strong data-start="1115" data-end="1131">unique codes</strong>:</p>
<ul data-start="1135" data-end="1256">
<li data-start="1135" data-end="1177">
<p data-start="1137" data-end="1177"><strong data-start="1137" data-end="1151">ap-south-1</strong> → Asia Pacific (Mumbai)</p>
</li>
<li data-start="1178" data-end="1219">
<p data-start="1180" data-end="1219"><strong data-start="1180" data-end="1193">us-east-1</strong> → US East (N. Virginia)</p>
</li>
<li data-start="1220" data-end="1256">
<p data-start="1222" data-end="1256"><strong data-start="1222" data-end="1235">eu-west-1</strong> → Europe (Ireland)</p>
</li>
</ul>
<h3 data-start="1258" data-end="1286"><strong data-start="1262" data-end="1284">Purpose of Regions</strong></h3>
<ul data-start="1287" data-end="1510">
<li data-start="1287" data-end="1510">
<p data-start="1289" data-end="1318">You choose a region based on:</p>
<ul data-start="1321" data-end="1510">
<li data-start="1321" data-end="1376">
<p data-start="1323" data-end="1376"><strong data-start="1323" data-end="1338">Low latency</strong> → Choose the nearest region to users.</p>
</li>
<li data-start="1379" data-end="1440">
<p data-start="1381" data-end="1440"><strong data-start="1381" data-end="1400">Data compliance</strong> → Some countries require local storage.</p>
</li>
<li data-start="1443" data-end="1510">
<p data-start="1445" data-end="1510"><strong data-start="1445" data-end="1469">Service availability</strong> → Some AWS services are region-specific.</p>
</li>
</ul>
</li>
</ul>
<p data-start="1512" data-end="1615"><strong data-start="1512" data-end="1523">Example</strong>:<br data-start="1524" data-end="1527">
If your users are in <strong data-start="1548" data-end="1557">India</strong>, choose <strong data-start="1566" data-end="1589">ap-south-1 (Mumbai)</strong> for <strong data-start="1594" data-end="1614">fast performance</strong>.</p>
<hr data-start="1617" data-end="1620">
<h2 data-start="1622" data-end="1661"><strong data-start="1625" data-end="1656">2. Availability Zones (AZs)</strong> 🏢</h2>
<h3 data-start="1663" data-end="1680"><strong data-start="1667" data-end="1678">Meaning</strong></h3>
<p data-start="1681" data-end="1906">An <strong data-start="1684" data-end="1705">Availability Zone</strong> is a <strong data-start="1711" data-end="1745">separate, isolated data center</strong> within a <strong data-start="1755" data-end="1765">Region</strong>.<br data-start="1766" data-end="1769">
Each AZ has its <strong data-start="1785" data-end="1827">own power supply, cooling, and network</strong>, but all AZs in a Region are <strong data-start="1857" data-end="1905">connected with high-speed, low-latency links</strong>.</p>
<h3 data-start="1908" data-end="1942"><strong data-start="1912" data-end="1925">Key Facts</strong> <em data-start="1926" data-end="1940">(as of 2025)</em></h3>
<ul data-start="1943" data-end="2121">
<li data-start="1943" data-end="1988">
<p data-start="1945" data-end="1988"><strong data-start="1945" data-end="1959">Total AZs:</strong> <strong data-start="1960" data-end="1967">114</strong> across 36 Regions.</p>
</li>
<li data-start="1989" data-end="2057">
<p data-start="1991" data-end="2057">Each Region has <strong data-start="2007" data-end="2029">a minimum of 3 AZs</strong>, some have <strong data-start="2041" data-end="2054">4 or more</strong>.</p>
</li>
<li data-start="2058" data-end="2121">
<p data-start="2060" data-end="2121">Designed for <strong data-start="2073" data-end="2094">high availability</strong> and <strong data-start="2099" data-end="2118">fault tolerance</strong>.</p>
</li>
</ul>
<h3 data-start="2123" data-end="2154"><strong data-start="2127" data-end="2152">Why AZs Are Important</strong></h3>
<ul data-start="2155" data-end="2312">
<li data-start="2155" data-end="2232">
<p data-start="2157" data-end="2232">If <strong data-start="2160" data-end="2180">one AZ goes down</strong>, your app can <strong data-start="2195" data-end="2215">continue running</strong> from another AZ.</p>
</li>
<li data-start="2233" data-end="2312">
<p data-start="2235" data-end="2312">You can <strong data-start="2243" data-end="2265">distribute servers</strong> across multiple AZs for <strong data-start="2290" data-end="2311">disaster recovery</strong>.</p>
</li>
</ul>
<p data-start="2314" data-end="2357"><strong data-start="2314" data-end="2355">Example — Mumbai Region (ap-south-1):</strong></p>
<ul data-start="2358" data-end="2439">
<li data-start="2358" data-end="2439">
<p data-start="2360" data-end="2385"><strong data-start="2360" data-end="2383">Availability Zones:</strong></p>
<ul data-start="2388" data-end="2439">
<li data-start="2388" data-end="2403">
<p data-start="2390" data-end="2403">ap-south-1a</p>
</li>
<li data-start="2406" data-end="2421">
<p data-start="2408" data-end="2421">ap-south-1b</p>
</li>
<li data-start="2424" data-end="2439">
<p data-start="2426" data-end="2439">ap-south-1c</p>
</li>
</ul>
</li>
</ul>
<p data-start="2441" data-end="2539">If <strong data-start="2444" data-end="2459">ap-south-1a</strong> fails, your traffic automatically shifts to <strong data-start="2504" data-end="2519">ap-south-1b</strong> or <strong data-start="2523" data-end="2538">ap-south-1c</strong>.</p>
<hr data-start="2541" data-end="2544">
<h2 data-start="2546" data-end="2578"><strong data-start="2549" data-end="2572">3. AWS Data Centers</strong> 🖥️</h2>
<h3 data-start="2580" data-end="2597"><strong data-start="2584" data-end="2595">Meaning</strong></h3>
<p data-start="2598" data-end="2739">AWS <strong data-start="2602" data-end="2618">data centers</strong> are the <strong data-start="2627" data-end="2650">physical facilities</strong> where Amazon keeps its <strong data-start="2674" data-end="2738">servers, storage, networking equipment, and security systems</strong>.</p>
<h3 data-start="2741" data-end="2775"><strong data-start="2745" data-end="2758">Key Facts</strong> <em data-start="2759" data-end="2773">(as of 2025)</em></h3>
<ul data-start="2776" data-end="2979">
<li data-start="2776" data-end="2830">
<p data-start="2778" data-end="2830">Around <strong data-start="2785" data-end="2817">135+ hyperscale data centers</strong> worldwide.</p>
</li>
<li data-start="2831" data-end="2881">
<p data-start="2833" data-end="2881"><strong data-start="2833" data-end="2879">Each AZ contains one or more data centers.</strong></p>
</li>
<li data-start="2882" data-end="2933">
<p data-start="2884" data-end="2933">Each data center has <strong data-start="2905" data-end="2930">50,000–80,000 servers</strong>.</p>
</li>
<li data-start="2934" data-end="2979">
<p data-start="2936" data-end="2979">AWS has <strong data-start="2944" data-end="2976">5–6 million servers globally</strong>.</p>
</li>
</ul>
<h3 data-start="2981" data-end="3019"><strong data-start="2985" data-end="3017">Features of AWS Data Centers</strong></h3>
<ul data-start="3020" data-end="3208">
<li data-start="3020" data-end="3059">
<p data-start="3022" data-end="3059"><strong data-start="3022" data-end="3043">24/7 power supply</strong> with backups.</p>
</li>
<li data-start="3060" data-end="3115">
<p data-start="3062" data-end="3115"><strong data-start="3062" data-end="3091">Redundant cooling systems</strong> to avoid overheating.</p>
</li>
<li data-start="3116" data-end="3208">
<p data-start="3118" data-end="3145"><strong data-start="3118" data-end="3144">Multi-layered security</strong>:</p>
<ul data-start="3148" data-end="3208">
<li data-start="3148" data-end="3168">
<p data-start="3150" data-end="3168">Biometric access</p>
</li>
<li data-start="3171" data-end="3190">
<p data-start="3173" data-end="3190">CCTV monitoring</p>
</li>
<li data-start="3193" data-end="3208">
<p data-start="3195" data-end="3208">24x7 guards</p>
</li>
</ul>
</li>
</ul>
<p data-start="3210" data-end="3328"><strong data-start="3210" data-end="3221">Example</strong>:<br data-start="3222" data-end="3225">
Inside <strong data-start="3232" data-end="3247">ap-south-1a</strong>, AWS may have <strong data-start="3262" data-end="3296">two or more large data centers</strong> to handle millions of requests.</p>
<hr data-start="3330" data-end="3333">
<h2 data-start="3335" data-end="3392"><strong data-start="3338" data-end="3387">4. Edge Locations / Points of Presence (PoPs)</strong> 🚀</h2>
<h3 data-start="3394" data-end="3411"><strong data-start="3398" data-end="3409">Meaning</strong></h3>
<p data-start="3412" data-end="3601"><strong data-start="3412" data-end="3430">Edge Locations</strong> are <strong data-start="3435" data-end="3478">AWS servers placed near users worldwide</strong> to <strong data-start="3482" data-end="3508">deliver content faster</strong>.<br data-start="3509" data-end="3512">
They are part of the <strong data-start="3533" data-end="3571">AWS Content Delivery Network (CDN)</strong> called <strong data-start="3579" data-end="3600">Amazon CloudFront</strong>.</p>
<h3 data-start="3603" data-end="3637"><strong data-start="3607" data-end="3620">Key Facts</strong> <em data-start="3621" data-end="3635">(as of 2025)</em></h3>
<ul data-start="3638" data-end="3763">
<li data-start="3638" data-end="3676">
<p data-start="3640" data-end="3676"><strong data-start="3640" data-end="3665">Total Edge Locations:</strong> <strong data-start="3666" data-end="3674">400+</strong></p>
</li>
<li data-start="3677" data-end="3713">
<p data-start="3679" data-end="3713"><strong data-start="3679" data-end="3704">Regional Edge Caches:</strong> <strong data-start="3705" data-end="3711">13</strong></p>
</li>
<li data-start="3714" data-end="3763">
<p data-start="3716" data-end="3763"><strong data-start="3716" data-end="3752">Total Points of Presence (PoPs):</strong> <strong data-start="3753" data-end="3761">410+</strong></p>
</li>
</ul>
<h3 data-start="3765" data-end="3788"><strong data-start="3769" data-end="3786">How They Work</strong></h3>
<ul data-start="3789" data-end="3964">
<li data-start="3789" data-end="3918">
<p data-start="3791" data-end="3918">When a user requests a video, image, or file, AWS <strong data-start="3841" data-end="3885">serves it from the nearest Edge Location</strong> instead of the main data center.</p>
</li>
<li data-start="3919" data-end="3964">
<p data-start="3921" data-end="3964">Reduces <strong data-start="3929" data-end="3940">latency</strong> and improves <strong data-start="3954" data-end="3963">speed</strong>.</p>
</li>
</ul>
<p data-start="3966" data-end="3980"><strong data-start="3966" data-end="3977">Example</strong>:</p>
<ul data-start="3981" data-end="4238">
<li data-start="3981" data-end="4027">
<p data-start="3983" data-end="4027">Your website is hosted in <strong data-start="4009" data-end="4026">Mumbai Region</strong>.</p>
</li>
<li data-start="4028" data-end="4070">
<p data-start="4030" data-end="4070">A user in <strong data-start="4040" data-end="4052">New York</strong> opens your app.</p>
</li>
<li data-start="4071" data-end="4182">
<p data-start="4073" data-end="4182">AWS <strong data-start="4077" data-end="4091">CloudFront</strong> fetches the data <strong data-start="4109" data-end="4117">once</strong> from Mumbai and <strong data-start="4134" data-end="4147">stores it</strong> in a <strong data-start="4153" data-end="4179">New York Edge Location</strong>.</p>
</li>
<li data-start="4183" data-end="4238">
<p data-start="4185" data-end="4238">Next time, the New York user gets data <strong data-start="4224" data-end="4237">instantly</strong>.</p>
</li>
</ul>
<hr data-start="4240" data-end="4243">
<h2 data-start="4245" data-end="4290"><strong data-start="4248" data-end="4288">5. AWS Infrastructure Overview Table</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Component | Meaning | Count (2025) | Purpose | Example
-- | -- | -- | -- | --
Region | Geographical area with multiple AZs | 36 | Choose where to host apps | ap-south-1
Availability Zone | Isolated data center(s) in a Region | 114 | High availability & fault tolerance | ap-south-1a
Data Center | Physical infrastructure for AWS servers | 135+ | Store, process & manage data | Inside AZs
Edge Location | CDN endpoints closer to users | 400+ | Faster content delivery | CloudFront PoP
PoPs | Edge + Regional Caches | 410+ | Speed up global connectivity | Worldwide

</div></div>
<hr data-start="5261" data-end="5264">
<h2 data-start="5266" data-end="5314"><strong data-start="5269" data-end="5312">6. Visual Diagram of AWS Infrastructure</strong></h2>
<pre class="overflow-visible!" data-start="5316" data-end="5808"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>             🌎 AWS Global Infrastructure
  ┌──────────────────────────┐
  │        AWS Region        │  → (e.g., ap-south-</span><span><span class="hljs-number">1</span></span><span>, Mumbai)
  └──────┬─────────┬────────┘
         │         │
 ┌───────┴───┐ ┌───┴───────┐
 │ AZ-</span><span><span class="hljs-number">1</span></span><span>      │ │ AZ-</span><span><span class="hljs-number">2</span></span><span>      │  → Separate, isolated data centers
 │ </span><span><span class="hljs-number">50</span></span><span>K servers│ │ </span><span><span class="hljs-number">60</span></span><span>K servers│
 └───────┬────┘ └────┬──────┘
         │           │
   ┌─────┴───────────┴─────┐
   │       Edge Locations   │  → </span><span><span class="hljs-number">400</span></span><span>+ worldwide, </span><span><span class="hljs-attribute">content</span></span><span> caching
   └───────────────────────┘
</span></span></code></div></div></pre>
<hr data-start="5810" data-end="5813">
<h2 data-start="5815" data-end="5848"><strong data-start="5818" data-end="5843">7. Real-World Example</strong> 🌐</h2>
<p data-start="5850" data-end="5893">Imagine you launch an <strong data-start="5872" data-end="5890">e-commerce app</strong>:</p>
<ul data-start="5895" data-end="6232">
<li data-start="5895" data-end="5954">
<p data-start="5897" data-end="5954">You <strong data-start="5901" data-end="5917">host servers</strong> in <strong data-start="5921" data-end="5944">ap-south-1 (Mumbai)</strong> Region.</p>
</li>
<li data-start="5955" data-end="6003">
<p data-start="5957" data-end="6003">You use <strong data-start="5965" data-end="5974">3 AZs</strong> for <strong data-start="5979" data-end="6000">high availability</strong>.</p>
</li>
<li data-start="6004" data-end="6074">
<p data-start="6006" data-end="6074">AWS data centers inside those AZs handle millions of transactions.</p>
</li>
<li data-start="6075" data-end="6179">
<p data-start="6077" data-end="6179">Use <strong data-start="6081" data-end="6110">CloudFront Edge Locations</strong> in <strong data-start="6114" data-end="6145">Delhi, London, and New York</strong> to <strong data-start="6149" data-end="6176">cache images and videos</strong>.</p>
</li>
<li data-start="6180" data-end="6232">
<p data-start="6182" data-end="6232">Users around the world <strong data-start="6205" data-end="6231">access your app faster</strong>.</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>