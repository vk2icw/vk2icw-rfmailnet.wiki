<h1>🧰 RFMailNet Troubleshooting & Diagnostics</h1>

<p>Reference guide for resolving common RFMailNet deployment issues on Raspberry Pi and VPS nodes.</p>

<hr>

<h2>⚙️ Service Diagnostics</h2>

<h3>1️⃣ Check service status</h3>
<pre><code>sudo systemctl status rfmailnet-gateway --no-pager
</code></pre>

<h3>2️⃣ Review recent logs</h3>
<pre><code>journalctl -u rfmailnet-gateway -n 100 --no-pager
</code></pre>

<h3>3️⃣ Continuous log tail</h3>
<pre><code>journalctl -u rfmailnet-gateway -f
</code></pre>

<h3>4️⃣ Verify port binding</h3>
<pre><code>sudo ss -ltnp | grep 8080
</code></pre>

<hr>

<h2>🧩 Common Issues</h2>

<h3>🚫 Service fails to start</h3>
<ul>
  <li>Check for syntax errors in <code>/etc/systemd/system/rfmailnet-gateway.service</code>.</li>
  <li>Run manually to see Python output:
    <pre><code>python3 /home/vk2icw/vk2icw-rfmailnet/src/rfmail_gateway/main.py</code></pre>
  </li>
  <li>Confirm directory permissions:
    <pre><code>sudo chown -R vk2icw:vk2icw /var/rfmailnet</code></pre>
  </li>
</ul>

<h3>🟠 Permission denied on <code>/var/rfmailnet/seen.json</code></h3>
<pre><code>sudo mkdir -p /var/rfmailnet
sudo chown -R $(whoami):$(whoami) /var/rfmailnet
sudo systemctl restart rfmailnet-gateway
</code></pre>

<h3>🟥 “Address already in use”</h3>
<ul>
  <li>Port 8080 occupied by another process.</li>
  <li>Identify conflict:
    <pre><code>sudo lsof -i :8080</code></pre>
  </li>
  <li>Terminate or reassign port in <code>main.py</code>.</li>
</ul>

<h3>⚠️ Gateway not reachable via WireGuard</h3>
<ul>
  <li>Verify tunnel interface:
    <pre><code>ip addr show wg0</code></pre>
  </li>
  <li>Ping peer node:
    <pre><code>ping 10.44.0.1</code></pre>
  </li>
  <li>Check peer status:
    <pre><code>sudo wg show</code></pre>
  </li>
</ul>

<h3>🕓 No routes appearing in <code>routes.json</code></h3>
<ul>
  <li>HELLO beacon interval ≈ 120 s — allow a few minutes.</li>
  <li>Confirm both nodes online and ports 8080 open over WG.</li>
  <li>Inspect HELLO logs:
    <pre><code>grep HELLO /var/log/syslog</code></pre>
  </li>
</ul>

<hr>

<h2>🧭 Validation Commands</h2>

<h3>Check gateway response</h3>
<pre><code>curl http://localhost:8080
</code></pre>

<h3>Send test message</h3>
<pre><code>curl -X POST http://localhost:8080 -H "Content-Type: application/json" \
  -d '{"msgid":"TEST-CLI","src":"VK2ICW","dest":"VPS","subject":"debug","body":"ping"}'
</code></pre>

<h3>Inspect inbox</h3>
<pre><code>ls -l /var/rfmailnet/inbox
cat /var/rfmailnet/inbox/TEST-CLI.json
</code></pre>

<hr>

<h2>📦 Log Rotation (recommended)</h2>
<p>Prevent excessive growth of lookup and message logs.</p>
<pre><code>sudo nano /etc/logrotate.d/rfmailnet
</code></pre>
<p>Paste:</p>
<pre><code>/var/rfmailnet/*.log {
    weekly
    rotate 4
    compress
    missingok
    notifempty
    create 640 vk2icw vk2icw
    postrotate
        systemctl reload rfmailnet-gateway >/dev/null 2>&1 || true
    endscript
}
</code></pre>

<hr>

<h2>🧠 Debug Mode (temporary)</h2>
<p>Enable verbose output in <code>main.py</code> for development nodes:</p>
<pre><code>DEBUG = True
print(f"[DEBUG] Message received: {msg}")
</code></pre>
<p>Never leave <code>DEBUG=True</code> on production systems.</p>

<hr>

<h2>🔄 Recovery Commands</h2>
<pre><code># Restart service
sudo systemctl restart rfmailnet-gateway

# Reload configuration
sudo systemctl daemon-reexec
sudo systemctl daemon-reload

# Clear stale routes
sudo rm /var/rfmailnet/routes.json
sudo systemctl restart rfmailnet-gateway
</code></pre>

<hr>

<h2>📡 Summary</h2>
<ul>
  <li>Use <code>systemctl status</code> and <code>journalctl -u</code> for all first-line diagnostics.</li>
  <li>Ensure correct file ownership under <code>/var/rfmailnet</code>.</li>
  <li>Validate WireGuard peer connectivity before testing routing.</li>
  <li>Inspect <code>routes.json</code> and <code>seen.json</code> for propagation state.</li>
</ul>

<p><strong>Revision 2025-11-11 | Author VK2ICW</strong></p>
