<html>
<body>
<!--StartFragment--><h1 data-start="202" data-end="236"><strong data-start="204" data-end="231">1. What is VPC Peering?</strong> 🔗</h1>
<p data-start="237" data-end="433"><strong data-start="237" data-end="252">VPC Peering</strong> is a <strong data-start="258" data-end="283">networking connection</strong> between <strong data-start="292" data-end="304">two VPCs</strong> (Virtual Private Clouds) that allows them to <strong data-start="350" data-end="381">communicate with each other</strong> <strong data-start="382" data-end="395">privately</strong> using their <strong data-start="408" data-end="432">private IP addresses</strong>.</p>
<ul data-start="435" data-end="703">
<li data-start="435" data-end="542">
<p data-start="437" data-end="542">It’s like creating a <strong data-start="458" data-end="481">direct private road</strong> between two separate apartments (VPCs) inside the AWS world.</p>
</li>
<li data-start="543" data-end="631">
<p data-start="545" data-end="631">The communication <strong data-start="563" data-end="605">never goes through the public internet</strong> → it’s <strong data-start="613" data-end="630">secure &amp; fast</strong>.</p>
</li>
<li data-start="632" data-end="703">
<p data-start="634" data-end="703">Works <strong data-start="640" data-end="670">within the same AWS Region</strong> or <strong data-start="674" data-end="702">across different regions</strong>.</p>
</li>
</ul>
<hr data-start="705" data-end="708">
<h1 data-start="710" data-end="750"><strong data-start="712" data-end="745">2. Why Do We Use VPC Peering?</strong> 🤔</h1>
<p data-start="751" data-end="829">We use <strong data-start="758" data-end="773">VPC peering</strong> when we want two VPCs to <strong data-start="799" data-end="818">share resources</strong> privately.</p>
<h3 data-start="831" data-end="850"><strong data-start="835" data-end="848">Use Cases</strong> ✅</h3>
<ul data-start="851" data-end="1170">
<li data-start="851" data-end="922">
<p data-start="853" data-end="922">Connecting <strong data-start="864" data-end="889">two departments’ VPCs</strong> → Example: Finance VPC ↔ HR VPC.</p>
</li>
<li data-start="923" data-end="1003">
<p data-start="925" data-end="1003">Sharing <strong data-start="933" data-end="946">databases</strong> → Web servers in <strong data-start="964" data-end="973">VPC A</strong> access database in <strong data-start="993" data-end="1002">VPC B</strong>.</p>
</li>
<li data-start="1004" data-end="1079">
<p data-start="1006" data-end="1079">Linking <strong data-start="1014" data-end="1040">different AWS accounts</strong> → If two teams have separate accounts.</p>
</li>
<li data-start="1080" data-end="1170">
<p data-start="1082" data-end="1170">Multi-region setup → Connect VPCs in <strong data-start="1119" data-end="1129">Mumbai</strong> and <strong data-start="1134" data-end="1147">Singapore</strong> for disaster recovery.</p>
</li>
</ul>
<hr data-start="1172" data-end="1175">
<h1 data-start="1177" data-end="1210"><strong data-start="1179" data-end="1207">3. How VPC Peering Works</strong> 🔄</h1>
<h3 data-start="1212" data-end="1245"><strong data-start="1216" data-end="1245">Step 1 — Request &amp; Accept</strong></h3>
<ul data-start="1246" data-end="1343">
<li data-start="1246" data-end="1299">
<p data-start="1248" data-end="1299"><strong data-start="1248" data-end="1257">VPC A</strong> sends a <strong data-start="1266" data-end="1285">peering request</strong> to <strong data-start="1289" data-end="1298">VPC B</strong>.</p>
</li>
<li data-start="1300" data-end="1340">
<p data-start="1302" data-end="1340"><strong data-start="1302" data-end="1311">VPC B</strong> must <strong data-start="1317" data-end="1327">accept</strong> the request.</p>
</li>
</ul>
<h3 data-start="1344" data-end="1377"><strong data-start="1348" data-end="1377">Step 2 — Configure Routes</strong></h3>
<ul data-start="1378" data-end="1465">
<li data-start="1378" data-end="1421">
<p data-start="1380" data-end="1421">Update the <strong data-start="1391" data-end="1407">Route Tables</strong> in both VPCs.</p>
</li>
<li data-start="1422" data-end="1465">
<p data-start="1424" data-end="1465">This tells AWS <strong data-start="1439" data-end="1464">where to send traffic</strong>.</p>
</li>
</ul>
<h3 data-start="1467" data-end="1502"><strong data-start="1471" data-end="1502">Step 3 — Set Security Rules</strong></h3>
<ul data-start="1503" data-end="1574">
<li data-start="1503" data-end="1574">
<p data-start="1505" data-end="1574">Allow inbound &amp; outbound traffic in <strong data-start="1541" data-end="1560">Security Groups</strong> or <strong data-start="1564" data-end="1573">NACLs</strong>.</p>
</li>
</ul>
<p data-start="1576" data-end="1636">Once this is done → both VPCs can <strong data-start="1610" data-end="1635">communicate privately</strong>.</p>
<hr data-start="1638" data-end="1641">
<h1 data-start="1643" data-end="1674"><strong data-start="1645" data-end="1669">4. Real-Life Example</strong> 🌐</h1>
<p data-start="1676" data-end="1708">Let's say you have <strong data-start="1695" data-end="1707">two VPCs</strong>:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
VPC | CIDR Range | Purpose
-- | -- | --
VPC A | 10.0.0.0/16 | Web Application
VPC B | 192.168.0.0/16 | Database Layer

</div></div><!--EndFragment-->
</body>
</html>