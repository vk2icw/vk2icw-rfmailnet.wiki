<h1>🍓 Raspberry Pi Gateway Setup</h1>

<p>This page guides you through setting up a full <strong>RFMailNet gateway node</strong> on a Raspberry Pi.</p>

<hr>

<h2>⚙️ Prerequisites</h2>
<ul>
  <li>Raspberry Pi 4 or 5 (2 GB RAM minimum)</li>
  <li>Hermes Lite 2 SDR (for radio integration)</li>
  <li>Internet or Net44 connectivity (WireGuard VPN recommended)</li>
  <li>Linux (Debian / Raspberry Pi OS)</li>
</ul>

<hr>

<h2>🧩 Installation</h2>
<pre><code>sudo apt update
sudo apt install python3 python3-pip git -y
git clone https://github.com/vk2icw/vk2icw-rfmailnet.git
cd vk2icw-rfmailnet
</code></pre>

<hr>

<h2>🚀 Run the Gateway</h2>
<pre><code>python3 src/rfmail_gateway/main.py
</code></pre>
<p>Check the status:</p>
<pre><code>curl http://localhost:8080
</code></pre>

<hr>

<h2>🧷 Enable as a systemd Service</h2>
<pre><code>sudo cp docs/rfmailnet-gateway.service /etc/systemd/system/
sudo systemctl enable rfmailnet-gateway
sudo systemctl start rfmailnet-gateway
</code></pre>

<hr>

<h2>🧭 Verification</h2>
<p>Confirm it’s running:</p>
<pre><code>sudo systemctl status rfmailnet-gateway
</code></pre>
<p>✅ If you see <strong>“Active: running”</strong>, your Pi node is live and connected to the RFMailNet network.</p>

<hr>

<h2>🟢 Updating an Existing Node</h2>
<p>If you already have RFMailNet installed and running as a service:</p>
<pre><code>cd ~/vk2icw-rfmailnet
git pull
sudo systemctl restart rfmailnet-gateway
</code></pre>
