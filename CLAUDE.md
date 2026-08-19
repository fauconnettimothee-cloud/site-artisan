# Instructions pour Claude Code

Tu travailles sur le **site vitrine d'un artisan du bâtiment**. Lis ce fichier
en entier avant de modifier quoi que ce soit.

---

## Ce qu'est ce projet

Un site d'une seule page, en HTML/CSS/JavaScript pur. **Aucun framework, aucune
compilation, aucune dépendance à installer.** On double-clique sur `index.html`
et le site s'ouvre.

C'est une contrainte, pas un hasard : la personne qui possède ce site n'est pas
développeur. Elle doit pouvoir ouvrir le fichier, changer un mot, sauvegarder,
et voir le résultat. Tout ce qui casserait ça est à refuser.

---

## Les cinq règles à ne jamais casser

**1. Ça doit marcher en double-clic, sans serveur.**
Donc : jamais de `fetch()`, jamais de `import`/`export`, jamais de
`type="module"`. Les navigateurs bloquent ces appels sur les fichiers locaux et
la page devient blanche. Le contenu est chargé par une simple balise
`<script src="contenu.js">`, et c'est volontaire.

**2. Tout le contenu vit dans `contenu.js`, et nulle part ailleurs.**
Aucun texte visible ne doit être écrit en dur dans `index.html`. Si tu ajoutes
une section, ses textes vont dans `contenu.js`, commentés en français simple,
et le HTML ne porte que la structure. Le propriétaire du site ne doit jamais
avoir à ouvrir un fichier de code pour changer une phrase.

**3. Jamais de faux avis, de faux chiffres, de fausse certification.**
En France, un avis client inventé est une pratique commerciale trompeuse
(article L121-2 du code de la consommation). Le site est construit pour ça :
tant que la liste `avis` est vide, la section disparaît d'elle-même. Ne
« remplis » jamais une section vide avec du contenu plausible — laisse-la vide.

**4. Chaque image doit montrer ce que le texte annonce.**
Une photo de toiture sous le mot « cuisine » et le visiteur décroche. Avant de
brancher une image, ouvre-la et vérifie qu'elle correspond.

**5. Les sections vides se masquent toutes seules.**
`avis: []`, `questions: []`, `chantiers: []` → la section correspondante
disparaît du site. C'est le comportement voulu. Ne le contourne pas.

---

## Les fichiers

| Fichier | Rôle | Modifiable par le propriétaire ? |
|---|---|---|
| `contenu.js` | **Tous** les textes et images | Oui, c'est fait pour |
| `index.html` | Structure des sections | Non, code |
| `styles.css` | Apparence | Non, code |
| `script.js` | Moteur : lit `contenu.js`, remplit la page, gère les animations | Non, code |
| `mentions.html` | Mentions légales (obligatoires en France) | Oui, texte à compléter |
| `images/` | Photos | Oui, en gardant les noms de fichiers |

---

## Les sections, dans l'ordre

1. **Accueil** — photo animée avant/après, titre, sous-titre
2. **Barre d'action** — les deux boutons, sous la photo
3. **Avant / après** — 4 comparateurs numérotés, balayage automatique
4. **Quels travaux** — tuiles par pièce et par métier
5. **Quiz** — 4 questions, donne un repère de délai
6. **Avis** — témoignages clients
7. **Zone** — carte + questionnaire qui génère un message WhatsApp
8. **Contact** — téléphone, horaires, formulaire optionnel

---

## Comment fonctionnent les animations

**Les comparateurs avant/après** (accueil et section 3) : deux images
superposées, celle du dessus découpée par `clip-path`. Une boucle
`requestAnimationFrame` fait glisser la découpe, et l'utilisateur peut prendre
la main à la souris ou au doigt. Le balayage tourne **tout seul** : c'est
volontaire, l'effet doit se comprendre sans que le visiteur fasse quoi que ce
soit. Ne le transforme pas en simple curseur à tirer.

**Le questionnaire WhatsApp** : les réponses remplissent les `{accolades}` du
tableau `geo.message`, puis le tout part dans un lien `wa.me`. La question sur
la région s'adapte au pays choisi juste avant (`selon_pays`).

**Le parallaxe** est piloté en JavaScript, jamais par `position: fixed` — sur
iOS `fixed` est cassé, et deux bandes fixes se recouvrent l'une l'autre.

---

## Apparence

Deux polices Google Fonts : **Noto Serif Display** pour les titres,
**Lato** pour le texte et l'interface. Pour en changer, modifie les variables
`--f` et `--f-t` en haut de `styles.css` **et** la balise `<link>` dans
`index.html` — les deux, sinon la police ne se charge pas.

Les couleurs et les matières sont toutes des variables CSS en haut de
`styles.css` (`--gold`, `--paper`, `--glass-l`, `--glass-d`, `--r-m`…).
Modifie les variables, pas les règles une par une.

Une règle de matière à respecter : **ne jamais poser une surface translucide
claire sur une autre surface translucide claire** — le texte devient illisible.
Et ne pose pas de verre sombre translucide directement sous une photo
lumineuse : il capte la lumière et vire au gris sale.

---

## Avant de dire que c'est fini

Ce projet a déjà connu deux régressions invisibles : un nettoyage CSS trop
large avait effacé le style d'une section entière — les cadres photo faisaient
28 pixels de haut au lieu de 738, **sans aucune erreur dans la console**.

Donc, systématiquement :

1. Ouvre la page et regarde-la, en 1440px **et** en 390px de large.
2. Vérifie qu'il n'y a pas d'erreur dans la console.
3. **Mesure la hauteur réelle** des blocs que tu as touchés — une section
   invisible ne lève aucune erreur.
4. Vérifie que la page ne déborde pas horizontalement sur mobile.
5. Si tu as modifié le CSS avec une expression régulière, vérifie que les
   accolades sont équilibrées.

Un contrôle rapide, à lancer avec Playwright si tu l'as :

```js
// hauteur des blocs clés — aucun ne doit être quasi plat
['.ba__frame', '.tile', '.qz', '.temo__it', '#map', '.ct'].forEach(sel => {
  const el = document.querySelector(sel);
  console.log(sel, el ? Math.round(el.getBoundingClientRect().height) + 'px' : 'ABSENT');
});
// débordement horizontal
console.log('largeur doc', document.documentElement.scrollWidth);
```

---

## Mise en ligne

**Le site est déjà en ligne ici : https://renov-artisan.surge.sh**

Il est hébergé sur **Surge**, gratuitement. Le compte qui le publie
appartient à la personne qui a fabriqué ce site — donc **tu ne pourras pas
republier sur cette adresse** sans ses identifiants. Ce n'est pas un
problème : les fichiers t'appartiennent, tu peux les héberger où tu veux.

### Pour republier sur la même adresse (si tu as les identifiants Surge)

```bash
npm install --global surge   # une seule fois
surge . renov-artisan.surge.sh
```

Vérifie ensuite que la page répond vraiment : `curl -I https://renov-artisan.surge.sh`.
Surge répartit les domaines sur plusieurs serveurs et certains tombent en
panne ; si tu obtiens une erreur de connexion, republie sous un autre nom
(`surge . un-autre-nom.surge.sh`) plutôt que de chercher la cause.

### Pour héberger ailleurs (aucun compte requis)

Le site n'est que des fichiers statiques, sans serveur ni base de données.
N'importe quel hébergeur l'accepte :

- **Netlify Drop** — va sur `app.netlify.com/drop` et glisse le dossier
  dans la page. En ligne en dix secondes, sans créer de compte.
- **GitHub Pages** — gratuit si le code est sur GitHub.
- **Cloudflare Pages**, **Vercel**, ou n'importe quel hébergement mutualisé
  classique (OVH, Infomaniak…) : dépose les fichiers par FTP, ça marche.

Aucune configuration de serveur n'est nécessaire — pas de Node, pas de PHP,
pas de règle de réécriture.

Un vrai nom de domaine coûte une douzaine d'euros par an chez OVH ou Gandi.
Les fichiers appartiennent au propriétaire du site : il peut changer
d'hébergeur quand il veut, rien n'est verrouillé.

---

## Ce qui reste à faire

- Remplacer les photos d'exemple par de **vraies** photos de chantiers.
  Les deux plus rentables : le même chantier photographié **avant** et
  **après**, depuis exactement le même endroit.
- Remplir `mentions.html` (obligatoire pour tout site professionnel en France).
- Mettre les vrais délais dans les résultats du quiz.
- Ajouter les vrais avis clients, avec leur autorisation pour la photo.
- Brancher le formulaire de contact si souhaité : créer un formulaire gratuit
  sur formspree.io et coller l'adresse obtenue dans `contact.formulaire_url`.
