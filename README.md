# Ressources en ligne — Construire le CV TSSR pas à pas

Page web **mono-page** qui réunit, **dans l'ordre d'utilisation**, toutes les plateformes
en ligne nécessaires pour reproduire le CV professionnel en autonomie. Chaque étape donne le
**lien exact** du service officiel. Pensée comme une boîte à outils pour les stagiaires TSSR
du **Centre de formation MODE 83** (Draguignan, Var), sur la charte **« Obsidienne & Or »**.

> Un seul fichier `index.html` qui s'ouvre directement dans un navigateur — aucune
> installation, aucune étape de compilation. Tous les outils listés sont gratuits ou libres.

---

## Sommaire

- [Objectif](#objectif)
- [Contenu du parcours](#contenu-du-parcours)
- [Fonctionnalités](#fonctionnalités)
- [Technologies](#technologies)
- [Système de design « Obsidienne & Or »](#système-de-design--obsidienne--or-)
- [Structure du projet](#structure-du-projet)
- [Démarrage](#démarrage)
- [Personnalisation](#personnalisation)
- [Accessibilité](#accessibilité)
- [Impression / PDF](#impression--pdf)
- [Mise en ligne](#mise-en-ligne)
- [Crédits & licences](#crédits--licences)

---

## Objectif

Guider les stagiaires, étape après étape, vers les bonnes plateformes pour construire leur
CV : éditeur de code, framework, polices, icônes, couleurs, images, accessibilité,
validation, hébergement et export PDF. Le parcours se suit **de haut en bas** : chaque phase
prépare la suivante.

---

## Contenu du parcours

**12 étapes** réparties en **3 phases**, suivies d'un aide-mémoire.

### Phase 1 · Préparer le terrain
1. **Éditeur de code** — Visual Studio Code + extension *Live Server*.
2. **Bases HTML / CSS** — MDN (apprendre le web, références HTML et CSS).
3. **Structure** — Bootstrap 5.3 (prise en main, grille, CDN jsDelivr).

### Phase 2 · Habiller le CV
4. **Polices** — Google Fonts : Playfair Display, Atkinson Hyperlegible, JetBrains Mono.
5. **Icônes** — Lucide.
6. **Couleurs & contraste** — WebAIM Contrast Checker, Coolors.
7. **Images** — Unsplash, Pexels, puis compression avec Squoosh ou TinyPNG.

### Phase 3 · Fiabiliser & publier
8. **Accessibilité** — RGAA (site officiel), guide de l'intégrateur, WAVE, WCAG (W3C).
9. **Validation du code** — validateurs HTML et CSS du W3C.
10. **Compatibilité & performance** — Can I use, Lighthouse.
11. **Mise en ligne** — GitHub Pages / GitHub, Netlify Drop.
12. **Export PDF** — via l'impression du navigateur.

### Aide-mémoire
Un index cliquable reprend les 12 blocs, dans l'ordre, avec un rappel de méthode — à garder
ouvert pendant la construction du CV.

---

## Fonctionnalités

- **Liens exacts et cliquables** — chaque ressource affiche son nom, son URL et son rôle en une ligne ; les liens s'ouvrent dans un nouvel onglet pour garder la page-guide ouverte.
- **Thème clair / sombre** — bascule manuelle, choix mémorisé (`localStorage`), respect de `prefers-color-scheme` et script anti-scintillement.
- **Responsive (mobile-first)** — grille Bootstrap, menu replié sur mobile.
- **Navigation ancrée** — la phase visible est mise en évidence dans le menu.
- **Apparitions au défilement** et **accroche rotative** en en-tête.
- **Bouton « retour en haut »** apparaissant au défilement.
- **Accessibilité soignée** — lien d'évitement, focus clavier visible, attributs ARIA, prise en charge de `prefers-reduced-motion`.

---

## Technologies

| Rôle | Outil |
| --- | --- |
| Structure | HTML5 sémantique (`header`, `main`, `section`, `article`, `footer`) |
| Mise en page | [Bootstrap 5.3](https://getbootstrap.com/docs/5.3/) via CDN jsDelivr |
| Typographie | [Google Fonts](https://fonts.google.com/) — Playfair Display, Atkinson Hyperlegible, JetBrains Mono |
| Icônes | [Lucide](https://lucide.dev/icons/) (SVG en ligne) |
| Interactions | JavaScript « vanilla » (aucune dépendance hors bundle Bootstrap) |

---

## Système de design « Obsidienne & Or »

### Polices

- **Playfair Display** — titres (display)
- **Atkinson Hyperlegible** — corps de texte (haute lisibilité)
- **JetBrains Mono** — libellés, URL, étiquettes

### Couleurs

| Jeton | Thème clair | Thème sombre |
| --- | --- | --- |
| Fond | `#f7f4ec` | `#0c0e13` |
| Surface | `#ffffff` | `#14171f` |
| Texte | `#17181d` | `#f4f2ea` |
| Or (accent) | `#9c6f08` | `#e6b84c` |
| Or « encre » (texte) | `#5f4a08` | `#e6b84c` |

Les couleurs sont définies en variables CSS dans `[data-bs-theme="light"]` et
`[data-bs-theme="dark"]` : la charte s'ajuste à un seul endroit.

---

## Structure du projet

```text
.
└── index.html      # La page de ressources complète (HTML + CSS + JS intégrés)
```

Le CSS et le JavaScript sont intégrés dans `index.html` pour garder le projet en un seul
fichier facile à distribuer.

---

## Démarrage

1. Récupérez le fichier `index.html`.
2. Ouvrez-le dans un navigateur — c'est tout.
3. Suivez les étapes de haut en bas ; ouvrez chaque lien dans un nouvel onglet et gardez la
   page ouverte.

---

## Personnalisation

Modifiez directement le contenu dans `index.html`. Points fréquents :

- **Liens** — chaque ressource est un `<a>` avec son URL et une courte description ; ajoutez,
  retirez ou remplacez une plateforme selon vos besoins.
- **Ajout d'une étape** — dupliquez un bloc `article.res-step` (numéro, titre, « pourquoi »
  et liste de liens) et renumérotez.
- **Aide-mémoire** — pensez à mettre à jour l'index final si vous modifiez les étapes.

> Les liens ont été vérifiés au moment de la création (par exemple le RGAA sur
> `accessibilite.numerique.gouv.fr` et les icônes sur `lucide.dev`). Contrôlez-les
> périodiquement, certaines pages officielles pouvant changer d'adresse.

---

## Accessibilité

La page vise le niveau **WCAG 2.1 AA** / **RGAA** :

- lien d'évitement vers le contenu principal ;
- navigation entièrement au clavier avec focus toujours visible ;
- attributs `alt`, `aria-label` et rôles pertinents ;
- animations désactivées si l'utilisateur a activé « réduire les animations » ;
- police de corps *Atkinson Hyperlegible*, conçue pour la lisibilité.

Référentiel officiel : <https://accessibilite.numerique.gouv.fr/>

---

## Impression / PDF

Une feuille de style d'impression produit une version papier propre : rendu en thème clair,
masquage de l'habillage d'écran (navigation, bouton « retour en haut ») et mise en page
lisible. Pour générer le PDF : <kbd>Ctrl</kbd> / <kbd>Cmd</kbd> + <kbd>P</kbd> puis
destination « Enregistrer au format PDF » (cochez « Graphiques d'arrière-plan » au besoin).

---

## Mise en ligne

Site statique, hébergeable gratuitement :

- **GitHub Pages** — <https://pages.github.com/> (via un dépôt Git) ;
- **Netlify Drop** — <https://app.netlify.com/drop> (glisser-déposer du dossier, sans Git).

---

## Crédits & licences

- **Bootstrap** — licence MIT.
- **Polices Google Fonts** (Playfair Display, Atkinson Hyperlegible, JetBrains Mono) — SIL Open Font License.
- **Icônes Lucide** — licence ISC.
- Les plateformes citées restent la propriété de leurs éditeurs respectifs ; la page ne fait
  qu'y renvoyer.

Projet pédagogique — Centre de formation **MODE 83**, Draguignan (Var).
