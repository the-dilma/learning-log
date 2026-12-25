# WebSockets vs HTTP — 2026-12-25

Revisiting this because my LoRa project gateway used a WebSocket to send messages from the Raspberry Pi to the server.

## HTTP: request → response
- The client asks, the server answers, the connection is done
- The server **can't send anything unless the client asks first**
- For live updates, the client has to keep asking ("polling"): "any new messages?" every few seconds → wasteful and slow

## WebSocket: an open two-way line
- Starts as a normal HTTP request, then **upgrades** to a WebSocket connection
- The connection stays open
- **Both sides can send messages at any time** — the server can push data the moment it has it

## Side by side
| | HTTP | WebSocket |
|---|---|---|
| Connection | opens and closes per request | stays open |
| Who can start a message | client only | client and server |
| Overhead per message | headers every time | very small after the handshake |
| Good for | loading pages, REST APIs, forms | chat, live dashboards, notifications, multiplayer games |
| URL scheme | `http://` / `https://` | `ws://` / `wss://` |

## Why it fit the LoRa gateway
Emergency messages arrive at random times. With a WebSocket the gateway pushes each message to the server immediately, instead of waiting for the server to ask. Lower latency matters when it's an emergency.

## Tiny example

Server (Node.js, `ws` library):

    const { WebSocketServer } = require("ws");
    const wss = new WebSocketServer({ port: 8080 });

    wss.on("connection", (socket) => {
      socket.on("message", (msg) => {
        console.log("Received:", msg.toString());
        socket.send("ACK");          // server replies without being asked again
      });
    });

Client (browser):

    const ws = new WebSocket("ws://localhost:8080");
    ws.onopen = () => ws.send("help,LAT:6.9,LON:79.8");
    ws.onmessage = (event) => console.log("Server says:", event.data);

## When NOT to use WebSockets
- Simple CRUD apps where normal REST requests are enough
- When the server rarely needs to push anything — the open connection is wasted

## Still need to understand
- [ ] How to reconnect automatically when the connection drops
- [ ] Socket.IO vs plain WebSockets — what extra does Socket.IO give?
