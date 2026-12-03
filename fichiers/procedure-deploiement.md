# Procédure de déploiement — Bizerte Voyages

## Prérequis
- Un compte GitHub.
- Git installé sur l’ordinateur.
- Le dossier du projet `Atelier4-bizerte-voyages` avec `index.html`, `style.css` et le dossier `images`.
- Une connexion Internet.

## Mise en ligne avec GitHub Pages
1. Ouvrir un terminal dans le dossier du projet.
2. Ajouter les fichiers du site :
   git add .
3. Créer un commit :
   git commit -m "Ajout"
4. Créer sur GitHub un dépôt nommé `Atelier4-bizerte-voyages`.
5. Relier le projet local au dépôt GitHub.
   git remote add origin https://github.com/UTILISATEUR/Atelier4-bizerte-voyages.git
6. Envoyer le projet sur GitHub :
   git branch -M main
   git push -u origin main
7. Sur GitHub, ouvrir **Settings**, puis **Pages**.
8. Dans **Build and deployment**, choisir **Deploy from a branch**.
9. Sélectionner la branche `main` et le dossier `/(root)`, puis cliquer sur **Save**.
10. Attendre la publication. L’adresse du site apparaît dans la section **Pages**.

## Vérification finale
- Ouvrir l’adresse publiée dans un navigateur.
- Vérifier le menu, les circuits, la galerie et le formulaire.
- Vérifier que les images et le fichier CSS se chargent correctement.
- Tester l’affichage sur ordinateur et téléphone.

## Retour arrière en cas de problème
1. Corriger les fichiers concernés dans le projet.
2. Enregistrer les changements et vérifier avec `git status`.
3. Créer un nouveau commit et l’envoyer :
   git add .
   git commit -m "Corriger le site après vérification"
   git push
4. Si la version publiée ne fonctionne toujours pas, utiliser l’historique Git pour rétablir une version précédente, puis envoyer la correction sur la branche `main`.
5. Attendre la mise à jour de GitHub Pages, recharger le site et refaire les vérifications.