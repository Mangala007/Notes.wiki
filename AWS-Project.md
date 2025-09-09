<html>
<body>
<!--StartFragment--><h1 data-start="358" data-end="389"><strong data-start="360" data-end="384">AWS Hands-on Project</strong> 🚀</h1>
<h3 data-start="390" data-end="413"><strong data-start="394" data-end="411">Project Name:</strong></h3>
<p data-start="414" data-end="473"><strong data-start="414" data-end="471">“Host a Dynamic Website on AWS with EC2, RDS, and S3”</strong></p>
<p data-start="475" data-end="627"><strong data-start="475" data-end="485">Level:</strong> Beginner → Intermediate<br data-start="509" data-end="512">
<strong data-start="512" data-end="525">Duration:</strong> 3-4 Hours<br data-start="535" data-end="538">
<strong data-start="538" data-end="547">Goal:</strong> Deploy a <strong data-start="557" data-end="580">2-tier architecture</strong> (web + database) with <strong data-start="603" data-end="624">high availability</strong>.</p>
<hr data-start="629" data-end="632">
<h1 data-start="634" data-end="666"><strong data-start="636" data-end="660">Project Architecture</strong> 🏗️</h1>
<pre class="overflow-visible!" data-start="667" data-end="819"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Users → Route </span><span><span class="hljs-number">53</span></span><span> (DNS) → Elastic Load Balancer → EC2 Instances → RDS (Database)
                                      ↘ S3 Bucket (Static Files)
</span></span></code></div></div></pre>
<hr data-start="821" data-end="824">
<h1 data-start="826" data-end="875"><strong data-start="828" data-end="873">AWS Services You'll Learn in This Project</strong></h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Service | Purpose
-- | --
EC2 | Virtual servers for website hosting
S3 | Store images, videos, or backups
RDS | MySQL database for dynamic content
IAM | Manage permissions & access
VPC | Network for EC2 & RDS
Elastic Load Balancer | Distribute traffic to multiple EC2s
CloudWatch | Monitor EC2 health & performance
Security Groups | Firewall rules for EC2 & RDS

</div></div>
<hr data-start="1419" data-end="1422">
<h1 data-start="1424" data-end="1463"><strong data-start="1426" data-end="1457">Step-by-Step Implementation</strong> 🛠️</h1>
<h2 data-start="1465" data-end="1502"><strong data-start="1468" data-end="1502">Step 1 — Set Up an AWS Account</strong></h2>
<ul data-start="1503" data-end="1606">
<li data-start="1503" data-end="1568">
<p data-start="1505" data-end="1568">Sign up at <a data-start="1516" data-end="1566" rel="noopener" target="_new" class="decorated-link cursor-pointer">https://aws.amazon.com/<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1569" data-end="1606">
<p data-start="1571" data-end="1606">Use <strong data-start="1575" data-end="1588">Free Tier</strong> for this project.</p>
</li>
</ul>
<hr data-start="1608" data-end="1611">
<h2 data-start="1613" data-end="1670"><strong data-start="1616" data-end="1651">Step 2 — Launch an EC2 Instance</strong> 🖥️ <em data-start="1656" data-end="1670">(Web Server)</em></h2>
<ol data-start="1671" data-end="1964">
<li data-start="1671" data-end="1708">
<p data-start="1674" data-end="1708">Go to <strong data-start="1680" data-end="1705">EC2 → Launch Instance</strong>.</p>
</li>
<li data-start="1709" data-end="1750">
<p data-start="1712" data-end="1750"><strong data-start="1712" data-end="1720">AMI:</strong> Amazon Linux 2 (Free Tier).</p>
</li>
<li data-start="1751" data-end="1786">
<p data-start="1754" data-end="1786"><strong data-start="1754" data-end="1772">Instance Type:</strong> <code data-start="1773" data-end="1783">t2.micro</code>.</p>
</li>
<li data-start="1787" data-end="1827">
<p data-start="1790" data-end="1827"><strong data-start="1790" data-end="1803">Key Pair:</strong> Download <code data-start="1813" data-end="1819">.pem</code> file.</p>
</li>
<li data-start="1828" data-end="1940">
<p data-start="1831" data-end="1857"><strong data-start="1831" data-end="1850">Security Group:</strong> Allow:</p>
<ul data-start="1861" data-end="1940">
<li data-start="1861" data-end="1894">
<p data-start="1863" data-end="1894"><strong data-start="1863" data-end="1876">HTTP (80)</strong> → Website access.</p>
</li>
<li data-start="1898" data-end="1940">
<p data-start="1900" data-end="1940"><strong data-start="1900" data-end="1912">SSH (22)</strong> → To connect from terminal.</p>
</li>
</ul>
</li>
<li data-start="1941" data-end="1964">
<p data-start="1944" data-end="1964">Launch the instance.</p>
</li>
</ol>
<hr data-start="1966" data-end="1969">
<h2 data-start="1971" data-end="2011"><strong data-start="1974" data-end="2011">Step 3 — Connect to EC2 Using SSH</strong></h2>
<pre class="overflow-visible!" data-start="2012" data-end="2065"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>ssh -i mykey.pem ec2-user@&lt;EC2-Public-IP&gt;
</span></span></code></div></div></pre>
<hr data-start="2067" data-end="2070">
<h2 data-start="2072" data-end="2106"><strong data-start="2075" data-end="2106">Step 4 — Install Web Server</strong></h2>
<pre class="overflow-visible!" data-start="2107" data-end="2218"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl </span><span><span class="hljs-built_in">enable</span></span><span> httpd
</span></span></code></div></div></pre>
<p data-start="2219" data-end="2297">Verify: Open <strong data-start="2232" data-end="2258">http://&lt;EC2-Public-IP&gt;</strong> → You should see <strong data-start="2276" data-end="2296">Apache test page</strong>.</p>
<hr data-start="2299" data-end="2302">
<h2 data-start="2304" data-end="2339"><strong data-start="2307" data-end="2339">Step 5 — Deploy Your Website</strong></h2>
<pre class="overflow-visible!" data-start="2340" data-end="2389"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cd</span></span><span> /var/www/html
sudo nano index.html
</span></span></code></div></div></pre>
<p data-start="2390" data-end="2409">Add sample content:</p>
<pre class="overflow-visible!" data-start="2410" data-end="2565"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-html"><span><span><span class="hljs-tag">&lt;<span class="hljs-name">html</span></span></span><span>&gt;
  </span><span><span class="hljs-tag">&lt;<span class="hljs-name">head</span></span></span><span>&gt;</span><span><span class="hljs-tag">&lt;<span class="hljs-name">title</span></span></span><span>&gt;AWS Project</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">title</span></span></span><span>&gt;</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">head</span></span></span><span>&gt;
  </span><span><span class="hljs-tag">&lt;<span class="hljs-name">body</span></span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">h1</span></span></span><span>&gt;Hello, AWS World! 🚀</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">h1</span></span></span><span>&gt;
    </span><span><span class="hljs-tag">&lt;<span class="hljs-name">p</span></span></span><span>&gt;Website hosted on EC2!</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">p</span></span></span><span>&gt;
  </span><span><span class="hljs-tag">&lt;/<span class="hljs-name">body</span></span></span><span>&gt;
</span><span><span class="hljs-tag">&lt;/<span class="hljs-name">html</span></span></span><span>&gt;
</span></span></code></div></div></pre>
<p data-start="2566" data-end="2609">Save → Refresh browser → Website <strong data-start="2599" data-end="2607">LIVE</strong> ✅</p>
<hr data-start="2611" data-end="2614">
<h2 data-start="2616" data-end="2662"><strong data-start="2619" data-end="2662">Step 6 — Add Amazon S3 for Static Files</strong></h2>
<ol data-start="2663" data-end="2808">
<li data-start="2663" data-end="2697">
<p data-start="2666" data-end="2697">Go to <strong data-start="2672" data-end="2694">S3 → Create Bucket</strong>.</p>
</li>
<li data-start="2698" data-end="2728">
<p data-start="2701" data-end="2728">Upload images, PDFs, etc.</p>
</li>
<li data-start="2729" data-end="2769">
<p data-start="2732" data-end="2769">Make objects <strong data-start="2745" data-end="2755">public</strong> (optional).</p>
</li>
<li data-start="2770" data-end="2808">
<p data-start="2773" data-end="2808">Use file links inside <code data-start="2795" data-end="2807">index.html</code>.</p>
</li>
</ol>
<hr data-start="2810" data-end="2813">
<h2 data-start="2815" data-end="2865"><strong data-start="2818" data-end="2861">Step 7 — Create an RDS Database (MySQL)</strong> 🗄️</h2>
<ol data-start="2866" data-end="3256">
<li data-start="2866" data-end="2903">
<p data-start="2869" data-end="2903">Go to <strong data-start="2875" data-end="2900">RDS → Create Database</strong>.</p>
</li>
<li data-start="2904" data-end="2938">
<p data-start="2907" data-end="2938">Select <strong data-start="2914" data-end="2923">MySQL</strong> → Free Tier.</p>
</li>
<li data-start="2939" data-end="3029">
<p data-start="2942" data-end="2946">Set:</p>
<ul data-start="2950" data-end="3029">
<li data-start="2950" data-end="2974">
<p data-start="2952" data-end="2974">DB Name → <code data-start="2962" data-end="2974">awsproject</code></p>
</li>
<li data-start="2978" data-end="2998">
<p data-start="2980" data-end="2998">Username → <code data-start="2991" data-end="2998">admin</code></p>
</li>
<li data-start="3002" data-end="3029">
<p data-start="3004" data-end="3029">Password → <code data-start="3015" data-end="3029">YourPassword</code></p>
</li>
</ul>
</li>
<li data-start="3030" data-end="3102">
<p data-start="3033" data-end="3102">Update <strong data-start="3040" data-end="3062">RDS Security Group</strong> → Allow MySQL <strong data-start="3077" data-end="3092">(Port 3306)</strong> from EC2.</p>
</li>
<li data-start="3103" data-end="3181">
<p data-start="3106" data-end="3134">Install MySQL client on EC2:</p>
<pre class="overflow-visible!" data-start="3138" data-end="3181"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sudo yum install mysql -y
</span></span></code></div></div></pre>
</li>
<li data-start="3182" data-end="3256">
<p data-start="3185" data-end="3199">Connect to DB:</p>
<pre class="overflow-visible!" data-start="3203" data-end="3256"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>mysql -h &lt;RDS-ENDPOINT&gt; -u admin -p
</span></span></code></div></div></pre>
</li>
</ol>
<hr data-start="3258" data-end="3261">
<h2 data-start="3263" data-end="3342"><strong data-start="3266" data-end="3310">Step 8 — Configure Elastic Load Balancer</strong> ⚖️ <em data-start="3314" data-end="3342">(Optional but Recommended)</em></h2>
<ul data-start="3343" data-end="3505">
<li data-start="3343" data-end="3386">
<p data-start="3345" data-end="3386">Go to <strong data-start="3351" data-end="3383">EC2 → Load Balancer → Create</strong>.</p>
</li>
<li data-start="3387" data-end="3415">
<p data-start="3389" data-end="3415">Add <strong data-start="3393" data-end="3412">2 EC2 instances</strong>.</p>
</li>
<li data-start="3416" data-end="3456">
<p data-start="3418" data-end="3456">Attach them to the <strong data-start="3437" data-end="3453">Target Group</strong>.</p>
</li>
<li data-start="3457" data-end="3505">
<p data-start="3459" data-end="3505">ELB will <strong data-start="3468" data-end="3490">distribute traffic</strong> automatically.</p>
</li>
</ul>
<hr data-start="3507" data-end="3510">
<h2 data-start="3512" data-end="3559"><strong data-start="3515" data-end="3556">Step 9 — Enable CloudWatch Monitoring</strong> 📊</h2>
<ul data-start="3560" data-end="3648">
<li data-start="3560" data-end="3595">
<p data-start="3562" data-end="3595">Go to <strong data-start="3568" data-end="3592">CloudWatch → Metrics</strong>.</p>
</li>
<li data-start="3596" data-end="3648">
<p data-start="3598" data-end="3648">Set alarms for <strong data-start="3613" data-end="3647">CPU usage, memory, or failures</strong>.</p>
</li>
</ul>
<hr data-start="3650" data-end="3653">
<h2 data-start="3655" data-end="3689"><strong data-start="3658" data-end="3689">Step 10 — Test Your Website</strong></h2>
<ul data-start="3690" data-end="3794">
<li data-start="3690" data-end="3758">
<p data-start="3692" data-end="3758">Open browser → Enter <strong data-start="3713" data-end="3730">EC2 Public IP</strong> or <strong data-start="3734" data-end="3755">Load Balancer DNS</strong>.</p>
</li>
<li data-start="3759" data-end="3794">
<p data-start="3761" data-end="3794">Website should load successfully.</p>
</li>
</ul>
<hr data-start="3796" data-end="3799">
<h1 data-start="3801" data-end="3826"><strong data-start="3803" data-end="3821">Project Output</strong> 🎉</h1>
<p data-start="3827" data-end="3952">✅ Website hosted on EC2<br data-start="3850" data-end="3853">
✅ Images/videos stored in S3<br data-start="3881" data-end="3884">
✅ Dynamic data stored in RDS<br data-start="3912" data-end="3915">
✅ Auto-scaling &amp; monitoring enabled</p>
<hr data-start="3954" data-end="3957">
<h1 data-start="3959" data-end="3995"><strong data-start="3961" data-end="3990">Next Projects to Practice</strong> 🔥</h1>
<p data-start="3996" data-end="4034">Once you complete this, you can try:</p>
<ol data-start="4036" data-end="4320">
<li data-start="4036" data-end="4108">
<p data-start="4039" data-end="4108"><strong data-start="4039" data-end="4061">Serverless Web App</strong> → Using <strong data-start="4070" data-end="4106">S3, CloudFront, Lambda, DynamoDB</strong></p>
</li>
<li data-start="4109" data-end="4184">
<p data-start="4112" data-end="4184"><strong data-start="4112" data-end="4138">CI/CD Pipeline Project</strong> → Using <strong data-start="4147" data-end="4182">CodePipeline + CodeDeploy + EC2</strong></p>
</li>
<li data-start="4185" data-end="4248">
<p data-start="4188" data-end="4248"><strong data-start="4188" data-end="4216">WordPress Hosting on AWS</strong> → Using <strong data-start="4225" data-end="4246">EC2, RDS, and EFS</strong></p>
</li>
<li data-start="4249" data-end="4320">
<p data-start="4252" data-end="4320"><strong data-start="4252" data-end="4274">Real-time Chat App</strong> → Using <strong data-start="4283" data-end="4318">API Gateway + Lambda + DynamoDB</strong></p>
</li>
</ol>
<hr data-start="4322" data-end="4325">
<p data-start="4327" data-end="4400">If you want, I can prepare a <strong data-start="4356" data-end="4384">complete AWS Project PDF</strong> for you with:</p>
<ul data-start="4401" data-end="4493">
<li data-start="4401" data-end="4428">
<p data-start="4403" data-end="4428">Step-by-step commands ✅</p>
</li>
<li data-start="4429" data-end="4456">
<p data-start="4431" data-end="4456">Architecture diagrams ✅</p>
</li>
<li data-start="4457" data-end="4474">
<p data-start="4459" data-end="4474">Screenshots ✅</p>
</li>
<li data-start="4475" data-end="4493">
<p data-start="4477" data-end="4493">Explanations ✅</p></li></ul><!--EndFragment-->
</body>
</html>