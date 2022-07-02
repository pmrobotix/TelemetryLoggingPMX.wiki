Cette page présente à titre informatif comment le projet a été initiallement créé.
Il n'est pas nécessaire de reproduire ces commandes pour cloner le projet sur votre système.

# Dossier du projet
Le projet est placé dans le dossier `/opt/pmx`. Ce dossier étant souvent utilisé pour installer des applications hors des gestionaires de paquets. Il faut bien faire attention à donner les droites à l'utilisateur d'écrire et lire le dossier, ici en le rendant propriétaire.
```
cd /opt
sudo mkdir pmx
sudo chown pi:pi -R pmx
cd pmx
```

## Création du depôt git
```
git init
git remote add origin git@github.com:pmrobotix/TelemetryLoggingPMX.git
```

## Créer le frontend, application react
```
npx create-react-app frontend
cd frontend
```

### Démarrer le serveur en mode debug
```
npm start
```
Faites `Ctrl+C` pour arrêter le serveur.

#### Lancer les tests
```
npm run test
```

#### Pour avoir un build optimisé
```
npm build run
npm install -g serve
serve -s build --no-clipboard # Ne copie pas l'adresse dans le presse-papier
```

## Créer le backend, NodeJS pure
Après avoir exécuté les commandes si-dessous, il faut ajouter un fichier `.gitignore` aussi pour cette partie du projet.
```
cd ..
mkdir backend
cd backend
npm init # Project name backend, version 1.0.0, description "Backend of the PMX telemetry project", entry point "server.js", test "test_server.js"
npm install ws
# Créer le server.js
```

Code d'exemple de `server.js` qui ne fait que ouvrir un serveur de websockets
```
const WebSocket = require('ws');
const server = new WebSocket.Server({
  port: 8080
});

let sockets = [];
server.on('connection', function(socket) {
  sockets.push(socket);

  // When you receive a message, send that message to every socket.
  socket.on('message', function(msg) {
    sockets.forEach(s => s.send(msg));
  });

  // When a socket closes, or disconnects, remove it from the array.
  socket.on('close', function() {
    sockets = sockets.filter(s => s !== socket);
  });
});

```