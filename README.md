<p align="center">
  <img src="build/icon.png" width="112" alt="Logo SteamPeb">
</p>

<h1 align="center">SteamPeb</h1>

<p align="center">
  <b>Un lanceur pour ta bibliothèque Steam, pensé pour la souris <i>et</i> la manette.</b><br>
  Tes jeux, le magasin, tes amis et ton temps de jeu, dans une interface plein écran claire et rapide.
</p>

<p align="center">
  <a href="https://github.com/peb258/steampeb/releases/latest"><img src="https://img.shields.io/github/v/release/peb258/steampeb?label=version&color=6E4BD8" alt="Dernière version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows" alt="Windows 10 et 11">
  <img src="https://img.shields.io/badge/langues-FR%20%C2%B7%20EN%20%C2%B7%20ES%20%C2%B7%20IT%20%C2%B7%20DE-2EA44F" alt="5 langues">
  <a href="https://github.com/peb258/steampeb/releases"><img src="https://img.shields.io/github/downloads/peb258/steampeb/total?color=444" alt="Téléchargements"></a>
</p>

<p align="center">
  <a href="https://github.com/peb258/steampeb/releases/latest"><b>⬇️ Télécharger la dernière version</b></a>
</p>

---

## Pourquoi SteamPeb ?

Steam reste installé : SteamPeb s'en sert pour **lancer, installer et acheter** tes jeux. Il apporte par-dessus une interface plus simple, et des infos que Steam rend difficiles à trouver :

- 🎁 **Les listes de souhaits de tous tes amis** au même endroit, du jeu le plus demandé au moins demandé. Idéal pour les cadeaux.
- ⏱️ **Ton temps de jeu regroupé** : total, 2 dernières semaines, cette année, top 10, jeux jamais lancés.
- 💶 **L'historique des prix sur 5 ans** et la date des **prochaines soldes Steam**.
- 🎮 **Tout se pilote à la manette**, comme Big Picture : Xbox, PlayStation, Switch Pro et manettes tierces.

## Fonctionnalités

### 🕹️ Jeux
- Toute ta bibliothèque en jaquettes, avec recherche et tri.
- Les jeux de ta **bibliothèque familiale Steam**, classés par membre.
- Tes **collections Steam importées en dossiers**, et tes propres dossiers en glisser-déposer ou par clic droit.
- Lancement, installation et mises à jour en un clic. Les jeux installés sont signalés.
- Démarrage instantané : la bibliothèque du dernier lancement s'affiche tout de suite, même **hors ligne**.

### 🛒 Magasin
- Le catalogue Steam **aux prix et dans la devise de ton pays**, avec les promotions et 17 genres.
- **Souhaits de mes amis** (avec un filtre par ami) et **ma liste de souhaits**.
- Ajout à ta liste de souhaits et achat directement sur la page officielle de Steam.

### 📄 Fiche d'un jeu
- Vidéos, captures, description, avis des joueurs et succès.
- **Langues disponibles** (textes et voix) en un coup d'œil.
- **Historique des prix** sur 5 ans, via IsThereAnyDeal, sans rien à configurer.

### 👥 Contacts et 📊 Bilan
- Tes amis, qui est en ligne, à quoi ils jouent et leur activité récente.
- Le Bilan de ton temps de jeu : total, 2 dernières semaines, cette année, top 10 et jeux jamais lancés.

### ⚙️ Confort
- **5 langues** : français, anglais, espagnol, italien et allemand. La langue de Windows est choisie automatiquement ; le français est utilisé si elle n'est pas proposée.
- **Plusieurs dispositions** au choix pour la page Jeux (2) et le Magasin (3), dans **Réglages → Affichage**.
- **Réglages par catégorie** : Général, Affichage, Dossiers, Compte Steam, Prix, Manette.
- Labels personnalisables : masquer, réordonner, rétablir.
- Lancement avec Windows, Steam discret, réduction pendant le jeu.
- **Guide de découverte** au premier lancement, et **« Quoi de neuf »** après chaque mise à jour qui apporte des nouveautés.
- **Mises à jour automatiques** : téléchargées en arrière-plan, installées au redémarrage.

## Installation

1. Télécharge **`SteamPeb-Setup-x.y.z.exe`** depuis la [dernière release](https://github.com/peb258/steampeb/releases/latest).
2. Lance l'installateur.
3. Au premier lancement, suis le guide puis **connecte-toi avec ton compte Steam** sur la page officielle de Steam.

> [!NOTE]
> L'installateur n'est pas signé : Windows peut afficher « Windows a protégé votre ordinateur ». Clique sur **Informations complémentaires → Exécuter quand même**.

> [!TIP]
> Pour voir ton temps de jeu, tes amis et leurs listes de souhaits, ton profil Steam et le leur doivent être **publics** (détails des jeux compris).

**Configuration requise** : Windows 10 ou 11 (64 bits) et Steam installé.

## Confidentialité

- La connexion se fait sur la **page officielle de Steam** : SteamPeb ne voit jamais ton mot de passe.
- Tes réglages et ta connexion restent **sur ton PC** (`%APPDATA%\SteamPeb`).
- SteamPeb **ne gère aucun paiement** et ne collecte aucune donnée bancaire : les achats se font sur la page de Steam.
- Aucune publicité, aucun suivi.

## Pour les développeurs

SteamPeb est une application [Electron](https://www.electronjs.org/) en JavaScript, sans framework.

```powershell
npm install
npm start          # lance l'application en mode développement
npm run dist       # crée l'installateur Windows dans dist/
```

| Fichier | Rôle |
|---|---|
| `main.js` | Processus principal : accès à Steam, fenêtres, manette (XInput), mises à jour |
| `preload.js` | Pont sécurisé entre l'interface et le processus principal |
| `renderer/app.js` | Toute l'interface |
| `renderer/styles.css` | Les styles |
| `renderer/lang/*.js` | Traductions (le texte français sert de clé) |

**Publier une version** : augmenter `version` dans `package.json`, lancer `npm run dist`, puis créer une release GitHub `vX.Y.Z` avec les 3 fichiers de `dist/` : l'installateur `.exe`, son `.blockmap` et `latest.yml`. Ces deux derniers sont indispensables aux mises à jour automatiques.

## Remerciements

- Données de jeux et de prix : [Steam](https://store.steampowered.com/) et [IsThereAnyDeal](https://isthereanydeal.com/).
- [electron-updater](https://www.electron.build/auto-update), [hls.js](https://github.com/video-dev/hls.js) et [koffi](https://koffi.dev/).

> SteamPeb est un projet indépendant, non affilié à Valve Corporation. Steam et le logo Steam sont des marques de Valve Corporation.

---

<details>
<summary>🇬🇧 <b>English</b></summary>

**SteamPeb** is a Windows launcher for your Steam library, designed for mouse *and* controller, full screen like Big Picture. Steam stays installed and is used to launch, install and buy games.

- **Games**: your whole library as covers, Steam Family games by member, Steam collections imported as folders, offline start.
- **Store**: Steam catalog with your country's prices, **all your friends' wishlists** in one place, your own wishlist.
- **Game page**: videos, reviews, achievements, available languages and **5-year price history**.
- **Friends** and **Stats**: who's online, recent activity, your grouped playtime.
- 5 languages (FR, EN, ES, IT, DE), several layouts to choose from, automatic updates.

Download the installer from the [latest release](https://github.com/peb258/steampeb/releases/latest). Requires Windows 10/11 64-bit and Steam. Sign-in happens on Steam's official page: SteamPeb never sees your password.
</details>
