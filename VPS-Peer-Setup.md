<h1>🖥️ VPS Peer Setup</h1>

<p>This guide provisions an RFMailNet peer on a VPS and links it to your Raspberry Pi node over WireGuard/Net44.</p>

<hr>

<h2>⚙️ Prerequisites</h2>
<ul>
  <li>Ubuntu 22.04/24.04 VPS with shell access</li>
  <li>WireGuard up and linked to the Pi (e.g., <code>wg0</code>)</li>
  <li>Pi WG IP: <code>10.44.0.2</code> (example)</li>
  <li>VPS WG IP: <code>10.44.0.1</code> (example)</li>
</ul>

<hr>

<h2>🧩 Install RFMailNet</h2>
<pre><code>sudo apt update
sudo apt install -y python3 python3-pip git
cd /root
git clone https://github.com/vk2icw/vk2icw-rfmailnet.git
</code></pre>

<hr>

<h2>🔧 Configure Peer URL</h2>
<p>Edit the gateway to point at the Pi’s WireGuard IP.</p>
<pre><code>nano /root/vk2icw-rfmailnet/src/rfmail_gateway/main.py
</code></pre>
<p>Set:</p>
<pre><code>PEER_URL = "http://10.44.0.2:8080"
</code></pre>

<hr>

<h2>📁 Runtime Directories</h2>
<p>Create persistent state paths used by the gateway:</p>
<pre><code>mkdir -p /var/rfmailnet/inbox
touch /var/rfmailnet/seen.json /var/rfmailnet/routes.json
</code></pre>

<hr>

<h2>🧷 systemd Service</h2>
<p>Create a service so the gateway starts at boot and restarts on failure.</p>
<pre><code>nano /etc/systemd/system/rfmailnet-gateway.service
</code></pre>
<p>Paste:</p>
<pre><code>[Unit]
Description=RFMailNet Gateway Service (VPS)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
ExecStart=/usr/bin/python3 /root/vk2icw-rfmailnet/src/rfmail_gateway/main.py
Restart=always
RestartSec=2

# Ensure state dir exists
ExecStartPre=/usr/bin/mkdir -p /var/rfmailnet
ExecStartPre=/usr/bin/touch /var/rfmailnet/seen.json /var/rfmailnet/routes.json

[Install]
WantedBy=multi-user.target
</code></pre>

<p>Enable and start:</p>
<pre><code>systemctl daemon-reload
systemctl enable rfmailnet-gateway
systemctl start rfmailnet-gateway
systemctl status rfmailnet-gateway --no-pager
</code></pre>

<hr>

<h2>🔒 Optional: Least-Privilege Service User</h2>
<p>(Recommended) Run as a dedicated user instead of root:</p>
<pre><code>useradd -r -s /usr/sbin/nologin rfmail
chown -R rfmail:rfmail /var/rfmailnet
sed -i 's/^User=root/User=rfmail/' /etc/systemd/system/rfmailnet-gateway.service
systemctl daemon-reload
systemctl restart rfmailnet-gateway
</code></pre>

<hr>

<h2>🧱 Firewall (restrict to WireGuard)</h2>
<p>Expose port 8080 only on the WireGuard interface:</p>
<pre><code># UFW example
ufw allow in on wg0 to any port 8080 proto tcp

# iptables example
iptables -A INPUT -i wg0 -p tcp --dport 8080 -j ACCEPT
iptables -A INPUT -p tcp --dport 8080 -j DROP
</code></pre>

<hr>

<h2>✅ Health Checks</h2>
<ol>
  <li>Local API:
    <pre><code>curl http://127.0.0.1:8080</code></pre>
  </li>
  <li>From the Pi (over WG):
    <pre><code>curl http://10.44.0.1:8080</code></pre>
  </li>
  <li>Logs:
    <pre><code>journalctl -u rfmailnet-gateway -n 100 --no-pager</code></pre>
  </li>
  <li>Routes learned (after ~2 min HELLO interval):
    <pre><code>cat /var/rfmailnet/routes.json</code></pre>
  </li>
</ol>

<hr>

<h2>🧪 Send a Test Message (from Pi)</h2>
<pre><code>curl -X POST http://10.44.0.2:8080 -H "Content-Type: application/json" \
  -d '{"msgid":"VPS-TEST-001","src":"PI","dest":"VPS","subject":"hello","body":"test via WG","ttl":3}'
</code></pre>
<p>Confirm saved on VPS:</p>
<pre><code>ls -l /var/rfmailnet/inbox | grep VPS-TEST-001
cat /var/rfmailnet/inbox/VPS-TEST-001.json
</code></pre>

<hr>

<h2>🔁 Operations</h2>
<ul>
  <li>Update code:
    <pre><code>cd /root/vk2icw-rfmailnet &amp;&amp; git pull &amp;&amp; systemctl restart rfmailnet-gateway</code></pre>
  </li>
  <li>Change peer:
    <pre><code>nano /root/vk2icw-rfmailnet/src/rfmail_gateway/main.py
# adjust PEER_URL, then:
systemctl restart rfmailnet-gateway
</code></pre>
  </li>
</ul>

<hr>

<h2>📌 Notes</h2>
<ul>
  <li>HELLO interval defaults ~120s; give it time to populate <code>routes.json</code>.</li>
  <li>TTL prevents infinite forwarding; messages with TTL&lt;0 are dropped.</li>
  <li>Run both nodes clock-synced (install <code>systemd-timesyncd</code> or <code>chrony</code>).</li>
</ul>
