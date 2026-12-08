# AWA1 — CFF Collection

Une collection de trains suisses (Giruno, ICN, FV-Dosto). On parcourt les trains, puis on ouvre la fiche de l'un d'eux.

> Concept de présentation indépendant · Non affilié aux CFF. Visuels repris de la maquette « CFF Collection ».

## Prérequis

Node.js LTS, npm, éditeur de code et navigateur.

## Démarrage

1. Installer les dépendances : `npm install`
2. Terminal 1 : `npm run server` (API à `http://localhost:3001/api/items`)
3. Terminal 2 : `npm run dev` (ouvrir l'URL Vite affichée)

## API

| Route | Réponse |
|---|---|
| `GET /api/items` | Liste des 3 trains (id, code, nom, description, image) |

## Organisation

```
server/index.js                API Express (données des trains)
public/images/                 Images des trains
src/App.vue                    En-tête, page d'arrivée, liste, fiche d'un train, rideau
src/style.css                  Styles généraux et animations CSS
src/components/LogoCff.vue     Logo CFF en SVG inline, animé et paramétrable
src/components/HomeHero.vue    Page d'arrivée (Giruno)
src/components/HomeHero.css    Styles de la page d'arrivée
src/components/TrainCard.vue   Carte d'un train, apparition au scroll
docs/                          Captures pour les reviews
```

---

## S2 — Interactions CSS

### Interaction 1 — Survol d'une carte (transition)

- **Besoin :** montrer qu'une carte est cliquable, sans déplacer le reste de la page.
- **Déclencheur :** `:hover` (souris) et `:focus-visible` (clavier, touche Tab).
- **Effet :** le fond de la carte fonce légèrement et le train avance et grandit (`transform: translateX(-10px) scale(1.03)`).
- **Pourquoi une transition :** il y a deux états (normal / survolé). La transition adoucit le passage à l'aller et au retour, car elle est placée sur l'état de départ.
- **Pourquoi `transform` :** il ne recalcule pas la mise en page, donc rien d'autre ne bouge.

### Interaction 2 — Rideau rouge entre la liste et la fiche (@keyframes)

- **Besoin :** signaler clairement le changement de vue quand on ouvre un train ou qu'on revient à la collection.
- **Déclencheur :** clic ou touche Entrée sur une carte, ou sur « ← La collection ». Vue ajoute la classe `.run` et le CSS joue l'animation.
- **Effet :** le rideau monte, recouvre l'écran (la vue change à ce moment), puis repart par le haut.
- **Pourquoi des keyframes :** l'animation a 3 étapes (0 %, 50 %, 100 %). Une transition ne va que d'un état à un autre.
- **Robustesse :** les clics répétés pendant l'animation sont ignorés.

### Accessibilité

- Les cartes sont atteignables au clavier (`tabindex="0"`) et s'ouvrent avec Entrée.
- `prefers-reduced-motion` : plus aucun mouvement. Le train ne glisse plus, il n'y a plus de rideau et la vue change immédiatement. Les états finaux restent visibles.

### Test clavier

| Étape | Résultat attendu | OK |
|---|---|---|
| `Tab` jusqu'à la première carte | Le fond fonce, le train avance | ☐ |
| `Tab` / `Maj + Tab` | Le focus passe d'une carte à l'autre, dans l'ordre | ☐ |
| `Entrée` sur une carte | Le rideau rouge passe, la fiche du train s'affiche | ☐ |
| `Tab` puis `Entrée` sur « ← La collection » | Le rideau passe, retour à la liste | ☐ |

### Test « réduire les animations »

Windows : Paramètres → Accessibilité → Effets visuels → désactiver « Effets d'animation », puis recharger la page.

| Étape | Résultat attendu | OK |
|---|---|---|
| Survol d'une carte | Le fond change, le train est directement à sa position finale | ☐ |
| Clic sur une carte | Pas de rideau, la fiche s'affiche tout de suite | ☐ |

---

## S3 — SVG inline animé

### Le composant `LogoCff.vue`

- **Quoi :** le logo CFF (rectangle rouge + emblème blanc), écrit **inline** dans le template (`<svg>…</svg>`), dans un composant Vue dédié.
- **Rôle dans l'interface :** signature de la collection dans l'en-tête. À l'arrivée sur la page, l'emblème glisse dans le rectangle rouge, comme un train qui entre en gare. L'effet joue une seule fois, puis le logo reste immobile.
- **Pourquoi inline :** chaque forme est un élément du DOM. Le `<path class="logo-emblem">` peut être ciblé et animé en CSS, ce qui est impossible avec `<img src="logo.svg">`.

### Animation

- **Forme animée :** uniquement l'emblème (`.logo-emblem`). Le rectangle rouge ne bouge pas.
- **Technique :** `@keyframes arrive`, de `translateX(-120px)` + `opacity: 0` à `translateX(0)` + `opacity: 1`, en 1 s, une seule fois.
- **Pourquoi `@keyframes` :** il n'y a ni survol ni clic. L'animation doit démarrer seule au chargement, ce qu'une transition ne permet pas.
- **Unités :** dans un SVG, `-120px` est exprimé en unités de la `viewBox`, pas en pixels écran. Ce qui sort du cadre est coupé par le `<svg>`.

### Paramètres (props)

| Prop | Type | Défaut | Effet |
|---|---|---|---|
| `width` | Number | `160` | Largeur d'affichage en px (`<LogoCff :width="108" />` dans l'en-tête) |
| `compact` | Boolean | `false` | `true` : la `viewBox` cadre seulement l'emblème (carré rouge) |

### À quoi sert la `viewBox` ?

La `viewBox` fixe le **repère de coordonnées** du dessin : `x y largeur hauteur`.

- Ici, `viewBox="142.24 457.687 220.333 73.158"` cadre exactement le rectangle rouge.
- La largeur affichée (`width`) choisit seulement la taille à l'écran : le dessin reste net à toutes les tailles, ses coordonnées ne changent pas.
- Avec `compact`, la `viewBox` devient `240 457.687 122.573 73.158` : **même dessin, autre cadrage**.

### Captures avant / après

| Avant (logo statique) | Après (emblème animé) |
|---|---|
| ![Logo avant](docs/s3-avant.png) | ![Logo après](docs/s3-apres.png) |

### Accessibilité

- `role="img"` et `aria-label="Logo CFF"` : le logo est annoncé correctement par les lecteurs d'écran.
- `prefers-reduced-motion` : l'emblème est directement à sa place, sans glissement.

| Test | Résultat attendu | OK |
|---|---|---|
| Recharger la page | L'emblème glisse dans le rectangle rouge en 1 s, une seule fois | ☐ |
| Zoom à 400 % | Le logo reste parfaitement net | ☐ |
| « Réduire les animations » activé | L'emblème est directement à sa place | ☐ |

---

## S4 — Tween GSAP

### Le tween

Dans la fiche d'un train, le bouton **« ▶ Faire rouler »** fait arriver le train du fond de l'image : il suit l'angle de la photo, petit et loin au bord droit de l'image, puis grandit jusqu'à sa place, comme s'il roulait vers nous.

```js
const train = ref(null);   // relié à <img ref="train"> dans le template

function play() {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;

  gsap.fromTo(
    train.value,
    { xPercent: 40, y: -90, scale: 0.35, opacity: 0 },
    { xPercent: 0, y: 0, scale: 1, opacity: 1, duration: 1.4, ease: 'power2.out' }
  );
}
```

### Chaque paramètre

| Paramètre | Rôle |
|---|---|
| `gsap.fromTo()` | Impose le départ **et** l'arrivée : le tween se rejoue à chaque clic (avec `gsap.to()`, un 2e clic ne ferait rien, le train étant déjà arrivé) |
| `train.value` | La cible : l'image du train, récupérée avec un `ref` Vue (pas de `querySelector`) |
| `{ xPercent: 40, y: -90, scale: 0.35, opacity: 0 }` | Départ : au bord droit de l'image (`xPercent: 40` = 40 % de la largeur de l'image, quelle que soit la taille de l'écran), un peu plus haut, petit (35 %), invisible |
| `xPercent: 0, y: 0, scale: 1, opacity: 1` | Arrivée : à sa place, taille normale, visible |
| `duration: 1.4` | Durée en secondes (en GSAP 3, la durée est une propriété, plus le 2e argument) |
| `ease: 'power2.out'` | Rapide au départ, freine à l'arrivée, comme un train qui entre en gare |

- **Déclencheur :** clic sur le bouton (`@click="play"`), ou touche Entrée / Espace au clavier puisque c'est un `<button>`.
- **Propriétés animées :** `transform` (via `xPercent`, `y`, `scale`) et `opacity`, qui ne recalculent pas la mise en page.
- **Clics répétés :** chaque clic relance le tween depuis le départ imposé, sans bug.
- **Reduced motion :** si « réduire les animations » est activé, le train reste à sa place.

### Pourquoi GSAP plutôt que CSS ici ?

Le mouvement est **décidé par le code**, au moment du clic, et doit pouvoir être **rejoué à chaque clic**. En CSS, il faudrait retirer puis remettre une classe (comme pour le rideau du S2), ce qui est plus fragile. Avec GSAP, un seul appel `fromTo()` suffit. Pour un simple survol, le CSS reste le bon choix (S2).

### Test

| Étape | Résultat attendu | OK |
|---|---|---|
| Ouvrir une fiche, cliquer « ▶ Faire rouler » | Le train arrive du fond en grandissant et freine à sa place | ☐ |
| Cliquer plusieurs fois rapidement | Le tween repart du début, sans bug | ☐ |
| `Tab` jusqu'au bouton, puis `Entrée` | Même effet qu'au clic | ☐ |
| « Réduire les animations » activé | Le train ne bouge pas | ☐ |

---

## S5 — Timeline GSAP

### La timeline

Le bouton **« ▶ Faire rouler »** lance désormais une **timeline** (`gsap.timeline()`), pas un seul tween. Trois étapes, dans cet ordre : le train sort à gauche → il revient du fond → le nom réapparaît. Ordre choisi pour raconter un départ puis une arrivée, avec le titre qui confirme la fin du mouvement.

```js
let tl = null;   // empty timeline kept in a variable

function play() {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
  if (!train.value || !title.value) return;

  if (!tl) {
    tl = gsap.timeline({ paused: true });

    // Step 1 — train exits left (duration 0.55: snappy but readable)
    tl.to(train.value, { xPercent: -110, opacity: 0, duration: 0.55, ease: 'power2.in' });
    tl.to(title.value, { opacity: 0, y: -12, duration: 0.35, ease: 'power1.in' }, 0);

    // Step 2 — train returns from the background
    // '-=.2' starts this tween 0.2s before the previous one ends → overlap, less dead air
    tl.fromTo(
      train.value,
      { xPercent: 40, y: -90, scale: 0.35, opacity: 0 },
      { xPercent: 0, y: 0, scale: 1, opacity: 1, duration: 1.4, ease: 'power2.out' },
      '-=.2',
    );

    // Step 3 — name reappears (position parameter)
    // '-=0.35': title fades in near the end of the arrival so both feel linked
    tl.fromTo(
      title.value,
      { opacity: 0, y: 16 },
      { opacity: 1, y: 0, duration: 0.45, ease: 'power2.out' },
      '-=0.35',
    );
  }

  tl.restart();   // replayable: every click restarts from the beginning
}
```

### Que change `-=.2` dans la séquence ?

Sans `-=.2`, l'étape 2 commence **après** la fin de l'étape 1 : il y a un trou. Avec `-=.2`, elle démarre **0,2 s avant** la fin de l'étape précédente : les deux tweens se chevauchent un peu, la séquence est plus fluide.

### Choix de timing (2–3)

| Choix | Pourquoi |
|---|---|
| Sortie en `0.55 s` | Assez courte pour rester dynamique, assez longue pour lire le départ |
| `'-=.2'` entre sortie et retour | Chevauchement léger : moins de temps mort entre les étapes |
| `'-=0.35'` pour le nom | Le titre réapparaît près de la fin de l'arrivée, lié au train qui freine |

### Robustesse

- **Clics répétés :** `tl.restart()` rejoue depuis le début, sans empiler de timelines.
- **Changement de vue :** la timeline est tuée (`kill`) en ouvrant / quittant une fiche, pour ne pas animer un ancien DOM.
- **Clavier :** vrai `<button>` → Entrée / Espace fonctionnent.
- **Reduced motion :** si « réduire les animations » est activé, `play()` ne lance rien.

### Test

| Étape | Résultat attendu | OK |
|---|---|---|
| Cliquer « ▶ Faire rouler » | Sortie à gauche → retour du fond → nom réapparaît | ☐ |
| Cliquer une 2ᵉ fois tout de suite | La timeline repart du début, sans bug | ☐ |
| `Tab` puis `Entrée` sur le bouton | Même effet qu'au clic | ☐ |
| « Réduire les animations » activé | Aucun mouvement | ☐ |

---

## S6 — Animation au scroll

### L'effet

Dans la section « Trois signatures. Une collection. », chaque carte de train est d'abord invisible et placée 40 px plus bas. Quand elle entre dans l'écran, elle apparaît en montant (0,7 s).

**Pourquoi ici ?** La page d'arrivée occupe tout le premier écran : les cartes sont plus bas. Les faire apparaître une par une pendant le défilement montre à l'utilisateur qu'il arrive dans la collection et attire l'œil sur chaque modèle, sans gêner la lecture.

### Le code (`src/components/TrainCard.vue`)

```js
onMounted(() => {
  observer = new IntersectionObserver(([entry]) => {
    if (entry.isIntersecting) {
      visible.value = true;
      observer.disconnect();
    }
  }, { threshold: 0.2 });

  observer.observe(card.value);
});

onUnmounted(() => observer.disconnect());
```

- **`IntersectionObserver`** : le navigateur prévient quand la carte entre dans l'écran. Pas besoin d'écouter l'événement `scroll` (qui se déclenche des dizaines de fois par seconde).
- **`threshold: 0.2`** : l'effet part quand 20 % de la carte est visible, pour qu'on la voie vraiment arriver.
- **`visible`** : un `ref` Vue qui ajoute la classe `.visible` ; le mouvement lui-même est une transition CSS (`opacity` + `transform`) dans `style.css`.
- **Une seule fois** : `observer.disconnect()` juste après l'apparition, la carte ne se recache pas.

### Nettoyage

Chaque carte crée son observer dans `onMounted` et le coupe dans `onUnmounted`. Quand on ouvre une fiche, les cartes quittent la page : plus aucun observer ne reste actif.

### Sans mouvement

Avec « réduire les animations » (`prefers-reduced-motion`), le CSS force `opacity: 1` et `transform: none` sur `.card.reveal` : les cartes sont visibles tout de suite, tout le contenu reste consultable.

### Test

| Étape | Résultat attendu | OK |
|---|---|---|
| Descendre jusqu'à la collection | Chaque carte apparaît en montant | ☐ |
| Cliquer une carte, ou `Tab` puis `Entrée` | La fiche s'ouvre comme avant | ☐ |
| Revenir à la collection | Les cartes réapparaissent | ☐ |
| « Réduire les animations » activé | Cartes visibles directement, aucun mouvement | ☐ |

---

## Journal des changements

- **S2**
  - Style de la maquette (police Arial, couleurs CFF).
  - Données des 3 trains dans l'API et images dans `public/images/`.
  - Interaction 1 : survol et focus des cartes (transition sur le fond et le train).
  - Vue détail d'un train.
  - Interaction 2 : rideau rouge `@keyframes` entre la liste et la fiche.
  - Prise en charge de `prefers-reduced-motion`.

- **S3**
  - Composant `LogoCff.vue` : logo en SVG inline, props `width` et `compact`.
  - Animation de l'emblème au chargement (`@keyframes arrive`).
  - Page d'arrivée `HomeHero.vue` (mot « GIRUNO », train, barre du bas) avec son CSS dans `HomeHero.css`.
  - En-tête avec le logo, section « Trois signatures. Une collection. ».

- **S4**
  - Installation de GSAP (`npm install gsap`).
  - Bouton « ▶ Faire rouler » dans la fiche : tween `gsap.fromTo()` sur l'image du train, ciblée par un `ref`.

- **S5**
  - Timeline GSAP (`gsap.timeline()`) sur « ▶ Faire rouler » : sortie → retour du fond → nom.
  - Rejouable avec `restart()`, respect de `prefers-reduced-motion`, commentaires de timing.

- **S6**
  - Composant `TrainCard.vue` : la carte d'un train sort de `App.vue` (prop `item`, événement `open`).
  - Apparition des cartes au scroll avec `IntersectionObserver`, nettoyage dans `onUnmounted`.
  - Sans mouvement : cartes visibles directement avec `prefers-reduced-motion`.

## Sources et usages d'IA

- Maquette « CFF Collection » (code et images) générée avec ChatGPT.
- Exercices du cours : 01-css-transform, 02-css-keyframes.
- Claude (Anthropic) : aide à la mise en place du jalon S2, étape par étape (concrettement a lu le PPTX et ma donner une liste des taches) il a aussi aider pour le .md.
- Logo : reproduction du logo SBB CFF FFS (marque des Chemins de fer fédéraux suisses), redessinée à la main en SVG. Projet de cours, non affilié aux CFF.
- Exercices du cours : 03-svg, 04-svg-animation, 08-svg-vue.
- Claude (Anthropic) : aide pour le jalon S3 (nettoyage du SVG, composant Vue, animation, page d'arrivée, README).
- Exercices du cours : 05-gsap-tween, 09-gsap-vue. Bibliothèque GSAP 3 (gsap.com).
- Claude (Anthropic) : aide pour le jalon S4 (tween, README).
- Exercices du cours : 06-gsap-timeline (diapos 13–14).
- Cursor / Composer : aide pour le jalon S5 (timeline, restart, README).
- Exercice du cours : 07-scroll (IntersectionObserver).
- Claude (Anthropic) : aide pour le jalon S6 (composant TrainCard, observer, README).
