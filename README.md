FMML Interactif - LMA2 (FST Tunis)

Une application web interactive conçue pour la révision du module Fondements Mathématiques pour le Machine Learning (LMA2), basée sur les cours et TDs de Mr. Haithem Lamouchi à la Faculté des Sciences de Tunis.

📖 Contexte Académique

Ce projet a été développé pour aider les étudiants de la Licence en Sciences des Données à visualiser les concepts abstraits du cours. Il sert de pont entre les démonstrations théoriques effectuées en amphithéâtre et l'application pratique des algorithmes de Machine Learning.

🚀 Fonctionnalités Détaillées

1. Analyse de Robustesse (TD4)

Objectif : Comprendre pourquoi la MAE est préférée à la MSE en présence de données aberrantes.

Interaction : Un curseur permet de déplacer un "outlier" en temps réel.

Visualisation : Comparaison instantanée de la pente de régression et des valeurs de perte.

Concept clé : Fonction d'influence bornée vs non-bornée.

2. Simulateur d'Optimisation (TD5)

Objectif : Maîtriser le réglage du pas d'apprentissage ($\alpha$).

Scénarios :

Pas optimal : Convergence rapide.

Pas trop petit : Convergence extrêmement lente.

Pas trop grand : Divergence et instabilité.

Visualisation : Courbe de la fonction de coût $J(\theta)$ sur 20 itérations.

3. Explorateur SVD & Énergie (TD6)

Objectif : Visualiser le théorème d'Eckart-Young et la compression de données.

Interaction : Choix du rang $k$ pour l'approximation matricielle.

Calculs en temps réel : Somme cumulée des carrés des valeurs singulières ($\sigma_i^2$) pour déterminer le ratio d'énergie conservée ($\rho_k$).

🛠️ Stack Technique

Frontend : HTML5 sémantique pour une accessibilité optimale.

Design : Tailwind CSS via CDN pour une interface responsive et moderne, adaptée aux mobiles pour les révisions de dernière minute.

Graphiques : Chart.js pour le rendu performant des fonctions mathématiques et des nuages de points.

Logique : Vanilla JavaScript (ES6+) pour garantir une légèreté totale sans dépendances lourdes.

🎮 Guide d'Utilisation

Navigation : Utilisez le menu latéral pour passer d'un concept à l'autre.

Expérimentation : Chaque graphique dispose de contrôles (sliders ou boutons). Modifiez les paramètres pour observer les changements immédiats sur les courbes.

Analyse : Des encadrés d'explication sous chaque module lient la visualisation aux concepts théoriques vus en TD.

📦 Installation & Déploiement

Exécution Locale

Téléchargez le fichier index.html.

Ouvrez-le simplement dans votre navigateur web préféré.

Hébergement via GitHub Pages

Pour rendre l'outil accessible en ligne :

Créez un nouveau dépôt sur GitHub nommé fmml-revision.

Importez le fichier index.html à la racine.

Allez dans Settings > Pages.

Sous Build and deployment, choisissez la branche main (ou master) et cliquez sur Save.

Votre application sera déployée à l'adresse : https://[votre-pseudo].github.io/fmml-revision/

Projet réalisé dans le cadre de la préparation à l'examen final de la FST - Session de Mai 2026.
