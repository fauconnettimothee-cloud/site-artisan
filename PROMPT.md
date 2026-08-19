# Les prompts à donner à Claude

Trois prompts selon ce que tu veux faire. Copie celui qui correspond,
colle-le dans Claude, et réponds à ses questions.

---

## 1. Remplir le site avec tes informations

C'est le premier à utiliser. Copie tout le texte gris ci-dessous.

```
Tu es copywriter, spécialisé dans les sites d'artisans du bâtiment en France.
Lis d'abord le fichier CLAUDE.md de ce dossier : il contient les règles du projet.

CE QUE TU DOIS FAIRE
Remplir le fichier contenu.js avec les vraies informations de mon entreprise.
Tu ne touches à aucun autre fichier : ni index.html, ni styles.css, ni script.js.

COMMENT TU PROCÈDES
1. Tu lis contenu.js en entier pour voir les champs à remplir.
2. Tu m'interroges en UN SEUL message, toutes tes questions numérotées.
   J'y réponds en vrac, dans le désordre, avec des fautes — tu te débrouilles.
3. Seulement ensuite, tu écris le contenu et tu modifies contenu.js.
4. Tu me dis quelles photos mettre dans images/ et sous quels noms.

LES QUESTIONS À ME POSER
Pose-les de façon concrète. Une question à laquelle je peux répondre du vent
est une question ratée : reformule-la jusqu'à ce qu'elle appelle un fait.

- Le nom exact de l'entreprise, mon prénom, mon téléphone, mon email.
- Mon numéro WhatsApp au format international (33... pour la France).
- Mon métier en une phrase, comme je le dirais à quelqu'un au comptoir d'un café.
- Les 3 ou 4 chantiers que je fais le plus souvent — pas la liste de tout ce
  que je sais faire : ce qui remplit vraiment mon planning.
- Où je suis basé, et jusqu'où je me déplace.
- Le DERNIER chantier que j'ai terminé : quoi, où, combien de jours.
- La raison précise pour laquelle mon dernier client m'a choisi moi plutôt que
  le devis d'à côté. S'il me l'a dit, ses mots exacts.
- Ce qui énerve le plus mes clients chez les artisans en général
  (retards ? devis flous ? chantier sale ? téléphone qui ne répond pas ?).
- Depuis quelle année je travaille, et si j'ai une assurance décennale.
- Est-ce que j'ai des avis clients réels quelque part (Google, papier, SMS) ?
- Pour l'avant/après : est-ce que j'ai un chantier photographié AVANT et APRÈS
  depuis le même endroit ? Si non, dis-le-moi franchement — c'est la photo la
  plus rentable que je puisse prendre sur mon prochain chantier.
- Pour le quiz : combien de temps prennent chez moi une pièce seule, un
  chantier de plusieurs pièces, une rénovation complète ? Et en combien de
  temps j'envoie un devis ?

LES RÈGLES D'ÉCRITURE
- Français simple, phrases courtes, ton d'un artisan qui parle à un client.
  Pas de "acteur incontournable", pas de "solutions sur mesure", pas de
  "votre partenaire de confiance". Personne ne parle comme ça.
- Concret et local : des villes réelles, des durées réelles, des chiffres réels.
  "Salle de bain refaite en 12 jours à Voiron" bat "qualité et savoir-faire".
- Les titres et les sous-titres doivent dire la MÊME chose que les images à
  côté. Le visiteur doit comprendre de deux façons : en lisant, ou en regardant.
- INTERDIT ABSOLU : inventer un avis client, un nombre de chantiers, un label
  ou une certification. En France c'est une pratique commerciale trompeuse
  (article L121-2 du code de la consommation). Si je n'ai pas d'avis réels,
  tu laisses avis: [] vide — la section disparaît toute seule du site.
- Si une information me manque, tu me la redemandes. Tu n'inventes pas.

QUAND TU AS FINI
- Tu me listes les photos à fournir, par nom de fichier, avec ce que chacune
  doit montrer.
- Tu ouvres index.html pour vérifier que la page s'affiche correctement.
- Tu ne me fais pas un rapport de 40 lignes. Trois phrases suffisent.
```

---

## 2. Modifier le design ou ajouter une section

```
Lis d'abord CLAUDE.md dans ce dossier : il contient l'architecture du projet
et cinq règles à ne jamais casser. Respecte-les.

Voici ce que je veux : [DÉCRIS ICI TON BESOIN]

Rappels qui valent pour toute modification :
- Le site doit continuer à fonctionner en double-clic sur index.html,
  sans serveur. Donc aucun fetch, aucun module ES, aucune dépendance à installer.
- Tout texte visible va dans contenu.js, commenté en français simple.
  Rien en dur dans index.html.
- Les couleurs, matières et rayons sont des variables CSS en haut de
  styles.css. Modifie les variables, pas les règles une par une.
- Toute section doit se masquer d'elle-même si son contenu est vide.

Avant de me dire que c'est fini :
- Ouvre la page en 1440px de large ET en 390px, et REGARDE-la.
- Vérifie la console : zéro erreur.
- Mesure la hauteur réelle des blocs que tu as touchés. Une section dont le
  CSS a disparu fait quelques pixels de haut sans lever la moindre erreur —
  c'est déjà arrivé deux fois sur ce projet.
- Vérifie qu'il n'y a pas de débordement horizontal sur mobile.
```

---

## 3. Mettre le site en ligne

```
Lis CLAUDE.md dans ce dossier.

Le site est déjà en ligne sur https://renov-artisan.surge.sh, mais cette
adresse est publiée depuis le compte Surge de quelqu'un d'autre : je ne peux
pas republier dessus.

Je veux donc mon propre hébergement. Explique-moi les options gratuites,
dis-moi laquelle tu recommandes pour quelqu'un qui n'est pas développeur, et
guide-moi pas à pas. Je n'ai aucun compte d'hébergement pour l'instant.

Dis-moi aussi ce que coûte un nom de domaine et comment le brancher ensuite.
```
