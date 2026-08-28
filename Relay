// ============================================================
//  TikTok Live Relay (TikFinity) - Node.js
// ------------------------------------------------------------
// Verbindet sich automatisch mit TikFinity und liefert
// Geschenke, Likes, Follower, Kommentare & Co. an Roblox.
//
// EINRICHTUNG (einmalig):
//   1. Diese Datei + package.json auf einem kostenlosen
//      Hosting-Dienst deployen (z.B. render.com).
//   2. Die erhaltene URL (z.B. https://mein-relay.onrender.com)
//      in Roblox bei ReplicatedStorage -> TikTokConfig
//      -> Config.Relay.Url eintragen.
//
// Der Spieler gibt danach NUR seinen TikTok-Namen ein und
// klickt auf "Verbinden" - fertig.
// ============================================================

const express = require('express');
const WebSocket = require('ws');

const app = express();
const PORT = process.env.PORT || 3000;

// Event-Puffer pro TikTok-Benutzername
const buffers = new Map(); // username -> [{ id, type, ... }]
const subscribed = new Set();

// ============ TikFinity WebSocket-Verbindung ============
const TIKFINITY_WS = process.env.TIKFINITY_WS || 'wss://api.tikfinity.com/ws';
const ws = new WebSocket(TIKFINITY_WS);

ws.on('open', () => {
  console.log('[Relay] Mit TikFinity verbunden');
});

ws.on('message', (data) => {
  try {
    handleTikFinityMessage(JSON.parse(data.toString()));
  } catch (e) {
    console.error('[Relay] Fehler beim Parsen:', e.message);
  }
});

ws.on('close', () => {
  console.log('[Relay] TikFinity-Verbindung geschlossen - Neustart...');
  setTimeout(() => process.exit(0), 3000); // Host startet den Prozess neu
});

ws.on('error', (err) => {
  console.error('[Relay] WebSocket-Fehler:', err.message);
});

// Stream abonnieren, sobald Roblox zum ersten Mal danach fragt
function subscribeToStream(username) {
  if (subscribed.has(username)) return;
  subscribed.add(username);
  if (ws.readyState === WebSocket.OPEN) {
    ws.send(JSON.stringify({ type: 'connect', username: username }));
    console.log('[Relay] Abonniere Stream:', username);
  }
}

// TikFinity-Nachricht -> Event im Roblox-Format
function handleTikFinityMessage(msg) {
  if (!msg || typeof msg !== 'object') return;

  // Der Streamer-Name kann je nach TikFinity-Version anders heißen
  const streamer = (msg.username || msg.streamer || msg.roomId || '').toLowerCase();
  if (!streamer) return;

  if (!buffers.has(streamer)) buffers.set(streamer, []);
  const buffer = buffers.get(streamer);

  const event = {
    id: Date.now(),
    type: msg.type || 'unknown',
    user: msg.user || msg.nickname || 'TikTokUser',
  };

  switch (event.type) {
    case 'gift':
      event.gift = msg.giftName || msg.gift || 'Geschenk';
      event.coins = msg.coins || msg.diamondCount || 0;
      event.count = msg.count || 1;
      break;
    case 'like':
      event.count = msg.count || msg.likeCount || 1;
      break;
    case 'comment':
      event.comment = msg.comment || msg.message || '';
      break;
    case 'follow':
    case 'share':
    case 'join':
      break;
    default:
      return; // unbekannte Events ignorieren
  }

  buffer.push(event);
  if (buffer.length > 1000) buffer.shift();
  console.log('[Relay] Event:', JSON.stringify(event));
}

// ============ Roblox-Abfrage (Polling) ============
app.get('/events', (req, res) => {
  const user = (req.query.user || '').toLowerCase();
  const since = parseInt(req.query.since) || 0;

  if (user) subscribeToStream(user);

  const buffer = buffers.get(user) || [];
  const events = buffer.filter((e) => e.id > since);

  res.json({ ok: true, connected: true, events: events });
});

app.get('/', (req, res) => {
  res.send('TikTok Live Relay (TikFinity) laeuft.');
});

app.listen(PORT, () => {
  console.log('[Relay] Laeuft auf Port ' + PORT);
});
