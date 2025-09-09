<html>
<body>
<!--StartFragment--><h1 data-start="291" data-end="327"><strong data-start="293" data-end="322">AWS Global Infrastructure</strong> 🌍</h1>
<p data-start="328" data-end="450">AWS has a <strong data-start="338" data-end="364">massive global network</strong> designed for <strong data-start="378" data-end="429">high availability, low latency, and scalability</strong>.<br data-start="430" data-end="433">
It consists of:</p>
<ul data-start="452" data-end="703">
<li data-start="452" data-end="490">
<p data-start="454" data-end="490"><strong data-start="454" data-end="465">Regions</strong> → Geographic locations</p>
</li>
<li data-start="491" data-end="565">
<p data-start="493" data-end="565"><strong data-start="493" data-end="521">Availability Zones (AZs)</strong> → Independent data centers inside regions</p>
</li>
<li data-start="566" data-end="620">
<p data-start="568" data-end="620"><strong data-start="568" data-end="584">Data Centers</strong> → Physical buildings with servers</p>
</li>
<li data-start="621" data-end="703">
<p data-start="623" data-end="703"><strong data-start="623" data-end="668">Edge Locations / Points of Presence (PoP)</strong> → Deliver content faster worldwide</p>
</li>
</ul>
<hr data-start="705" data-end="708">
<h2 data-start="710" data-end="736"><strong data-start="713" data-end="731">1. AWS Regions</strong> 🌎</h2>
<h3 data-start="738" data-end="758"><strong data-start="742" data-end="756">Definition</strong></h3>
<p data-start="759" data-end="900">A <strong data-start="761" data-end="771">Region</strong> is a <strong data-start="777" data-end="798">geographical area</strong> where AWS has <strong data-start="813" data-end="838">multiple data centers</strong>.<br data-start="839" data-end="842">
Each region contains <strong data-start="863" data-end="897">two or more Availability Zones</strong>.</p>
<h3 data-start="902" data-end="922"><strong data-start="906" data-end="920">Key Points</strong></h3>
<ul data-start="923" data-end="1235">
<li data-start="923" data-end="974">
<p data-start="925" data-end="974">Currently, AWS has <strong data-start="944" data-end="958">33 Regions</strong> (as of 2025).</p>
</li>
<li data-start="975" data-end="1074">
<p data-start="977" data-end="1074">Regions are <strong data-start="989" data-end="1015">completely independent</strong> of each other for security, reliability, and compliance.</p>
</li>
<li data-start="1075" data-end="1235">
<p data-start="1077" data-end="1118">Each region has a <strong data-start="1095" data-end="1110">unique name</strong> like:</p>
<ul data-start="1121" data-end="1235">
<li data-start="1121" data-end="1158">
<p data-start="1123" data-end="1158"><strong data-start="1123" data-end="1136">us-east-1</strong> → N. Virginia (USA)</p>
</li>
<li data-start="1161" data-end="1196">
<p data-start="1163" data-end="1196"><strong data-start="1163" data-end="1177">ap-south-1</strong> → Mumbai (India)</p>
</li>
<li data-start="1199" data-end="1235">
<p data-start="1201" data-end="1235"><strong data-start="1201" data-end="1214">eu-west-1</strong> → Ireland (Europe)</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="1237" data-end="1255"><strong data-start="1241" data-end="1253">Use Case</strong></h3>
<p data-start="1256" data-end="1287">You choose a region based on:</p>
<ul data-start="1288" data-end="1484">
<li data-start="1288" data-end="1345">
<p data-start="1290" data-end="1345"><strong data-start="1290" data-end="1301">Latency</strong> → Choose the region closest to your users</p>
</li>
<li data-start="1346" data-end="1413">
<p data-start="1348" data-end="1413"><strong data-start="1348" data-end="1367">Data Compliance</strong> → Some countries require local data storage</p>
</li>
<li data-start="1414" data-end="1484">
<p data-start="1416" data-end="1484"><strong data-start="1416" data-end="1440">Service Availability</strong> → Some AWS services are <strong data-start="1465" data-end="1484">region-specific</strong></p>
</li>
</ul>
<p data-start="1486" data-end="1589"><strong data-start="1486" data-end="1498">Example:</strong><br data-start="1498" data-end="1501">
If your app serves <strong data-start="1520" data-end="1536">Indian users</strong>, choose <strong data-start="1545" data-end="1568">ap-south-1 (Mumbai)</strong> for <strong data-start="1573" data-end="1588">low latency</strong>.</p>
<hr data-start="1591" data-end="1594">
<h2 data-start="1596" data-end="1635"><strong data-start="1599" data-end="1630">2. Availability Zones (AZs)</strong> 🏢</h2>
<h3 data-start="1637" data-end="1657"><strong data-start="1641" data-end="1655">Definition</strong></h3>
<p data-start="1658" data-end="1868">An <strong data-start="1661" data-end="1682">Availability Zone</strong> is a <strong data-start="1688" data-end="1723">physically isolated data center</strong> <strong data-start="1724" data-end="1743">within a region</strong>.<br data-start="1744" data-end="1747">
Each AZ has its <strong data-start="1763" data-end="1801">own power, cooling, and networking</strong>, but all AZs in a region are <strong data-start="1831" data-end="1867">connected with low-latency links</strong>.</p>
<h3 data-start="1870" data-end="1890"><strong data-start="1874" data-end="1888">Key Points</strong></h3>
<ul data-start="1891" data-end="2104">
<li data-start="1891" data-end="1964">
<p data-start="1893" data-end="1964">Each AWS Region has <strong data-start="1913" data-end="1931">at least 2 AZs</strong> (some have <strong data-start="1943" data-end="1960">3, 4, or more</strong>).</p>
</li>
<li data-start="1965" data-end="2028">
<p data-start="1967" data-end="2028">Designed for <strong data-start="1980" data-end="2001">high availability</strong> and <strong data-start="2006" data-end="2025">fault tolerance</strong>.</p>
</li>
<li data-start="2029" data-end="2104">
<p data-start="2031" data-end="2104">If one AZ goes down, another AZ in the same region can handle requests.</p>
</li>
</ul>
<h3 data-start="2106" data-end="2139"><strong data-start="2110" data-end="2137">Example — Mumbai Region</strong></h3>
<ul data-start="2140" data-end="2257">
<li data-start="2140" data-end="2175">
<p data-start="2142" data-end="2175"><strong data-start="2142" data-end="2153">Region:</strong> ap-south-1 (Mumbai)</p>
</li>
<li data-start="2176" data-end="2257">
<p data-start="2178" data-end="2203"><strong data-start="2178" data-end="2201">Availability Zones:</strong></p>
<ul data-start="2206" data-end="2257">
<li data-start="2206" data-end="2221">
<p data-start="2208" data-end="2221">ap-south-1a</p>
</li>
<li data-start="2224" data-end="2239">
<p data-start="2226" data-end="2239">ap-south-1b</p>
</li>
<li data-start="2242" data-end="2257">
<p data-start="2244" data-end="2257">ap-south-1c</p>
</li>
</ul>
</li>
</ul>
<p data-start="2259" data-end="2356">If <strong data-start="2262" data-end="2277">ap-south-1a</strong> fails, AWS automatically routes traffic to <strong data-start="2321" data-end="2336">ap-south-1b</strong> or <strong data-start="2340" data-end="2355">ap-south-1c</strong>.</p>
<hr data-start="2358" data-end="2361">
<h2 data-start="2363" data-end="2395"><strong data-start="2366" data-end="2389">3. AWS Data Centers</strong> 🖥️</h2>
<h3 data-start="2397" data-end="2417"><strong data-start="2401" data-end="2415">Definition</strong></h3>
<p data-start="2418" data-end="2544"><strong data-start="2418" data-end="2434">Data centers</strong> are the <strong data-start="2443" data-end="2465">physical buildings</strong> where AWS stores its <strong data-start="2487" data-end="2541">servers, networking equipment, and storage systems</strong>.</p>
<h3 data-start="2546" data-end="2566"><strong data-start="2550" data-end="2564">Key Points</strong></h3>
<ul data-start="2567" data-end="2863">
<li data-start="2567" data-end="2617">
<p data-start="2569" data-end="2617">Each AZ contains <strong data-start="2586" data-end="2614">one or more data centers</strong>.</p>
</li>
<li data-start="2618" data-end="2697">
<p data-start="2620" data-end="2697">Equipped with <strong data-start="2634" data-end="2653">redundant power</strong>, <strong data-start="2655" data-end="2666">cooling</strong>, and <strong data-start="2672" data-end="2694">networking systems</strong>.</p>
</li>
<li data-start="2698" data-end="2759">
<p data-start="2700" data-end="2759">Designed for <strong data-start="2713" data-end="2734">24/7 availability</strong> and <strong data-start="2739" data-end="2756">99.99% uptime</strong>.</p>
</li>
<li data-start="2760" data-end="2863">
<p data-start="2762" data-end="2793">Use <strong data-start="2766" data-end="2792">multi-layered security</strong>:</p>
<ul data-start="2796" data-end="2863">
<li data-start="2796" data-end="2816">
<p data-start="2798" data-end="2816">Biometric access</p>
</li>
<li data-start="2819" data-end="2841">
<p data-start="2821" data-end="2841">Video surveillance</p>
</li>
<li data-start="2844" data-end="2863">
<p data-start="2846" data-end="2863">Physical guards</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="2865" data-end="2882"><strong data-start="2869" data-end="2880">Example</strong></h3>
<p data-start="2883" data-end="2923">In the <strong data-start="2890" data-end="2920">Mumbai Region (ap-south-1)</strong>:</p>
<ul data-start="2924" data-end="3044">
<li data-start="2924" data-end="2988">
<p data-start="2926" data-end="2988">Each AZ (ap-south-1a, 1b, 1c) has <strong data-start="2960" data-end="2985">separate data centers</strong>.</p>
</li>
<li data-start="2989" data-end="3044">
<p data-start="2991" data-end="3044">If one <strong data-start="2998" data-end="3013">data center</strong> fails, other AZs keep working.</p>
</li>
</ul>
<hr data-start="3046" data-end="3049">
<h2 data-start="3051" data-end="3107"><strong data-start="3054" data-end="3102">4. Edge Locations / Points of Presence (PoP)</strong> 🚀</h2>
<h3 data-start="3109" data-end="3129"><strong data-start="3113" data-end="3127">Definition</strong></h3>
<p data-start="3130" data-end="3299"><strong data-start="3130" data-end="3148">Edge Locations</strong> are <strong data-start="3153" data-end="3201">AWS content delivery network (CDN) endpoints</strong> used by <strong data-start="3210" data-end="3231">Amazon CloudFront</strong> and <strong data-start="3236" data-end="3262">AWS Global Accelerator</strong> to <strong data-start="3266" data-end="3296">cache data closer to users</strong>.</p>
<h3 data-start="3301" data-end="3321"><strong data-start="3305" data-end="3319">Key Points</strong></h3>
<ul data-start="3322" data-end="3684">
<li data-start="3322" data-end="3368">
<p data-start="3324" data-end="3368">AWS has <strong data-start="3332" data-end="3355">600+ Edge Locations</strong> worldwide.</p>
</li>
<li data-start="3369" data-end="3432">
<p data-start="3371" data-end="3432">Designed for <strong data-start="3384" data-end="3399">low latency</strong> and <strong data-start="3404" data-end="3429">fast content delivery</strong>.</p>
</li>
<li data-start="3433" data-end="3594">
<p data-start="3435" data-end="3458">Handle services like:</p>
<ul data-start="3461" data-end="3594">
<li data-start="3461" data-end="3509">
<p data-start="3463" data-end="3509"><strong data-start="3463" data-end="3490">Amazon CloudFront (CDN)</strong> → Caches content</p>
</li>
<li data-start="3512" data-end="3549">
<p data-start="3514" data-end="3549"><strong data-start="3514" data-end="3530">AWS Route 53</strong> → DNS resolution</p>
</li>
<li data-start="3552" data-end="3594">
<p data-start="3554" data-end="3594"><strong data-start="3554" data-end="3574">AWS Shield / WAF</strong> → DDoS protection</p>
</li>
</ul>
</li>
<li data-start="3595" data-end="3684">
<p data-start="3597" data-end="3684">Edge Locations are <strong data-start="3616" data-end="3648">different from Regions &amp; AZs</strong> — they are <strong data-start="3660" data-end="3683">closer to end users</strong>.</p>
</li>
</ul>
<h3 data-start="3686" data-end="3703"><strong data-start="3690" data-end="3701">Example</strong></h3>
<p data-start="3704" data-end="3793">If your app is hosted in <strong data-start="3729" data-end="3752">Mumbai (ap-south-1)</strong> but a user opens it from <strong data-start="3778" data-end="3790">New York</strong>,</p>
<ul data-start="3794" data-end="3936">
<li data-start="3794" data-end="3854">
<p data-start="3796" data-end="3854">CloudFront caches the data in <strong data-start="3826" data-end="3852">New York Edge Location</strong></p>
</li>
<li data-start="3855" data-end="3936">
<p data-start="3857" data-end="3936">User gets <strong data-start="3867" data-end="3889">fast loading speed</strong> without connecting directly to Mumbai servers.</p>
</li>
</ul>
<hr data-start="3938" data-end="3941">
<h2 data-start="3943" data-end="3980"><strong data-start="3946" data-end="3975">5. How They Work Together</strong> 🧩</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Component | Definition | Purpose | Example
-- | -- | -- | --
Region | Geographic area containing AZs | Choose where your resources live | ap-south-1 (Mumbai)
Availability Zone | Independent data centers within a region | High availability & fault tolerance | ap-south-1a, ap-south-1b
Data Center | Physical infrastructure inside AZs | Stores servers & networking gear | Inside ap-south-1a
Edge Location / PoP | CDN endpoints closer to users | Faster content delivery | CloudFront caching in Bangalore

</div></div>
<hr data-start="4699" data-end="4702">
<h2 data-start="4704" data-end="4752"><strong data-start="4707" data-end="4750">6. Visual Diagram of AWS Infrastructure</strong></h2>
<pre class="overflow-visible!" data-start="4754" data-end="5250"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>                    🌎 AWS Global Infrastructure
 ┌────────────────────────┐
 │   Region (ap-south-</span><span><span class="hljs-number">1</span></span><span>)   │  → Geographic Area
 └──────┬───────────┬─────┘
        │           │
 ┌──────┴───┐   ┌───┴──────┐
 │ AZ-</span><span><span class="hljs-number">1</span></span><span> (a) │   │ AZ-</span><span><span class="hljs-number">2</span></span><span> (b) │  → Isolated Data Centers
 └──────┬───┘   └───┬──────┘
        │           │
   ┌────┴────┐   ┌──┴─────┐
   │ Servers │   │ Storage│  → Inside Data Centers
   └─────────┘   └────────┘
        ↑
   Edge Locations
   (CloudFront CDN → Caches data near users)
</span></span></code></div></div></pre>
<hr data-start="5252" data-end="5255">
<h2 data-start="5257" data-end="5290"><strong data-start="5260" data-end="5285">7. Real-World Example</strong> 🌐</h2>
<p data-start="5292" data-end="5341">Imagine you build an <strong data-start="5313" data-end="5331">e-commerce app</strong> on AWS:</p>
<ul data-start="5342" data-end="5662">
<li data-start="5342" data-end="5397">
<p data-start="5344" data-end="5397">You host the app in <strong data-start="5364" data-end="5387">ap-south-1 (Mumbai)</strong> Region.</p>
</li>
<li data-start="5398" data-end="5438">
<p data-start="5400" data-end="5438">Use <strong data-start="5404" data-end="5413">3 AZs</strong> for high availability.</p>
</li>
<li data-start="5439" data-end="5503">
<p data-start="5441" data-end="5503">AWS automatically manages <strong data-start="5467" data-end="5483">data centers</strong> inside these AZs.</p>
</li>
<li data-start="5504" data-end="5601">
<p data-start="5506" data-end="5601">Use <strong data-start="5510" data-end="5539">CloudFront Edge Locations</strong> in Delhi, London, and New York to <strong data-start="5574" data-end="5598">cache product images</strong>.</p>
</li>
<li data-start="5602" data-end="5662">
<p data-start="5604" data-end="5662">Users worldwide get <strong data-start="5624" data-end="5661">fast, reliable, and secure access</strong>.</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>