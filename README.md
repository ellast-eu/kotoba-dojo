# 言葉の道場 Kotoba Dōjō

**Mini-jeu 3D pour préparer le JLPT N5, jouable hors ligne dans un simple navigateur.**

Un petit village japonais au crépuscule où chaque lieu entraîne une partie du programme N5 : syllabaires, kanji, vocabulaire et grammaire. Tout tient dans **un seul fichier HTML** (moteur 3D, données et polices japonaises compris). Il fonctionne sans connexion, sans installation et sans compte.

> ▶️ **Jouer** : télécharger [`dist/kotoba-dojo.html`](dist/kotoba-dojo.html) et l'ouvrir dans un navigateur, sur ordinateur ou sur mobile.

---

## Contenu

| Lieu | Mode | Contenu |
|---|---|---|
| ⛩️ かな · Torii | Lanternes | 138 kana : hiragana et katakana, avec ゛ et ゜ |
| 🏯 漢字 · Pagode | Lanternes | 102 kanji : sens, lectures on et kun, mot d'exemple |
| 🏮 言葉 · Boutique | Lanternes | 225 mots de vocabulaire classés en 9 thèmes |
| 📜 文法 · Tableau | Lanternes et ordre | 101 phrases : particules, conjugaisons, adjectifs, tournures, ordre des mots, avec un mémo de grammaire |
| 🌉 探検 · Pont | Exploration | 30 objets du village à retrouver par leur nom japonais |
| 🪣 復習 · Puits | Révision | Les cartes à revoir, tous lieux confondus |

**566 éléments** au total, répartis en 30 séries.

### Les modes de jeu

- **Lanternes** : une question s'affiche devant le sanctuaire et il faut allumer la bonne lanterne parmi quatre. Les questions changent de sens selon la série : kana → romaji, romaji → kana, kanji → sens, sens → kanji, mot → lecture, phrase à compléter…
- **Ordre de la phrase** : les morceaux d'une phrase sont accrochés aux lanternes ; on les allume dans l'ordre. Quand plusieurs ordres sont corrects en japonais, ils sont tous acceptés.
- **Exploration** : un mot apparaît (病院, 自転車, 交番…) et il faut toucher l'objet correspondant dans le village, en trois essais au plus. La promenade libre affiche toutes les étiquettes.
- **Fiche après chaque réponse** : lecture, sens, exemple ou règle de grammaire, et prononciation.

### Répétition espacée

Chaque élément suit un système de Leitner à 6 boîtes. Une carte ratée revient tout de suite ; une carte réussie revient de plus en plus tard : 10 min, 1 jour, 3 jours, 1 semaine, 3 semaines. Elle est considérée comme maîtrisée à partir de la troisième réussite d'affilée.

## Utilisation

- **Souris ou doigt** : glisser pour tourner autour du village, molette ou pincement pour zoomer.
- **Clavier** : `1` à `4` pour répondre, `Entrée` pour continuer, `Échap` pour revenir au village.
- **Réglages** : furigana affichés ou masqués, prononciation automatique, effets sonores, thème clair ou sombre, remise à zéro de la progression.

### À savoir

- **Progression** : elle est enregistrée dans le `localStorage` du navigateur, sous la clé `kotoba-dojo-v1`. Elle reste sur l'appareil et le navigateur utilisés ; aucune donnée n'est envoyée nulle part.
- **Prononciation** : elle utilise la synthèse vocale du système (Web Speech API). Il faut une voix japonaise installée sur l'appareil, ce qui se règle dans les réglages de langue ou d'accessibilité du système. Le bouton « Tester la voix » dans les Réglages permet de vérifier.
- **Navigateur** : il faut un navigateur récent avec WebGL (Firefox, Chrome, Edge, Safari). Le réglage « réduire les animations » du système est respecté.

## Structure du dépôt

```
├── dist/
│   └── kotoba-dojo.html   ← le jeu compilé, autonome (≈ 1,5 Mo)
├── src/
│   ├── template.html      ← page, styles et interface
│   ├── game.js            ← scène 3D, modes de jeu, répétition espacée
│   ├── data.js            ← kana, kanji, vocabulaire, objets du village
│   └── grammar.js         ← phrases de grammaire et mémo
├── build.py               ← assemble dist/kotoba-dojo.html
├── package.json           ← three.js r128
└── requirements.txt       ← fontTools, brotli
```

## Compiler soi-même

Prérequis : Node.js (pour récupérer three.js), Python 3.8+ et les polices **Noto Sans CJK** (Regular et Bold) et **Noto Serif CJK** (Bold).

```bash
git clone https://github.com/Numidara/kotoba-dojo.git
cd kotoba-dojo
npm install
pip install -r requirements.txt
python3 build.py
```

Le script ne garde des polices que les caractères réellement utilisés par le jeu, les convertit en WOFF2 et les intègre en base64. Il cherche les polices dans `fonts/`, dans le dossier indiqué par la variable `NOTO_DIR` et dans les emplacements système habituels. Il accepte les fichiers `.ttc` (paquet `fonts-noto-cjk` sous Debian ou Ubuntu) et les `.otf` japonais (`NotoSansCJKjp-Regular.otf`…) des [notofonts/noto-cjk](https://github.com/notofonts/noto-cjk/releases).

```bash
NOTO_DIR=~/polices/noto python3 build.py
```

## Ajouter du contenu

Les données sont du texte simple, une ligne par élément, avec des champs séparés par `|`. Après une modification, relancer `python3 build.py` : les nouveaux caractères sont ajoutés automatiquement aux polices.

| Fichier | Format d'une ligne |
|---|---|
| `data.js` – kanji | `漢字\|on\|kun\|sens\|mot d'exemple\|lecture\|sens de l'exemple` |
| `data.js` – vocabulaire | `mot\|lecture\|sens` |
| `grammar.js` – phrase à trou | `phrase avec ＿\|réponse\|3 leurres séparés par /\|lecture avec ＿\|traduction\|règle` |
| `grammar.js` – ordre | `4 morceaux séparés par /\|lecture\|traduction\|règle\|autres ordres acceptés (ex. 1023,0213)` |

Pour une phrase à trou, les trois leurres doivent être faux **compte tenu de la traduction affichée**. C'est la traduction qui lève l'ambiguïté quand plusieurs particules seraient grammaticalement possibles.

## Composants tiers

- [three.js](https://threejs.org/) r128 et OrbitControls, licence MIT.
- [Noto Sans CJK et Noto Serif CJK](https://github.com/notofonts/noto-cjk) (Google, Adobe), [SIL Open Font License 1.1](https://openfontlicense.org/). Le fichier compilé en contient des sous-ensembles.

## Licence

Voir le fichier [`LICENSE`](LICENSE). Les composants tiers ci-dessus gardent leur propre licence.
