<p id="bkmrk-open-the-shell-of-ea">Open the shell of each node and edit the corosync.conf</p>
<pre id="bkmrk-nano-%2Fetc%2Fpve%2Fcorosy"><code class="language-bash">nano /etc/pve/corosync.conf</code></pre>
<p id="bkmrk-change">Change</p>
<pre id="bkmrk-quorum_votes%3A-1"><code class="language-">quorum_votes: 1</code></pre>
<p id="bkmrk-to">to</p>
<pre id="bkmrk-quorum_votes%3A-2"><code class="language-">quorum_votes: 2</code></pre>
<p id="bkmrk-%C2%A0">&nbsp;</p>
<p id="bkmrk-and">And</p>
<pre id="bkmrk-config_version%3A-2"><code class="language-">config_version: 2</code></pre>
<p id="bkmrk-to-0">to</p>
<pre id="bkmrk-config_version%3A-3"><code class="language-">config_version: 3</code></pre>