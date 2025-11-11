Welcome to **RFMailNet** — a decentralised amateur-radio messaging gateway for HF, Net44, and IP-over-RF.
This wiki provides setup guides for the Raspberry Pi node, VPS relay, and network architecture.

<h1 align="center">🛰 RFMailNet Wiki</h1>
<p align="center">
  <img src="https://github.com/vk2icw/vk2icw-rfmailnet/raw/main/assets/rfmailnet-banner.png" alt="RFMailNet Logo" width="600">
</p>

<hr>

<h2>⚙️ Overview</h2>
<p>
  <strong>RFMailNet</strong> allows <em>radio-linked gateways</em> to exchange small, delay-tolerant messages —
  similar to a decentralised <strong>Winlink-style network</strong>, but fully open and peer-to-peer.
</p>

<p>Each node runs a lightweight Python gateway that:</p>
<ul>
  <li>Stores and forwards messages (<code>inbox</code>, <code>outbox</code>)</li>
  <li>Advertises itself to peers via <code>HELLO</code> beacons</li>
  <li>Maintains a route map in <code>routes.json</code></li>
  <li>Syncs automatically using TTL-based propagation</li>
</ul>

<hr>

<h2>🌍 System Components</h2>
<table>
  <tr><th>Component</th><th>Platform</th><th>Role</th></tr>
  <tr><td><strong>Raspberry Pi Node</strong></td><td>Linux (Python)</td><td>Local RFMailNet gateway for HF or UHF connections</td></tr>
  <tr><td><strong>VPS Node</strong></td><td>Ubuntu (WireGuard + RFMailNet)</td><td>Acts as relay, route discovery, and cloud peer</td></tr>
  <tr><td><strong>Optional RF Modem</strong></td><td>e.g., VaraHF / Direwolf / Soundmodem</td><td>Physical link to radio layer</td></tr>
</table>

<hr>

<h2>🔧 Setup Guides</h2>

<h3>Raspberry Pi (Field Node)</h3>
<ol>
  <li>Clone the repository:</li>
</ol>

<pre><code>git clone https://github.com/vk2icw/vk2icw-rfmailnet.git
</code></pre>

<ol start="2">
  <li>Install dependencies:</li>
</ol>

<pre><code>sudo apt install python3 python3-pip -y
</code></pre>

<ol start="3">
  <li>Run the gateway:</li>
</ol>

<pre><code>python3 src/rfmail_gateway/main.py
</code></pre>

<ol start="4">
  <li>Confirm it’s live:</li>
</ol>

<pre><code>curl http://localhost:8080
</code></pre>

<hr>

<h3>VPS (Cloud Peer)</h3>
<ol>
  <li>Deploy WireGuard and link it to your Pi.</li>
  <li>Clone the same repository:</li>
</ol>

<pre><code>git clone https://github.com/vk2icw/vk2icw-rfmailnet.git
</code></pre>

<ol start="3">
  <li>Set <code>FORWARD_PEER</code> to your Pi’s WireGuard IP.</li>
  <li>Start it as a <code>systemd</code> service.</li>
</ol>

<blockquote>
  <strong>🟢 Note for existing node operators:</strong><br>
  If your RFMailNet gateway is already installed and running as a <code>systemd</code> service, simply update and restart it with:
  <pre><code>cd ~/vk2icw-rfmailnet
git pull
sudo systemctl restart rfmailnet-gateway
</code></pre>
</blockquote>

<hr>

<h2>🛰 RFMailNet Routing Diagram</h2>
<pre><code class="language-mermaid">
flowchart LR
    A["User Message: curl or CLI"] --> B["RFMailNet Gateway: Raspberry Pi"]
    B -->|"Auto-discovery HELLO"| C["VPS Peer Node"]
    B -->|"Route-based Forwarding"| C
    C -->|"Store in Inbox & Optional Relay"| D["Remote Node(s)"]
    B -.->|"TTL & Loop Check"| B
</code></pre>

<hr>

<h2>📂 File Locations</h2>
<table>
  <tr><th>Path</th><th>Purpose</th></tr>
  <tr><td><code>/var/rfmailnet/inbox</code></td><td>Stores received messages</td></tr>
  <tr><td><code>/var/rfmailnet/routes.json</code></td><td>Routing intelligence table</td></tr>
  <tr><td><code>/var/rfmailnet/seen.json</code></td><td>Loop protection records</td></tr>
  <tr><td><code>/etc/systemd/system/rfmailnet-gateway.service</code></td><td>Autostart service file</td></tr>
</table>

<hr>

<h2>🧭 Development Roadmap</h2>
<table>
  <tr><th>Version</th><th>Feature</th><th>Status</th></tr>
  <tr><td>v0.7</td><td>Auto-discovery + routing</td><td>✅ Working</td></tr>
  <tr><td>v0.8</td><td>Encrypted message payloads</td><td>⏳ Planned</td></tr>
  <tr><td>v0.9</td><td>HF radio link driver (Direwolf bridge)</td><td>🔜 In testing</td></tr>
  <tr><td>v1.0</td><td>GUI dashboard + map of live peers</td><td>🚧 Design phase</td></tr>
</table>

<hr>

<h2>📡 About</h2>
<p>Built by <strong>Louis LeMerle (VK2ICW)</strong> — bridging the worlds of <strong>RF</strong>, <strong>Net44</strong>, and <strong>modern digital comms</strong>.</p>

<p align="center">
  <sub>🚀 RFMailNet — Decentralised Amateur Digital Messaging • VK2ICW</sub>
</p>
