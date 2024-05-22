<ol id="bkmrk-create-an-lxc-contai">
<li>Create an LXC container</li>
<li>Untick "Unprivileged Container"</li>
<li>As OS choose the Turnkey Linux Core</li>
<li>Give 30GB of Harddrive, 4 Cores, 4096MB RAM and 1024MB swap</li>
<li>Create the Container</li>
<li>Open the options of the container and double click on "Features" and activate "Nesting"</li>
<li>Start the container</li>
<li>SSH into the container</li>
<li>
<pre><code class="language-bash">apt update &amp;&amp; apt full-upgrade -y</code></pre>
</li>
<li>
<pre><code class="language-bash">cd /tmp

# Download KASM
curl -O https://kasm-static-content.s3.amazonaws.com/kasm_release_1.14.0.7f3582.tar.gz

#Extract the files
tar -xf kasm_release_1.14.0.7f3582.tar.gz

cd kasm_release</code></pre>
</li>
<li>Edit the install script
<pre><code class="language-bash">nano install.sh</code></pre>
</li>
<li>Search and remove all entries with "sudo" and save</li>
<li>Repeat the process with "install_depencies.sh"</li>
<li>Create fuse dir and give them permissions&nbsp;
<pre><code class="language-bash">mkdir /dev/fuse
chmod 777 /dev/fuse</code></pre>
</li>
<li>Start the installation&nbsp;
<pre><code class="language-bash">bash /kasm_release/install.sh</code></pre>
</li>
<li>Note down the credentials</li>
</ol>
<p id="bkmrk-%C2%A0">&nbsp;</p>
<h2 id="bkmrk-create-persistent-pr">Create persistent profiles</h2>
<ol id="bkmrk-administrator-settin">
<li>Administrator Settings -&gt; Workspaces -&gt; Edit the Workspace you want</li>
<li>Paste&nbsp;
<pre><code class="language-bash">/mnt/kasm_profiles/{image_id}/{user_id}</code></pre>
<p>Into "<strong>Persistent Profile Path</strong>"</p>
</li>
</ol>
<p id="bkmrk-%C2%A0-0">&nbsp;</p>
<h2 id="bkmrk-running-container-as">Running container as root</h2>
<ol id="bkmrk-administrator-settin-0">
<li>Administrator Settings -&gt; Workspaces -&gt; Edit the Workspace you want</li>
<li>Paste&nbsp;
<pre><code class="language-bash">{
    "user":"root"
}</code></pre>
<p>Into "<strong>Docker Run Config Override"</strong></p>
</li>
</ol>