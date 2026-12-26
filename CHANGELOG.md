# Notes de version

Depuis la 1.3.0, l'app suit une numérotation `x.y.z`, commune avec l'add-on Home Assistant. Avant, les versions étaient numérotées v1 à v46 : **la v46 est la 1.3.0**.

## 1.3.0 (v46) · 24 décembre 2026

- Un lien de partage complet est reconnu quel que soit le champ où il est collé, avec ou sans `https://`, y compris avec un sous-dossier
- Android : au premier lancement, le lien de partage suffit
- Connexion par mot de passe : une adresse terminée par `/index.html` est acceptée
- Correctif : le mode Lecture seule ne s'affiche plus comme « Invité » après un rechargement

## v45 · 23 décembre 2026

- Version en ligne : proxy dédié (`cors-worker.js`), essayé avant les proxys publics. L'URL du calendrier ne passe plus par un service tiers dans le cas normal

## v44 · 23 décembre 2026

- La version en ligne déménage vers [brightspace-agenda.nidobyte.fr](https://brightspace-agenda.nidobyte.fr). Sur l'ancienne adresse, un bandeau invite à exporter ses données pour les importer sur la nouvelle

## API · 11 novembre 2026

- `upcoming` : `individuels` et `collectifs` comptent les devoirs restants de chaque type ; nouveaux champs `devoirs` et `devoir_type`
- `urgents` ne compte plus les devoirs rendus, `days_until` est en jours calendaires

## v43 · 11 novembre 2026

- Type de devoir (individuel ou collectif) modifiable d'un clic sur la pastille
- Listes centrées sur aujourd'hui, avec un bouton « Afficher 5 précédents »
- ⚠️ Un client resté en v42 ou antérieur qui enregistre un rendu ou une note efface les types modifiés : mettre à jour tous les appareils

## v42 · 14 octobre 2026

- Champ « Proxy perso » et diagnostic des proxys en mode Local

## v33 à v35 · 11 juillet 2026

- Widgets Android : code matière, intervenant, lien de réunion et statut « en cours »

## v29 à v32 · 10 juillet 2026

- Archivage des matières terminées et tableau « Moyennes par matière »
- Correctifs : moyenne combinée et numéro de semaine ISO
