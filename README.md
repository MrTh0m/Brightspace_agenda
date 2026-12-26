# 📚 Brightspace Agenda

Tous les devoirs, live sessions et ateliers de groupe **Brightspace by D2L** dans un seul tableau de bord, avec des rappels avant chaque échéance.

**[Ouvrir l'app en ligne](https://brightspace-agenda.nidobyte.fr)** · [Présentation](https://nidobyte.fr/projets/brightspace-agenda.html) · [Notes de version](CHANGELOG.md)

![Tableau de bord Brightspace Agenda](screenshots/dashboard.png)

## Quelle version choisir ?

| Version | Pour qui |
|---|---|
| [En ligne](https://brightspace-agenda.nidobyte.fr) | Essayer, ou un usage sur un seul appareil. Rien à installer, mode Local uniquement |
| [Add-on Home Assistant](https://github.com/nidobyte-fr/hassio-addons/tree/main/Brightspace-Agenda) | Synchroniser plusieurs appareils et partager l'agenda, avec Home Assistant OS ou Supervised |
| [Serveur PHP](#-installation-sur-serveur-auto-hébergé) | La même chose sur ton propre hébergement |
| [Android](https://nidobyte.fr/projets/brightspace-agenda-android.html) | Rappels application fermée et widgets |

L'[intégration HACS](https://github.com/nidobyte-fr/Brightspace_agenda_HACS) complète l'add-on ou le serveur avec des capteurs et une carte Home Assistant.

## Fonctionnalités

- **Agenda** : semaine en grille ou en liste, charge à venir et planning des cours
- **Devoirs** : compte à rebours, rendus, type individuel ou collectif modifiable, notes
- **Live Sessions** : bouton Rejoindre, ajout à Google Calendar ou Outlook
- **Ateliers** : réunions de groupe d'un calendrier privé, à lier à un devoir
- **Notes et Progression** : moyennes et avancement par matière, archivage des matières terminées
- **Notifications** : devoirs à J-3 et J-1, programme du jour, rappel 15 min avant une session
- Thème clair ou sombre, utilisable hors ligne, sauvegarde et restauration

## 🔐 Modes de fonctionnement

L'écran d'accueil propose trois modes. **↻ Changer de mode**, dans ⚙ Paramètres, permet d'en changer à tout moment.

| Mode | Fonctionnement |
|---|---|
| **Local** | Tout reste dans le navigateur. Il suffit de l'URL ICS Brightspace, ou du contenu du fichier `.ics` collé à la main |
| **Connecté** | Un mot de passe, les données sur le serveur, synchronisées entre appareils. Permet le partage et l'export vers Google, Outlook ou Apple |
| **Lecture seule** | Ouvre l'agenda de quelqu'un d'autre à partir de son lien de partage |

<table>
<tr>
<td><img src="screenshots/setup-local.png" alt="Écran d'accueil, onglet Local" width="260"></td>
<td><img src="screenshots/setup-share.png" alt="Écran d'accueil, onglet Lecture seule" width="260"></td>
<td><img src="screenshots/setup-connected.png" alt="Écran d'accueil, onglet Connecté" width="260"></td>
</tr>
</table>

En mode Local, les notifications ne fonctionnent que tant que l'app est ouverte. En mode Connecté, Chrome et Edge peuvent les envoyer app fermée si elle est installée.

L'export propose deux liens d'abonnement : un **privé** (tout, y compris les liens de réunion) et un **public** (types d'événements au choix, sans lien ni description). Chacun peut être régénéré ou désactivé séparément.

## 🚀 Installation sur serveur auto-hébergé

Il faut PHP avec l'extension curl (sous Debian ou Ubuntu : `sudo apt install php-curl`, puis redémarrer le serveur web).

1. Copie les fichiers du dépôt dans le dossier servi, en HTTPS
2. Ouvre `https://ton-domaine/setup.php` et définis ton mot de passe
3. **Supprime `setup.php` et `test-proxy.php`** une fois la configuration terminée

Le dossier `data/` est créé automatiquement. Son accès est bloqué par un `.htaccess`, que seul Apache lit : **avec Nginx, bloque toi-même l'accès à `/data/`**, il contient l'empreinte du mot de passe et les URL des calendriers.

**Mise à jour** : remplace tous les fichiers ensemble, en gardant `data/`.

## 📱 Installer comme une application

- **Android** : Chrome → ⋮ → « Ajouter à l'écran d'accueil »
- **iPhone, iPad** : Safari → Partager → « Sur l'écran d'accueil »
- **Ordinateur** : Chrome ou Edge → icône d'installation dans la barre d'adresse

## 🔒 Sécurité

- En mode Connecté, les URL des calendriers restent sur le serveur et le mot de passe est haché
- Les liens de partage et d'export utilisent des jetons aléatoires, révocables
- Le proxy ne relaie que `brightspace.com`
- En mode Local dans un navigateur, le calendrier passe par le proxy de l'app (`proxy.php`, ou un proxy dédié sur la version en ligne). S'il ne répond pas, des proxys publics tiers prennent le relais : l'URL du calendrier, qui contient un jeton personnel, leur est alors transmise. Coller le contenu du `.ics` évite tout proxy

Pour signaler une faille : [SECURITY.md](SECURITY.md).

## Développement

| Fichier | Rôle |
|---|---|
| `index.html` | Toute l'interface |
| `sw.js` | Hors ligne, notifications, numéro de version |
| `api.php` | Mode Connecté : compte, données, partage, export |
| `proxy.php` | Récupération du calendrier en mode Local |
| `setup.php`, `test-proxy.php` | Configuration initiale et diagnostic, à supprimer après usage |
| `cors-worker.js` | Proxy Cloudflare de la version en ligne |

Structures de données : [docs/donnees.md](docs/donnees.md).

**Version** : un seul numéro, `VERSION` dans `sw.js`, au format `x.y.z`. L'incrémenter à chaque modification de l'app (le cache des navigateurs est alors renouvelé) et compléter `CHANGELOG.md`. L'add-on Home Assistant reprend le numéro de l'app qu'il embarque. L'application Android a sa propre numérotation.

## 📄 Licence

[MIT](LICENSE), Copyright (c) 2026 Nidobyte. Projet indépendant, sans lien avec D2L.
