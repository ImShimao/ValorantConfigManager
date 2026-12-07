<h1 align="center">Valorant Config Manager</h1>

<p align="center">
  Sauvegarde et transfère tes paramètres Valorant (vidéo, crosshair, sensibilité, keybinds…)<br>
  entre plusieurs comptes Riot sur le même PC.
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/ImShimao/ValorantConfigManager?color=ff4655&label=version" alt="Version">
  <img src="https://github.com/ImShimao/ValorantConfigManager/actions/workflows/tests.yml/badge.svg" alt="Tests">
  <img src="https://img.shields.io/badge/licence-tous%20droits%20r%C3%A9serv%C3%A9s-lightgrey" alt="Tous droits réservés">
  <img src="https://img.shields.io/github/downloads/ImShimao/ValorantConfigManager/total?color=ff4655" alt="Téléchargements">
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0f1923" alt="Windows">
</p>

<p align="center">
  <img src="docs/screenshot-gestion.png" alt="Écran principal — comptes et profils" width="840">
</p>

## ⬇️ Téléchargement

Rends-toi sur la [**page des releases**](../../releases/latest) et prends l'un des deux :

- **`ValorantConfigManager-Setup-x.y.z.exe`** — l'installeur (crée les raccourcis et associe les fichiers `.vcmprofile`).
- **`ValorantConfigManager.exe`** — la version portable, à lancer directement, sans installation.

## Comment ça marche

Valorant stocke les paramètres à deux endroits :

1. **Fichiers locaux** (paramètres vidéo, propres au PC) :
   `%LOCALAPPDATA%\VALORANT\Saved\Config\<identifiant-du-compte>\`
2. **Cloud Riot** (crosshair, sensibilité, keybinds…) : synchronisé par les serveurs Riot
   à chaque connexion. *C'est pour ça qu'une simple copie de fichiers ne suffit pas —
   le jeu réécrase tout avec le cloud au lancement.*

Le logiciel gère **les deux** : il copie les fichiers locaux ET lit/écrit les paramètres
cloud via l'API du client Riot (la même que le jeu utilise). Aucun mot de passe n'est
demandé ni stocké : il utilise la session déjà ouverte dans le client Riot.

## Utilisation (transfert complet)

1. **Ferme le jeu Valorant** (le client Riot peut rester ouvert — il le faut, même).
2. Ouvre le **client Riot** et connecte-toi au compte **source** (celui dont tu veux
   copier les paramètres). L'en-tête de l'appli affiche « Client Riot : Pseudo#TAG ».
3. Clique sur **💾 Sauvegarder en profil** sur ce compte → le profil affiche **☁**
   (= crosshair, sensi et keybinds inclus).
4. Dans le client Riot, **déconnecte-toi et connecte-toi au compte cible**.
5. Clique sur **▶ Appliquer sur un compte** sur le profil, choisis le compte cible.
6. Lance Valorant : tous les paramètres sont là.

L'appli vérifie que le compte connecté correspond au compte cible (grâce au PUUID),
crée une **sauvegarde automatique** avant chaque application (locaux + cloud), et le
bouton **↩ Restaurer une sauvegarde** permet de revenir en arrière.

Les comptes sont **nommés automatiquement** avec leur Riot ID dès qu'ils sont connectés
au client Riot pendant que l'appli tourne. Tu peux aussi les renommer à la main.

Profils et sauvegardes sont stockés dans `%LOCALAPPDATA%\ValorantConfigManager\`.

> 💡 Tout est aussi expliqué pas à pas dans l'onglet **Aide** de l'appli :

<p align="center">
  <img src="docs/screenshot-aide.png" alt="Onglet Aide — guide intégré" width="840">
</p>

## Fonctions

- ✅ **Transfert à la carte** : à la sauvegarde, tu choisis les catégories à mettre dans
  le profil (réglages vidéo, touches, sensibilité, crosshair, audio, minimap,
  interface & jeu). À l'application, **seules celles-ci remplacent** les réglages du
  compte cible — tout le reste du compte est conservé. Un profil « Touches » ne change
  donc que les touches.
- ⚡ **Transfert express** : applique un profil au compte connecté + lance le jeu, en un clic.
- 🔄 **Détection de changement de compte** : bannière (et notification) quand un autre
  compte se connecte au client Riot, avec transfert express direct.
- 📸 **Historique automatique** : instantané silencieux (fichiers + cloud) du compte
  connecté à chaque session, marqué « auto » dans les sauvegardes.
- ⇆ **Comparateur de profils** : différences côte à côte (sensi, ADS, crosshairs,
  touches, résolution, FPS…).
- 🔔 **Icône barre système** : fermer la fenêtre réduit l'appli à côté de l'horloge
  (double-clic pour rouvrir, clic droit → Quitter).
- 🪟 **Instance unique** : relancer le raccourci réaffiche la fenêtre déjà ouverte
  (même minimisée dans la barre système) au lieu d'ouvrir un second exemplaire.
- 📁 **Double-clic sur un `.vcmprofile`** : l'extension est associée automatiquement,
  le fichier s'importe tout seul.
- ⚙️ **Onglet Paramètres** : langue FR/EN, réglages de comportement (barre système,
  instantanés automatiques, alerte de changement de compte), accès au dossier de
  données, à propos.
- 🔄 **Mise à jour en un clic** : au lancement (et une fois par jour), l'appli signale
  les nouvelles versions publiées ici. Le bouton « Mettre à jour » télécharge, installe
  et relance l'appli tout seul — que ce soit la version installée ou la portable.
  Désactivable dans les Paramètres ; aucune donnée envoyée.

<p align="center">
  <img src="docs/screenshot-parametres.png" alt="Onglet Paramètres" width="840">
</p>

## Développement

Python 3 + CustomTkinter, découpé en modules :

- `main.py` — point d'entrée (arguments, langue, lancement)
- `app.py` — fenêtre principale
- `core.py` — logique sans interface : comptes, profils, sauvegardes, archives
- `riot_cloud.py` — accès local au client Riot + service player-preferences
  (serveurs `player-preferences-*.pp.sgp.pvp.net`, trouvés via la config publique
  du client Riot ; l'ancien `playerpreferences.riotgames.com` est mort)
- `dialogs.py` — boîtes de dialogue personnalisées
- `single_instance.py` — verrou d'instance unique (socket en boucle locale)
- `updater.py` — vérification des mises à jour (lecture de la redirection
  `releases/latest` de GitHub, sans API ni quota)
- `theme.py` — couleurs, polices, icônes · `i18n.py` — langue FR/EN ·
  `appinfo.py` — métadonnées · `make_icon.py` — génère `icon.ico`
- `logutil.py` — journal dans `%LOCALAPPDATA%\ValorantConfigManager\logs\vcm.log`
  (rotation ; capture les exceptions non rattrapées, utile pour le support)
- Dépendances : `pip install -r requirements.txt` (dev : `-r requirements-dev.txt`)
- Tests : `python -m pytest` (logique pure, sans interface ni données réelles)
- Build : `python -m PyInstaller --noconfirm ValorantConfigManager.spec`
  (le `.spec` embarque `icon.ico` **et** `VERSION`, et collecte customtkinter + pystray)
- Installateur : compiler `installer.iss` avec Inno Setup (`iscc installer.iss`) ;
  la version est lue automatiquement depuis le fichier `VERSION`

## Avertissement

Le logiciel ne modifie que des fichiers de configuration et les préférences de jeu
du compte connecté. Il ne demande jamais d'identifiants et n'automatise rien dans le
jeu. Les jetons de session ne sont jamais écrits sur le disque.

Ce projet est indépendant et n'est ni affilié à, ni approuvé par Riot Games. Valorant
et Riot Games sont des marques de Riot Games, Inc.

## Licence

© 2026 ImShimao. Tous droits réservés : le code est visible pour être lu, pas pour être repris ([licence](LICENSE)).
