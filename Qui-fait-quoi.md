Cette page est la référence pour les rôles courants, la matrice RACI et « Où trouver quoi ». Les changements se discutent dans une issue ou une PR, puis sont reportés ici.

## L’équipe

| Personne | Compte GitHub | Rôle principal |
| --- | --- | --- |
| Quentin | [@Cromca](https://github.com/Cromca) | Propriétaire du dépôt, API, merge et CI |
| Mohand | [@Mohand-123](https://github.com/Mohand-123) | Front React et validation côté API |
| Hugo | [@H129hj](https://github.com/H129hj) | Documentation et front |

## Matrice RACI

**R** : réalise · **A** : valide, un seul par ligne · **C** : consulté avant · **I** : informé après.

Cette répartition organise les prochains travaux ; elle ne réattribue pas les contributions passées, qui restent tracées dans les issues et les PR. R réalise le travail, A en porte la validation. Les confirmations et la review sont conservées dans la [PR #38](https://github.com/Cromca/collaborative-notes-app/pull/38).

| Livrable | Quentin (@Cromca) | Mohand (@Mohand-123) | Hugo (@H129hj) | Formateur |
| --- | --- | --- | --- | --- |
| Nouvelle route ou correctif de l’API | A | R | C | I |
| Nouveau composant ou correctif du front | C | A | R | I |
| README | C | C | R / A | I |
| ADR | A | C | R | C |
| CONTRIBUTING.md et CODEOWNERS | A | C | R | I |
| Modèles d’issue et de PR | A | I | R | — |
| CI | R / A | I | C | — |
| Merge sur main | A | R | R | I |

La responsabilité A ne remplace jamais la review par une autre personne : une PR requiert une approbation GitHub et une CI verte avant le squash.

## Où trouver quoi

| Information | Où | Pourquoi là |
| --- | --- | --- |
| Installation, usage, routes API et architecture | [README](https://github.com/Cromca/collaborative-notes-app/blob/main/README.md) | Évolue avec le code et se relit en PR |
| Décisions techniques | [ADR](https://github.com/Cromca/collaborative-notes-app/tree/main/docs/adr) | Décisions versionnées avec leurs conséquences |
| Workflow Git, review, merge et documentation | [CONTRIBUTING](https://github.com/Cromca/collaborative-notes-app/blob/main/CONTRIBUTING.md) | Règles de contribution communes |
| Propriétaires et reviewers par dossier | [CODEOWNERS](https://github.com/Cromca/collaborative-notes-app/blob/main/.github/CODEOWNERS) | Demandes de review automatiques par GitHub |
| Rôles et RACI | Cette page Wiki ; [point d’entrée dans le dépôt](https://github.com/Cromca/collaborative-notes-app/blob/main/docs/equipe.md) | Le Wiki fait référence ; le dépôt y renvoie sans dupliquer la matrice |
| Bugs et tâches | [Issues](https://github.com/Cromca/collaborative-notes-app/issues) | Assignation, contexte et suivi de résolution |
| Discussion sur un changement | [Pull requests](https://github.com/Cromca/collaborative-notes-app/pulls) | Review attachée aux lignes modifiées |
| Résultats des tests | [Actions](https://github.com/Cromca/collaborative-notes-app/actions) | Workflow Vérifications |
| Énoncés et rendus des quêtes | [quetes.dev](https://quetes.dev) | Plateforme du formateur |
| Discussion rapide | Messagerie de l’équipe | Toute conclusion utile est recopiée dans une issue ou une PR |
