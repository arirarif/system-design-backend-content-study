# SD-11: Sockets

> **Track:** System Design · **Module:** 11 of 18  
> **Navigation:** ← [SD-10: RabbitMQ As Service Bus](sd-10-rabbitmq.md) | [SD-12: Mapping System Design with AWS & Docker](sd-12-mapping-system-design.md) →

---

## 1. WHY SOCKETS EXIST

**The fundamental limitation of HTTP:**

HTTP is a **request-response** protocol. The client must ask; the server can only answer. The server can never proactively push data to the client.

```
HTTP (pull model):
Client → "any new messages?" → Server → "no"   (every 1s)
Client → "any new messages?" → Server → "no"
Client → "any new messages?" → Server → "yes, 3 messages"

Problems:
- Wasteful: 999 requests get "no" to find 1 "yes"
- Latency: user waits up to [polling interval] for updates
- Scale: 100,000 users × 1 req/sec = 100,000 DB queries/sec
```

**The socket solution (push model):**

```
WebSocket (push model):
Client ←→ Server   (persistent bidirectional connection)
Server → "new message!" → Client  (any time, no request needed)
Server → "user online!" → Client
Client → "typing..."   → Server → broadcast to room participants
```

Sockets provide **full-duplex, persistent, low-latency** communication. Once open, either side can send data at any time.

**When you NEED sockets:**
- Chat applications (messages arrive in real time)
- Live collaboration (Google Docs — see other cursors)
- Live sports scores, stock tickers, dashboards
- Multiplayer games (game state must sync at ~60fps)
- Notifications (order shipped, mention, payment received)
- Live auctions (price updates, bid confirmations)

**When HTTP is fine:**
- CRUD APIs (user fetches their profile)
- Data that updates on user action (submit form → get result)
- Polling every 30+ seconds is acceptable for your use case

---

## 2. HOW WEBSOCKETS ACTUALLY WORK

### The Upgrade Handshake

WebSocket connections **start as HTTP** then upgrade:

```
1. Client sends HTTP upgrade request:
   GET /chat HTTP/1.1
   Host: example.com
   Upgrade: websocket
   Connection: Upgrade
   Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==   ← random base64 nonce
   Sec-WebSocket-Version: 13

2. Server accepts the upgrade:
   HTTP/1.1 101 Switching Protocols
   Upgrade: websocket
   Connection: Upgrade
   Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=  ← SHA1(key + GUID)

3. HTTP connection is now repurposed as a WebSocket connection
   Both sides switch to WebSocket framing protocol
```

After the handshake, the TCP connection remains open. Both sides send **WebSocket frames** (not HTTP). No more headers per message — very low overhead.

### WebSocket Frame Structure

```
 0               1               2               3
 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7
 +-+-+-+-+-------+-+-------------+-------------------------------+
 |F|R|R|R| opcode|M| Payload len |    Extended payload length    |
 |I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
 |N|V|V|V|       |S|             |                               |
 | |1|2|3|       |K|             |                               |
 +-+-+-+-+-------+-+-------------+-------------------------------+

FIN bit: 1 = this is the final fragment
opcode:  0x1 = text, 0x2 = binary, 0x8 = close, 0x9 = ping, 0xA = pong
MASK:    clients MUST mask; servers must NOT mask
```

**Key opcodes:**
- `0x1` — UTF-8 text frame (JSON messages)
- `0x2` — binary frame (images, audio, game state blobs)
- `0x8` — close frame (graceful termination, includes status code)
- `0x9` — ping (keepalive sent by browser or server)
- `0xA` — pong (response to ping)

### WebSocket vs HTTP Long-Polling vs SSE

| | WebSocket | Long-Polling | Server-Sent Events (SSE) |
|---|---|---|---|
| Direction | Bidirectional | Simulated push (poll) | Server → Client only |
| Protocol | Separate WS protocol | HTTP | HTTP (text/event-stream) |
| Connection | Persistent TCP | New HTTP request per message | Persistent HTTP GET |
| Overhead | Very low (frames, no headers) | High (full HTTP per message) | Low |
| Browser support | ✅ Universal | ✅ Universal | ✅ No IE, but modern browsers |
| Firewalls/proxies | Sometimes blocked | Works everywhere | Works everywhere |
| Use for | Chat, games, collaboration | Simple notifications (legacy) | Live feeds, notifications |

---

## 3. SOCKET.IO — THE PRODUCTION LIBRARY

Raw WebSockets are low-level. **Socket.IO** wraps WebSocket with:
- Automatic fallback to long-polling if WebSocket is blocked
- Automatic reconnection with exponential backoff
- Rooms and namespaces (logical grouping of connections)
- Event-based API (emit/on instead of raw messages)
- Broadcasting helpers
- Acknowledgments (request-reply over WebSocket)

```
npm install socket.io         # server
npm install socket.io-client  # client
```

### Core Architecture

```
Socket.IO Server
├── Namespace 1: / (default)
│   ├── Room: "general"       ← connections can join/leave rooms
│   │   ├── socket A
│   │   └── socket B
│   └── Room: "room:42"
│       └── socket C
└── Namespace 2: /admin       ← separate logical channel
    └── socket D
```

**Namespace** = top-level separation of concerns (e.g., `/chat` vs `/notifications`)  
**Room** = dynamic group within a namespace (e.g., a chat room, a game session, a user's personal room)

---

## 4. SOCKET.IO — DEEP DIVE WITH CODE

### 4.1 Basic Server

```javascript
// server.js
const express = require('express');
const http = require('http');
const { Server } = require('socket.io');

const app = express();
const httpServer = http.createServer(app); // Socket.IO piggybacks on the HTTP server

const io = new Server(httpServer, {
  cors: {
    origin: process.env.CLIENT_URL || 'http://localhost:3000',
    methods: ['GET', 'POST'],
    credentials: true
  },
  // Tune for production
  pingTimeout: 20000,    // How long to wait for pong before disconnecting (ms)
  pingInterval: 25000,   // How often to send ping (ms)
  transports: ['websocket', 'polling'], // Try WebSocket first, fall back to polling
});

io.on('connection', (socket) => {
  console.log(`Client connected: ${socket.id}`);
  const userId = socket.handshake.auth.userId; // passed from client

  // Handle disconnection
  socket.on('disconnect', (reason) => {
    console.log(`Client disconnected: ${socket.id}, reason: ${reason}`);
  });

  // Handle custom events
  socket.on('message:send', (data) => {
    console.log('Message received:', data);
    // Process and broadcast...
  });
});

httpServer.listen(4000, () => console.log('Socket.IO server running on :4000'));
```

### 4.2 Basic Client (Browser)

```javascript
// client.js (browser or Node.js)
import { io } from 'socket.io-client';

const socket = io('http://localhost:4000', {
  auth: { userId: '42' },        // sent in handshake, available as socket.handshake.auth
  transports: ['websocket'],     // skip polling for lower latency
  reconnectionDelay: 1000,       // wait 1s before first reconnect attempt
  reconnectionDelayMax: 10000,   // max wait between retries
  reconnectionAttempts: 10,      // give up after 10 attempts
});

socket.on('connect', () => {
  console.log('Connected! socket.id:', socket.id);
});

socket.on('disconnect', (reason) => {
  console.log('Disconnected:', reason);
  // reason: 'io server disconnect' | 'transport close' | 'transport error'
  if (reason === 'io server disconnect') {
    socket.connect(); // manually reconnect if server kicked us
  }
  // otherwise socket.io auto-reconnects
});

socket.on('connect_error', (err) => {
  console.error('Connection error:', err.message);
});

// Send an event
socket.emit('message:send', { roomId: 'general', text: 'Hello!' });

// Listen for events
socket.on('message:new', (message) => {
  console.log('New message:', message);
});
```

---

### 4.3 Rooms — Chat Room Pattern

**The core pattern for any multi-user feature:**

```javascript
// server.js — room management
io.on('connection', (socket) => {
  const userId = socket.handshake.auth.userId;

  // ── Join a room ──────────────────────────────────────
  socket.on('room:join', async ({ roomId }) => {
    await socket.join(roomId);
    
    // Notify others in the room that someone joined
    socket.to(roomId).emit('user:joined', { userId, roomId });
    
    // Confirm to the joining user
    socket.emit('room:joined', { roomId });
    
    console.log(`User ${userId} joined room ${roomId}`);
  });

  // ── Leave a room ─────────────────────────────────────
  socket.on('room:leave', async ({ roomId }) => {
    await socket.leave(roomId);
    socket.to(roomId).emit('user:left', { userId, roomId });
  });

  // ── Send a message ────────────────────────────────────
  socket.on('message:send', async ({ roomId, text }) => {
    const message = {
      id: Date.now().toString(),
      userId,
      text,
      timestamp: new Date().toISOString()
    };
    
    // Persist to DB
    await db.messages.insert({ roomId, ...message });
    
    // Broadcast to everyone in the room (including sender)
    io.to(roomId).emit('message:new', message);
  });

  // ── Typing indicator ──────────────────────────────────
  socket.on('typing:start', ({ roomId }) => {
    socket.to(roomId).emit('typing:start', { userId });  // socket.to = everyone EXCEPT sender
  });

  socket.on('typing:stop', ({ roomId }) => {
    socket.to(roomId).emit('typing:stop', { userId });
  });

  // ── Cleanup: auto-leave all rooms on disconnect ───────
  // Socket.IO does this automatically, but you may need to broadcast
  socket.on('disconnect', () => {
    // socket.rooms is already cleaned up — iterate before if needed
  });
});
```

---

### 4.4 Emit Cheat Sheet

```javascript
// ── Targeting ─────────────────────────────────────────────────────

// Send to one specific socket (by socket ID)
io.to(socketId).emit('event', data);

// Send to everyone in a room
io.to(roomId).emit('event', data);

// Send to everyone in a room EXCEPT the sender
socket.to(roomId).emit('event', data);

// Send to everyone connected (all namespaces, all rooms)
io.emit('event', data);

// Send to everyone in a namespace
io.of('/chat').emit('event', data);

// Send to multiple rooms at once
io.to('room1').to('room2').emit('event', data);

// Exclude specific sockets from broadcast
io.except(socketId).to(roomId).emit('event', data);

// ── Acknowledgments (request-reply over socket) ───────────────────

// Client emits with callback
socket.emit('message:send', payload, (response) => {
  // Called when server explicitly invokes the callback
  console.log('Server acknowledged:', response);
});

// Server receives and acknowledges
socket.on('message:send', (payload, callback) => {
  try {
    // process...
    callback({ status: 'ok', messageId: '101' }); // invoke callback with response
  } catch (err) {
    callback({ status: 'error', error: err.message });
  }
});

// With timeout (Socket.IO v4+)
socket.timeout(5000).emit('message:send', payload, (err, response) => {
  if (err) {
    console.error('Timed out — server did not acknowledge within 5s');
  } else {
    console.log('Acknowledged:', response);
  }
});
```

---

### 4.5 Namespaces

```javascript
// Default namespace: /
io.on('connection', socket => { /* ... */ });

// Custom namespace: /admin
const adminNamespace = io.of('/admin');
adminNamespace.use((socket, next) => {
  // Middleware: authenticate admin
  if (!socket.handshake.auth.adminToken) {
    return next(new Error('Unauthorized'));
  }
  next();
});

adminNamespace.on('connection', (socket) => {
  console.log('Admin connected:', socket.id);
  socket.emit('dashboard:data', { activeUsers: 1200 });
});

// Client connects to a specific namespace
const adminSocket = io('http://localhost:4000/admin', {
  auth: { adminToken: 'secret-token' }
});
```

---

### 4.6 Middleware (Auth + Rate Limiting)

```javascript
// Authentication middleware — runs before connection is established
io.use(async (socket, next) => {
  const token = socket.handshake.auth.token;
  
  if (!token) {
    return next(new Error('Authentication required'));
  }
  
  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET);
    socket.data.userId = payload.sub; // attach to socket.data for later use
    socket.data.role = payload.role;
    next();
  } catch (err) {
    next(new Error('Invalid token'));
  }
});

// Rate limiting middleware
const connectionCounts = new Map();

io.use((socket, next) => {
  const ip = socket.handshake.address;
  const count = connectionCounts.get(ip) || 0;
  
  if (count >= 10) {
    return next(new Error('Too many connections from this IP'));
  }
  
  connectionCounts.set(ip, count + 1);
  
  socket.on('disconnect', () => {
    const current = connectionCounts.get(ip) || 1;
    connectionCounts.set(ip, current - 1);
  });
  
  next();
});
```

---

## 5. DESIGNING A CHAT SYSTEM

### System Design: Chat Application Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENTS (Browser/Mobile)              │
│  Connect via WebSocket to a load-balanced socket server  │
└────────────────────┬────────────────────────────────────┘
                     │ WebSocket (Socket.IO)
                     ▼
┌─────────────────────────────────────────────────────────┐
│                   LOAD BALANCER (Nginx/ALB)              │
│  sticky sessions (IP hash or cookie) — CRITICAL         │
│  Without sticky sessions, client ends up on different    │
│  server than its socket → connection broken              │
└──────────┬──────────────────────────┬───────────────────┘
           │                          │
    ┌──────▼──────┐            ┌──────▼──────┐
    │  Socket     │            │  Socket     │
    │  Server 1   │←──────────→│  Server 2   │
    │  (node A)   │  Pub/Sub   │  (node B)   │
    └──────┬──────┘  (Redis)   └──────┬──────┘
           │                          │
           └──────────┬───────────────┘
                      │
         ┌────────────┴────────────┐
         │                         │
  ┌──────▼──────┐          ┌───────▼──────┐
  │   Redis     │          │  PostgreSQL  │
  │  (Pub/Sub   │          │  (messages,  │
  │  + presence)│          │   users,     │
  └─────────────┘          │   rooms)     │
                            └─────────────┘
```

**The cross-server problem:**  
User A is on Server 1. User B is on Server 2. A sends B a message. Server 1 can't directly push to B's socket (it lives on Server 2).

**The Redis Pub/Sub solution:**  
Server 1 publishes to Redis channel `room:42`. Server 2 is subscribed to `room:42`. Server 2 receives it from Redis and pushes to B's socket.

### Socket.IO Redis Adapter

```javascript
// npm install @socket.io/redis-adapter redis
const { createClient } = require('redis');
const { createAdapter } = require('@socket.io/redis-adapter');
const { Server } = require('socket.io');

const pubClient = createClient({ url: process.env.REDIS_URL });
const subClient = pubClient.duplicate(); // subscriber needs separate connection

await Promise.all([pubClient.connect(), subClient.connect()]);

const io = new Server(httpServer);
io.adapter(createAdapter(pubClient, subClient));

// Now io.to(roomId).emit() works across ALL server instances
// The adapter uses Redis Pub/Sub to relay events between servers
io.to('room:42').emit('message:new', message);
// Server 1 broadcasts via Redis → Server 2 receives → delivers to connected sockets
```

---

## 6. SCALING STRATEGY

### Step 1: Sticky Sessions at Load Balancer (Required)

WebSocket connections are stateful — the TCP connection lives on a specific server. You must route a client to the **same server** every time.

**Nginx sticky sessions:**
```nginx
upstream socketio_servers {
    ip_hash;  # ← Route same IP to same server (sticky)
    server server1:4000;
    server server2:4000;
    server server3:4000;
}

server {
    location /socket.io/ {
        proxy_pass http://socketio_servers;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 86400s;   # ← don't timeout long-lived WebSocket connections
    }
}
```

### Step 2: Redis Adapter for Cross-Server Events

As shown above — Redis Pub/Sub lets all server instances share events.

### Step 3: Connection Count Per Server

```
1 Socket.IO server: ~10,000–50,000 concurrent connections (depends on RAM + messages/sec)
10 servers: 100,000–500,000 concurrent connections
```

Each open socket uses ~50KB of memory (socket buffer + event listeners). Monitor with:
```javascript
setInterval(() => {
  console.log(`Connected sockets: ${io.engine.clientsCount}`);
}, 5000);
```

### Step 4: Horizontal Pod Autoscaler (Kubernetes)

```yaml
# HPA scales socket server pods based on connection count exposed via custom metric
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  scaleTargetRef:
    kind: Deployment
    name: socket-server
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Pods
      pods:
        metric:
          name: socket_connections_per_pod
        target:
          type: AverageValue
          averageValue: 5000  # scale out when avg connections > 5000/pod
```

---

## 7. CONNECTION LIFECYCLE & PRESENCE

### Tracking Online Users

```javascript
// Use Redis Sets for online presence (survives server restarts)
// npm install redis

io.on('connection', async (socket) => {
  const userId = socket.data.userId;

  // Mark user online
  await redis.sAdd('users:online', userId);
  await redis.set(`presence:${userId}`, socket.id, { EX: 90 }); // TTL refresh

  // Broadcast to all connected clients
  io.emit('presence:update', { userId, status: 'online' });

  // Keepalive: refresh TTL on every message
  socket.onAny(() => {
    redis.set(`presence:${userId}`, socket.id, { EX: 90 });
  });

  socket.on('disconnect', async () => {
    // Wait briefly in case of reconnect (mobile network switch)
    setTimeout(async () => {
      const stillConnected = await redis.get(`presence:${userId}`);
      if (!stillConnected) {
        await redis.sRem('users:online', userId);
        io.emit('presence:update', { userId, status: 'offline' });
      }
    }, 5000); // 5s grace period for reconnects
  });
});

// Get all online users
async function getOnlineUsers() {
  return redis.sMembers('users:online');
}
```

---

## 8. PAYLOAD DESIGN

### Event Naming Convention
```
domain:action  (noun:verb)

Examples:
  message:send      message:new       message:delete
  room:join         room:leave        room:created
  user:connected    user:disconnected
  typing:start      typing:stop
  reaction:add      reaction:remove
  call:start        call:end          call:offer  call:answer
```

### Message Envelope Pattern
```javascript
// Always include: type, timestamp, correlationId (for dedup/ack)
const message = {
  id: uuid(),
  type: 'message:new',
  roomId: 'room:42',
  payload: {
    text: 'Hello!',
    userId: '42',
    userName: 'Alice'
  },
  timestamp: new Date().toISOString(),
};

// Client receives and deduplicates by id
const seen = new Set();
socket.on('message:new', (msg) => {
  if (seen.has(msg.id)) return; // duplicate — skip
  seen.add(msg.id);
  renderMessage(msg);
});
```

---

## 9. 🔑 KEY NOTES / MEMORY ANCHORS

- **WebSocket is a TCP connection over HTTP upgrade** — after the 101 Switching Protocols handshake, no more HTTP, just WebSocket frames. Very low overhead per message.
- **Socket.IO ≠ WebSocket** — Socket.IO is a higher-level library that uses WebSocket when available, falls back to long-polling, adds rooms/namespaces/acknowledgements.
- **`socket.to(room)` vs `io.to(room)`** — `socket.to()` excludes the sender; `io.to()` includes everyone. Common mistake.
- **Sticky sessions are non-negotiable** — WebSocket connections are stateful. Without sticky sessions at the load balancer, a client that reconnects may land on a different server where its room memberships don't exist.
- **Redis adapter solves cross-server broadcasting** — without it, `io.to(roomId).emit()` only reaches sockets on the current server instance.
- **Disconnect ≠ user offline** — mobile clients temporarily disconnect on network switches. Add a grace period (5–30s) before marking a user offline.
- **Rooms are free and ephemeral** — Socket.IO rooms have zero overhead when empty. No need to pre-create them. `socket.join('any-string')` just works.
- **Each socket has a unique `socket.id`** — use it to send to a specific user (store userId → socketId mapping in Redis for cross-server lookup).
- **Memory per connection** — each open socket uses ~50KB. 10,000 connections ≈ 500MB RAM. Size your instances accordingly.
- **Ping/pong keeps connections alive through proxies** — some firewalls and proxies close idle TCP connections. Socket.IO's ping every 25s prevents this.

---

## 10. WHAT'S CHALLENGING

1. **Scaling across multiple servers** — the biggest challenge. Each server only knows its own connected sockets. Without Redis adapter or similar, cross-server events are impossible. Must solve this before going beyond one server.

2. **Reconnection state reconciliation** — when a client reconnects after a network drop, it may have missed messages. You need to either: (a) deliver missed messages from DB on reconnect, (b) use sequence numbers with gaps detected client-side, or (c) accept eventual consistency.

3. **Memory leaks** — event listeners accumulate if not cleaned up on disconnect. `socket.on()` listeners inside `io.on('connection')` are scoped to that socket and cleaned up on disconnect — but any external subscriptions (Redis, event emitters) must be manually removed.

4. **Mobile connections** — mobile apps frequently switch between WiFi/LTE, go to background, and reconnect. Each reconnect generates a new socket.id. Your system must map `userId` → `socketId` reliably, handling multiple simultaneous connections per user.

5. **Message ordering guarantees** — TCP guarantees ordering per connection. But with multiple servers + Redis adapter, two messages from different senders arriving at the same room can be delivered in different orders to different clients. Use server-side sequence numbers to enforce canonical order.

6. **Authorization for rooms** — Socket.IO doesn't check whether a user is allowed in a room. You must implement this yourself on every `room:join` event (check DB/permission service before `socket.join()`).

7. **Thundering reconnect herd** — if your socket server crashes, thousands of clients all try to reconnect simultaneously. Use exponential backoff with jitter (`reconnectionDelayMax: 30000`, `randomizationFactor: 0.5`). Socket.IO does this by default but confirm your config.

---

## 11. USE CASES (Real Companies)

| Company | How They Use WebSockets |
|---|---|
| **Slack** | Every message, reaction, user presence change, and typing indicator is delivered via WebSocket. ~12M DAU, each with a persistent WS connection to Slack's servers. |
| **Discord** | Voice, video, and text chat. Also delivers presence for 8M+ concurrent users via WebSocket to a Gateway service. Uses Elixir/Phoenix for massive connection counts per node. |
| **Figma** | Real-time collaborative design. Every cursor move, shape drag, and text edit is transmitted via WebSocket to all collaborators in a file. |
| **Notion** | Real-time collaborative editing — cursors and block updates delivered via WebSocket. |
| **Binance / Coinbase** | Live order book updates, trade feeds, price tickers — all via WebSocket. REST for placing orders, WebSocket for streaming market data. |
| **Uber Eats** | Live order tracking — GPS location of driver delivered to customer app via WebSocket at ~1-second intervals. |

---

## 12. BEST PRACTICES

1. **Always authenticate in Socket.IO middleware** — validate JWT on connection before any event handlers run. Don't trust `socket.handshake.auth` without verifying it.

2. **Validate every event payload** — treat socket events like HTTP endpoints. Use Zod or Joi to validate incoming data.

3. **Use acknowledgments for critical messages** — for actions you care about (message sent, payment confirmed), use Socket.IO's callback/ack mechanism to confirm server receipt.

4. **Set up Redis adapter before launching multiple instances** — don't wait until you need to scale. The adapter adds minimal overhead when there's only one server.

5. **Use `socket.data` for per-socket state** — `socket.data.userId`, `socket.data.role`. This is the correct place to store per-connection state (vs global maps that need cleanup).

6. **Limit rooms a single socket can join** — unbounded room joins waste memory. Enforce a maximum (e.g., a user can't be in more than 100 rooms simultaneously).

7. **Emit binary data as Uint8Array, not base64** — for high-frequency binary (audio, video, game state), use binary frames (`socket.binary(true).emit()`). Base64 adds 33% overhead.

8. **Monitor with metrics** — track `socket_connections_total`, `socket_events_per_second`, `socket_rooms_total`. Alert on connection spikes or drops.

9. **Handle the `error` event on sockets** — unhandled errors in Socket.IO crash the process. `socket.on('error', handler)`.

10. **Never store sensitive data in the event payload that other room members receive** — authorization is per-event. When broadcasting to a room, make sure all recipients are authorized to see the data.

---

## 13. HANDS-ON EXERCISES

### Exercise 1 — Basic Socket.IO Chat Server + Client

```bash
# Setup
mkdir socket-chat && cd socket-chat
npm init -y
npm install express socket.io socket.io-client
```

```javascript
// server.js
const express = require('express');
const http = require('http');
const { Server } = require('socket.io');
const path = require('path');

const app = express();
const httpServer = http.createServer(app);
const io = new Server(httpServer, {
  cors: { origin: '*' }
});

app.get('/', (req, res) => {
  res.sendFile(path.join(__dirname, 'index.html'));
});

io.on('connection', (socket) => {
  const username = socket.handshake.auth.username || `User_${socket.id.slice(0, 4)}`;
  console.log(`${username} connected`);

  socket.on('message', (text) => {
    io.emit('message', { username, text, time: new Date().toLocaleTimeString() });
  });

  socket.on('disconnect', () => {
    io.emit('message', { username: 'System', text: `${username} left`, time: new Date().toLocaleTimeString() });
  });

  socket.broadcast.emit('message', { username: 'System', text: `${username} joined`, time: new Date().toLocaleTimeString() });
});

httpServer.listen(3000, () => console.log('Chat server at http://localhost:3000'));
```

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<body>
  <div id="messages" style="height:300px;overflow-y:scroll;border:1px solid #ccc;padding:8px"></div>
  <input id="msg" placeholder="Type a message..." style="width:300px">
  <button onclick="send()">Send</button>
  <script src="/socket.io/socket.io.js"></script>
  <script>
    const username = prompt('Enter your name:') || 'Guest';
    const socket = io({ auth: { username } });
    
    socket.on('message', ({ username, text, time }) => {
      const div = document.createElement('div');
      div.textContent = `[${time}] ${username}: ${text}`;
      document.getElementById('messages').appendChild(div);
    });
    
    function send() {
      const input = document.getElementById('msg');
      if (input.value) {
        socket.emit('message', input.value);
        input.value = '';
      }
    }
    
    document.getElementById('msg').addEventListener('keydown', e => {
      if (e.key === 'Enter') send();
    });
  </script>
</body>
</html>
```

```bash
node server.js
# Open http://localhost:3000 in two browser tabs
# Type messages — they appear in both tabs in real time
```

---

### Exercise 2 — Rooms + Typing Indicators

```javascript
// rooms-server.js
const { Server } = require('socket.io');
const http = require('http');

const httpServer = http.createServer();
const io = new Server(httpServer, { cors: { origin: '*' } });

io.on('connection', (socket) => {
  const userId = socket.handshake.auth.userId;

  socket.on('room:join', ({ roomId }) => {
    socket.join(roomId);
    socket.to(roomId).emit('user:joined', { userId, roomId });
    
    // Send room member list to joiner
    const members = [...(io.sockets.adapter.rooms.get(roomId) || [])];
    socket.emit('room:members', { roomId, count: members.length });
    
    console.log(`User ${userId} joined ${roomId} (${members.length} members)`);
  });

  socket.on('room:leave', ({ roomId }) => {
    socket.leave(roomId);
    socket.to(roomId).emit('user:left', { userId });
  });

  socket.on('message:send', ({ roomId, text }) => {
    const message = { id: Date.now().toString(), userId, text, ts: new Date().toISOString() };
    io.to(roomId).emit('message:new', message); // includes sender
  });

  socket.on('typing:start', ({ roomId }) => {
    socket.to(roomId).emit('typing:update', { userId, typing: true });
  });

  socket.on('typing:stop', ({ roomId }) => {
    socket.to(roomId).emit('typing:update', { userId, typing: false });
  });

  socket.on('disconnect', () => {
    console.log(`User ${userId} disconnected`);
  });
});

httpServer.listen(4000, () => console.log('Rooms server on :4000'));
```

```javascript
// rooms-client.js (Node.js test client)
const { io } = require('socket.io-client');

async function createClient(userId) {
  return new Promise((resolve) => {
    const socket = io('http://localhost:4000', { auth: { userId } });
    socket.on('connect', () => resolve(socket));
  });
}

async function main() {
  const alice = await createClient('alice');
  const bob = await createClient('bob');

  alice.on('message:new', msg => console.log(`[Alice receives] ${msg.userId}: ${msg.text}`));
  bob.on('message:new', msg => console.log(`[Bob receives]   ${msg.userId}: ${msg.text}`));
  bob.on('typing:update', ({ userId, typing }) => console.log(`[Bob sees] ${userId} typing: ${typing}`));

  // Both join the same room
  alice.emit('room:join', { roomId: 'general' });
  bob.emit('room:join', { roomId: 'general' });

  await new Promise(r => setTimeout(r, 100));

  // Alice types then sends
  alice.emit('typing:start', { roomId: 'general' });
  await new Promise(r => setTimeout(r, 500));
  alice.emit('typing:stop', { roomId: 'general' });
  alice.emit('message:send', { roomId: 'general', text: 'Hey Bob!' });

  await new Promise(r => setTimeout(r, 200));
  bob.emit('message:send', { roomId: 'general', text: 'Hey Alice!' });

  await new Promise(r => setTimeout(r, 200));
  alice.close();
  bob.close();
}

main();
```

---

### Exercise 3 — Acknowledgment Pattern (Reliable Send)

```javascript
// ack-server.js
io.on('connection', (socket) => {
  socket.on('message:send', async ({ roomId, text }, callback) => {
    try {
      // Simulate saving to DB
      await new Promise(r => setTimeout(r, 50));
      const message = { id: Date.now().toString(), text, saved: true };
      
      io.to(roomId).emit('message:new', message);
      callback({ status: 'ok', messageId: message.id }); // ← ACK back to sender
      
    } catch (err) {
      callback({ status: 'error', message: err.message }); // ← error ACK
    }
  });
});

// Client: use acknowledgment to show "delivered" checkmark
socket.timeout(5000).emit('message:send', { roomId: 'general', text: 'Hello' }, (err, res) => {
  if (err) {
    showStatus('⚠️ Failed to send (timeout)');
  } else if (res.status === 'ok') {
    showStatus('✓ Delivered');
  } else {
    showStatus(`⚠️ Error: ${res.message}`);
  }
});
```

---

## 14. PROS & CONS

| Pros | Cons |
|---|---|
| True real-time, sub-10ms latency | Stateful — harder to scale than HTTP |
| Bidirectional — server pushes autonomously | Requires sticky sessions at load balancer |
| Low overhead — no HTTP headers per message | Long-lived connections consume server resources |
| Socket.IO handles reconnection automatically | Cross-server broadcasting needs Redis adapter |
| Rooms/namespaces make multi-tenant easy | Not all environments support WebSocket (some corporate firewalls) |
| Works through Nginx/ALB with correct config | Mobile background/foreground state management is complex |

---

## 15. INTERVIEW CHEAT SHEET

**Q: What is a WebSocket and how does it differ from HTTP?**  
A: WebSocket is a full-duplex communication protocol over a single persistent TCP connection. Unlike HTTP (request-response, client must initiate), WebSocket allows either side to send data at any time after the initial HTTP upgrade handshake. This enables real-time push from server to client with minimal overhead — no headers per message after the handshake.

**Q: Why can't you use WebSockets with a simple round-robin load balancer?**  
A: WebSocket connections are stateful — the TCP connection and Socket.IO room memberships live on a specific server instance. If a client reconnects and lands on a different server (via round-robin), it has no room memberships and its socket.id changes. You need sticky sessions (IP hash or cookie-based) so the same client always routes to the same server, or a Redis adapter so room events are shared across all servers.

**Q: How does Socket.IO scale across multiple servers?**  
A: Using the Redis adapter (`@socket.io/redis-adapter`). When you call `io.to(roomId).emit()`, the adapter publishes the event to a Redis Pub/Sub channel. All server instances subscribe to that channel. Each server forwards the event to any sockets in `roomId` that are connected to it. This makes cross-server broadcasting transparent.

**Q: What is the difference between `socket.to(room)` and `io.to(room)`?**  
A: `io.to(room)` broadcasts to everyone in the room, including the sender's socket. `socket.to(room)` excludes the sender. Use `socket.to(room)` for "broadcast to others" (e.g., typing indicators) and `io.to(room)` when the sender should also receive the event (e.g., confirming their own message was saved and should appear in their chat window).

**Q: How would you handle a user going offline and back online?**  
A: On connect: store `userId → socketId` in Redis with a TTL. On disconnect: don't immediately mark offline — set a 5–30 second grace period with `setTimeout`. If the socket reconnects within the grace period, update the Redis entry and don't broadcast offline status. If the timer fires and no reconnect: remove from Redis presence set and broadcast `user:offline`. This handles mobile network switches gracefully.

---

## 16. REFERENCES

### Official Documentation
- [Socket.IO Documentation](https://socket.io/docs/v4/) — comprehensive, with migration guides
- [Socket.IO Redis Adapter](https://socket.io/docs/v4/redis-adapter/)
- [WebSocket RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455) — the actual protocol spec
- [MDN WebSockets API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)

### Books
- 📘 **Designing Data-Intensive Applications** — Kleppmann — Chapter 11: Stream Processing (broader context for event-driven systems)
- 📗 **High Performance Browser Networking** — Ilya Grigorik — Chapter 17: WebSocket (free online at hpbn.co)
- 📙 **System Design Interview Vol. 2** — Alex Xu — Chapter 12: Chat System Design

### Real Projects
| Project | Purpose |
|---|---|
| [socket.io](https://github.com/socketio/socket.io) | The Socket.IO server library |
| [@socket.io/redis-adapter](https://github.com/socketio/socket.io-redis-adapter) | Multi-server Redis adapter |
| [ws](https://github.com/websockets/ws) | Raw WebSocket library (lower level than Socket.IO) |
| [uWebSockets.js](https://github.com/uNetworking/uWebSockets.js) | Extremely fast WebSocket server (10× faster than ws) — used by Discord |

---

*← [SD-10: RabbitMQ As Service Bus](sd-10-rabbitmq.md) | [SD-12: Mapping System Design with AWS & Docker](sd-12-mapping-system-design.md) →*
