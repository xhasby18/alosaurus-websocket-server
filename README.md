# ALOSAURUS — Realtime WebSocket Server
WebSocket Server (Node.js + Express + `ws`) di port `3000` untuk sinkronisasi realtime antar Client-Tier Java Swing dan Application-Tier PHP.

## Menjalankan
```powershell
npm install
node server.js
```
Endpoint:
- WebSocket: `ws://localhost:3000`
- HTTP Notify (dipanggil PHP): `POST http://localhost:3000/notify`
- Health Check: `GET http://localhost:3000/health`
