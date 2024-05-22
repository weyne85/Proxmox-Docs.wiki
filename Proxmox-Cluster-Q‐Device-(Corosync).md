<h2 id="bkmrk-q-device-vorbereiten">Q-Device vorbereiten</h2>
<ol id="bkmrk-debian-auf-dem-q-dev">
<li>Debian auf dem Q-Device installieren</li>
<li>SSH Root zugriff aktivieren</li>
<li>Betriebssystem aktualisieren</li>
<li>Benötigten Pakete installieren<br></li>
</ol>
<pre id="bkmrk-apt-update-%26%26-apt-in"><code class="language-bash">apt update &amp;&amp; apt install corosync-qnetd corosync-qdevice</code></pre>
<h2 id="bkmrk-pves-vorbereiten">PVEs vorbereiten</h2>
<ol id="bkmrk-auf-beiden-pves-die-">
<li>Auf beiden PVEs die benötigten Pakete installieren</li>
</ol>
<pre id="bkmrk-apt-update-%26%26-apt-in-0"><code class="language-">apt update &amp;&amp; apt install corosync-qdevice -y</code></pre>
<h2 id="bkmrk-q-device-in-vorhande">Q-Device in vorhandenem Cluster einfügen</h2>
<p id="bkmrk-auf-dem-ersten-pve-d">Auf dem ersten PVE die Shell öffnen</p>
<pre id="bkmrk-pvecm-qdevice-setup-"><code class="language-">pvecm qdevice setup [IP-Addresse des Q-Devices] -f</code></pre>