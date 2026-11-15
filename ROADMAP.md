# Feuille de route : Projet 6, génération et reconstruction 3D

Les étapes se suivent dans l'ordre. Une case n'est cochée qu'une fois l'étape validée, c'est-à-dire quand on peut expliquer ce qui a été fait et ce que disent les résultats.

- [ ] **0. Mise en place**
  Dépôt GitHub, Colab avec GPU activé, Google Drive connecté.
  *Validé quand :* le GPU est détecté dans Colab et le dépôt contient la structure du PDF.

- [ ] **1. Données 3D**
  Choisir 2 à 4 catégories de ModelNet10, convertir les objets en voxels 32×32×32.
  *Validé quand :* on peut afficher un objet en voxels et dire ce que représente chaque cube.

- [ ] **2. Génération 3D**
  Entraîner un petit autoencodeur variationnel (VAE) 3D, puis générer de nouvelles formes à partir du latent.
  *Validé quand :* la loss baisse, et les formes générées ressemblent à la catégorie apprise.

- [ ] **3. Évaluation de la génération**
  Mesurer avec l'IoU voxel et la distance de Chamfer, produire une galerie d'exemples réussis et ratés.
  *Validé quand :* chaque métrique est expliquée, avec ses limites.

- [ ] **4. Capture**
  Photographier un objet avec TEL (50 à 100 photos, fond simple, bon recouvrement entre les vues).
  *Validé quand :* les photos sont triées et on peut expliquer pourquoi le recouvrement compte.

- [ ] **5. Reconstruction 3D**
  Estimer les positions des caméras avec COLMAP, puis entraîner un Gaussian Splatting.
  *Validé quand :* les rendus depuis de nouveaux angles sont cohérents, et on sait décrire une gaussienne.

- [ ] **6. Compression et mesures**
  Réduire le nombre de gaussiennes, mesurer la taille du modèle, le temps d'entraînement et la qualité (PSNR).
  *Validé quand :* on peut présenter le compromis qualité / taille / vitesse avec des chiffres.

- [ ] **7. Démo**
  Visionneuse 3D interactive pour la reconstruction, génération à la demande pour les formes.
  *Validé quand :* la démo tourne sans aide sur une machine autre que la nôtre.

- [ ] **8. Rapport et soutenance**
  Rapport de 6 à 8 pages et présentation de 10 minutes.
  *Validé quand :* chaque chiffre du rapport se retrouve dans `results/`.
