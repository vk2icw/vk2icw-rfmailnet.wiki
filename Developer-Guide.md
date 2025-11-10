<h1>🧑‍💻 RFMailNet Developer Guide</h1>

<p>This document defines the RFMailNet source layout, coding standards, and contribution workflow for developers and maintainers.</p>

<hr>

<h2>📁 Repository Structure</h2>

<pre><code>rfmailnet/
├── src/
│   └── rfmail_gateway/
│       ├── main.py              # Core gateway server (HTTP API + message handler)
│       ├── hello.py             # Auto-discovery and peer beacon module (planned)
│       ├── routing.py           # TTL logic and message forwarding (planned)
│       └── utils.py             # Shared helper functions
│
├── docs/
│   ├── rfmailnet-gateway.service  # systemd unit template
│   └── protocol.md                # protocol notes and HELLO format
│
├── assets/
│   └── rfmailnet-banner.png
│
├── LICENSE
└── README.md
</code></pre>

<hr>

<h2>🧠 Code Overview</h2>

<ul>
  <li><strong>main.py</strong> — Entry point; starts HTTP server, handles <code>GET</code> and <code>POST</code>.</li>
  <li><strong>hello.py</strong> — Handles periodic HELLO broadcasts and route discovery.</li>
  <li><strong>routing.py</strong> — Forwards messages between peers using TTL control and route tables.</li>
  <li><strong>utils.py</strong> — Reusable I/O utilities, logging, and JSON persistence.</li>
</ul>

<hr>

<h2>🧩 Gateway API (current)</h2>

<h3>GET /</h3>
<p>Returns gateway status JSON.</p>
<pre><code>{
  "status": "OK",
  "node": "RFMailNet Gateway",
  "version": "0.7",
  "inbox_path": "/var/rfmailnet/inbox"
}
</code></pre>

<h3>POST /</h3>
<p>Accepts JSON-encoded RFMail message:</p>
<pre><code>{
  "msgid": "TEST-001",
  "src": "VK2ICW",
  "dest": "VK6BH",
  "subject": "Message Subject",
  "body": "Message Body",
  "ttl": 3
}
</code></pre>

<hr>

<h2>🧭 Development Environment</h2>

<pre><code># clone the repo
git clone https://github.com/vk2icw/vk2icw-rfmailnet.git
cd vk2icw-rfmailnet

# create isolated environment
python3 -m venv venv
source venv/bin/activate

# install development dependencies
pip install -r requirements.txt
</code></pre>

<p>If <code>requirements.txt</code> is absent, install manually:</p>
<pre><code>pip install flask requests
</code></pre>

<hr>

<h2>🧪 Local Test Execution</h2>
<pre><code># run gateway in foreground
python3 src/rfmail_gateway/main.py

# send a message
curl -X POST http://127.0.0.1:8080 -H "Content-Type: application/json" \
  -d '{"msgid":"DEV-001","src":"LOCAL","dest":"PEER","subject":"Test","body":"debug","ttl":3}'
</code></pre>

<h3>File output</h3>
<pre><code>/var/rfmailnet/inbox/DEV-001.json
</code></pre>

<hr>

<h2>🧷 Logging & Debugging</h2>

<ul>
  <li>All messages logged to stdout (captured by <code>systemd</code>).</li>
  <li>For verbose output:
    <pre><code>DEBUG = True</code></pre>
    <p>inside <code>main.py</code>.</p>
  </li>
  <li>Log inspection:
    <pre><code>journalctl -u rfmailnet-gateway -n 100 --no-pager</code></pre>
  </li>
</ul>

<hr>

<h2>🧭
