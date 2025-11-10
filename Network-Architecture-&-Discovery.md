<h1>🛰 RFMailNet Network Architecture & Discovery</h1>

<p>This document describes how RFMailNet nodes discover, verify, and route messages across the mesh of connected gateways.</p>

<hr>

<h2>⚙️ Core Design</h2>

<ul>
  <li>Each node operates a lightweight HTTP gateway (typically on port <code>8080</code>).</li>
  <li>Nodes interconnect over IP (LAN, VPN, or Net44) or RF (via modem).</li>
  <li>Routing is decentralised — no central server or hub.</li>
  <li>Each node periodically emits <strong>HELLO</strong> beacons announcing its identity and reachability.</li>
  <li>Messages include a <strong>TTL</strong> field to limit propagation loops.</li>
</ul>

<hr>

<h2>🧩 Data Structures</h2>

<table>
  <tr><th>File</th><th>Purpose</th></tr>
  <tr><td><code>routes.json</code></td><td>Stores known peers and reachable destinations.</td></tr>
  <tr><td><code>seen.json</code></td><td>Records processed message IDs for loop prevention.</td></tr>
  <tr><td><code>inbox/</code></td><td>Persisted inbound messages.</td></tr>
  <tr><td><code>outbox/</code></td><td>Pending outbound messages for forwarding.</td></tr>
</table>

<hr>

<h2>🌍 Topology</h2>

<pre><code class="language-mermaid">
flowchart LR
    A["Node A (VK2ICW / Raspberry Pi)"] -->|"HELLO beacon"| B["Node B (VPS Relay)"]
    B -->|"Peer table update"| C["Node C (Remote RF Gateway)"]
    C -->|"Forward messages with TTL"| D["Node D (Downlink Gateway)"]
    D -->|"ACK / Delivery receipt"| A
</code></pre>

<hr>

<h2>🔁 Auto-Discovery Protocol</h2>

<ol>
  <li><strong>Beacon Broadcast:</strong>  
      Every node sends a small <code>HELLO</code> JSON packet periodically:
      <pre><code>{
  "type": "HELLO",
  "src": "VK2ICW",
  "ip": "44.136.166.10",
  "timestamp": "2025-11-11T09:00:00Z",
  "version": "0.7"
}</code></pre>
  </li>

  <li><strong>Peer Table Update:</strong>  
      Upon receiving a HELLO, a node records the sender’s address and timestamp in <code>routes.json</code>.</li>

  <li><strong>Route Expiry:</strong>  
      Routes older than a threshold (default 15 minutes) are dropped.</li>
</ol>

<hr>

<h2>📨 Message Propagation Logic</h2>

<pre><code class="language-mermaid">
flowchart TD
    A["Incoming Message Received"] --> B{"Seen Before?"}
    B -- Yes --> C["Discard (loop protection)"]
    B -- No --> D["Store to inbox/"]
    D --> E{"TTL > 0?"}
    E -- No --> F["Stop (expired)"]
    E -- Yes --> G{"Route Known?"}
    G -- Yes --> H["Forward to Next Hop"]
    G -- No --> I["Send to Default Peer"]
    H --> J["Decrement TTL and Log"]
    I --> J
    J --> K["Await ACK or HELLO update"]
</code></pre>

<hr>

<h2>🔒 Future Features</h2>
<ul>
  <li>Encrypted message payloads (PGP-compatible JSON objects).</li>
  <li>Optional signed HELLO beacons for node authentication.</li>
  <li>Automatic route cost metric based on hop count and RTT.</li>
</ul>

<hr>

<h2>📡 Summary</h2>
<p>
RFMailNet maintains a self-organising mesh where each node:
</p>
<ul>
  <li>Announces itself using <strong>HELLO</strong> packets</li>
  <li>Maintains neighbour routes</li>
  <li>Forwards messages using TTL-controlled propagation</li>
  <li>Persists data for reliability in low-connectivity environments</li>
</ul>

<p><strong>Status:</strong> Protocol version 0.7 — operational for testing across VK2ICW mesh.</p>
