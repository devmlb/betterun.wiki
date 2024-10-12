### Installation

#### Google Chrome sur Windows

1. Téléchargez sur votre ordinateur [la dernière version des fichiers `itsbetter.crx` et `Outil_Chrome_ItsBetter.exe`](https://github.com/devmlb/itsbetter/releases/latest)
2. Ouvrez le gestionnaire d'extensions de Chrome en entrant `chrome://extensions/` dans la barre d'adresse et activez le mode développeur en cliquant sur le bouton en haut à droite
3. Glissez le fichier `itsbetter.crx` sur la page depuis votre gestionnaire de fichier
4. Lancez `Outil_Chrome_ItsBetter.exe`, autorisez l'application à s'exécuter dans le popup d'UAC et cliquez sur `Autoriser ItsBetter`

> Note : en raison de la politique de sécurité de Google, Chrome [bloque l'installation d'extension en dehors du Chrome Web Store](https://blog.chromium.org/2013/11/protecting-windows-users-from-malicious.html) ; l'outil `Outil_Chrome_ItsBetter.exe` ajoute donc automatiquement au registre Windows les clés nécessaires pour autoriser uniquement l'extension ItsBetter

5. Redémarrez Chrome en entrant `chrome://restart` dans la barre d'adresse (tous vos onglets seront réouverts)
6. Félicitations, l'extension est installée !

#### Mozilla Firefox

1. Téléchargez sur votre ordinateur [la dernière version du fichier `itsbetter.xpi`](https://github.com/devmlb/itsbetter/releases/latest) depuis Firefox
2. Félicitations, l'extension est installée !

#### Opera

1. Téléchargez sur votre ordinateur [la dernière version du fichier `itsbetter.crx`](https://github.com/devmlb/itsbetter/releases/latest)
2. Ouvrez le gestionnaire d'extensions d'Opera en entrant `opera://extensions/` dans la barre d'adresse
3. Glissez le fichier `itsbetter.crx` sur la page depuis votre gestionnaire de fichier
4. Un message apparait sur le gestionnaire ; cliquez sur le bouton `Installer`
5. Félicitations, l'extension est installée !

### Mise à jour

#### Google Chrome sur Windows

1. Téléchargez sur votre ordinateur [la dernière version du fichier `itsbetter.crx`](https://github.com/devmlb/itsbetter/releases/latest)
2. Ouvrez le gestionnaire d'extensions de Chrome en entrant `chrome://extensions/` dans la barre d'adresse
3. Glissez le fichier `itsbetter.crx` sur la page depuis votre gestionnaire de fichier
4. Félicitations, l'extension a été mise à jour !

#### Mozilla Firefox

1. Téléchargez sur votre ordinateur [la dernière version du fichier `itsbetter.xpi`](https://github.com/devmlb/itsbetter/releases/latest) depuis Firefox
2. Félicitations, l'extension a été mise à jour !

#### Opera

1. Téléchargez sur votre ordinateur [la dernière version du fichier `itsbetter.crx`](https://github.com/devmlb/itsbetter/releases/latest)
2. Ouvrez le gestionnaire d'extensions d'Opera en entrant `opera://extensions/` dans la barre d'adresse
3. Glissez le fichier `itsbetter.crx` sur la page depuis votre gestionnaire de fichier
4. Félicitations, l'extension a été mise à jour !

### Désinstallation

#### Google Chrome sur Windows

1. Si ce n'est pas déjà fait, téléchargez sur votre ordinateur [le fichier `Outil_Chrome_ItsBetter.exe`](https://github.com/devmlb/itsbetter/releases/latest)
2. Lancez `Outil_Chrome_ItsBetter.exe`, autorisez l'application à s'exécuter dans le popup d'UAC et cliquez sur `Supprimer l'autorisation`
3. Ouvrez le gestionnaire d'extensions de Chrome en entrant `chrome://extensions/` dans la barre d'adresse
3. Cliquez sur le bouton `Supprimer` correspondant à l'extension ItsBetter
4. L'extension a correctement été désinstallée !

#### Mozilla Firefox

1. Ouvrez le gestionnaire d'extensions de Firefox en entrant `about:addons` dans la barre d'adresse
2. Cliquez sur les trois points à côté d'ItsBetter et appuyez sur `Supprimer`
3. L'extension a correctement été désinstallée !

#### Opera

1. Ouvrez le gestionnaire d'extensions d'Opera en entrant `opera://extensions/` dans la barre d'adresse
2. Cliquez sur le bouton `Enlever` correspondant à l'extension ItsBetter
3. L'extension a correctement été désinstallée !

### Erreurs avec l'outil Chrome

#### Impossible de localiser le répertoire d'installation de Chrome

L'outil cherche l'id de l'extension dans le répertoire d'installation de Chrome. Un répertoire par défaut convenant pour la majorité des utilisateurs est défini dans le code de l'outil, mais il se peut que Chrome soit installé à un autre emplacement sur votre système. Vérifiez que le répertoire `%LOCALAPPDATA%\Local\Google\Chrome\User Data\Default\Extensions` existe. Si ce n'est pas le cas, l'outil n'est pas encore capable de demander le chemin vers votre installation de Chrome, mais cela est prévu dans de futures mises à jour.

#### Impossible de localiser le répertoire d'installation d'ItsBetter. Avez-vous bien installé l'extension ?

Les extensions Chrome sont présente dans un répertoire du système destiné à Chrome. Le code source de celles-ci est contenu dans un dossier dont le nom est l'id de l'extension. L'outil parcours ainsi ces dossiers pour obtenir l'id de l'extension automatiquement dans l'optique de l'autoriser grâce à une clé du registre.  
Si l'outil ne parvient pas à détecter où est installée l'extension, cela signifie forcément qu'elle n'est pas installée. Assurez-vous qu'elle est bien listée dans le gestionnaire d'extensions de Chrome à l'adresse `chrome://extensions/`, même si un message indiquant qu'elle ne peut pas être activée est affiché. Si ce n'est pas le cas, essayez de glisser de nouveau le fichier `itsbetter.crx`.

#### Impossible d'ajouter les clés au registre / Impossible de supprimer les clés du registre

Cette erreur signifie que l'outil ne peut pas accéder au registre de Windows pour ajouter ou supprimer les clés nécessaires pour autoriser ItsBetter. [Signalez-la](https://forms.gle/Poo2q21Fc2fXqF3z9) pour qu'elle soit corrigée. En attendant, vous pouvez [cloner les sources](#derni%C3%A8re-solution--cloner-les-sources).

#### Erreur inconnue

Une erreur non prévue dans le code de l'outil est survenue. [Signalez-la](https://forms.gle/Poo2q21Fc2fXqF3z9) pour qu'elle soit corrigée. En attendant, vous pouvez [cloner les sources](#derni%C3%A8re-solution--cloner-les-sources).

#### Dernière solution : cloner les sources

Si l'aide fournie ou les mises à jour n'ont pu résoudre votre problème, vous pouvez directement [cloner les sources](https://github.com/devmlb/itsbetter#charger-la-derni%C3%A8re-version-de-lextension-%C3%A0-partir-des-sources).