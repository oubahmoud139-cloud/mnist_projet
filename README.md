# Model Sentinel

Prototype de recherche pour le scan et la détection de backdoors dans les modèles d'IA.

## Contenu

- `index.html` — page de présentation du projet
- `styles.css` — design du site
- `script.js` — interactions du site
- `notebooks/mnist_backdoor_detection_lab.ipynb` — notebook Google Colab
- `LICENSE` — licence MIT

## Site

Le site est statique. Pour le publier avec GitHub Pages :

1. Ouvrir **Settings → Pages**.
2. Choisir **Deploy from a branch**.
3. Sélectionner la branche `main` et le dossier `/ (root)`.
4. Enregistrer.

## Notebook

Ouvrir `notebooks/mnist_backdoor_detection_lab.ipynb` dans Google Colab ou Jupyter, puis exécuter les cellules dans l'ordre.

Le notebook entraîne 5 modèles sains et 5 modèles trojans sur MNIST, mesure l'accuracy et l'ASR, puis génère des signatures et une détection comportementale simple.

## Avertissement

Ce projet est un prototype pédagogique et défensif. Il ne garantit pas la détection de tous les backdoors et ne doit pas être utilisé sur des systèmes sans autorisation.

## Identité publique

Ne pas ajouter de nom réel, d'adresse, de numéro de téléphone, d'établissement ou de lien personnel dans le dépôt public.
