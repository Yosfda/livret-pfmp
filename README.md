# Livrets de suivi PFMP – Maintenance des véhicules

Livrets en ligne pour le suivi des périodes de formation en milieu professionnel (PFMP) du **Lycée Saint François d’Assise** :

- **CAP Maintenance des véhicules** : `/cap/`
- **Bac Pro Maintenance des véhicules** : `/bacpro/`

Adresse du site (une fois GitHub Pages activé) : `https://VOTRE-PSEUDO.github.io/livret-pfmp/`

## Fonctionnement

Le tuteur en entreprise évalue des tâches concrètes (niveaux : Observé, Ne sait pas, Difficultés, Peu d’aide, Parfait). Le niveau de chaque compétence (`++`, `+`, `-`, `--`, `NE`) est calculé automatiquement. Le tuteur renseigne aussi le comportement, les aptitudes et l’appréciation générale.

À la fin, il peut :

- copier le résumé et le coller dans un mail pour l’enseignant ;
- télécharger la synthèse en PDF (une page A4, à imprimer).

## Données et confidentialité

Chaque livret est une page web autonome (un seul fichier HTML, sans serveur ni base de données). Les réponses sont enregistrées uniquement dans le navigateur de la personne qui remplit le livret. Aucune donnée d’élève n’est stockée dans ce dépôt ni envoyée à un tiers.

## Structure

```
index.html        page d’accueil (choix du livret)
cap/index.html    livret CAP
bacpro/index.html livret Bac Pro
```

## Mettre à jour un livret

Remplacer le fichier `index.html` du dossier concerné (Add file > Upload files, même nom de fichier), puis valider (Commit). Le site se met à jour en quelques minutes.

## Droits

Le logo SFDA appartient à l’établissement. Le contenu pédagogique (tâches, rattachement aux compétences) est à valider par l’équipe enseignante.
