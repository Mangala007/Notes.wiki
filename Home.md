<html>
<body>
<!--StartFragment--><h1 data-start="238" data-end="266"><strong data-start="240" data-end="260">1. What is SUDO?</strong> 🛡️</h1>
<p data-start="267" data-end="296"><strong data-start="267" data-end="275">SUDO</strong> = <strong data-start="278" data-end="294">SuperUser DO</strong></p>
<ul data-start="297" data-end="568">
<li data-start="297" data-end="394">
<p data-start="299" data-end="394">It allows a <strong data-start="311" data-end="326">normal user</strong> to <strong data-start="330" data-end="375">execute commands as the root (admin) user</strong> <strong data-start="376" data-end="391">temporarily</strong>.</p>
</li>
<li data-start="395" data-end="481">
<p data-start="397" data-end="481">You stay as your current user, but for that command, you get <strong data-start="458" data-end="478">admin privileges</strong>.</p>
</li>
<li data-start="482" data-end="568">
<p data-start="484" data-end="568">Commonly used when installing software, changing system files, or managing services.</p>
</li>
</ul>
<h3 data-start="570" data-end="592"><strong data-start="574" data-end="590">Basic Syntax</strong></h3>
<pre class="overflow-visible!" data-start="593" data-end="619"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sudo &lt;</span><span><span class="hljs-built_in">command</span></span><span>&gt;
</span></span></code></div></div></pre>
<h3 data-start="621" data-end="638"><strong data-start="625" data-end="636">Example</strong></h3>
<pre class="overflow-visible!" data-start="639" data-end="666"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sudo apt update
</span></span></code></div></div></pre>
<ul data-start="667" data-end="754">
<li data-start="667" data-end="694">
<p data-start="669" data-end="694">Updates the package list.</p>
</li>
<li data-start="695" data-end="754">
<p data-start="697" data-end="754">Without <code data-start="705" data-end="711">sudo</code>, you'll get a <strong data-start="726" data-end="747">Permission denied</strong> error.</p>
</li>
</ul>
<hr data-start="756" data-end="759">
<h1 data-start="761" data-end="786"><strong data-start="763" data-end="781">2. What is SU?</strong> 👤</h1>
<p data-start="787" data-end="838"><strong data-start="787" data-end="793">SU</strong> = <strong data-start="796" data-end="811">Switch User</strong> (or <strong data-start="816" data-end="835">Substitute User</strong>)</p>
<ul data-start="839" data-end="1042">
<li data-start="839" data-end="891">
<p data-start="841" data-end="891">It is used to <strong data-start="855" data-end="890">switch from one user to another</strong>.</p>
</li>
<li data-start="892" data-end="970">
<p data-start="894" data-end="970">If used <strong data-start="902" data-end="935">without specifying a username</strong>, it switches to the <strong data-start="956" data-end="969">root user</strong>.</p>
</li>
<li data-start="971" data-end="1042">
<p data-start="973" data-end="1042">After switching, <strong data-start="990" data-end="1026">all commands run as the new user</strong> until you exit.</p>
</li>
</ul>
<h3 data-start="1044" data-end="1066"><strong data-start="1048" data-end="1064">Basic Syntax</strong></h3>
<pre class="overflow-visible!" data-start="1067" data-end="1092"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>su &lt;username&gt;
</span></span></code></div></div></pre>
<p data-start="1093" data-end="1115">or, to switch to root:</p>
<pre class="overflow-visible!" data-start="1116" data-end="1130"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>su
</span></span></code></div></div></pre>
<h3 data-start="1132" data-end="1149"><strong data-start="1136" data-end="1147">Example</strong></h3>
<pre class="overflow-visible!" data-start="1150" data-end="1169"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>su root
</span></span></code></div></div></pre>
<ul data-start="1170" data-end="1291">
<li data-start="1170" data-end="1214">
<p data-start="1172" data-end="1214">System will ask for the <strong data-start="1196" data-end="1213">root password</strong>.</p>
</li>
<li data-start="1215" data-end="1291">
<p data-start="1217" data-end="1291">After entering, your terminal prompt changes, meaning you’re now <strong data-start="1282" data-end="1290">root</strong>.</p>
</li>
</ul>
<p data-start="1293" data-end="1328">To go back to your previous user:</p>
<pre class="overflow-visible!" data-start="1329" data-end="1345"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">exit</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1347" data-end="1350">
<h1 data-start="1352" data-end="1393"><strong data-start="1354" data-end="1391">3. Difference Between SUDO and SU</strong> ⚡</h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Feature | SUDO | SU
-- | -- | --
Full Form | SuperUser DO | Switch User
Purpose | Run a single command as root | Switch to another user or root
Scope | Temporary admin privileges | Permanent until you exit
Password Needed | Asks for your own password | Asks for root’s password
Recommended For | Beginners & security best practice | System admins
Example | sudo apt install docker | su root → apt install docker

</div></div>
<hr data-start="2903" data-end="2906">
<h1 data-start="2908" data-end="2935"><strong data-start="2910" data-end="2930">7. Best Practice</strong> 🔐</h1>
<ul data-start="2936" data-end="3135">
<li data-start="2936" data-end="2984">
<p data-start="2938" data-end="2984"><strong data-start="2938" data-end="2968">Use <code data-start="2944" data-end="2950">sudo</code> instead of <code data-start="2962" data-end="2966">su</code></strong> for security.</p>
</li>
<li data-start="2985" data-end="3065">
<p data-start="2987" data-end="3065">Root login can be <strong data-start="3005" data-end="3018">dangerous</strong> — a wrong command can <strong data-start="3041" data-end="3062">break your system</strong>.</p>
</li>
<li data-start="3066" data-end="3135">
<p data-start="3068" data-end="3135">In Ubuntu, <strong data-start="3079" data-end="3099">root is disabled</strong> by default; you use <code data-start="3120" data-end="3126">sudo</code> instead.</p>
</li>
</ul>
<hr data-start="3137" data-end="3140">
<p data-start="3142" data-end="3265">Mana, since you’re also learning <strong data-start="3175" data-end="3206">Docker, Kubernetes, and AWS</strong>, understanding <code data-start="3222" data-end="3228">sudo</code> and <code data-start="3233" data-end="3237">su</code> is <strong data-start="3241" data-end="3254">important</strong> because:</p>
<ul data-start="3266" data-end="3521">
<li data-start="3266" data-end="3337">
<p data-start="3268" data-end="3337">While <strong data-start="3274" data-end="3295">installing Docker</strong> → You'll use <code data-start="3309" data-end="3334">sudo apt install docker</code>.</p>
</li>
<li data-start="3338" data-end="3440">
<p data-start="3340" data-end="3440">While <strong data-start="3346" data-end="3373">running Docker commands</strong> → Either <strong data-start="3383" data-end="3416">add your user to docker group</strong> or always use <code data-start="3431" data-end="3437">sudo</code>.</p>
</li>
<li data-start="3441" data-end="3521">
<p data-start="3443" data-end="3521">In <strong data-start="3446" data-end="3477">Kubernetes &amp; AWS CLI setups</strong> → You’ll often need <code data-start="3498" data-end="3504">sudo</code> for permissions.</p>
</li>
</ul>
<hr data-start="3523" data-end="3526">
<p data-start="3528" data-end="3691">If you want, I can prepare a <strong data-start="3557" data-end="3582">simple visual diagram</strong> showing:<br data-start="3591" data-end="3594">
<strong data-start="3594" data-end="3640">Normal User → sudo → Temporary Root Access</strong><br data-start="3640" data-end="3643">
and<br data-start="3646" data-end="3649">
<strong data-start="3649" data-end="3689">Normal User → su → Full Root Session</strong></p>
<p data-start="3693" data-end="3788" data-is-last-node="" data-is-only-node=""></p><!--EndFragment-->
</body>
</html>

4. Combined Use: sudo su 🌀

This command combines both sudo & su.

It allows you to switch to root without entering the root password.

Uses your password (the one used with sudo).

Example
sudo su


After entering your user password, you’ll directly become root:

root@ubuntu:/home/mana#


To return to your normal user:

exit
