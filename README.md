# Ajouter un cours

1. Dépose le PDF dans `cours/informatique/`. Nom de fichier sans accents ni espaces (ex. `python.pdf`).
2. Ajoute une ligne dans `cours.json` (sans virgule après la dernière) :
   `{"classe":"Informatique","lecon":"Python","pdf":"informatique/python.pdf","pages":20,"taille":"1 Mo","niveau":"Collège – Lycée","examen":"alg","icone":"🐍","description":"Courte description du cours."},`
   (`examen` = identifiant du quiz associé dans `index.html`.)
3. Envoie les fichiers sur GitHub. Le site se met à jour tout seul.
