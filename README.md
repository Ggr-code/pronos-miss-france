# Pronos Miss France

Jeu de pronostics pour l'élection de Miss France 2027 (soirée du 12 décembre 2026), pensé pour le téléphone.

1. Chaque joueur choisit un pseudo.
2. Il compose son top 12 parmi les 31 candidates.
3. Après l'annonce du jury, il reçoit une première note sur 12.
4. Il choisit son top 5 parmi les 12 retenues et couronne sa favorite.
5. Au couronnement : résultat final sur 27 et classement des joueurs.

Barème : 1 point par Miss du top 12 trouvée, 2 points par finaliste du top 5 trouvée, 5 points si la favorite est élue.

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

## Pendant la soirée

En bas de la page, **Accès organisateur** ouvre une connexion Google. Avec le compte déclaré dans les règles, la régie apparaît :
cocher les 12 Miss retenues → **Publier le top 12 officiel**, puis attribuer les 5 places → **Publier le résultat final**.

Données des candidates : fiche TF1 Pro relayée par paillettes-et-mauvaise-foi.fr. Photos officielles : Sipa pour TF1.
