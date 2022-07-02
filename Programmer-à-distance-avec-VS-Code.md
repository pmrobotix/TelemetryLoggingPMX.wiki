# Installer VS Code

Pour faciliter la programmation du projet, nous vous proposons d'utiliser la fonctionnalité à distance de VS Code. Il suffit de télécharger VS Code sur votre machine en allant sur leur [site](https://code.visualstudio.com/) et vous pourrez éditer le code sur le Raspberry Pi depuis votre machine.

# Installer l'extension

Une fois VS Code installé, sur la gauche de l'écran se trouve l'onglet des extensions, il a la forme de 4 carrés dont un est détaché des autres.
Dans le champs de texte en haut, tapez `remote` pour filtrer l'extension qui nous intéresse. Elle se nomme `Remote - SSH`, sélectionnez la et cliquez sur le bouton `install`.

![image](https://user-images.githubusercontent.com/4648588/176995326-bf6dc6d6-925c-4d82-ba48-fe916a1c047b.png)

# Connexion en SSH

Un nouvel onglet du nom de `Remote Explorer` doit être apparu sur la gauche. Cliquez sur le `+` à droite de `SSH TARGETS` pour ajouter le Raspberry Pi. Un invite de commande s'ouvre au centre de la fenêtre et vous demande d'entrer la commande pour se connecter, inscrivez alors:
```
ssh pi@[adresse IP]
```
En remplacer l'adresse IP par celle du Raspberry Pi sur votre réseau bien sûr. "pi" est le nom d'utilisateur par défaut sur le Raspberry, vous pouvez le changer si vous avez créé un autre utilisateur.

VS Code va demander d’accepter l'emprunte de la connexion, d'entrer le mot de passe ainsi que de choisir le système d'exploitation.
Une fois fait VS Code installe un serveur VS Code dans le dossier `~/.vscode-server`.

![image](https://user-images.githubusercontent.com/4648588/176995470-f73e78f6-7e5b-4062-a065-ab81679976e3.png)

# Ouvrir le projet

Une fois connecté une nouvelle fenêtre a dû s'ouvrir et il vous faut encore choisir le dossier du projet. Cliquez sur `Open Folder` et naviguez jusqu'au dossier `/opt/pmx`.

![image](https://user-images.githubusercontent.com/4648588/176995818-b107698b-634e-4c62-9f3c-75b90ccab6a4.png)

Vous êtes maintenant prêt à programmer à distance. Vous pouvez à tout moment quitter la fenêtre et y revenir en sélectionnant votre `Target` via le `Remote Explorer`.