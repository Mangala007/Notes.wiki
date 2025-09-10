<html>
<body>
<!--StartFragment--><h1 data-start="294" data-end="325"><strong data-start="296" data-end="322">1. What is a Firewall?</strong> 🔒</h1>
<p data-start="326" data-end="533">A <strong data-start="328" data-end="340">firewall</strong> controls <strong data-start="350" data-end="373">inbound (coming in)</strong> and <strong data-start="378" data-end="402">outbound (going out)</strong> traffic.<br data-start="411" data-end="414">
It acts like a <strong data-start="429" data-end="447">security guard</strong> for your AWS resources — deciding which <strong data-start="488" data-end="507">data is allowed</strong> and which is <strong data-start="521" data-end="532">blocked</strong>.</p>
<hr data-start="535" data-end="538">
<h1 data-start="540" data-end="574"><strong data-start="542" data-end="574">2. Types of Firewalls in AWS</strong></h1>
<p data-start="575" data-end="622">There are <strong data-start="585" data-end="612">3 main firewall options</strong> in AWS:</p>
<hr data-start="624" data-end="627">
<h2 data-start="629" data-end="659"><strong data-start="632" data-end="659">A. Security Groups (SG)</strong></h2>
<ul data-start="660" data-end="1133">
<li data-start="660" data-end="717">
<p data-start="662" data-end="717"><strong data-start="662" data-end="672">Level:</strong> Instance-level firewall (for EC2, RDS, etc.)</p>
</li>
<li data-start="718" data-end="769">
<p data-start="720" data-end="769"><strong data-start="720" data-end="733">Controls:</strong> <strong data-start="734" data-end="745">Inbound</strong> + <strong data-start="748" data-end="760">Outbound</strong> traffic.</p>
</li>
<li data-start="770" data-end="859">
<p data-start="772" data-end="859"><strong data-start="772" data-end="785">Stateful:</strong> If you allow inbound, the <strong data-start="812" data-end="858">response outbound is automatically allowed</strong>.</p>
</li>
<li data-start="860" data-end="968">
<p data-start="862" data-end="885"><strong data-start="862" data-end="883">Default Behavior:</strong></p>
<ul data-start="888" data-end="968">
<li data-start="888" data-end="926">
<p data-start="890" data-end="926">Inbound = <strong data-start="900" data-end="922">Everything blocked</strong> ❌</p>
</li>
<li data-start="929" data-end="968">
<p data-start="931" data-end="968">Outbound = <strong data-start="942" data-end="964">Everything allowed</strong> ✅</p>
</li>
</ul>
</li>
<li data-start="969" data-end="1133">
<p data-start="971" data-end="983"><strong data-start="971" data-end="983">Example:</strong></p>
<ul data-start="988" data-end="1133">
<li data-start="988" data-end="1040">
<p data-start="990" data-end="1040">Allow <strong data-start="996" data-end="1009">HTTP (80)</strong> → Users can open your website.</p>
</li>
<li data-start="1045" data-end="1091">
<p data-start="1047" data-end="1091">Allow <strong data-start="1053" data-end="1065">SSH (22)</strong> → You can connect to EC2.</p>
</li>
<li data-start="1096" data-end="1133">
<p data-start="1098" data-end="1133">Block all other ports for security.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1135" data-end="1138">
<h2 data-start="1140" data-end="1168"><strong data-start="1143" data-end="1168">B. Network ACL (NACL)</strong></h2>
<ul data-start="1169" data-end="1627">
<li data-start="1169" data-end="1247">
<p data-start="1171" data-end="1247"><strong data-start="1171" data-end="1181">Level:</strong> Subnet-level firewall (applies to all resources inside a subnet).</p>
</li>
<li data-start="1248" data-end="1299">
<p data-start="1250" data-end="1299"><strong data-start="1250" data-end="1263">Controls:</strong> <strong data-start="1264" data-end="1275">Inbound</strong> + <strong data-start="1278" data-end="1290">Outbound</strong> traffic.</p>
</li>
<li data-start="1300" data-end="1378">
<p data-start="1302" data-end="1378"><strong data-start="1302" data-end="1316">Stateless:</strong> You must <strong data-start="1326" data-end="1352">allow rules separately</strong> for inbound and outbound.</p>
</li>
<li data-start="1379" data-end="1473">
<p data-start="1381" data-end="1396"><strong data-start="1381" data-end="1394">Use Case:</strong></p>
<ul data-start="1399" data-end="1473">
<li data-start="1399" data-end="1425">
<p data-start="1401" data-end="1425">Block a <strong data-start="1409" data-end="1424">specific IP</strong>.</p>
</li>
<li data-start="1428" data-end="1473">
<p data-start="1430" data-end="1473">Add <strong data-start="1434" data-end="1452">extra security</strong> at the subnet level.</p>
</li>
</ul>
</li>
<li data-start="1474" data-end="1627">
<p data-start="1476" data-end="1488"><strong data-start="1476" data-end="1488">Example:</strong></p>
<ul data-start="1493" data-end="1627">
<li data-start="1493" data-end="1536">
<p data-start="1495" data-end="1536">Allow inbound <strong data-start="1509" data-end="1519">80/443</strong> for web servers.</p>
</li>
<li data-start="1541" data-end="1579">
<p data-start="1543" data-end="1579">Deny inbound from <strong data-start="1561" data-end="1578">malicious IPs</strong>.</p>
</li>
<li data-start="1584" data-end="1627">
<p data-start="1586" data-end="1627">Allow outbound <strong data-start="1601" data-end="1614">0.0.0.0/0</strong> for updates.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1629" data-end="1632">
<h2 data-start="1634" data-end="1684"><strong data-start="1637" data-end="1684">C. AWS Network Firewall (Advanced Firewall)</strong></h2>
<ul data-start="1685" data-end="1992">
<li data-start="1685" data-end="1725">
<p data-start="1687" data-end="1725"><strong data-start="1687" data-end="1697">Level:</strong> VPC-level managed firewall.</p>
</li>
<li data-start="1726" data-end="1869">
<p data-start="1728" data-end="1743"><strong data-start="1728" data-end="1741">Use Case:</strong></p>
<ul data-start="1746" data-end="1869">
<li data-start="1746" data-end="1773">
<p data-start="1748" data-end="1773">Protects <strong data-start="1757" data-end="1772">entire VPCs</strong>.</p>
</li>
<li data-start="1776" data-end="1814">
<p data-start="1778" data-end="1814">Provides <strong data-start="1787" data-end="1813">deep packet inspection</strong>.</p>
</li>
<li data-start="1817" data-end="1869">
<p data-start="1819" data-end="1869">Allows <strong data-start="1826" data-end="1868">rules for domain names, IPs, protocols</strong>.</p>
</li>
</ul>
</li>
<li data-start="1870" data-end="1992">
<p data-start="1872" data-end="1887"><strong data-start="1872" data-end="1885">Best For:</strong></p>
<ul data-start="1890" data-end="1992">
<li data-start="1890" data-end="1943">
<p data-start="1892" data-end="1943">Enterprises needing <strong data-start="1912" data-end="1942">centralized firewall rules</strong>.</p>
</li>
<li data-start="1946" data-end="1992">
<p data-start="1948" data-end="1992">Protection against <strong data-start="1967" data-end="1991">malware &amp; data leaks</strong>.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1994" data-end="1997">
<h1 data-start="1999" data-end="2022"><strong data-start="2001" data-end="2022">3. Simple Example</strong></h1>
<p data-start="2023" data-end="2078">Let’s assume you have an <strong data-start="2048" data-end="2064">EC2 instance</strong> in a <strong data-start="2070" data-end="2077">VPC</strong>:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Firewall Type | Where It Works | What It Does | Example
-- | -- | -- | --
Security Group | EC2 Level | Controls access to/from instance | Allow SSH only for your IP
NACL | Subnet Level | Controls traffic for all resources in a subnet | Block an entire country’s IP range
Network Firewall | VPC Level | Protects entire VPC | Block malicious domains

</div></div>
<hr data-start="3725" data-end="3728">
<h1 data-start="3730" data-end="3753"><strong data-start="3732" data-end="3753">6. Quick Takeaway</strong></h1>
<ul data-start="3754" data-end="4008">
<li data-start="3754" data-end="3824">
<p data-start="3756" data-end="3824">Use <strong data-start="3760" data-end="3779">Security Groups</strong> → For <strong data-start="3786" data-end="3808">EC2 instance-level</strong> protection. ✅</p>
</li>
<li data-start="3825" data-end="3895">
<p data-start="3827" data-end="3895">Use <strong data-start="3831" data-end="3840">NACLs</strong> → For <strong data-start="3847" data-end="3870">subnet-wide control</strong> and <strong data-start="3875" data-end="3890">IP blocking</strong>. ✅</p>
</li>
<li data-start="3896" data-end="4008">
<p data-start="3898" data-end="4008">Use <strong data-start="3902" data-end="3926">AWS Network Firewall</strong> → For <strong data-start="3933" data-end="3947">large VPCs</strong>, <strong data-start="3949" data-end="3968">deep inspection</strong>, and <strong data-start="3974" data-end="4004">advanced threat protection</strong>. 🔒</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>