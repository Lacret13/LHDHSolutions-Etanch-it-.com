# Journal des décisions

Décisions prises sur le site, numérotées. Une décision remplacée est barrée et renvoie à la suivante.
Le dossier `_docs/` n'est pas publié par GitHub Pages (les dossiers commençant par `_` sont ignorés).

## Refonte de novembre-décembre 2026

**D001 — Site statique d'une page, sans outil de build.** `index.html` contient styles et script. Publication par GitHub Pages depuis `main` : pousser sur `main` met en ligne.

**D002 — Identité visuelle resserrée.** Bleu marine `#0F2040` + un seul accent ambre (`#B45309` pour les boutons, `#F59E0B` pour les repères). Polices Barlow (400, 600) et Barlow Condensed (700) : 3 graisses au total. Un seul rayon d'angle, 4 px. Aplats, aucun dégradé, sauf dans le logo (voir D013). ~~Logo goutte en aplat ambre~~ : remplacé par D013.

**D003 — Parti pris « bordereau de chantier ».** Le site doit ressembler au travail d'un artisan, pas à un gabarit : lignes franches, normes indiquées sous chaque technique, vraies photos de chantier. Sont exclus : pastille au-dessus du titre, rangée de compteurs, badges sur photo, bandeau d'engagements, grilles de cartes à icônes, étoiles et avatars, animations au défilement, tirets cadratins et points médians dans le texte. Un seul bouton d'action par écran.

**D004 — Ton.** « On » plutôt que « nous » dans la page (les pages légales restent au « nous »). Titres factuels. Chaque promesse (délais, assurance, secteur) n'est dite qu'une fois, là où elle sert.

**D005 — Normes citées.** Uniquement les références qui s'appliquent : DTU 43.1, 43.3, 43.4, 40.35, 51.4, règles professionnelles CSFE, avis techniques. Retirées car fausses : NF P98-405 (garde-corps de ponts) et DTU 40.41 (couverture zinc). La résine relève de l'avis technique du fabricant, pas du DTU 43.1.

**D006 — Pas de prix publié pour l'instant.** La fourchette « 80 à 180 € HT/m² » est retirée : un prix HT seul est trompeur pour un particulier. Si le dépannage de fuite est proposé aux particuliers, ses tarifs TTC (taux horaire, déplacement, forfaits) devront être publiés (arrêté du 24 janvier 2017).

**D007 — Avis clients retirés.** Tant que les avis originaux, leurs dates et les accords de publication ne sont pas confirmés, aucun avis n'est publié, ni visible ni masqué dans le code. L'ancienne section est récupérable : `git show a7aa082:index.html` (section `id="avis"`, styles `.quotes`). À la remise en ligne, citer les avis tels quels avec leur date et rétablir le paragraphe « Avis clients » des mentions légales.

**D008 — Formulaire de devis.** Obligatoires : prénom, un téléphone **ou** un email, commune du chantier, type de travaux. Nom, profil, surface et délai sont repliés sous « Ajouter des précisions ». Pas de case à cocher de consentement : la base légale est l'article 6.1.b du RGPD (mesures précontractuelles), annoncée par une phrase sous le formulaire. Envoi par EmailJS. Chaque demande porte une référence (`Dxxxxxx-XXX`), conservée si le visiteur réessaie après un échec, pour repérer les doublons. Message distinct entre « refusé » (rien n'est parti) et « pas de confirmation » (peut-être parti). Champ anti-robot : rien n'est envoyé et la saisie est conservée. Récapitulatif PDF facultatif, à la demande.

**D009 — Aucune ressource tierce au chargement.** Polices, EmailJS (4.4.1) et jsPDF (2.5.1) sont hébergés dans `assets/` avec empreinte SRI. EmailJS n'est chargé qu'au premier champ du formulaire, jsPDF qu'au clic sur le récapitulatif.

**D010 — Adresse de référence provisoire.** Canonical, liens de partage, `robots.txt` et `sitemap.xml` pointent vers `lacret13.github.io/LHDHSolutions-Etanch-it-.com` tant que le domaine `lhdh-solutions.fr` n'est pas rebranché (il ne pointe vers rien).

**D011 — Anciennes ancres conservées.** `#prestations`, `#systemes`, `#processus`, `#garanties`, `#atouts` et `#avis` mènent aux sections qui les remplacent, pour ne pas casser les liens déjà partagés.

**D012 — Mise en ligne avant les informations du client** (16 décembre 2026). Le site est publié avec les pages légales encore incomplètes (passages `[…]` surlignés), sans téléphone et sans avis. Ces éléments s'ajoutent dès qu'ils sont fournis.

**D013 — Le logo officiel est respecté tel quel** (16 décembre 2026). Goutte bleue en dégradé avec reflet, « LHDH » gris-bleu foncé `#2F3A45`, « SOLUTIONS » en petites capitales dessous. Fichiers tirés du document officiel de l'entreprise : `assets/logo-lhdh.png` (fond clair) et `assets/logo-lhdh-blanc.png` (texte blanc, pour les fonds bleu marine) ; favicon et icône d'écran d'accueil reprennent la goutte. Le logo source ne fait que 231 px : demander au client un fichier vectoriel (SVG, PDF ou AI) pour un rendu net sur les écrans haute définition.

## En attente d'informations du client

- Logo en vectoriel (SVG, PDF ou AI), voir D013.
- Téléphone (réglage `tel` de l'objet `LHDH`, en bas de `index.html`).
- Mentions légales : forme juridique, SIRET (le SIREN 939 284 550 est renseigné), adresse, assureur décennale et activités couvertes, médiateur de la consommation, directeur de la publication.
- Avis réels (voir D007).
- Confirmation que les photos sont des chantiers LHDH, avec lieu, année, surface ; une photo du gérant ou de l'équipe.
- Domaine `lhdh-solutions.fr` et email sur ce domaine (voir D010).
- Tarifs et conditions de dépannage de fuite (voir D006).
- Faits à confirmer : « depuis 2022 », « démarrage sous une à deux semaines », « attestation décennale jointe au devis ».
