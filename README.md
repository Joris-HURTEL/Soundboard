# Soundboard

A soundboard for Windows. Play sounds into your microphone with a key, a mouse button or a
combination of keys, everywhere, games included, while you keep talking.

![The main window of Soundboard: pages of sounds, each with its picture and its key](images/board-en.png)

*Le texte en français se trouve [plus bas](#français).*

This repository only holds the published versions of the app (the `.exe` file).

## Download

**[Download the latest version](https://github.com/Joris-HURTEL/Soundboard/releases/latest/download/Soundboard.exe)**

Earlier versions, and what is new in each one, are on the
[Releases](https://github.com/Joris-HURTEL/Soundboard/releases) page.

## Installation

There is nothing to install: put `Soundboard.exe` wherever you like (in `Documents`, for example) and
run it.

The first time, Windows may show "Windows protected your PC", because the app is not signed. Click
**More info**, then **Run anyway**.

Requirements: Windows 10 or 11, 64-bit.

## Antivirus check

Version 1.1.2 was checked on [VirusTotal](https://www.virustotal.com/gui/file/e3ea57eaa3561623fe97c95146f624d5b74fc7bcbbf42eb724e2b0c6746508b8) on 29 December 2026: none of the 70 antivirus engines that gave a result found
anything.

<a href="https://www.virustotal.com/gui/file/e3ea57eaa3561623fe97c95146f624d5b74fc7bcbbf42eb724e2b0c6746508b8"><img src="images/virustotal-1.1.2.png" width="600" alt="VirusTotal report of version 1.1.2: 0 detections out of 70"></a>

## How to use it

1. Run the app and choose your real microphone at the top of the window.
2. Click **Install** to add the virtual microphone. Windows asks for permission, and sound may cut for a
   few seconds.
3. In Discord or in your game, choose **Soundboard (…)** as the input device. The **Use in Discord…**
   button shows the settings to change, with pictures.
4. Press **F8**, **F9** or **F10** to play the three sounds that come with the app, then add your own.

### Play sounds

- **Shortcuts**: each sound has its own key, mouse button or combination of up to 3 keys. They work
  everywhere, even while you hold other keys, and the game still receives them.
- **One sound at a time**: a new sound replaces the one that is playing, and the same key starts it again.
- **Talk over**: keep talking while a sound plays, or turn this off to mute your microphone meanwhile.
- **Hear the soundboards in my headphones**: hear what the others hear, or not.
- **Band on the screen**: at the top left, over the games, it shows the sound started or stopped and the
  page chosen. It cannot be seen over a game in exclusive fullscreen.

### Add and adjust your sounds

- **Import** audio or video files with **Add a sound**, or drop them on the window: MP3, WAV, OGG, FLAC,
  M4A, AAC, WMA, MP4, MOV, MKV, AVI, WEBM and WMV.
- **Crop** a sound to keep only the right part. A sound can last 1 minute at most.
- **Equalize** brings all your sounds to a similar level. The volume of each sound then goes from 0 to 1000%.
- **Name, picture, left or right side, mono**: point at a card to see its buttons, and click its name to
  change it.

![The window that crops a sound](images/crop-en.png)

![The settings menu of a card: equalize, picture, key, delete](images/menu-en.png)

### Get organized

- **Pages**: sort your sounds into up to 10 pages. The same key can be used on each page, because only the
  sounds of the page shown answer.
- **Drag and drop** the cards to move them, including onto another page.
- **Backup and sharing**: export all your sounds, or a single page, to one `.soundboard` file. Keep it as a
  backup, open it on another PC or send it to a friend. It holds the sounds, pictures, keys and settings.

### Options

- **Shortcuts active on every page**: stop the sound, previous page, next page. You choose the keys.
- **Show my shortcuts on the screen** (on by default): the band described above.
- **Keep running when I close the window** (on by default): the icon next to the clock reopens the window
  or quits.
- **Start with Windows**: the app waits next to the clock, the window stays closed.
- **Check for updates at startup** (on by default), and the **Check now** button.
- **VB-CABLE virtual microphone**: uninstalls it.

The buttons at the top of the window change the language (**EN / FR**) and the theme (light or dark, the
one of Windows by default).

## Virtual microphone

Windows does not let an app play sounds into a real microphone. Soundboard mixes your microphone and your
sounds into **VB-CABLE**, a virtual microphone by VB-Audio (<https://vb-cable.com>). It is donationware: all
participations are welcome.

The app installs it for you and names it "Soundboard", followed by the name of your real microphone. This
microphone only works while the app is running.

In Discord, turn off **noise suppression** and **echo cancellation**: otherwise it erases the sounds.

## Updates

At startup, the app checks whether a new version is published here. If so, a band appears at the top of the
window. Click **Update and restart**: the app downloads the new version, checks that it is intact, replaces
the file in the same place and restarts. The previous version is kept as a single backup in
`%APPDATA%\Soundboard\update`. Your sounds and settings are kept.

## Your sounds and settings

They are saved in `%APPDATA%\Soundboard`.

To uninstall: in **Options**, turn off "Start with Windows" and uninstall VB-CABLE, quit the app, then delete
the `.exe` file and the `%APPDATA%\Soundboard` folder.

## License

Copyright (c) 2026 Joris Hurtel. Distributed under the [PolyForm Strict 1.0.0](LICENSE) license: free for
non-commercial use, without redistribution or modification.

## Français

<details>
<summary>Lire en français</summary>

Soundboard pour Windows. Jouez des sons dans votre micro avec une touche, un bouton de souris ou une
combinaison de touches, partout, jeux compris, tout en continuant à parler.

![La fenêtre principale de Soundboard : des pages de sons, chacun avec son image et sa touche](images/board-fr.png)

Ce dépôt contient uniquement les versions publiées de l'application (fichier `.exe`).

### Télécharger

**[Télécharger la dernière version](https://github.com/Joris-HURTEL/Soundboard/releases/latest/download/Soundboard.exe)**

Les versions précédentes et les nouveautés de chaque version sont sur la page
[Releases](https://github.com/Joris-HURTEL/Soundboard/releases).

### Installation

Il n'y a rien à installer : placez `Soundboard.exe` où vous voulez (par exemple dans `Documents`) et
lancez-le.

Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur », car
l'application n'est pas signée. Cliquez sur **Informations complémentaires**, puis sur
**Exécuter quand même**.

Configuration : Windows 10 ou 11, 64 bits.

### Vérification antivirus

La version 1.1.2 a été vérifiée sur [VirusTotal](https://www.virustotal.com/gui/file/e3ea57eaa3561623fe97c95146f624d5b74fc7bcbbf42eb724e2b0c6746508b8) le 29 décembre 2026 : aucun des 70 antivirus qui ont donné un résultat n'a
trouvé quoi que ce soit.

<a href="https://www.virustotal.com/gui/file/e3ea57eaa3561623fe97c95146f624d5b74fc7bcbbf42eb724e2b0c6746508b8"><img src="images/virustotal-1.1.2.png" width="600" alt="Rapport VirusTotal de la version 1.1.2 : 0 détection sur 70"></a>

### Utilisation

1. Lancez l'application et choisissez votre vrai micro en haut de la fenêtre.
2. Cliquez sur **Installer** pour ajouter le micro virtuel. Windows demande l'autorisation, et le son peut
   couper quelques secondes.
3. Dans Discord ou dans votre jeu, choisissez **Soundboard (…)** comme périphérique d'entrée. Le bouton
   **Utiliser dans Discord…** montre les réglages à faire, en images.
4. Appuyez sur **F8**, **F9** ou **F10** pour jouer les trois sons fournis, puis ajoutez les vôtres.

#### Jouer des sons

- **Raccourcis** : chaque son a sa touche, son bouton de souris ou sa combinaison de 3 touches maximum. Ils
  marchent partout, même en maintenant d'autres touches, et le jeu les reçoit toujours.
- **Un seul son à la fois** : un nouveau son remplace celui en cours, et la même touche le relance du début.
- **Parler par-dessus** : continuez à parler pendant un son, ou désactivez ce réglage pour couper votre micro
  le temps du son.
- **Entendre les soundboards dans mon casque** : écoutez ou non ce que les autres entendent.
- **Bandelette à l'écran** : en haut à gauche, par-dessus les jeux, elle indique le son lancé ou coupé et la
  page choisie. Elle ne se voit pas sur un jeu en plein écran exclusif.

#### Ajouter et régler vos sons

- **Importez** des fichiers audio ou vidéo avec **Ajouter un son**, ou déposez-les sur la fenêtre : MP3, WAV,
  OGG, FLAC, M4A, AAC, WMA, MP4, MOV, MKV, AVI, WEBM et WMV.
- **Recadrez** un son pour ne garder que le bon passage. Un son dure 1 minute au maximum.
- **Égaliser** met tous vos sons à un niveau proche. Le volume de chaque son se règle ensuite de 0 à 1000 %.
- **Nom, image, côté gauche ou droit, mono** : passez la souris sur une carte pour voir ses boutons, et
  cliquez sur son nom pour le changer.

![La fenêtre qui recadre un son](images/crop-fr.png)

![Le menu de réglages d'une carte : égaliser, image, touche, supprimer](images/menu-fr.png)

#### S'organiser

- **Pages** : rangez vos sons sur 10 pages maximum. Une même touche peut servir sur chaque page, car seuls les
  sons de la page affichée répondent.
- **Glissez-déposez** les cartes pour les déplacer, y compris vers une autre page.
- **Sauvegarde et partage** : exportez tous vos sons, ou une seule page, dans un fichier `.soundboard`.
  Gardez-le en sauvegarde, ouvrez-le sur un autre PC ou envoyez-le à un ami. Il contient les sons, les images,
  les touches et les réglages.

#### Menu Options

- **Raccourcis actifs sur toutes les pages** : couper le son, page précédente, page suivante. Vous choisissez
  les touches.
- **Afficher mes raccourcis à l'écran** (activé par défaut) : la bandelette décrite plus haut.
- **Rester en arrière-plan quand je ferme la fenêtre** (activé par défaut) : l'icône près de l'horloge rouvre
  la fenêtre ou quitte.
- **Lancer au démarrage de Windows** : l'application reste près de l'horloge, la fenêtre reste fermée.
- **Rechercher les mises à jour au démarrage** (activé par défaut), et le bouton **Vérifier maintenant**.
- **Micro virtuel VB-CABLE** : le désinstalle.

Les boutons en haut de la fenêtre changent la langue (**EN / FR**, anglais par défaut) et le thème (clair ou
sombre, celui de Windows par défaut).

### Micro virtuel

Windows ne permet pas à une application de jouer des sons dans un vrai micro. Soundboard mélange votre micro
et vos sons dans **VB-CABLE**, un micro virtuel de VB-Audio (<https://vb-cable.com>). C'est un
« donationware » : toutes les participations sont les bienvenues.

L'application l'installe pour vous et le nomme « Soundboard », suivi du nom de votre vrai micro. Ce micro ne
marche que lorsque l'application est lancée.

Dans Discord, désactivez la **suppression du bruit** et l'**annulation d'écho** : sinon, il efface les sons.

### Mises à jour

Au démarrage, l'application regarde si une nouvelle version est publiée ici. Si c'est le cas, un bandeau
apparaît en haut de la fenêtre. Cliquez sur **Mettre à jour et redémarrer** : l'application télécharge la
nouvelle version, vérifie qu'elle est intacte, remplace le fichier au même endroit et redémarre. La version
précédente est gardée en une seule copie de secours dans `%APPDATA%\Soundboard\update`. Vos sons et vos
réglages sont conservés.

### Vos sons et vos réglages

Ils sont enregistrés dans `%APPDATA%\Soundboard`.

Pour désinstaller : dans **Options**, décochez « Lancer au démarrage de Windows » et désinstallez VB-CABLE,
quittez l'application, puis supprimez le fichier `.exe` et le dossier `%APPDATA%\Soundboard`.

### Licence

Copyright (c) 2026 Joris Hurtel. Distribué sous la licence
[PolyForm Strict 1.0.0](LICENSE) : utilisation libre à des fins non commerciales, sans
redistribution ni modification.

</details>
