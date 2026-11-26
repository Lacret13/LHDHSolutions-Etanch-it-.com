# LHDH Solutions — site vitrine

Site d'une page pour LHDH Solutions, entreprise d'étanchéité en Île-de-France.
HTML/CSS/JS statique, sans outil de build, publié par GitHub Pages depuis la branche `main`.

En ligne : https://lacret13.github.io/LHDHSolutions-Etanch-it-.com/

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | la page (styles et script inclus) |
| `mentions-legales.html`, `confidentialite.html` | pages légales — **les passages surlignés `[…]` sont à compléter** |
| `assets/realisations/` | photos de chantier en WebP (`*-sm.webp` = vignette, sinon grand format) |
| `assets/fonts/`, `assets/vendor/` | polices et bibliothèques (EmailJS, jsPDF) hébergées sur le site |
| `assets/og-image.jpg` | image de partage (réseaux sociaux) |
| `robots.txt`, `sitemap.xml` | référencement |

## Réglages (en bas de `index.html`, objet `LHDH`)

- `tel` : numéro de téléphone. Vide = tous les boutons « Appeler » sont masqués.
- `emailjs` : clés du formulaire de devis (service EmailJS). Le gabarit EmailJS reçoit
  `from_name`, `from_email`, `reply_to`, `telephone`, `profil`, `projet`, `surface`, `delai`,
  `lieu`, `description`, `date_envoi`.

## Ajouter une photo de chantier

1. Exporter deux versions en WebP : `nom.webp` (1280 px max) et `nom-sm.webp` (560 px max).
2. Les déposer dans `assets/realisations/`.
3. Copier un bloc `<li data-cat="…">` de la section `#realisations` et adapter les noms,
   dimensions, texte alternatif et légende. Les compteurs des filtres se calculent seuls.

## Avis clients

La section `#avis` est masquée (attribut `hidden`) tant que les avis originaux et les accords
de publication ne sont pas confirmés. Retirer `hidden` pour l'afficher.

## Domaine

Si `lhdh-solutions.fr` est rebranché : recréer le fichier `CNAME`, puis remplacer
l'adresse `lacret13.github.io/...` dans `index.html` (canonical, og:url, og:image, schema.org),
`robots.txt` et `sitemap.xml`.
