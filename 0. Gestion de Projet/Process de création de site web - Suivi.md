---
titre: "Process de création de site web : état et reste à faire"
etape: "0. Gestion de Projet"
type: suivi
tags:
  - web-project-standards
  - process
  - suivi
date: 2027-01-01
statut: en cours
---
# Process de création de site web : état et reste à faire

Le process n'est pas encore prêt pour un vrai projet client. La méthode et les modèles existent, et le thème parent accessible est bien avancé. Il manque surtout le parcours client en ligne, le thème enfant type et les vérifications automatiques. Objectif : tout mettre en place avant le prochain projet client.

État au 1er janvier 2027, établi à partir de ce dépôt, du dépôt [wp-a11y-theme](https://github.com/CodeExp/wp-a11y-theme) et du tableau Trello « WebProjectsStandarts - WebProjectsProcess - Modèles de Sites ».

## Le process, étape par étape

| Étape | Ce qui sert | État |
| --- | --- | --- |
| Avant-vente | [[1 - Avant-vente]] : 10 questions pour orienter vers un pack | Rédigé, à relire ; packs à reporter dans le tableau d'orientation |
| Devis | [[2 - Au devis]] : questions glissées dans l'échange, réalisations à montrer | Rédigé, à relire ; modèle de devis absent de ce dépôt |
| Onboarding | [[3 - Onboarding]] : calendrier des validations, accès, interlocuteurs | Rédigé, à relire |
| 0. Gestion de projet | Journal de bord, comptes rendus, planning, questions en suspens | Modèles en Markdown |
| 1. Étude marketing | [[4a - Entreprise et cible]], persona, grille d'analyse de site | Modèles en Markdown ; grille à revoir (carte Backlog) |
| 2. Conception | Cahier des charges, fiche client, dictionnaire de données | Modèles en Markdown |
| 3. Design | [[4b - Design]], plan-type de charte graphique, style tiles | Modèles en Markdown ; pas encore relié au brief du thème enfant |
| 4. Contenus et SEO | [[4c - Contenus et référencement]], trame de rédaction, plan et audit SEO | Modèles en Markdown ; trame à compléter (carte Backlog) |
| 5. Développement | [[4d - Technique]], thème parent wp-a11y-theme, thèmes enfants | Parent en version 0.1.0 ; contrat des enfants rédigé ; thème enfant type à faire |
| 6. Tests et audits | Grilles RGAA, Opquast, plans de test | Modèles en Markdown ; vérifications automatiques à faire |
| 7. Formation et documentation | Plan de formation, norme de documentation | Modèles en Markdown |
| 8. Sauvegardes et maintenance | Procédure de mise en ligne (carte Trello) | À écrire dans ce dépôt |

## Ce qui a été fait le 1er janvier 2027

- Tous les modèles de ce dépôt convertis en notes Markdown pour Obsidian, avec un en-tête de suivi : [[Sommaire des modèles]].
- Le questionnaire de premier rendez-vous découpé en parcours client : [[0 - Parcours client]].
- Le contrat des thèmes enfants rédigé : `CHILD_THEME_SPEC.md` et un modèle de brief, dans la [pull request 19 de wp-a11y-theme](https://github.com/CodeExp/wp-a11y-theme/pull/19).

## Reste à faire

### Avant le prochain projet client

Le minimum pour mener un projet de bout en bout avec le nouveau process.

- [ ] Relire et fusionner la pull request des modèles Markdown de ce dépôt
- [ ] Relire et fusionner la pull request 19 de wp-a11y-theme (contrat des thèmes enfants)
- [ ] Relire les notes du parcours client, et y mettre les vrais packs et leurs prix
- [ ] Choisir l'outil des questionnaires en ligne : Tally, Typeform ou Fillout
- [ ] Mettre en ligne le questionnaire d'avant-vente, puis ceux des équipes
- [ ] Faire le thème enfant type, prêt à copier (carte « Pilier 2 — Scaffold child-theme-template/ »)
- [ ] Préparer un brief de thème enfant depuis les questionnaires 4a et 4b (carte « Pilier 3 »)
- [ ] Écrire la procédure de mise en ligne dans l'étape 8 (carte « Procédure de mise en ligne »)
- [ ] Remplacer GDPR Cookie Consent par Complianz (carte En cours)

### Ensuite

- [ ] Vérifications automatiques des thèmes enfants : Stylelint, PHPCS, contrastes, axe-core, Lighthouse (carte « Pilier 5 »)
- [ ] Skill Claude Code qui applique le contrat des thèmes enfants (carte « Pilier 4 »)
- [ ] Boucle de revue humaine ciblée (carte « Pilier 6 »)
- [ ] Migration des sites clients existants sur le thème parent (carte « Phase 5 »)
- [ ] Synchronisation régulière avec Susty WP (carte « Phase 6 »)
- [ ] Passage du dépôt privé wp-a11y-theme au dépôt public, en gardant l'historique (carte Trello)
- [ ] Pull requests encore ouvertes de wp-a11y-theme : 17 (a11ythemepatterns) et 18 (recommandations Access42)
- [ ] Landing pages par type de site (vitrine, e-commerce, sur mesure, refonte)
- [ ] Trancher les doublons des modèles et rédiger les trois modèles vides (voir le [[Sommaire des modèles]])
- [ ] Mettre à jour les grilles d'audit au RGAA 5 quand son décret sera publié

## À décider

- Quel outil pour les questionnaires : Tally, Typeform ou Fillout ?
- Quels packs, à quels prix ? Le tableau d'orientation de [[1 - Avant-vente]] en dépend.
- Les questionnaires d'équipe sont-ils envoyés au client en ligne, ou remplis avec lui en rendez-vous ?
