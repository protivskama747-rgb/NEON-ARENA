const WebSocket = require('ws');
const port = process.env.PORT || 8080;
const wss = new WebSocket.Server({ port });

const players = {};

wss.on('connection', (ws) => {
  const id = Math.random().toString(36).substring(2, 9);
  players[id] = { id };

  // Отправляем вошедшему игроку его ID и список всех, кто уже в комнате
  ws.send(JSON.stringify({ type: 'init', id, players }));

  // Сообщаем друзьям, что зашёл новый игрок
  broadcast({ type: 'join', id }, ws);

  // Пересылаем движения и действия игрока всем остальным
  ws.on('message', (message) => {
    try {
      const data = JSON.parse(message);
      data.id = id;
      players[id] = { ...players[id], ...data };
      broadcast(data, ws);
    } catch (e) {}
  });

  // Удаляем игрока, если он закрыл вкладку
  ws.on('close', () => {
    delete players[id];
    broadcast({ type: 'leave', id });
  });
});

function broadcast(data, sender) {
  const msg = JSON.stringify(data);
  wss.clients.forEach((client) => {
    if (client !== sender && client.readyState === WebSocket.OPEN) {
      client.send(msg);
    }
  });
}

console.log('Сервер запущен на порту ' + port);
