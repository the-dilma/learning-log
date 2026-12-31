# WebSocket reconnection & Socket.IO — 2026-12-31

Follow-up from [WebSockets vs HTTP](2026-12-25-websockets-vs-http.md): answering both open questions.

## Plain WebSockets don't reconnect on their own
If WiFi drops or the server restarts, the connection closes and stays closed. I have to handle it myself.

## Reconnecting with exponential backoff
Don't retry instantly in a loop (that hammers the server). Wait longer after each failure: 1 s, 2 s, 4 s, 8 s… up to a limit.

    let retries = 0;

    function connect() {
      const ws = new WebSocket("ws://localhost:8080");

      ws.onopen = () => {
        console.log("Connected");
        retries = 0;                         // reset after a successful connection
      };

      ws.onmessage = (e) => console.log("Message:", e.data);

      ws.onclose = () => {
        const delay = Math.min(1000 * 2 ** retries, 30000);   // max 30 s
        console.log(`Disconnected — retrying in ${delay / 1000}s`);
        retries++;
        setTimeout(connect, delay);
      };
    }

    connect();

For something like the LoRa gateway this matters: messages that arrive while disconnected should be **queued** and sent after reconnecting, not lost.

## Socket.IO: what it adds on top
Socket.IO is a library built *around* WebSockets that handles the annoying parts:

| Feature | Plain WebSocket | Socket.IO |
|---|---|---|
| Auto-reconnect | write it yourself | built in |
| Fallback if WebSockets are blocked | none | falls back to HTTP long-polling |
| Named events | just raw messages | `socket.emit("alert", data)` / `socket.on("alert", ...)` |
| Rooms / broadcasting to groups | write it yourself | built in |
| Acknowledgements (callback when received) | write it yourself | built in |

    // client
    const socket = io("http://localhost:3000");
    socket.emit("alert", { msg: "help" }, (ack) => console.log("Server got it:", ack));

## Important catch
Socket.IO uses its **own protocol** on top of WebSockets → a Socket.IO client can't talk to a plain WebSocket server, and the other way round. Both sides must use Socket.IO.

## When to pick which
- **Plain WebSocket** — lightweight, IoT devices, any language/client, full control
- **Socket.IO** — web apps with chat, live notifications or collaborative features (like a task board app!)

## Still need to understand
- [ ] How to scale Socket.IO across multiple servers (Redis adapter?)
