CURIOSITÉ 4.0 — prototype PWA
================================

Installation / mise à jour GitHub Pages
1. Décompressez l'archive.
2. Dans le dépôt GitHub WelcomeKnowledge/curiosite, remplacez les fichiers à la racine par ceux de cette archive.
3. Téléversez aussi le dossier icons avec ses deux PNG.
4. Validez le commit, puis attendez le déploiement GitHub Pages.
5. Sur Android, ouvrez le site, actualisez. Si l'ancienne version reste affichée, fermez l'application installée et videz le cache du navigateur ou désinstallez/réinstallez le raccourci PWA.

Fonctionnalités du prototype
- Diagnostic initial de 8 questions.
- Radar de 6 domaines et objectifs ajustables.
- Activités : quiz, réponse libre guidée, cas concret et esprit critique.
- Bibliothèque consultable.
- Progression et objectifs stockés localement (localStorage).
- Fonctionnement PWA avec cache hors ligne.

Limites assumées
- Le radar est une estimation pédagogique simple, pas une évaluation psychométrique.
- Les réponses libres ne sont pas corrigées par une IA : l'application affiche des repères d'auto-évaluation.
- Pas de génération quotidienne automatique ni de flux d'actualité analysé par IA.
- Pour connecter une IA, analyser des actualités en temps réel et synchroniser plusieurs appareils, il faudra un backend et une API sécurisée. Ne placez jamais une clé API dans les fichiers publics GitHub Pages.
