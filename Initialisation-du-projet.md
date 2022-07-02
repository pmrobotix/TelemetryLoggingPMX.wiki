Cette page présente à titre informatif comment le projet a été initiallement créé.
Il n'est pas nécessaire de reproduire ces commandes pour cloner le projet sur votre système.

# Dossier du projet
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
# Ctrl+C
```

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
```
mkdir backend
cd backend
npm init # Project name backend, version 1.0.0, description "Backend of the PMX telemetry project", entry point "server.js", test "test_server.js"
npm install ws
# Créer le server.js
# Ajouter le .gitignore
```