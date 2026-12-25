# 📚 Brightspace Agenda — Devoirs & Live Sessions

Suivi des devoirs, live sessions et ateliers de groupe pour tout établissement utilisant **Brightspace by D2L**.
Un seul fichier HTML + un backend PHP léger, hébergeable sur ton propre serveur ou en statique (mode invité uniquement).

🔗 **[github.com/nidobyte-fr/Brightspace_agenda](https://github.com/nidobyte-fr/Brightspace_agenda)**
📄 **Licence MIT** — libre d'utilisation, modification et redistribution.

![Tableau de bord Brightspace Agenda](screenshots/dashboard.png)

---

## 📁 Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Dashboard principal — toute l'interface |
| `proxy.php` | Proxy ICS pour le mode invité (contourne le CORS Brightspace) |
| `api.php` | Backend du mode connecté (auth, état, URL ICS, partage) |
| `setup.php` | Configuration initiale — mot de passe, token de partage |
| `test-proxy.php` | Diagnostic réseau/PHP — **à supprimer après usage** |
| `cors-worker.js`                | Proxy CORS perso (Cloudflare Workers) pour la version GitHub Pages |
| `manifest.json` | Manifest PWA — installation sur Android/iOS/Desktop |
| `sw.js` | Service Worker — cache offline + notifications + sync périodique |
| `icon-192.png` / `icon-512.png` | Icônes PWA |
| `apple-touch-icon.png` | Icône iOS |
| `data/` | Dossier créé automatiquement — `config.json`, `state.json` |

---

## 🔐 Modes de fonctionnement

L'écran d'accueil (premier lancement, ou aucun calendrier configuré) propose désormais **3 onglets** :
**Local** · **Lecture seule** · **Connecté**. Un bouton **↻ Changer de mode** dans ⚙ Paramètres permet de
revenir à cet écran à tout moment pour basculer d'un mode à l'autre.

<table>
<tr>
<td><img src="screenshots/setup-local.png" alt="Écran d'accueil — onglet Local" width="260"></td>
<td><img src="screenshots/setup-share.png" alt="Écran d'accueil — onglet Lecture seule" width="260"></td>
<td><img src="screenshots/setup-connected.png" alt="Écran d'accueil — onglet Connecté" width="260"></td>
</tr>
<tr>
<td align="center"><sub>Local</sub></td>
<td align="center"><sub>Lecture seule</sub></td>
<td align="center"><sub>Connecté</sub></td>
</tr>
</table>

### Mode Local (anciennement « invité », aucune configuration serveur requise)
- URL ICS et état stockés dans le `localStorage` du navigateur
- Utilise `proxy.php` pour récupérer le calendrier Brightspace (proxies publics en cascade)
- **Alternative au proxy** : coller directement le contenu brut du fichier `.ics` dans un champ dédié
  (utile si le proxy est bloqué ou l'URL Brightspace inaccessible depuis le navigateur)
- URL ICS groupe (privée) optionnelle, stockée localement
- Tous les onglets disponibles, y compris **Ateliers**
- Badge d'entête : **Invité**

<img src="screenshots/settings-local.png" alt="Panneau Mode Local dans les Paramètres" width="360">

<sub>Panneau ⚙ Paramètres en mode Local : URL ICS Brightspace, collage direct du contenu .ics, URL ICS privée, notifications et sauvegarde/restauration.</sub>

### Mode connecté (1 compte, persistance serveur)
- Login par mot de passe (bcrypt PHP)
- URL ICS Brightspace + URL ICS privée stockées dans `data/config.json` — jamais exposées au navigateur
- État (rendus, attributions, notes) stocké dans `data/state.json`, synchronisé sur tous les appareils
- **Nom personnalisé** du dashboard configurable dans les paramètres
- Notifications en arrière-plan via Periodic Background Sync (app fermée, Chrome/Edge installés)
- **Exporter l'agenda** (paramètres → « Exporter l'agenda ») : 2 liens `?action=export_ics&token=…`
  à ajouter comme calendrier par abonnement (Google/Outlook/Apple). Chaque flux est régénéré à la
  volée à chaque requête depuis les calendriers sources, donc ajouts/suppressions/modifications
  suivent automatiquement au fil des rafraîchissements périodiques du client abonné :
  - **Lien abonnement privé** : toujours tout inclus (devoirs, live sessions, ateliers/groupe),
    y compris les liens Teams/virtual-room — usage perso
  - **Lien abonnement public** : mêmes événements filtrés par type (case à cocher indépendante par
    type — Devoirs / Live sessions / Ateliers), sans aucun lien ni corps de description (infos de
    connexion, codes, etc. entièrement retirés) — pensé pour être partagé à des proches
  - Chaque lien a son propre token, régénérable/désactivable indépendamment
  - Les événements masqués/ignorés (onglet Ateliers) sont exclus des deux flux

### Mode Lecture seule — lien de partage
- Depuis l'écran d'accueil, onglet **Lecture seule** : colle le lien complet (`https://…?share=TOKEN`)
  ou le token brut, avec détection automatique du serveur si un lien complet est collé (sinon URL du
  serveur éditable manuellement, vide = ce serveur)
- URL directe possible : `https://ton-domaine/index.html?share=TOKEN`
- Accès en lecture seule à tous les onglets, dont **Ateliers** (attributions visibles, sans édition)
- URLs privées Brightspace et groupe jamais exposées
- ⚙ Paramètres accessible pour configurer les **notifications** (réglages propres à l'appareil)
- Bouton "Installer l'app" masqué (le start_url du manifest ne contient pas le token)

---

## 🚀 Installation sur serveur auto-hébergé

### Prérequis PHP
```bash
sudo apt install php8.2-curl
sudo systemctl restart apache2
```

### Déploiement
1. Upload tous les fichiers dans le dossier servi (Apache/Nginx)
2. Visite `https://ton-domaine/setup.php` → définis ton mot de passe
3. Le dossier `data/` est créé automatiquement avec `.htaccess` bloquant l'accès direct
4. Supprime `setup.php` et `test-proxy.php` après configuration

### Mises à jour
À chaque modification de `index.html` ou `sw.js`, incrémenter `SHELL_VER` dans `sw.js` pour invalider le cache PWA.

---

## 📱 PWA — Installation en app

- **Android** : Chrome → ⋮ → "Ajouter à l'écran d'accueil" ou bouton **↓ Installer l'app**
- **iOS** : Safari → bouton partage → "Sur l'écran d'accueil"
- **Desktop** : Chrome → icône d'installation dans la barre d'adresse

![Barre d'entête avec bouton Installer l'app](screenshots/topbar-install.png)

Mode offline : Service Worker cache le dernier ICS et l'état des rendus.

---

## ✨ Fonctionnalités

### Interface globale
- **Bouton ℹ️ "À propos"** : description de l'app, notice d'utilisation, lien GitHub
- **Entête sticky compacte** au scroll (titre + badge mode toujours visibles), barre d'onglets et filtres sticky
- **Chip "Prochain événement"** : prochaine live session OU atelier groupe, selon l'échéance la plus proche ; compte à rebours `"Dans X min"` quand < 60 min
- **Navigation par swipe** gauche/droite entre les onglets (mobile) ; changement d'onglet revient au début du contenu
- **Bouton ↑ retour en haut** (flottant, apparaît après 300 px)
- **Badges semaine/total** sur les onglets Devoirs et Ateliers (ex. `3/12`) : le premier nombre exclut les éléments de la semaine déjà rendus ou passés
- Thème clair / sombre / système · Design responsive mobile et desktop

### Tableau de bord (cartes de stats, au-dessus des onglets)
Recalculé à chaque chargement, visible dans tous les modes :

| Carte | Contenu |
|---|---|
| **À venir** | Devoirs futurs non rendus · sous-texte `rendus/total` |
| **Individuels** | Devoirs individuels restants · sous-texte `restants · total` |
| **Collectifs** | Devoirs collectifs restants · sous-texte `restants · total` |
| **Urgents ≤7j** | Devoirs à venir dont l'échéance est ≤ 7 jours (rouge si > 0, vert sinon) |
| **Rendus** | Total rendus · sous-texte `sur total · pourcentage` |

Sous les cartes, la **chip "Prochaine live session" / "Prochain atelier"** (libellé dynamique selon
lequel des deux est le plus proche dans le temps) reste affichée et cliquable vers l'onglet Live Sessions.

### Onglet Agenda *(premier onglet, toujours visible)*
- **Vue semaine** combinée : devoirs, live sessions et ateliers sur la même grille ou liste
  - Mode **Grille** : créneaux horaires (08h–20h) + ligne dédiée "tout-le-jour" pour les devoirs
  - Mode **Liste** : chronologique par jour, devoirs en tête
  - Légende : Live (teal) · Atelier (vert) · Sous-groupe (orange) · Devoir (violet)
  - Navigation semaine ← → · bouton retour à la semaine courante
- **Charge par semaine** : histogramme des échéances sur 8 semaines, tooltip détaillant chaque devoir
- **Planning des cours** (Gantt) : durées des live sessions par matière, ligne "Aujourd'hui", charge hebdomadaire

### Onglet Devoirs
- Détection automatique : `Assessment`, `Co-construction`, `à échéance`
- Nettoyage des titres (séparateurs résiduels, suffixe `à échéance`)
- Compte à rebours coloré : rouge ≤ 3j · orange ≤ 7j · vert ≥ 15j
- Filtres **Passés**, **Rendus** et **Notés** alignés à droite, persistants entre sessions
- **Case "Noté"** sur chaque devoir → chip `—/—` ou `12/20` cliquable → formulaire inline de saisie de note (pts / total) avec prévisualisation en temps réel ramenée sur 20
- Boutons Copier tâche / Google Cal. / Outlook masqués quand le devoir est rendu
- **Atelier lié** affiché sur tous les devoirs (individuels et collectifs), uniquement si lié explicitement via l'onglet Ateliers
- Filtres par type (Individuel/Collectif) et discipline, avec chips de discipline sticky
- **Type modifiable** : clic sur la pastille Individuel/Collectif pour corriger la détection automatique (icône crayon si forcé)
- Liste **centrée sur aujourd'hui** : boutons « Afficher 5 précédents » en haut et « Afficher 5 de plus » en bas (idem Live Sessions et Ateliers)

### Onglet Live Sessions
- Détection : `Cours distanciel`, `virtual-room`, URLs Teams
- **Sous-groupes** (depuis le calendrier privé) affichés avec badge orange, filtrables via chip "Sous-groupes"
- Boutons Rejoindre / Google Cal. / Outlook masqués pour les sessions passées
- Filtres : Toutes / Live Sessions / Sous-groupes · Passées

### Onglet Ateliers *(tous modes)*
- **Source** : calendrier ICS privé (Outlook 365, Google Calendar...)
  - Mode connecté : URL stockée côté serveur, jamais exposée
  - Mode invité : URL + attributions en `localStorage`
  - Mode partage : attributions visibles en lecture seule
- Liste avec filtres **Tous / Non lié** et **Passés / Masqués** (persistants), pagination
- **Attribution** : lier un événement à une matière + devoir précis, ou désigner formellement "Sous-groupe live session"
- **Masquer** : exclut un événement non pertinent de tous les calculs et affichages
- Lien de réunion extrait automatiquement (Teams, virtual-room) → bouton **Rejoindre** + Google Cal. / Outlook

### Onglet Notes *(visible dès qu'un devoir est coché "Noté")*
- Synthèse en lecture seule — la saisie des notes se fait depuis l'onglet **Devoirs**
- Regroupement par **matière** (header sticky avec moyenne globale de la matière)
- Sections **Individuels** / **Collectifs** avec moyenne par type
- Badge `N/X` : devoirs avec note saisie / total cochés "Noté"
- Formulaire inline cliquable depuis le badge coloré de chaque card
- Filtres : type (Tous / Individuels / Collectifs) · matière · **En attente** (devoirs sans note saisie)
- Codes couleur : vert ≥ 70 % · bleu ≥ 50 % · orange ≥ 30 % · rouge < 30 %

### Onglet Progression
- Cartes par matière : barre de progression, répartition individuel/collectif
- **Moyennes de notes** par matière (individuels et collectifs) si des notes sont saisies
- Ateliers et sous-groupes comptés par matière (si attribués)
- **Ateliers par matière** : tableau récapitulatif (ateliers, sous-groupes, prochaine échéance)

### 🔔 Notifications *(tous modes, réglages par appareil)*
Section dans ⚙ Paramètres.

| Déclencheur | Condition |
|---|---|
| Devoir non rendu approchant | J−3 et J−1, groupées si plusieurs devoirs |
| Devoir collectif sans atelier | Échéance ≤ 7j, aucun atelier lié |
| Programme du jour | Sessions + ateliers du jour avec horaires (une fois/jour) |
| Événement imminent | 15 min avant, avec bouton Rejoindre si lien de réunion |

- Réglages en `localStorage` (indépendants entre appareils)
- Anti-doublon avec purge automatique après 3 jours
- **Periodic Background Sync** (Chrome/Edge, PWA installée) : notifications même app fermée
- PWA Android : notifications via Service Worker avec actions (Rejoindre, Voir)
- ⚠️ Mode invité : fonctionne uniquement tant qu'un onglet de l'app est ouvert

---

## 🆕 Notes de version

### v29-v32 · 10 juillet 2026 · Archivage et moyennes par matière
- **Archivage des matières terminées** : bouton dédié sur chaque carte de l'onglet Progression ; la matière disparaît du Gantt « Planning des cours » tout en conservant son historique
- Nouveau tableau **« Moyennes par matière »** (remplace « Ateliers par matière ») : moyennes Individuel, Collectif et Moyenne combinée par matière, colonnes Terminé et Succès (succès uniquement si les deux moyennes sont indépendamment ≥ 10/20, une moyenne globale seule ne suffit pas)
- Correction de la moyenne combinée par matière : elle inclut désormais les ateliers notés collectivement en plus des devoirs individuels
- Correction du calcul de semaine ISO (`isoWeek()`) : ancrage sur le jeudi de la semaine du 4 janvier, corrige un décalage d'une semaine observé en 2026
- Complément automatique du code matière depuis les sessions live (`allSessions`) quand le résumé Brightspace ne le fournit pas

### v33-v35 · 11 juillet 2026 · Widgets Android (payload v3)
- Le payload des widgets Android (`buildWidgetPayload()`, code partagé avec l'app APK) passe en v3 : ajout des champs code, intervenant, lien de réunion et statut « en cours »
- Détail complet des nouveautés widgets dans le README du dépôt APK

### v42 · 14 octobre 2026 · Proxy CORS perso (correctif GitHub Pages)

- **Correctif** : sur la version GitHub Pages, le chargement du calendrier en mode Local échouait car les proxys publics tiers (corsproxy.io, allorigins, codetabs) ne répondent plus de façon fiable et `proxy.php` n'existe pas sur un hébergement statique
- Nouveau champ **« Proxy perso (optionnel) »** sous la zone de collage du .ics : accepte une URL HTTPS avec `{url}` (ex. `https://mon-proxy.workers.dev/?url={url}`) ; sans `{url}`, le paramètre `?url=` est ajouté automatiquement
- Ordre d'essai désormais : `proxy.php` (hébergement avec PHP) → requête directe → **proxy perso** → proxys publics en dernier recours
- Nouveau fichier `cors-worker.js` : Worker Cloudflare prêt à déployer (offre gratuite), limité aux domaines `brightspace.com` et à l'origine de la version en ligne
- Message d'erreur adapté sur GitHub Pages, avec rappel de l'option « coller le .ics »
- **Diagnostic des proxys** : en cas d'échec, l'erreur liste chaque proxy testé et son résultat (code HTTP, délai dépassé, bloqué par CORS) ; le détail est aussi dans la console du navigateur
- Code des proxys factorisé (`fetchIcsViaProxies()`), partagé entre le calendrier Brightspace et l'ICS groupe privé
- Aucun changement pour le mode connecté, le mode lecture seule, l'APK ni l'addon Home Assistant
- `SHELL_VER` : `emmgo-shell-v41` → `emmgo-shell-v42`

### v43 · 11 novembre 2026 · Type de devoir modifiable et listes centrées sur aujourd'hui

- **Type de devoir modifiable** : dans l'onglet Devoirs, un clic sur la pastille **Individuel / Collectif** bascule le type quand la détection automatique (présence de « co-construction ») se trompe ; une icône crayon signale un type forcé, un nouveau clic rétablit le type détecté
- Le type forcé est pris en compte partout : filtres, statistiques, onglets Notes et Progression, rappel « devoir collectif sans atelier », widgets Android
- Persistance : nouvelle map `devoir_types` dans `state.json` (mode connecté, visible en lecture seule), clé `bsa_devoir_types_v1` en mode invité ; seuls les écarts avec la détection automatique sont stockés
- Sauvegarde / restauration : nouvelle case **« Types de devoirs modifiés »**
- **Listes centrées sur aujourd'hui** (Devoirs, Live Sessions, Ateliers) : quel que soit le filtre, la liste démarre au premier événement non passé, même avec « Passés » coché ; s'il reste moins de 5 événements à venir, elle est complétée par les passés les plus récents
- Nouveau bouton **« Afficher 5 précédents (N restants) »** au-dessus de la liste pour remonter dans le passé 5 par 5, sans perdre la position de lecture ; le bouton « Afficher 5 de plus » du bas est inchangé
- `api.php` : `devoir_types` ajouté aux maps normalisées de `set_state` (une map vide reste `{}` et non `[]`)
- ⚠️ À déployer ensemble : `index.html`, `sw.js` et `api.php`. Un client resté en v42 (ex. APK non mis à jour) qui enregistre un rendu ou une note réécrit tout `state.json` et efface les types forcés
- `SHELL_VER` : `emmgo-shell-v42` → `emmgo-shell-v43`

### v46 · 24 décembre 2026 · Lien de partage reconnu dans tous les champs

- **Correctif** : un lien de partage complet (`https://…/index.html?share=TOKEN`) est reconnu quel que soit le champ où il est collé ; le serveur et le token sont répartis automatiquement
- Le lien est accepté sans `https://`, et avec un sous-dossier
- Application Android : au premier lancement, le lien de partage suffit, l'URL du serveur n'est plus exigée en plus
- Connexion par mot de passe : une adresse de serveur terminée par `/index.html` est acceptée
- **Correctif** : après un rechargement sans `?share=`, le mode lecture seule s'affiche correctement (il affichait « Invité »)
- `SHELL_VER` : `emmgo-shell-v45` → `emmgo-shell-v46`

### v45 · 23 décembre 2026 · Proxy CORS dédié pour la version en ligne

- La version en ligne a désormais son propre proxy CORS : un Worker Cloudflare (`cors-worker.js`) à l'adresse `brightspace-cors.nidobyte.workers.dev`, essayé **avant les proxys publics** (corsproxy.io, allorigins.win, codetabs), qui restent en secours
- Plus fiable que les proxys publics, et l'URL du calendrier, qui contient un jeton personnel, ne passe plus par un service tiers dans le cas normal
- Le Worker ne relaie que `https://*.brightspace.com` et ne répond en CORS qu'aux origines de l'app
- Ordre d'essai : proxy perso (s'il est renseigné) → proxy de la version en ligne → proxys publics
- Uniquement sur la version en ligne : l'auto-hébergement garde `proxy.php`, l'APK fait ses requêtes en natif (CapacitorHttp)
- `SHELL_VER` : `emmgo-shell-v44` → `emmgo-shell-v45`

### v44 · 23 décembre 2026 · Déménagement de la version en ligne

- La version en ligne déménage de `mrth0m.github.io/Brightspace_agenda` vers **[brightspace-agenda.nidobyte.fr](https://brightspace-agenda.nidobyte.fr)** (alias court `ba.nidobyte.fr`)
- Sur l'ancienne adresse, un bandeau invite à **exporter ses données** (Sauvegarde & restauration) puis à les importer à la nouvelle adresse : en mode invité, les données sont liées à l'adresse du site et ne suivent pas toutes seules
- Les nouvelles adresses sont reconnues comme hébergement statique, comme `*.github.io` (pas de `proxy.php` ni d'`api.php`)
- `cors-worker.js` : nouvelles origines autorisées ; l'ancienne reste acceptée le temps du déménagement. Redéployer le Worker
- `SHELL_VER` : `emmgo-shell-v43` → `emmgo-shell-v44`

### API · 11 novembre 2026 · Statistiques `upcoming` par type de devoir (intégration HACS)

- **Correctif** : dans `api.php?action=upcoming`, `stats.individuels` comptait tous les devoirs et `stats.collectifs` les ateliers liés ; les deux comptent désormais les **devoirs restants (non rendus)** de chaque type, comme les tuiles de l'application
- Le type suit la même règle que l'app (« co-construction » = collectif, sinon individuel) et tient compte des **types forcés** (`devoir_types`, v43)
- Nouveau champ `devoir_type` (`individuel`, `collectif` ou `null`) sur chaque événement renvoyé
- Nouvelle statistique `devoirs` : tous les devoirs restants (individuels + collectifs), équivalent de la tuile « À venir » de l'app ; `a_venir` continue de compter tous les événements de la fenêtre
- `urgents` ne compte plus les devoirs déjà rendus
- `days_until` est désormais exprimé en **jours calendaires** (0 = aujourd'hui, 1 = demain) : un devoir du lendemain matin consulté la veille au soir renvoyait 0
- Compatible avec l'intégration HACS existante ; la version 1.3.0 de l'intégration exploite `devoirs` et `devoir_type`
- `index.html` et `sw.js` inchangés : `SHELL_VER` reste `emmgo-shell-v43`

---

## 🔒 Sécurité

| Élément | Protection |
|---|---|
| Token ICS Brightspace | Jamais exposé au navigateur |
| URL ICS privée | Auth ou share token requis |
| Mot de passe | bcrypt |
| Dossier `data/` | `.htaccess` Deny all |
| Token de partage | 32 caractères aléatoires, révocable |
| Anti-brute-force | Délai 1s |
| SSRF Brightspace | Domaine `brightspace.com` uniquement |
| ICS privée | HTTPS requis, tout domaine |

---

## 🗂 Structures de données

### `data/config.json`
```json
{
  "password_hash": "$2y$...",
  "share_token": "abc123...",
  "ics_url": "https://[school].brightspace.com/...",
  "private_ics_url": "https://outlook.office365.com/...",
  "dashboard_name": "Master Management 2026"
}
```

### `data/state.json`
```json
{
  "rendus": { "uid-devoir": true },
  "group_tags": {
    "uid-atelier": { "subject": "PGMC05", "subjectName": "...", "devoirUid": "uid" },
    "uid-sous-groupe-manuel": { "subject": "PGMC09", "subjectName": "...", "devoirUid": "__subgroup__" },
    "uid-ignoré": { "ignored": true }
  },
  "grades": {
    "uid-devoir": { "pts": "12", "total": "20" }
  },
  "devoir_types": { "uid-devoir": "collectif" }
}
```

### `localStorage` (par appareil)

| Clé | Contenu |
|---|---|
| `bsa_ics_url_v2` | URL ICS Brightspace (invité) |
| `bsa_rendu_v1` | Rendus (invité) |
| `bsa_private_ics_url_v1` | URL ICS privée (invité) |
| `bsa_group_tags_v1` | Attributions + exclusions (invité) |
| `bsa_grades_v1` | Notes des devoirs (invité) |
| `bsa_devoir_types_v1` | Types de devoirs forcés manuellement (invité) |
| `bsa_theme` | Thème |
| `bsa_notif_settings_v1` | Préférences notifications |
| `bsa_notif_sent_v1` | Anti-doublon notifications |
| `bsa_filter_prefs_v1` | État des checkboxes (Passés/Rendus/Notés/Masqués) |
| `bsa_guest_share_token_v1` | Token de partage (mode invité) |
| `bsa_guest_share_server_v1` | URL serveur (mode invité connecté à distance) |
| `bsa_remote_cfg_v1` | Configuration distante |

### IndexedDB `brightspace-pbs` (partagée app ↔ Service Worker)

| Clé | Contenu |
|---|---|
| `pbs-config` | Mode (connecté/partage/invité) + token de partage |
| `notif-prefs` | Copie des préférences de notification pour la sync en arrière-plan |
| `notif-sent` | Anti-doublon partagé entre `setInterval` (app) et `periodicsync` (SW) |

---

## 📄 Licence

MIT License — Copyright (c) 2025 Nidobyte

Compatible avec tout établissement utilisant Brightspace by D2L.
