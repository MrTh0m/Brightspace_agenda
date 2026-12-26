# Structures de données

Référence pour qui veut lire ou modifier le code. Rien à connaître pour utiliser l'app.

## `data/config.json`
```json
{
  "password_hash": "$2y$...",
  "share_token": "abc123...",
  "ics_url": "https://[school].brightspace.com/...",
  "private_ics_url": "https://outlook.office365.com/...",
  "dashboard_name": "Master Management 2026"
}
```

## `data/state.json`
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

## `localStorage` (par appareil)

| Clé | Contenu |
|---|---|
| `bsa_ics_url_v2` | URL ICS Brightspace (mode Local) |
| `bsa_rendu_v1` | Rendus (mode Local) |
| `bsa_private_ics_url_v1` | URL ICS privée (mode Local) |
| `bsa_group_tags_v1` | Attributions + exclusions (mode Local) |
| `bsa_grades_v1` | Notes des devoirs (mode Local) |
| `bsa_devoir_types_v1` | Types de devoirs forcés manuellement (mode Local) |
| `bsa_custom_proxy_v1` | Proxy CORS perso |
| `bsa_archived_courses_v1` | Matières archivées |
| `bsa_theme` | Thème |
| `bsa_notif_settings_v1` | Préférences notifications |
| `bsa_notif_sent_v1` | Anti-doublon notifications |
| `bsa_filter_prefs_v1` | État des checkboxes (Passés/Rendus/Notés/Masqués) |
| `bsa_guest_share_token_v1` | Token de partage (lecture seule) |
| `bsa_guest_share_server_v1` | URL serveur (lecture seule à distance) |
| `bsa_remote_cfg_v1` | Configuration distante |

## IndexedDB `brightspace-pbs` (partagée app ↔ Service Worker)

| Clé | Contenu |
|---|---|
| `pbs-config` | Mode (connecté/partage/local) + token de partage |
| `notif-prefs` | Copie des préférences de notification pour la sync en arrière-plan |
| `notif-sent` | Anti-doublon partagé entre `setInterval` (app) et `periodicsync` (SW) |
