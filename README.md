# 🥐 CSS Bistro

> **Maîtrisez les sélecteurs CSS en jouant** — un jeu d'apprentissage interactif inspiré de [CSS Diner](https://flukeout.github.io/), entièrement en français.

![CSS Bistro](https://img.shields.io/badge/HTML-CSS-gold?style=flat-square&logo=html5) ![Niveaux](https://img.shields.io/badge/14%20niveaux-progressifs-c0392b?style=flat-square) ![Langue](https://img.shields.io/badge/langue-français-blue?style=flat-square) ![Licence](https://img.shields.io/badge/licence-MIT-green?style=flat-square)

---

## 🎮 Démo

Ouvrez simplement `css-bistro.html` dans votre navigateur — aucune installation requise.

---

## 📖 À propos

CSS Bistro est un jeu pédagogique à fichier unique qui met en scène une **brasserie parisienne** pour enseigner les sélecteurs CSS de façon ludique. Chaque niveau vous demande de cibler des éléments sur une table de restaurant (plats, boissons, desserts) en écrivant le bon sélecteur CSS.

Le projet a été conçu comme une alternative francophone à CSS Diner, avec une attention particulière portée à la **pédagogie** (descriptions claires, exemples concrets, indices progressifs) et au **design** (thème bistro, animations, feedback immédiat).

---

## ✨ Fonctionnalités

- **14 niveaux progressifs** couvrant l'essentiel des sélecteurs CSS
- **Animations** — les éléments sélectionnés rebondissent et brillent
- **Exemples de code** dans chaque niveau pour ancrer la notion
- **Tooltips au survol** affichant la structure HTML complète de chaque élément
- **Conteneurs parents visibles** pour les sélecteurs de relation (descendant, enfant direct)
- **Feedback intelligent** — distingue "trop peu", "trop" ou "aucun" élément sélectionné
- **Système d'indices** en deux étapes : indice → réponse
- **Barre de progression** et navigation libre entre les niveaux
- **Zéro dépendance** — un seul fichier HTML, fonctionne hors ligne

---

## 📚 Sélecteurs enseignés

| # | Concept | Exemple |
|---|---------|---------|
| 1 | Sélecteur de type | `plat` |
| 2 | Sélecteur de classe | `.chaude` |
| 3 | Sélecteur d'ID | `#chef` |
| 4 | Sélecteur universel | `*` |
| 5 | Combinaison type + classe | `dessert.glace` |
| 6 | Sélecteur descendant | `plateau plat` |
| 7 | Enfant direct | `menu > plat` |
| 8 | Frère adjacent | `plat + boisson` |
| 9 | Frères généraux | `plat ~ dessert` |
| 10 | Pseudo-classe `:first-child` | `plat:first-child` |
| 11 | Pseudo-classe `:last-child` | `dessert:last-child` |
| 12 | Pseudo-classe `:nth-child()` | `plat:nth-child(even)` |
| 13 | Sélecteur d'attribut | `boisson[data-type="sans-alcool"]` |
| 14 | Négation `:not()` | `*:not(dessert)` |

---

## 🚀 Utilisation

```bash
# Cloner le dépôt
git clone https://github.com/votre-pseudo/css-bistro.git

# Ouvrir dans le navigateur
open css-bistro.html
```

Ou directement : téléchargez `css-bistro.html` et double-cliquez dessus.

---

## 🗂️ Structure

```
css-bistro/
└── css-bistro.html   # Le jeu complet — HTML + CSS + JS dans un seul fichier
└── README.md
```

Tout le code est contenu dans un unique fichier pour faciliter la distribution et l'hébergement (GitHub Pages, etc.).

---

## 🛠️ Technologies

- **HTML5** — balises personnalisées (`<plat>`, `<boisson>`, `<dessert>`) pour simuler un vrai DOM à sélectionner
- **CSS3** — animations keyframes, variables CSS, grid layout, pseudo-éléments
- **JavaScript vanilla** — aucun framework, aucune dépendance
- **Google Fonts** — Playfair Display, DM Mono, Lato

---

## 🤝 Contribuer

Les contributions sont les bienvenues ! Quelques idées d'amélioration :

- Ajouter des niveaux (`:hover`, `:focus`, `::before`, sélecteurs CSS modernes)
- Ajouter un mode sombre / clair
- Sauvegarder la progression dans `localStorage`
- Traduire en d'autres langues

```bash
# Forker le projet, puis
git checkout -b feature/nouveau-niveau
# ... vos modifications ...
git commit -m "feat: ajout niveau :has()"
git push origin feature/nouveau-niveau
# Ouvrir une Pull Request
```

---

## 📄 Licence

MIT — libre d'utilisation, de modification et de distribution.

---

<p align="center">Conçu avec ☕ par <strong>Fideline</strong></p>