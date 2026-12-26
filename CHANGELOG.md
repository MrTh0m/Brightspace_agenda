# Notes de version

Numérotation `x.y.z`, commune à l'app et à l'add-on Home Assistant. Les anciens numéros internes (v1 à v46) sont rappelés entre parenthèses.

## 1.3.0 · 24 décembre 2026 (v44 à v46)

- Un lien de partage complet est reconnu quel que soit le champ où il est collé, avec ou sans `https://`
- Android : au premier lancement, le lien de partage suffit
- Connexion par mot de passe : une adresse terminée par `/index.html` est acceptée
- Version en ligne : nouvelle adresse, [brightspace-agenda.nidobyte.fr](https://brightspace-agenda.nidobyte.fr), et proxy dédié essayé avant les proxys publics
- Correctif : le mode Lecture seule ne s'affiche plus comme « Invité » après un rechargement

## 1.2.1 · 11 novembre 2026

- API `upcoming` : nouvelle statistique `devoirs`, `days_until` en jours calendaires, `urgents` sans les devoirs rendus

## 1.2.0 · 11 novembre 2026 (v42 et v43)

- Type de devoir, individuel ou collectif, modifiable d'un clic sur la pastille
- Listes centrées sur aujourd'hui, avec un bouton « Afficher 5 précédents »
- Mode Local : proxy perso et diagnostic des proxys
- API `upcoming` : devoirs restants par type et champ `devoir_type`
- ⚠️ Un appareil resté sur une version antérieure efface les types modifiés quand il enregistre un rendu ou une note : mettre à jour tous les appareils

## 1.1.0 · 25 juillet 2026 (v38 à v41)

- Une session ou un atelier du jour n'est « passé » qu'une fois terminé
- Matières archivées retirées du choix de matière dans les ateliers
- Détection des salles virtuelles et exemples d'adresses valables pour tout établissement
- Correctif : en mode Connecté, une nouvelle URL de calendrier est bien enregistrée

## 1.0.0 · 12 juillet 2026 (jusqu'à v37)

- Première version publiée
