# Cap Expert · Pix+ Édu

Application web pour préparer le **volet 2 de la certification Pix+ Édu** (dossier et oral) aux niveaux **Avancé** ou **Expert**. Elle sert pendant un webinaire d'environ une heure, projetée par l'animatrice, puis seul, à son rythme.

Un seul fichier `index.html`, sans installation, sans compte, sans serveur.

## Ce que contient l'application

| Onglet | Pour quoi faire |
|---|---|
| Météo | Brise‑glace : choisir sa météo de préparation et un mot, dessiner en une minute. |
| Les niveaux | Comprendre l'escalier Initié → Expert, puis jouer à « Avancé ou Expert ? » à partir de la grille de descripteurs du jury. |
| Avancé ou Expert ? | Se positionner sur les 16 compétences du CRCN‑Édu (duel Avancé / Expert ou grille complète) et obtenir un verdict sur le niveau à viser. |
| Carte de preuves | Décrire jusqu'à 3 situations vécues, les relier aux compétences, repérer les manques, dessiner le dispositif. |
| Mon dossier | Checklist de 14 points et plan indicatif en 10 pages. |
| L'oral | Chrono 15 min + 30 min, questions d'entraînement tirées au sort par thème, trame de l'analyse critique. |
| Ma timeline | 8 étapes de janvier à juin, et la question « Allez‑vous passer l'oral cette année ? ». |
| Ma synthèse | Tout ce qui a été saisi, à copier ; sauvegarde et restauration des données. |

Le bouton **Mode projection** agrandit le texte pour l'écran partagé.

## Déroulé de webinaire proposé (≈ 55 min)

1. **0–8 min · Météo.** Chacun choisit sa météo et un mot ; l'animatrice colle les mots du chat dans « Le ciel du groupe ». Message clé : préparer dès maintenant, même sans certitude de passer cette année.
2. **8–18 min · Les niveaux.** L'escalier des niveaux, puis le jeu « Avancé ou Expert ? » (réponses dans le chat avant de cliquer).
3. **18–28 min · Avancé ou Expert ?** Chacun se positionne et lit son verdict.
4. **28–40 min · Carte de preuves.** Choisir la séance, relier les compétences, repérer les trous (traces, dynamique collective).
5. **40–50 min · L'oral.** La trame des 15 minutes, une ou deux questions tirées au sort, un volontaire répond.
6. **50–55 min · Ma timeline.** Les étapes jusqu'en juin, la question sur le passage de l'oral, le mail de suivi.

## Vos données

Sur GitHub Pages, **tout reste dans le navigateur de chaque personne** (stockage local). Rien n'est envoyé nulle part. Changer de navigateur ou d'appareil, ou vider les données du site, efface les saisies : l'onglet **Ma synthèse** permet de copier une sauvegarde et de la restaurer.

## Animer en direct avec Firebase (optionnel)

Sans réglage, la version GitHub Pages fonctionne en **mode personnel** : tout marche, sauf le direct. Avec la **Realtime Database** Firebase, vous retrouvez le direct pendant le webinaire, puis chacun garde l'application en mode personnel.

### Ce que permet le direct

- Vos participants flashent le QR code. Quand vous changez d'onglet, leurs écrans suivent (ils peuvent décocher « Suivre l'animatrice »).
- La météo et les mots du groupe arrivent en direct. Pendant le jeu « Avancé ou Expert ? », vous lancez la phrase, ils votent et vous révélez la réponse. La question d'oral tirée s'affiche chez tous.
- Vous voyez la vue du groupe : positionnements, verdicts et décompte du sondage.
- **Terminer le direct** : à la fin, ce bouton repasse tous les participants en mode personnel, et plus rien n'est envoyé. **Reprendre le direct** le relance.

### Réglage, une seule fois

1. **Configuration.** La configuration Firebase (Realtime Database) est déjà dans `index.html` (`FIREBASE_CONFIG`). Ces clés ne sont pas des secrets : ce sont les règles qui protègent la base.
2. **Règles.** Dans *Realtime Database → Règles*, ajoutez le nœud `capexpert` (fourni à part, il n'est **pas** dans ce dépôt car il contient le code de pilotage), puis publiez.
3. **Le jour du webinaire.** Ouvrez `https://votre-identifiant.github.io/cap-expert-pix-edu/?animatrice`, cliquez sur **Connexion animatrice** et saisissez le code de pilotage (une seule fois par appareil). En haut s'affiche « En direct · vous pilotez ». Les participants utilisent l'adresse normale (celle du QR code), sans compte. Pour ressaisir le code : `?animatrice&nouveaucode`.

Comme pour les autres applis, le code n'est jamais écrit dans la page : seules les règles de la base le connaissent.

Les données sont rangées sous `capexpert/g/webinaire0/…`. Le bouton « Effacer les réponses du groupe » (onglet Avancé ou Expert ?, en animatrice) ouvre une session vide (`webinaire1`, `webinaire2`…).

**Partagé pendant le direct, sans nom :** la météo et le mot, les votes du jeu, le positionnement et la réponse au sondage. **Reste sur l'appareil :** la carte de preuves, le dossier, les dessins, la timeline et la synthèse. Pensez à le dire aux participants. Effacez les réponses du groupe après la séance.

## Sans Firebase, ce qui ne marche pas sur GitHub Pages

| Fonction | Avec Firebase (ou artefact Claude) | GitHub Pages seul |
|---|---|---|
| Tous les onglets, saisies, dessins, chrono, synthèse | Oui | Oui |
| QR code pour rejoindre | Oui | Oui |
| Les écrans suivent l'animatrice | Oui | Non |
| Météos et mots du groupe en direct | Oui | Non : collez les mots du chat |
| Votes du jeu et « Révéler » | Oui | Non : réponses dans le chat |
| Vue du groupe et décompte du sondage | Oui | Non |

## Mettre en ligne sur GitHub Pages

1. Créer un dépôt sur GitHub (public pour un GitHub Pages gratuit), par exemple `cap-expert-pix-edu`.
2. Déposer les fichiers de ce dossier à la racine : `index.html`, `README.md`, `LICENSE`, `.nojekyll`. Sur le site GitHub : **Add file → Upload files**.
3. Aller dans **Settings → Pages**. Sous **Build and deployment**, choisir **Source : Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`. Enregistrer.
4. Après une à deux minutes, l'adresse s'affiche en haut de la page : `https://<votre-identifiant>.github.io/cap-expert-pix-edu/`.

L'application charge des ressources externes : les polices Google Fonts, la bibliothèque `qrcodejs` (cdnjs) et, si vous l'avez configuré, Firebase (gstatic.com). Sans elles, elle reste utilisable : les polices système sont utilisées et le lien remplace le QR code.

## Avertissements

- **Les questions d'oral sont des questions d'entraînement**, rédigées à partir des thèmes annoncés aux candidats. Ce ne sont pas des questions officielles du jury.
- La grille de descripteurs, les conseils et les thèmes de questions viennent du **document de cadrage du jury national (DNE/DGESCO, 26/08/2022, phase pilote)**. Il peut avoir évolué : le texte du CRCN‑Édu publié au Journal officiel et la fiche Pix+ Édu font foi.
- Le verdict « niveau à viser » est une aide à la réflexion, pas une prédiction du résultat. Le jury confirme le niveau obtenu au volet 1 ou certifie le niveau inférieur.
- Accompagnement : votre DANE ou DRANE.

## Licence

Code sous licence MIT (voir `LICENSE`). Les extraits du CRCN‑Édu et de la grille de descripteurs restent la propriété de leurs auteurs institutionnels.
