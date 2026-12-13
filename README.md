# Pronos Miss France

Jeu de pronostics pour l'élection de Miss France 2027 (soirée du 12 décembre 2026), pensé pour le téléphone.

1. Chaque joueur choisit un pseudo.
2. Il compose son top 12 parmi les 31 candidates (remarques et étoiles possibles sur chaque Miss).
3. Après l'annonce du jury : première note, puis il choisit 5 Miss parmi les 12 retenues.
4. Après l'annonce du top 5 : il classe les 5 finalistes, de la Miss France à la 4e dauphine.
5. Au couronnement : résultat final et classement des joueurs.

Barème (35 points) : 1 point par Miss du top 12 trouvée, 2 points par finaliste du top 5 trouvée,
puis sur le podium 5 points pour la bonne Miss France et 2 points par dauphine à la bonne place.

## Mise en ligne

Site statique servi par GitHub Pages depuis la branche `main` (fichier `index.html` + dossier `img/`).

## Brancher la partie partagée (Firebase)

Sans Firebase, la page fonctionne mais chaque joueur garde ses choix sur son téléphone, sans classement commun.

1. Sur https://console.firebase.google.com, crée un projet (Google Analytics inutile).
2. Dans **Paramètres du projet → Vos applications**, ajoute une application **Web** (icône `</>`), sans Hosting. Copie l'objet `firebaseConfig`.
3. **Authentication → Commencer**, puis dans **Mode de connexion** active **Anonyme** et **Google**.
4. **Authentication → Paramètres → Domaines autorisés** : ajoute `ggr-code.github.io`.
5. **Firestore Database → Créer une base de données**, en mode production, région `eur3 (europe-west)`.
6. **Firestore → Règles** : colle le contenu de `firestore.rules` en remplaçant `TON_EMAIL_GOOGLE` par l'adresse Google de l'organisateur, puis **Publier**.
7. Colle l'objet `firebaseConfig` dans `const FIREBASE` (fichier `index.html`), puis pousse. (Fait pour le projet `miss2026-95ee1`.)

## Pendant la soirée : la régie

Page organisateur : **https://ggr-code.github.io/pronos-miss-france/admin.html** (connexion Google avec le compte déclaré dans les règles).

1. **Top 12** : au début de l'annonce du jury, **Bloquer les votes du top 12**. Touche les 12 Miss retenues, puis **Valider le top 12** : chaque joueur reçoit sa première note et le top 5 s'ouvre.
2. **Top 5** : **Bloquer les votes du top 5** avant l'annonce, touche les 5 finalistes, puis **Valider le top 5** : nouvelle note et ouverture du podium.
3. **Podium** : **Bloquer les votes du podium** avant le couronnement, donne la place de chaque finaliste, puis **Publier le résultat final**.

Chaque étape peut être annulée (« Revenir à l'étape… »), et **Remettre la partie à zéro** efface tous les joueurs.

Le blocage est appliqué aussi par les règles Firestore : une fois bloqué, aucun joueur ne peut plus modifier son choix, même en contournant la page.
Un top complet compte même si le joueur n'a pas touché « Valider » avant le blocage.

Données des candidates : fiche TF1 Pro relayée par paillettes-et-mauvaise-foi.fr. Photos officielles : Sipa pour TF1.
