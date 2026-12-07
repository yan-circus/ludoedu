# LudoEdu — plateforme de jeux pédagogiques

Repo GitHub : `yan-circus/ludoedu`.
Firebase project : `ludoedu-fea1d` (Firestore + Auth + Storage).
Stack : HTML/CSS/JS vanilla, pas de build system, scripts chargés via `<script>` dans l'ordre.

## Structure du repo

```
shared/                  ← code partagé entre tous les jeux
cliconvocabulary/        ← jeu 1 : vocabulaire anglais (images + marqueurs)
calcnplay/               ← jeu 2 : calcul mental (en cours)
```

---

## shared/ — fichiers partagés

### shared/firebase-core.js
Initialise Firebase, expose les globaux `auth`, `db`, `_currentUser`, `_authResolved`.
- Appelle `window.onAuthChanged(user)` à chaque changement d'état auth.
- `_authResolved` passe à `true` dès que Firebase a résolu l'état auth (utile pour le
  chargement dynamique de scripts : après avoir défini `window.onAuthChanged`, tester
  `if (_authResolved) window.onAuthChanged(_currentUser)` pour éviter la race condition).
- **Doit être chargé avant tout fichier service.**
- Ne charge pas Firebase Storage (chargé uniquement par les pages qui en ont besoin).

### shared/platform-methods.js
Définit `_platformMethods` (global). Requiert `firebase-core.js` avant, `GAME_ID` défini
dans le service du jeu, `GAME_CONFIG.game_id` pour les méthodes progress.

**Auth** : `getUser`, `signIn`, `signOut`, `signInWithGoogle`, `signUp`, `resetPassword`,
`reauthWithPassword`, `reauthWithGoogle`, `getSupervisorProvider`

**Profils** : `getProfiles`, `createChildProfile`, `updateProfileAvatar`,
`updateDeniedLevels`, `updateShowLockedSetting`, `updateSupervisorSettings`, `getUserAccount`

**Familles/Niveaux** (filtrent par `GAME_ID`) : `getFamilies`, `getLevels(familyId)`,
`getLevelById(levelDocId)`, `getAllLevels`

**Types de jeu** : `getGameTypes()` — fetches `game_types` where `game_id == GAME_ID`, triés par `order`

**Progress/Scores** (utilisent `GAME_CONFIG.game_id` comme slug) : `getProgress`,
`updateProgress`, `saveScore`, `getProgressForProfiles`

### shared/index.js
**Page d'accueil générique pour tous les jeux.** Construit tout le DOM dans `<div id="app">`,
gère : profils, familles/carousel, grille de niveaux, modes, difficulté, scores, aide, auth.

**Requiert** : `GAME_CONFIG` (game-config.js), `gameService` (firebase-service.js).

**Configure via `GAME_CONFIG` :**
```js
GAME_CONFIG.name          // ex: 'CliConVocabulary'
GAME_CONFIG.modes         // [{slug, id, icon, label, chrono_s, audio_required, score_tracking}]
GAME_CONFIG.difficulties  // [{id, label}] — utilisé si ui.difficulty
GAME_CONFIG.ui = {
  level_display:  'thumbnail' | 'list',
  audio:          bool,   // affiche le toggle son
  chrono:         bool,   // affiche le toggle chrono
  difficulty:     bool,   // affiche la barre de difficulté
  access_control: bool,   // affiche le lien "Niveaux autorisés" (access.html)
  item_label:     string, // label au singulier pour le compteur footer (ex: 'mot', 'question')
  mobile_options_panel: bool, // téléphone : son/aide/scores DÉPLACÉS (pas copiés) dans un
                              // panneau ouvert par un bouton ☰ flottant en bas à gauche
}
GAME_CONFIG.help_sections  // [{title, text}] — contenu du panneau Aide
```

**Requiert aussi `gameService.getItemCount(levelDocId)`** → nombre d'items du niveau (pour le footer).

**localStorage** : clés préfixées par `GAME_CONFIG.game_id` (ex: `cliconvocabulary-mode`).

**`VERSION`** : constante dans ce fichier, à incrémenter à chaque push.

### shared/editor-platform-methods.js
Définit `_editorPlatformMethods` et deux helpers async. Requiert `firebase-core.js` avant.

- `_editorNextFamilyId()` → prochain id entier auto-incrémenté pour `level_families`
- `_editorNextLevelId()` → prochain id entier auto-incrémenté pour `levels`
- `_editorPlatformMethods.updateLevelMeta(levelDocId, fields)` → update Firestore générique

À charger dans **toutes** les pages éditeur (manager et éditeur de contenu).

### shared/editor_manager.html + editor_manager.js + editor_manager.css
**Page browser commune à tous les jeux.** Gère : familles, niveaux, meta panel, modal
nouveau niveau. Aucune logique spécifique au jeu.

**Fonctionnement :** charge les scripts dynamiquement selon `?game=` dans l'URL.
Séquence de chargement (async/await) :
```
firebase-core.js → platform-methods.js → editor-platform-methods.js
→ ../${game}/editor-firebase-service.js → editor_manager.js
```
Pas de `game-config.js` (non nécessaire pour le manager).

**Utilise `window.editorService`** qui doit exposer :
```js
{
  GAME_NAME,          // string — affiché dans le titre
  DIFFICULTIES,       // [{id, label}] — pour les selects
  GAME_ID,            // entier
  getFamilies(),      // depuis _platformMethods
  getLevels(famId),   // depuis _platformMethods
  signOut(),          // depuis _platformMethods
  createFamily(name),
  deleteFamily(familyDocId),
  createLevel(familyId, familyUuid, name, difficulty, notes),
  deleteLevel(levelDocId),
  updateLevelMeta(levelDocId, fields),  // depuis _editorPlatformMethods
}
```

**Navigation :** clic "Éditer le contenu" → `../${game}/editor.html?level=${docId}`

**Lien depuis un jeu :** `../shared/editor_manager.html?game=cliconvocabulary`

---

## Firestore — structure des collections

```
users/{uid}                        → compte (email, profile_ids[], role)
profiles/{id}                      → profil joueur (avatar, denied_levels, supervisors…)
  scores/{autoId}                  → session de jeu (game_id, level_id, score, stars…)
  progress/{game_slug}             → meilleurs scores (best_scores{}, best_points{})
level_families/{docId}             → famille (game_id, name, id, uuid)
levels/{docId}                     → niveau (game_id, family_id, name, title, difficulty,
                                     notes, valid, item_count…) + champs spécifiques au jeu
  words/{docId}                    → sous-collection CliConVocabulary uniquement
games/{id}                         → métadonnées jeu
game_types/{id}                    → types de jeu (game_id, id, slug, name, icon, order,
                                     chrono_s, audio_required) — à enrichir via seedGameTypes
```

### Registre des GAME_ID

| GAME_ID | Slug              | Jeu                          |
|---------|-------------------|-------------------------------|
| 2       | cliconvocabulary  | CliConVocabulary — Anglais   |
| 3       | calcnplay         | CalcNPlay                    |
| 4       | cliconvocabulary  | CliConVocabulary — Allemand  |
| 5       | cliconvocabulary  | CliConVocabulary — Italien   |

CliConVocabulary est multilangue : un `game_id` par langue, résolu via `?lang=` dans
`cliconvocabulary/langs.js` (`VOCAB_LANGS`). Voir la section CliConVocabulary ci-dessous.

---

## CliConVocabulary (dossier cliconvocabulary/)

**game_id : `2` (anglais), `4` (allemand), `5` (italien) — slug : `'cliconvocabulary'`** — jeu complet et
fonctionnel, multilangue.

### langs.js
Doit être chargé en premier (avant `game-config.js`/`firebase-service.js`/
`editor-firebase-service.js`), y compris dans les séquences dynamiques
(`shared/editor_manager.html`, `shared/dashboard.js` — chargement silencieusement ignoré
si absent, pour ne pas casser les autres jeux).
```js
VOCAB_LANGS = [ {game_id:2, code:'en', label:'Anglais'}, {game_id:4, code:'de', label:'Allemand'},
                {game_id:5, code:'it', label:'Italien'} ]
VOCAB_LANG  = VOCAB_LANGS.find(l => l.code === (?lang= dans l'URL, défaut 'en'))
```
`GAME_ID` dans `firebase-service.js`/`editor-firebase-service.js` vaut `VOCAB_LANG.game_id`
(plus une constante en dur). **Pour ajouter une langue** : ajouter une entrée à
`VOCAB_LANGS` (avec un `game_id` libre), créer les niveaux via `editor.html?lang=<code>`,
ajouter le lien sur la page d'accueil racine (`/index.html`).

### game-config.js
```js
GAME_CONFIG.game_id = 'cliconvocabulary'
GAME_CONFIG.name    = 'CliConVocabulary'
GAME_CONFIG.modes   = [ learning(0), findword(1), chooseword(2), typeword(3), listenclick(4), listentype(5) ]
GAME_CONFIG.ui      = { level_display:'thumbnail', audio:true, chrono:true, difficulty:false,
                        access_control:true, item_label:'mot', mobile_options_panel:true }
// Backward compat game.js :
GAME_CONFIG.game_types = { learning:0, findword:1, chooseword:2, typeword:3, listenclick:4, listentype:5 }
GAME_CONFIG.chrono_s   = { findword:8, chooseword:5, typeword:20, listenclick:5, listentype:20 }
ICONS.speaker : SVG inline
```

### firebase-service.js
`window.gameService = { ..._platformMethods, GAME_ID:2, getWords(levelDocId), getWordCount(levelDocId), getItemCount(levelDocId) }`

### editor-firebase-service.js
`window.editorService = { ..._platformMethods, ..._editorPlatformMethods, GAME_ID:2, GAME_NAME:'CliConVocabulary', DIFFICULTIES, … }`
Méthodes spécifiques : `createFamily`, `deleteFamily` (+ sous-coll. words), `createLevel`
(champs image/marqueurs), `deleteLevel` (+ sous-coll. words), `getWords`, `saveWords`,
`uploadAudio`, `uploadImage`, `deleteImage`, `seedVocabularyGame`.
Storage initialisé en lazy via `_storage()` pour ne pas crasher dans editor_manager.html.
Auth aliases : `getProvider()`, `reauthPassword(pw)`, `reauthGoogle()`.

### index.html
Thin wrapper : charge `game.css` + Firebase SDKs + `game-config.js` + `shared/index.js`.
Contient uniquement `<div id="app"></div>` — tout le DOM est construit par `shared/index.js`.

### game.html + game.js
Modes : `learning`, `findword`, `chooseword`, `typeword`, `listenclick`, `listentype`.
Lit params URL : `level`, `mode`, `speed`, `seconds`, `audio`, `avatar`, `player`, `profile`.
Appelle `gameService.getWords`, `saveScore`, `updateProgress`.
**`VERSION`** à incrémenter à chaque push — affiché en bas à droite de game.html (`.version-display`, à gauche du bouton plein écran).

**Comportements audio notables :**
- `stopCurrentAudio()` — helper qui fait `pause()` + `src=''` pour libérer la ressource
- `typeword`/`chooseword` : attend la fin de l'audio avant d'afficher la question suivante (`_afterAnswer` avec `waitAudio=true`)
- `listentype` : audio joué, marqueur de la réponse **caché** pendant la question (sinon il donne la réponse) ; il n'est montré qu'en cas d'erreur. Audio stoppé dès validation, **pas** rejoué
- `listenclick` : même comportement que `listentype` pour le chrono (attend la fin audio avant de démarrer)
- `learning` : séparateur `→` entre mot anglais et traduction française (desktop ; masqué sur téléphone).
  Liste triable (`_learnSort {key, asc}`) : bouton ↑/↓ = ordre du niveau (index dans `allWords`,
  `getWords` trie par `order`), bouton A↑/A↓ = alphabétique. Défaut : ordre du niveau croissant.

Bouton en haut à gauche (`.game-stop-btn`) : ✕ « Fermer » dans **tous** les modes, apprentissage
compris → retour à la sélection des niveaux (`_homeHref()`, garde `?lang=`).

### Adaptation téléphone (≤ 750 px, portrait)

Règle : chaque adaptation mobile ne s'applique **qu'au téléphone** — desktop et tablette
inchangés — sauf exception demandée explicitement. On reste en **portrait**.

**CSS** : toutes les règles mobile sont **à la fin** de `cliconvocabulary/game.css`, dans des
blocs `@media (max-width: 750px)` (placés avant les règles de base, elles étaient écrasées).
Un bloc pour l'accueil, puis un bloc pour la page de jeu : règles communes sans préfixe, puis
sous-sections par mode préfixées `.mode-<slug>` (`game.js` ajoute `mode-<MODE>` sur `<body>`).

**Accueil** (`shared/index.js` + game.css) : header sur 1 ligne (gauche : type de jeu en icône
seule, chrono ; droite : 🏠, avatar rond sans nom), panneau ☰ (`ui.mobile_options_panel`),
textes d'aide masqués, footer réduit à une fine bande de débogage, `overflow-x: clip` sur le
carrousel des familles (sinon la page s'élargit et les éléments `position: fixed` sortent).

**Page de jeu — commun à tous les modes :**
- Header en grille 2 lignes : ligne 1 = ✕ · score (centré, 70 %, bleu clair) · vies 60 % +
  avatar sans nom ; ligne 2 = zone de question + compteur `#game-counter`, **déplacé** en JS de
  l'image vers le header (revient dans l'image au-delà de 750 px). Textes d'indice masqués.
- Zoom de l'image (`_zoom*`) : pincement 2 doigts, glissement 1 doigt, molette (test sur ordi).
  Seule l'`<img>` est transformée, les marqueurs sont redessinés à une taille proportionnelle
  à la largeur affichée (`marker_size × largeur × zoom / ZOOM_REF_WIDTH`), min visuel 4 px,
  rayon cliquable min 16 px ; un geste > 8 px n'est pas un clic.
  `_zoomReset()` = zoom par défaut (image sur toute la hauteur), à chaque question ;
  `_zoomReveal(idx, instant)` = fait glisser l'image pour amener un marqueur à ≥ 15 % du bord.
  **Piège** : tout calcul de zoom/position de marqueurs doit se faire **après** la mise en
  place complète de la question (header, clavier, liste d'apprentissage), sinon décalage.
- Bonne réponse montrée et recentrée en cas d'erreur ou de temps écoulé.
- Clavier AZERTY à la largeur de l'écran (touches à 1/10e de la ligne, ⌫ = 1,5 touche) ;
  cases de réponse à 60 %. La touche de la lettre **attendue** a une zone de détection
  invisible agrandie (`KB_EXPAND`, détection dans `resolveKey`) ; la touche **retenue**
  s'allume (`.kb-pressed`), `:active` est neutralisé.
- Mauvaise réponse tapée (typeword/listentype) : bonne réponse en rouge au centre de l'image
  (`.answer-overlay`, retiré dans `nextQuestion`), la réponse tapée reste dans le header.

**Par mode :**
- `chooseword` : 3 choix côte à côte sur la ligne 2.
- `listentype` : image recentrée à chaque question sur le point de la réponse (non activé).
- `learning` : liste de mots à largeur minimale (largeur du mot le plus large, compteur
  « N mots » masqué) ; mots > 10 caractères dans une fenêtre de `10ch` (`.learn-word-long`,
  `--len`) qui ne **défile** que lorsque le mot est sélectionné. Header : français au centre
  de la ligne 1 (cellule du score, masqué dans ce mode), anglais en ligne 2, pas de flèche.
  Zoom par défaut recalculé à la fin de `setupLearning()` ; clic sur un mot de la liste →
  `_zoomReveal`.

**Tester** : Chrome, clic droit → Inspecter, mode appareil. Le cache trompe : vérifier la
`VERSION` affichée dans la console.

### editor.html + editor.js
**Éditeur de contenu uniquement** (marqueurs, mots, image, audio).
Reçoit `?level=levelDocId` depuis l'URL (navigué depuis editor_manager).
Auth : si non connecté → redirige vers `../shared/editor_manager.html?game=cliconvocabulary`.
Bouton "← Retour" → `history.back()`.
Charge : `../shared/editor_manager.css` + `editor.css` (styles spécifiques).

### access.html + access.js
Gestion accès niveaux par le superviseur.

---

## CalcNPlay (dossier calcnplay/)

**game_id : `3` — slug : `'calcnplay'`** — jeu de calcul mental, complet et fonctionnel.

### game-config.js
```js
GAME_CONFIG.game_id = 'calcnplay'
GAME_CONFIG.name    = 'CalcNPlay'
GAME_CONFIG.modes   = [ { slug:'calcul', id:0, icon:'🧮', label:'Calcul mental',
                          speed_levels:[ {level:0,label:'Sans chrono',seconds:0},
                                         {level:1..5, ..., seconds:13→1.5} ],
                          audio_required:false, score_tracking:true } ]
GAME_CONFIG.ui      = { level_display:'thumbnail', audio:false, difficulty:false,
                        access_control:false, item_label:'question' }
GAME_CONFIG.score3_per_question = 500   // seuil pts/question pour la 3e étoile
GAME_CONFIG.help_sections = [ ... ]
// Backward compat game.js :
GAME_CONFIG.game_types = { calcul:0 }
```
Différences notables avec CliConVocabulary : le chrono est géré **par mode** via un
tableau `speed_levels` (pas de `chrono_s` global ni de champ `ui.chrono`) ; pas de
`GAME_CONFIG.difficulties` global — la difficulté est un tableau `difficulties[]` porté par
chaque niveau (Firestore), et `ui.difficulty` vaut `false` (pas de barre de difficulté sur
l'accueil).

### firebase-service.js
`window.gameService = { ..._platformMethods, GAME_ID:3, getItemCount(levelDocId) }`
`getItemCount` retourne le nombre de questions (mode `list`) ou `null` (mode `computed`,
compte dynamique).

### editor-firebase-service.js
`window.editorService = { ..._platformMethods, ..._editorPlatformMethods, GAME_ID:3, GAME_NAME:'CalcNPlay' }`
- `createFamily(name)` — id auto-incrémenté, `uuid: cnp-fam-{id}-{ts}`
- `createLevel(familyId, familyUuid, name, difficulties=[], notes='', source='standard', ownerUid=null, isPrivate=true)` —
  signature étendue par rapport au contrat générique de `editor_manager` (`difficulties`
  est un **tableau**, plus `source`/`owner_uid`/`private` pour le système niveaux
  standard/perso/tiers). Niveau créé avec `valid:false`, `rules:null`.
- `deleteFamily` (+ niveaux liés en cascade), `deleteLevel`
- Auth aliases : `getProvider()`, `reauthPassword(pw)`, `reauthGoogle()`

### formats.json
Templates de questions pour le mode `computed` : `default` (résultat inconnu),
`find_op1_q`/`find_op2_q` (terme inconnu, écriture `= ?`), `find_op1_dots`/`find_op2_dots`
(même chose, style `...`). Chaque entrée : `{id, label, template, placeholder_display, answer_key}`.

### editor.html + editor.js
Éditeur de niveaux complet. Un niveau (`rules`) a deux modes exclusifs :
- `mode:'computed'` — génération procédurale : `a`/`b` (`min`, `max`, `coef`),
  `operators[]`, `result{min,max}`, `format_id` (référence `formats.json`). Aperçu formule
  live (`_renderFormulaPreview`), génération d'exemples (`generateExamples`), zone de test
  interactive au clavier (`_nextTestQuestion`/`_validateTestAnswer`).
- `mode:'list'` — questions saisies à la main (`list.questions[]`).

`_defaultRules()` initialise un niveau vierge en mode `computed`, opérateur `+`, bornes 1–10.

### index.html
Thin wrapper identique à CliConVocabulary — tout géré par `shared/index.js`.

### game.html + game.js
Jeu façon "puzzle qui tombe" : les questions apparaissent et descendent dans
`#question-layer`, au-dessus d'un fond (`#bg-layer`) ; chaque bonne réponse révèle une
pièce de `#puzzle-layer`. Réponse saisie via numpad (`#numpad`), qui remplit des slots
(`_buildSlots` / `_typedAnswer` / `_expectedAnswer`).
Lit params URL : `level`, `mode` (`calcul`), `speed`, `seconds`, `avatar`, `player`, `profile`.
`MAX_LIVES = 3`. Étoiles (`_computeStars`) : ★ = partie terminée, ★★ = sans perdre de vie,
★★★ = sans perdre de vie + chrono actif (`SPEED > 0`).
Sauvegarde via `gameService.saveScore` + `updateProgress` (`game_type_id` résolu depuis
`GAME_CONFIG.game_types[MODE]`).
**`VERSION`** (actuellement `v0.2.3`) à incrémenter à chaque push — même convention que
CliConVocabulary.

---

## Ordre de chargement — pages index (thin wrapper)

```html
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
<script src="game-config.js"></script>
<script src="../shared/firebase-core.js"></script>
<script src="../shared/platform-methods.js"></script>
<script src="firebase-service.js"></script>
<script src="../shared/index.js"></script>
```

## Ordre de chargement — game.html

```html
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
<!-- Storage uniquement si nécessaire -->
<script src="game-config.js"></script>
<script src="../shared/firebase-core.js"></script>
<script src="../shared/platform-methods.js"></script>
<script src="firebase-service.js"></script>
<script src="game.js"></script>
```

## Ordre de chargement — éditeur de contenu (editor.html)

```html
<script src="...firebase-app-compat.js"></script>
<script src="...firebase-auth-compat.js"></script>
<script src="...firebase-firestore-compat.js"></script>
<script src="...firebase-storage-compat.js"></script>  <!-- si upload nécessaire -->
<script src="../shared/firebase-core.js"></script>
<script src="../shared/platform-methods.js"></script>
<script src="../shared/editor-platform-methods.js"></script>
<script src="editor-firebase-service.js"></script>
<script src="editor.js"></script>
```

## Ordre de chargement — editor_manager.html (dynamique)

Géré automatiquement par l'IIFE dans `editor_manager.html` selon `?game=`.
Ne pas charger `game-config.js` (inutile pour le manager).

---

## Créer un nouveau jeu — checklist

1. `monjeu/game-config.js` : `GAME_CONFIG.game_id`, `GAME_CONFIG.name`, `GAME_CONFIG.modes`,
   `GAME_CONFIG.ui`, `GAME_CONFIG.help_sections`, `GAME_CONFIG.difficulties` (si ui.difficulty)
2. `monjeu/firebase-service.js` : `window.gameService = { ..._platformMethods, GAME_ID, getItemCount, … }`
3. `monjeu/editor-firebase-service.js` : `window.editorService` avec `GAME_NAME`, `DIFFICULTIES`,
   `createFamily`, `deleteFamily`, `createLevel`, `deleteLevel` (+ `..._editorPlatformMethods`)
4. `monjeu/editor.html` + `editor.js` : éditeur de contenu, reçoit `?level=`, redirige
   vers `../shared/editor_manager.html?game=monjeu` si non auth
5. `monjeu/index.html` : thin wrapper (`<div id="app">` + scripts + `../shared/index.js`)
6. `monjeu/game.html` + `game.js` : logique jeu
7. Firestore : créer `games/{id}` et `game_types/{id}` (avec slug, icon, order, chrono_s)

## Conventions

- Pas de build system, pas de modules ES6
- Globaux entre fichiers : `const`/`let` top-level visibles dans les scripts suivants
- `window.gameService` sur les pages jeu/index, `window.editorService` sur les pages éditeur
- Auth callback unique : `window.onAuthChanged(user)`
- Chargement dynamique (editor_manager) : tester `if (_authResolved) window.onAuthChanged(_currentUser)` après avoir défini le callback
- **Version bump** : `VERSION` dans `shared/index.js` et `game.js` à chaque push

## Responsive design — breakpoints

Trois appareils cibles, définis par `window.innerWidth` :

| Device   | Largeur         |
|----------|-----------------|
| Mobile   | ≤ 750 px        |
| Tablette | 751 px – 900 px |
| Desktop  | > 900 px        |

**CSS — deux media queries :**
```css
@media (max-width: 900px) { /* tablette + mobile */ }
@media (max-width: 750px) { /* mobile uniquement */ }
```

**JS — détection device :**
```js
const w = window.innerWidth;
const device = w <= 750 ? 'mobile' : w <= 900 ? 'tablette' : 'desktop';
```
