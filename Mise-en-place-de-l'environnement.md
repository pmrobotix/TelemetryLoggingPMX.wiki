Cette page présente l'installation du système d'exploitation sur un raspberry pi et l'installation des dépendances du projet.

# Installer le système d'exploitation

Télécharger Raspberry Pi Imager
https://www.raspberrypi.com/software/

Prendre Raspberry Pi OS Lite (64-bit)

Dans les options avancés, activez le SSH et définissez un mot de passe.

## Mettre à jours l'OS
```
sudo apt update
sudo apt dist-upgrade
sudo apt install git
```

# Installer NVM
```
cd /opt
sudo git clone https://github.com/nvm-sh/nvm.git
cd nvm
sudo git checkout v0.39.1
```

## Installer NodeJS
```
sudo su
. ./nvm.sh
nvm install node
exit
```

## Tester NodeJS
```
. ./nvm.sh
node
# Ctrl+D
```


## Sourcer automatiquement le fichier nvm.sh
```
# Ajouter ces lignes à la fin du fichier ~/.bashrc et /root/.bashrc
# Note: Ceci ajoute un lag au login (evirons 1 seconde)
export NVM_DIR="/opt/nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```