<h1>📡 RFMailNet Protocol Specification</h1>

<p>Defines the message, routing, and discovery protocol for RFMailNet nodes.  
Version: <strong>0.7</strong> — baseline operational standard (VK2ICW mesh release).</p>

<hr>

<h2>📘 Overview</h2>
<p>
RFMailNet provides a lightweight JSON-based transport layer for exchanging short messages
across amateur radio or IP-linked nodes.  
The design prioritises resilience, delay tolerance, and interoperability between
low-bandwidth transport layers (HF packet, VARA, AX.25, Net44, etc.).
</p>

<hr>

<h2>📦 Core Objects</h2>

<h3>1️⃣ Message Object</h3>
<p>Represents an RFMail message exchanged between nodes.</p>

<pre><code>{
  "type": "MSG",
  "msgid": "UUID or unique string",
  "src": "VK2ICW",
  "dest": "VK6BH",
  "subject": "Example subject",
  "body": "Message text",
  "timestamp": "2025-11-11T08:30:00Z",
  "ttl": 3,
  "via": ["VK2ICW", "VPS"],
  "signature": "optional-digital-signature"
}
</code></pre>

<ul>
  <li><strong>msgid</strong> — Unique identifier to prevent duplication.</li>
  <li><strong>src/dest</strong> — Callsigns or node identifiers.</li>
  <li><strong>ttl</strong> — Time-To-Live (decremented each hop).</li>
  <li><strong>via</strong> — Path record for loop detection.</li>
  <li><strong>signature</strong> — Optional message authentication block (future).</li>
</ul>

<hr>

<h3>2️⃣ HELLO Beacon</h3>
<p>Periodic discovery packet sent by all nodes to advertise presence and routes.</p>

<pre><code>{
  "type": "HELLO",
  "src": "VK2ICW",
  "ip": "44.136.166.10",
  "hostname": "pi-gw.local",
  "timestamp": "2025-11-11T08:31:00Z",
  "version": "0.7",
  "capabilities": {
    "relay": true,
    "hf_link": false,
    "encryption": false
  }
}
</code></pre>

<ul>
  <li>Broadcast every 120s by default.</li>
  <li>Stored in <code>routes.json</code> with timestamp and peer metadata.</li>
  <li>Routes older than 15 minutes expire automatically.</li>
</ul>

<hr>

<h3>3️⃣ ACK (Acknowledgement)</h3>
<p>Confirms message delivery or relay acceptance.</p>

<pre><code>{
  "type": "ACK",
  "msgid": "TEST-001",
  "src": "VK6BH",
  "dest": "VK2ICW",
  "timestamp": "2025-11-11T08:35:00Z",
  "status": "delivered"
}
</code></pre>

<ul>
  <li>ACKs are optional; designed for low-latency or RF links.</li>
  <li>Stored alongside original message in <code>inbox/</code>.</li>
</ul>

<hr>

<h2>🔁 Routing Algorithm</h2>

<ol>
  <li>Incoming message parsed.</li>
  <li>Check <code>msgid</code> in <code>seen.json</code>.  
      If seen, discard to prevent loop.</li>
  <li>If new:
    <ul>
      <li>Persist in <code>inbox/</code>.</li>
      <li>Decrement <code>ttl</code>.</li>
      <li>If <code>ttl &gt; 0</code>, forward via next available route.</li>
    </ul>
  </li>
</ol>

<h3>Forwarding Priority</h3>
<ol>
  <li>Direct match in <code>routes.json</code></li>
  <li>Relay nodes with <code>relay=true</code> capability</li>
  <li>Default peer (if defined)</li>
</ol>

<hr>

<h2>📡 Route Discovery Process</h2>

<pre><code class="language-mermaid">
sequenceDiagram
    participant A as Node A (Pi)
    participant B as Node B (VPS)
    participant C as Node C (Remote)

    A->>B: HELLO (src=VK2ICW)
    B->>B: Update routes.json
    B->>C: Forward HELLO (TTL=2)
    C->>C: Update routes.json
    C-->>A: ACK (optional)
</code></pre>

<p>Nodes maintain peer tables updated dynamically through HELLO propagation.</p>

<hr>

<h2>🕒 Time-To-Live (TTL)</h2>
<p>TTL defines maximum hop count before discard.</p>
<table>
  <tr><th>Value</th><th>Behaviour</th></tr>
  <tr><td>0</td><td>Drop message immediately</td></tr>
  <tr><td>1</td><td>Deliver locally only</td></tr>
  <tr><td>2-5</td><td>Forward across mesh</td></tr>
</table>

<p>Each node decrements <code>ttl</code> before forwarding. Expired packets are logged with reason <code>TTL_EXPIRED</code>.</p>

<hr>

<h2>🔒 Security & Integrity</h2>

<ul>
  <li>Messages optionally include a <code>signature</code> field (future PGP integration).</li>
  <li>Each node should validate timestamps to mitigate replay attacks.</li>
  <li>Optional capability: node-level shared secret for peer verification.</li>
</ul>

<hr>

<h2>📡 Error Codes (future)</h2>

<table>
  <tr><th>Code</th><th>Description</th></tr>
  <tr><td>100</td><td>OK (message accepted)</td></tr>
  <tr><td>200</td><td>TTL expired</td></tr>
  <tr><td>300</td><td>Duplicate message (ignored)</td></tr>
  <tr><td>400</td><td>Invalid JSON format</td></tr>
  <tr><td>500</td><td>Internal processing error</td></tr>
</table>

<hr>

<h2>🧭 Implementation Notes</h2>

<ul>
  <li>HELLO and MSG packets transmitted via HTTP POST to known peers.</li>
  <li>All timestamps in UTC ISO-8601 format.</li>
  <li>Routes synchronised automatically when receiving HELLO with unseen <code>src</code>.</li>
  <li>Nodes should implement rate limiting to avoid excessive RF transmissions.</li>
</ul>

<hr>

<h2>📂 File Persistence Summary</h2>

<table>
  <tr><th>File</th><th>Purpose</th></tr>
  <tr><td><code>/var/rfmailnet/inbox/</code></td><td>Inbound messages</td></tr>
  <tr><td><code>/var/rfmailnet/routes.json</code></td><td>Active routes (HELLO-derived)</td></tr>
  <tr><td><code>/var/rfmailnet/seen.json</code></td><td>Processed message registry</td></tr>
  <tr><td><code>/var/rfmailnet/queue/</code></td><td>Outgoing relays (future)</td></tr>
</table>

<hr>

<h2>🚧 Future Protocol Versions</h2>

<table>
  <tr><th>Version</th><th>Enhancements</th><th>Status</th></tr>
  <tr><td>0.8</td><td>PGP message encryption and signed HELLO packets</td><td>Planned</td></tr>
  <tr><td>0.9</td><td>Mesh route cost metrics and dynamic prioritisation</td><td>In design</td></tr>
  <tr><td>1.0</td><td>Full HF modem interface + compression</td><td>Planned</td></tr>
</table>

<hr>

<h2>📜 Change History</h2>
<ul>
  <li><strong>v0.7</strong> — Initial release (HELLO, TTL, loop protection)</li>
  <li><strong>v0.6</strong> — Persistent storage and REST interface</li>
  <li><strong>v0.5</strong> — Base routing structure draft</li>
</ul>

<hr>

<h2>👤 Maintainer</h2>
<p><strong>Louis LeMerle (VK2ICW)</strong><br>
<a href="https://vk2icw.com">vk2icw.com</a></p>

<p align="center"><sub>RFMailNet Protocol v0.7 — Decentralised Amateur Digital Messaging</sub></p>
