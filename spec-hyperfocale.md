# Spécification — Format de contenu Hyperfocale

> **Source de vérité canonique.** Ce document définit le format Hyperfocale — un standard de **séries photo pour le web**, portable entre SSG (Astro, Next.js, Hugo, 11ty...), vaults Obsidian, et CMS headless (Strapi, Sanity, Payload...). Le travail qui précède la publication — projets, originaux, sélection — relève d'**Hyperfocus** ([`spec-hyperfocus.md`](https://github.com/izo/hyperfocus/blob/main/spec-hyperfocus.md)), qui découle de cette spec. Toute évolution du format doit être proposée d'abord ici, dans ce dépôt.

**Version** : 2.20-draft
**Statut** : spécification active — source de vérité canonique
**Dernière révision** : 2026-12-27

### Implémentations de référence

| Implémentation | Dépôt | Rôle | Conformité |
|----------------|-------|------|------------|
| Plugin Astro `@regrets/hyperfocale` | https://github.com/izo/hyperfocale-astro-plugins | Adaptateur Astro (couche 2) et outils d'ingestion (couche 4) | ✅ Conforme v2.16 sur le contrat §2.0 — **v0.25.1 publiée sur npm** ; ⚠️ **v0.28.0 sur `main`** (2026-12-27), étiquetée mais **non publiée** : rejoue les fixtures d'ingestion de la 2.20, conformité partielle depuis la 2.17 (§0.5) |
| Site `mathieu-drouet.com` | https://github.com/izo/mdr-monorepo | Consommateur grandeur nature (Astro) et **premier pipeline d'ingestion** (couche 4, via le plugin) | ⚠️ Couche 4 conforme v2.11 (plugin `0.25.1`, projection publiable), source iCloud Drive depuis le 2026-12-27 ; racines et dossiers en `_` (2.20) tenus par des gardes du site ; restent le tri, et deux écarts assumés : `.tif` et documents joints (§0.5) |
| Site `laurenceguenoun.com` | https://github.com/izo/laurenceguenoun | Consommateur en **couche data seule** (Astro), et synchro lancée à la main depuis iCloud Drive (couche 4, via le plugin) | ✅ Conforme v2.8 (`embeds[]` §1.11 depuis le 2026-08-12), `draft` respecté, un écart assumé — plugin `0.25.1` sur `main@c2d245c` (2026-12-27) ; §1.12 (2.17) non relevé |
| Hyperfocale CMS | https://github.com/izo/hyperfocale-cms | Éditeur Swift (CLI, macOS, iOS) : lecture tolérante, écriture stricte | ⚠️ Vise v2.12 hors couche 4 ; écriture pour une source distante et dossier Dropbox / iCloud en place, canal GitHub retiré (24 oct.) — **retrait ni compilé ni testé**, jamais essayé sur un vrai `MDR Content/` ni sur appareil ([cms#77](https://github.com/izo/hyperfocale-cms/issues/77), [#78](https://github.com/izo/hyperfocale-cms/issues/78)) |
| Exporter Lightroom | https://github.com/izo/hyperfocale-exporter-app | Source de contenu : LR → format Hyperfocale | ⚠️ Conforme v2.1 — correctifs RAW (§1.9) et date (§2.7) fusionnés le 2026-10-20 ([exporter-app#98](https://github.com/izo/hyperfocale-exporter-app/pull/98)), slug pur fusionné le 2026-10-25 ([#102](https://github.com/izo/hyperfocale-exporter-app/pull/102)), tous **non compilés** ; date sans saisie manuelle ([#101](https://github.com/izo/hyperfocale-exporter-app/issues/101)) |
| hyperfocale-vault | https://github.com/izo/hyperfocale-vault | Gestion de projets photo macOS : producteur du dossier de travail (G.12, repris par Hyperfocus) et export vers une série | ✅ Vise v2.11 (ADR-034) — vérifié contre §0 et G.12, pas contre les fixtures ; **non conforme à Hyperfocus** (pas de `type: project`, quatre statuts sur sept, ni `next`, ni journal, ni `inbox/`) |
| Site `hyperfocale.app` | https://github.com/izo/hyperfocale.app | Site de l'écosystème, lui-même une archive Hyperfocale (Astro) | ✅ Refait le 2026-10-27 (FR/EN), plugin `0.25.1` : présente Hyperfocale, Hyperfocus, le plugin et ses composants ; fiches lues par `seriesLoader` ; affiche la 2.18-draft ; pas encore en ligne |

Le détail de conformité par implémentation est en **§0.5 — État des implémentations**.

---

## Table des matières

Les numéros sont ceux des sections : `§4.10` est la section 4.10 de la couche 4, non le dixième item de cette liste.

- [§0 — Spec générique : qu'est-ce qu'un contenu Hyperfocale ?](#0--spec-générique--quest-ce-quun-contenu-hyperfocale-)
- [§0.5 — État des implémentations de référence](#05--état-des-implémentations-de-référence)
- [Philosophie](#philosophie) · [Architecture en couches](#architecture-en-couches)
- [Couche 1 — Format de contenu](#couche-1--format-de-contenu) : §1.1 série · §1.2 structure filesystem · §1.3 frontmatter · §1.4 exemple · §1.5 mode distant · §1.6 règles métier · §1.7 ajout · §1.8 conteneur · §1.9 documents joints · §1.10 page de section · §1.11 contenus embarqués · §1.12 modèle de confiance · §1.13 racines du corpus · §1.14 pages
- [Couche 2 — Adaptateurs plateforme](#couche-2--adaptateurs-plateforme) : §2.0 contrat · §2.1 Astro · §2.2 Next.js · §2.3 Hugo · §2.4 11ty · §2.5 Obsidian · §2.6 CMS headless · §2.7 Exporter Lightroom
- [Couche 3 — Composants UI](#couche-3--composants-ui) : §3.1 vocabulaire · §3.2 types partagés · §3.3 interactions
- [Couche 4 — Ingestion : sources, snapshots et publication](#couche-4--ingestion--sources-snapshots-et-publication) : §4.0 trois contrats · §4.1 chemins · §4.2 exclusions · §4.3 classification · §4.4 hash · §4.5 ContentSnapshot · §4.6 identifiant · §4.7 ContentChangeSet · §4.8 ProviderCapabilities · §4.9 PublicationState · §4.10 diagnostics · §4.11 garde · §4.12 fixtures · §4.13 exemples
- [Annexes](#annexes) : A validation · B migration · C IPTC ↔ EXIF · D thème · E flux · F i18n · G profils
- [Changelog](#changelog)

**Mots-clés normatifs.** DOIT et DOIVENT, NE DOIT PAS et NE DOIVENT PAS, DEVRAIT et DEVRAIENT, PEUT et PEUVENT s'entendent au sens de la [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), en français ; le singulier et le pluriel ont le même sens, et `SHOULD` s'écrit DEVRAIT. Hors de ces mots, une phrase décrit ou justifie sans obliger.

---

## 0 — Spec générique : qu'est-ce qu'un contenu Hyperfocale ?

Cette section est une description normative et autosuffisante du format. Elle peut être lue indépendamment du reste de la spec. C'est le document de référence pour implémenter un adaptateur de zéro.

### Définition

Un **contenu Hyperfocale** est une **série photo** : un ensemble cohérent de photographies, accompagné de métadonnées et d'un texte libre, stocké comme une unité autonome dans le système de fichiers.

### Anatomie

Un contenu Hyperfocale est toujours un **dossier** avec cette structure stricte :

```
<slug>/
├── index.md
└── media/
    ├── 01.jpg
    ├── 02.jpg
    └── ...
```

| Élément | Rôle | Contrainte |
|---------|------|-----------|
| `<slug>/` | Identifiant de la série | `^[a-z0-9]+(-[a-z0-9]+)*$` |
| `index.md` | Toutes les métadonnées + texte | Obligatoire |
| `media/` | Médias de la série (images, documents joints, originaux) | Plat (pas de sous-dossiers). Présent dès que la série a des fichiers locaux ; PEUT être absent sinon (§1.2) |

### Le fichier `index.md`

Il contient deux parties : un **frontmatter YAML** et un **body Markdown**.

```
---
[frontmatter YAML]
---

[body Markdown — texte libre, affiché avant la galerie]
```

#### Frontmatter minimal valide

```yaml
---
title: "Titre de la série"
date: 2024-06-15
---
```

Deux champs sont **obligatoires** : `title` (string) et `date` (ISO 8601). `title` l'est toujours. `date` l'est par défaut : une **collection** entière PEUT la rendre optionnelle en se déclarant `dateRequired: false` (§1.3, *Date requise ou optionnelle*). Une page d'index de section ne porte pas de `date` (§1.10).

#### Frontmatter complet

```yaml
---
# ── Core (standardisé) ──────────────────────────
title: "Bretagne 2024"
date: 2024-06-15
description: "Côtes sauvages du Finistère"
cover: "./media/01.jpg"     # fallback : première image alphabétique
location: "Finistère, France"
draft: false                # true = absent de la production (§1.6)
lang: "fr"                  # code ISO 639-1

# ── Extension IPTC (optionnelle) ─────────────────
iptc:
  creator: "Mathieu Drouet"
  copyright: "© 2024 Mathieu Drouet"
  keywords: [paysage, bretagne, mer]
  camera: "Fujifilm X-T5"
  lens: "XF 16-55mm f/2.8"
  city: "Brest"
  country: "France"
  country_code: "FR"
  gps: { lat: 48.39, lng: -4.49 }
---
```

### Règles invariantes

Ces règles s'appliquent quel que soit l'adaptateur ou la plateforme :

| Règle | Description |
|-------|-------------|
| **Corps avant galerie** | Le body Markdown s'affiche avant les images |
| **Tri des images** | Alphabétique par nom de fichier, au sens strict : ordre des octets UTF-8 du nom en NFC, casse comprise (§1.6). `10.jpg` précède `9.jpg`, `B.jpg` précède `a.jpg` — d'où le nommage `01.jpg`, `02.jpg`... |
| **Couverture** | `cover` du frontmatter, sinon première image alphabétique |
| **Tri des séries** | Date décroissante dans les listings ; à date égale, titre croissant puis chemin ; les séries sans date après les datées (§1.6) |
| **Brouillons** | `draft: true` → ni page, ni listing, ni flux en production (§1.6) ; ce n'est pas une protection d'accès aux fichiers |
| **Formats images** | `.jpg`, `.jpeg`, `.png`, `.webp`, `.avif`, `.tif`, `.tiff` — seuls formats alimentant la galerie. L'extension se compare sans tenir compte de la casse : `DSCF0001.JPG` est une image |
| **Fichiers système** | Un nom qui commence par `.` (`.DS_Store`, `._01.jpg`), `Thumbs.db`, `desktop.ini` et `Icon\r` (§4.2) ne sont jamais des médias : ni image, ni original, ni document joint |
| **Originaux** | RAW et sidecars (`.raf`, `.cr3`, `.nef`, `.dng`, `.xmp`… — liste fermée, §1.9) sont des originaux : ignorés par les lecteurs — ni galerie, ni documents joints, ni couverture |
| **Documents joints** | Tout autre fichier de `media/`, ni image ni original, est un document joint (§1.9), listé après la galerie |
| **Pas de récursion** | `media/` est plat, pas de sous-dossiers |
| **Passthrough** | Les champs inconnus du frontmatter ne provoquent pas d'erreur |
| **Contenu exécutable** | Pas de `index.mdx` : seul `index.md` porte une série. Le HTML rendu depuis le body est assaini (§1.12) |
| **URLs de contenu** | Un champ d'URL n'admet que `http:`, `https:`, un chemin absolu au site ou un chemin relatif : `javascript:`, `data:`, `file:` et tout autre schéma sont refusés (§1.12) |
| **Données de retour** | Un dossier `_responses/` à la racine du corpus porte ce que des visiteurs ont renvoyé (réponses à un sondage, G.13), pas du contenu : ni série, ni média, jamais rendu ni copié dans une sortie de build (§1.12, §4.2) |
| **Dossiers non publiés** *(v2.20)* | Un dossier dont le nom commence par `_`, à toute profondeur, ainsi que `node_modules` et `__MACOSX`, ne sont jamais lus comme contenu ni publiés (§1.2, §4.2) |
| **Racines du corpus** *(v2.20)* | Un corpus PEUT dire, dans `hyperfocale.json` à sa racine, où vivent ses séries et ses pages ; un outil qui écrit ne crée alors rien ailleurs (§1.13) |

### Ce que n'est PAS le format

- Une base de données — pas de relations entre séries, pas de joins
- Un CMS — pas d'interface d'administration
- Un format propriétaire — du Markdown standard lisible par n'importe quel outil
- Un outil de gestion de projet — le suivi d'un travail en cours (statuts, tâches, échéances, originaux) est le périmètre d'**Hyperfocus**, pas de cette spec

### Contrat minimum d'un lecteur Hyperfocale

Toute implémentation (adaptateur, script, outil) qui lit du contenu Hyperfocale **doit** :

1. Parser le frontmatter YAML de `index.md`
2. Exiger `title`, et `date` sauf dans une collection déclarée `dateRequired: false` (§1.3) ; ignorer les champs inconnus
3. Scanner `media/` — absent, il vaut un `media/` vide — en ignorant les fichiers système (§4.2), et trier les fichiers alphabétiquement au sens de §1.6 — les images alimentent la galerie, les originaux sont ignorés, les autres fichiers sont des documents joints (§1.9)
4. Utiliser `cover` ou la première image comme couverture (ni les documents joints ni les originaux ne sont jamais candidats)
5. Exclure les entrées `draft: true` des listings publics
6. Rendre le body Markdown, en HTML assaini (§1.12)
7. Ne jamais échouer sur un fichier de type inconnu dans `media/`
8. Ne pas traiter comme une série un `index.md` déclarant `type: section` — c'est un rangement, pas un contenu (§1.10)
9. Ne rendre en lien ou en ressource (`href`, `src`) qu'une URL de forme admise : le contenu d'un corpus partagé n'est pas fiable (§1.12)
10. Ne pas lire comme contenu un dossier dont le nom commence par `_`, ni `node_modules`, ni `__MACOSX` *(v2.20, §1.2)*

---

## 0.5 — État des implémentations de référence

Section informative — un audit de conformité des implémentations connues, mis à jour à chaque révision majeure de la spec. **Dernière mise à jour de cette section : 2026-12-30** — plugin et trois sites (`mathieu-drouet.com`, `laurenceguenoun.com`, `hyperfocale.app`), par lecture du code de leur `main`, sans rien exécuter ; npm rend `0.25.1`. La ligne *Livraison* de `mathieu-drouet.com` date du 2026-11-18, les fiches du CMS, du vault et de l'exporter du 2026-10-25 ; la date de révision du **format** est celle de l'en-tête, et une mise à jour de §0.5 seule ne la change pas. Chaque fiche porte la date et le commit de son relevé : un chiffre sans date ni commit est un défaut de cette section.

**Décision du propriétaire du 2026-12-27.** La v1 de l'écosystème prend **iCloud Drive** comme source éditoriale. Dropbox reste dans la spec et vient ensuite, chaque site fournissant sa propre application Dropbox ; WebDAV et kDrive sont décrits (§4.13). Aucun provider ne devient normatif. **Aucune implémentation n'est déclarée conforme à la 2.19 ni à la 2.20** (racines du corpus, dossiers en `_`). Au 2026-12-30, le plugin en rejoue les fixtures d'ingestion sur son `main` (0.28.0), mais cette version n'est pas publiée ; les deux sites qui ingèrent, restés en 0.25.1, en ont écrit une partie de leur côté, sans les fixtures.

### Plugin Astro `@regrets/hyperfocale` (v0.25.1 publiée sur npm ; v0.28.0 sur `main`, non publiée)

**Conformité** : ✅ Conforme sur le contrat d'adaptateur (§2.0), obligations v2.6 comprises, aligné sur les profils de l'Annexe G depuis la v0.12.0, et **§1.11 (contenus embarqués) implémentée depuis la v0.17.0** — plus aucune obligation ouverte. **La couche 4 (ingestion) est implémentée depuis la v0.19.0** : les 109 fixtures cross-language de la spec (`main@18f48de`) passent toutes. **Les deux obligations rouvertes par la v2.11 sont refermées en v0.20.0** (fusionnée le 2026-10-20, publiée sur npm le 2026-10-21) : les originaux (§1.9) et leur exclusion par la garde de publication (§4.11). Un site resté sur la 0.19.0 ne doit pas recevoir de dossier de travail (ex-G.12, aujourd'hui Hyperfocus). **Les versions 0.21.0 à 0.24.0** ne touchent pas le contrat §2.0 : loader Content Layer hors de `src/content/` (0.21.0, 2.12), options du loader (0.22.0), i18n et jetons des composants (0.23.0), feuilles émises à la demande (0.24.0). La 2.13 et la 2.15 avaient ouvert trois écarts hors du contrat §2.0 — pagination, tri, sous-séries (§1.6, §1.8) —, relevés sur `main@f8d1a52` et **refermés en v0.25.0** ([plugin#144](https://github.com/izo/hyperfocale-astro-plugins/pull/144), fusionnée le 2026-10-25 ; 851 tests unitaires et composants et 76 e2e verts). **v0.25.0 retire aussi le preset `project`** : changement cassant pour un site qui l'utilisait.

**Relevé du 2026-12-30, `main@4eb725c`** (2026-12-27, étiquette `v0.28.0`), par lecture du code et du CHANGELOG ; la CI de ce commit est verte pour le typage et les tests unitaires, les tests e2e n'y ont pas tourné. **Les versions 0.26.0, 0.27.0 et 0.28.0 n'ont jamais été publiées** ([plugin#189](https://github.com/izo/hyperfocale-astro-plugins/issues/189)) : un site qui installe le paquet reçoit la 0.25.1, sans rien de ce que le tableau note « 0.26.0 » et au-delà. Les fixtures `ingestion/` de la 2.20 (`main@2624058`) sont rejouées, ainsi que le tri et le parent d'une série de `format/`.

**Ce que la 0.28.0 ne couvre pas**, et que son README ne revendique pas : l'assainissement du HTML rendu depuis le body (§1.12, §2.0), la liste blanche d'hôtes et le contrôle des adresses à la récupération d'URL (§1.12 ; `fixtures/security/` n'est pas rejoué), `routes.json` de `fixtures/format/`, et les exigences de §4.0 sur les providers autres que les liens symboliques, non revérifiées. Le service isolé des documents joints (§1.12) revient au site. La conformité à la 2.17 et aux versions suivantes est donc **partielle**.

> Le paquet s'appelait `@izo/hyperfocale` jusqu'au 2026-08-04. Le scope `@izo` ne correspondait à aucun compte npm et aucune version n'avait jamais été publiée sous ce nom : le renommage n'a rien cassé.

| Obligation | Statut | Note |
|------------|--------|------|
| Slug regex | ✅ | Enforced par Astro |
| `title` + `date` requis | ✅ | `dateRequired` configurable via preset, comme §1.3 et §2.0.1 le prévoient (défaut `true`) |
| `description`, `cover`, `location` | ✅ | Tous optionnels, présents |
| `draft` respecté | ✅ | |
| `lang` lu | ✅ | Ajouté au schéma Zod (v0.3.0) |
| Bloc `iptc.*` | ✅ | `z.looseObject()` pour `iptc.custom.*` — champs inconnus transmis (v0.4.0) |
| Mode distant (`images[]`) | ✅ | `getSeriesImages()` détecte `images[]` ; SeriesGallery/Lightbox gèrent les URLs distantes (v0.3.0) |
| Documents joints (§1.9) | ✅ | Implémenté en **v0.7.0** : `classifyAttachment()`, `getSeriesAttachments()`, bloc `attachments:`, `files[]` en mode distant, `<SeriesAttachments>` rendu après la galerie (invariant §1.9) |
| Manifeste d'images (§1.5.1) | ✅ | Implémenté en **v0.10.0** : priorité `images:` > `images.json` > `media/`, formes courte et longue, résolution des trois formes d'URL, clé `files`. Le manifeste est lu en `?raw` puis parsé dans un `try` — un import JSON ferait échouer le bundler au parsing, là où §1.5.1 impose un repli sur `media/` sans échec de build |
| Page d'index de section (§1.10) | ✅ | Implémentée en **v0.9.0** : champ `type`, exclusion des listings, `date` non requise pour une section. `isSection()` ne teste que `type` — jamais l'absence de date (« discriminant explicite »). Helpers `isSection()` / `getSections()` exposés ; la route de section reste au site consommateur (§1.10 la donne en PEUT) |
| Séries imbriquées (§1.8) | ✅ | Implémentées en **v0.12.0** : `getSubSeries()` et line-up rendu sur la page du conteneur, tri par `lineup_order` puis date décroissante. **Depuis la v0.25.0**, le parent d'une série est son plus proche ancêtre *qui est une série* (§1.8, précisé en 2.16) : un dossier de rangement intercalé (`conteneur/lots/sous-serie/`) ou une page de section (§1.10) ne l'écarte plus. Avant, seules les entrées situées exactement un segment plus bas étaient retenues |
| Profils de contenu (Annexe G) | ✅ | Les **onze profils** de l'annexe — `series` et dix hors noyau — sont couverts depuis la **v0.14.0** ; le preset `project` (G.12), ajouté en **v0.20.0**, est **retiré en v0.25.0** (G.12 est passé dans Hyperfocus, 2.14) ; leurs prefix restent localisés en français, ce que §2.0.1 autorise |
| Originaux (§1.9, v2.11) | ✅ | **v0.20.0** : `isOriginal()`, exclus de la galerie, des documents joints, de `files[]` et de la couverture ; l'exclusion se fait dès le glob, sans quoi Vite émettrait le fichier au build. Le motif du glob est insensible à la casse (une classe par lettre, `[rR][aA][fF]`) : une graphie mixte comme `.Raf` est exclue aussi ([#125](https://github.com/izo/hyperfocale-astro-plugins/issues/125)) |
| Garde : originaux (§4.11, v2.11) | ✅ | **v0.20.0** : `publishable(snapshot)`, `guard-originals-excluded` (`count`, `bytes`), `guard-oversize` sur la projection, règle 12 de §4.10. Fixtures rejouées sur `main@51cbf73` (spec 2.11, 207 fichiers à cette date) |
| Ingestion (couche 4) | ✅ | Implémentée en **v0.19.0**, en quatre sous-chemins **additifs** : `/ingest` (contrat, agnostique du runtime), `/ingest/fs`, `/ingest/dropbox`, `/ingest/webdav`, plus les commandes `validate`, `snapshot` et `diff` du CLI. Les 109 fixtures alors présentes dans `fixtures/ingestion/` (spec 2.10, `main@18f48de`) sont copiées à une ref épinglée et rejouées en totalité. L'entrée racine n'atteint aucun code d'ingestion : rien ne change pour un site qui ne l'importe pas. **v0.28.0** *(non publiée)* ajoute `/ingest/icloud` (`ICloudDriveProvider` : un fichier non téléchargé est lu ou listé `placeholder`, jamais omis, §4.8) et `kDriveWebDAVUrl`, non éprouvé sur un kDrive réel |
| Contenus embarqués (§1.11) | ✅ | Implémentés en **v0.17.0** : champ `embeds`, `getSeriesEmbeds()` (résolution dans l'ordre du tableau, `playable` = plateforme reconnue + `id` présent), `<SeriesEmbeds>` rendu **en façade** (le poster s'affiche, l'iframe n'arrive qu'au clic ; sans JavaScript la façade reste un lien fonctionnel), liste de plateformes ouverte (valeur inconnue → repli en lien), posters exclus du scan de galerie. Vocabulaires (`EMBED_PLATFORMS`, `ATTACHMENT_KINDS`) exportés à la racine en v0.17.1 |
| URLs (§1.6, v2.13) | ✅ | Routes injectées sur l'`id` du loader, c'est-à-dire sur le chemin (`${prefix}/[...slug]/`) : règle *Identité* respectée. **Depuis la v0.25.0**, la page *n* d'une galerie est servie à `${prefix}/[...slug]/page/[n]/` (le dossier `page` est réservé), ce qui supprime la collision entre la page 2 d'une galerie et une sous-série `2` ; l'ancienne forme `${prefix}/[...slug]/[n]/` redirige en 301 sauf collision avec une série réelle. **Les URLs des pages 2 et suivantes ont changé** |
| Données de retour (§4.2, v2.18) | ✅ | **v0.27.0** (`342acdd`, 2026-11-18), **non publiée** — la version en ligne sur npm ne l'a pas : `isExcluded` écarte `_responses/` à la racine sans règle du consommateur, casse du premier segment ignorée ; `writeResponse` (`/ingest`) n'écrit que sous ce dossier et refuse tout autre chemin ; un delta qui ne porte que lui ne signale aucun changement. Les fixtures `responses` de la 2.18 passent (copie épinglée sur `21d9ca7`). Profil Livraison (G.13) : sous-chemin pur `/delivery` (validation des notes, document de réponse v1, rendu) et composant `SeriesPoll` (§3.1), dont le script client est exporté pour les sites qui ne connaissent leurs images qu'après authentification. Relevé le 2026-11-18, suite de tests exécutée |
| Dossiers non publiés (§1.2, §4.2, v2.20) | ✅ | **v0.28.0**, **non publiée** : tout dossier en `_`, à toute profondeur, `node_modules` et `__MACOSX` sont écartés de l'ingestion, du `seriesLoader`, de la collection virtuelle et des globs de médias. La 0.25.1 publiée les lit comme du contenu |
| Racines du corpus (§1.13, §4.11, v2.20) | ✅ | **v0.28.0**, **non publiée** : `parseCorpusConfig`, `rootOfPath`, `isReservedName` (`/ingest`) ; `validateSnapshot` lit `hyperfocale.json`. **À la charge du consommateur** : passer ces racines à `publishable` **et** à `guardChangeSet` — sans elles, rien n'est écarté, et un dossier hors racines part sans avoir été contrôlé |
| Modèle de confiance (§1.12, v2.17) | ⚠️ | **v0.27.0**, **non publiée** : `index.mdx` n'est plus lu, formes d'URL et références sûres jugées par le schéma, le loader et le rendu, bornes de lecture, identifiants d'embed, liens symboliques jamais suivis (`entry-symlink`), seuils de garde actifs par défaut. **Manquent** l'assainissement du body et le contrôle des URL récupérées (ci-dessus) |
| Passthrough racine (champs inconnus) | ✅ | `z.looseObject()` racine — les extensions site-spécifiques ne sont jamais rejetées (v0.4.0) |
| Tri date desc | ⚠️ | **Depuis la v0.25.0**, `getSeriesList()`, `getSubSeries()` et `querySeries()` comparent la date calendaire seule, départagent à égalité par titre puis chemin et placent les séries sans date après les datées (§1.6, 2.15) ; images et documents joints se trient dans l'ordre canonique de §4.1. Les brouillons sont absents des listings et des routes en production. **Écart de la 0.25.1 publiée depuis la 2.17** : le jour est lu sur la `Date` déjà coercée par le schéma, donc en UTC, alors que la spec fixe le jour **écrit** (§1.3) — une date avec heure et fuseau (`2026-06-15T23:30:00-05:00`) peut tomber la veille ou le lendemain ; sans effet sur une date `AAAA-MM-JJ` seule. **Corrigé en v0.27.0** *(non publiée)* : schéma et loader ramènent la date au jour écrit, et `sort-series.json` passe |

**Changements depuis v0.4.0** :
- **v0.7.0** — documents joints (§1.9) ; slot de layout du site consommateur (options `layout`, `injectRoutes`) ; `galleryLayout: 'grid' | 'column'` ; images locales ordonnées portant leur `alt`.
- **v0.8.0** — presets de domaine (option `preset`) ; option `listRoute` (désactive l'injection de la route d'index) ; correctif de packaging : `<SeriesFilter>`, `<SeriesMap>` et `<SeriesMasonry>` étaient livrés mais absents du champ `exports`, donc non importables.
- **v0.9.0** — page d'index de section (§1.10) ; renommage du paquet en `@regrets/hyperfocale`. Correctif structurel associé : le module virtuel `virtual:hyperfocale/collection` redéclarait le schéma en dur et avait divergé de la source sur §1.9. Il délègue désormais au schéma exporté — sans quoi le correctif §1.10 n'aurait atteint aucun site installé par `hyperfocale init`.
- **v0.10.0** — manifeste d'images externalisé (§1.5.1).
- **v0.11.0** — `pageSize` exposé dans le résultat de pagination (§3.2).
- **v0.12.0** — séries imbriquées (§1.8) : `getSubSeries()`, line-up, champ `lineup_order` ; preset canonique renommé `series` (`photo` conservé en alias déprécié, retiré en 1.0) ; option `imageOptimization` et `srcset` omis en développement, où les endpoints d'optimisation d'un hébergeur n'existent pas.
- **v0.13.0** — `images[]` valide enfin les trois formes que `getSeriesImages()` traitait déjà : une entrée `{ file: '01.jpg' }` était rejetée par Zod avant d'atteindre le helper qui savait la lire.
- **v0.14.0** — les cinq profils manquants de l'Annexe G (`event`, `app`, `book`, `place`, `screen`) ; `music` aligné sur G.8, qui donne la date de sortie optionnelle ; `published` déprécié au profit de `draft`.
- **v0.15.0** — `theme: 'none'`, qui n'injecte aucune feuille. Remonté par `laurenceguenoun.com`, premier site à monter le plugin en **couche data seule** — schéma et helpers, pages entièrement maison : il embarquait les 30 custom properties du thème sur toutes ses pages sans qu'une règle les lise. Cet usage-là n'était pas prévu ; il est désormais un cas pris en charge.
- **v0.16.0** — `theme: 'light'` / `'dark'` agissent enfin sur l'apparence (#FE-012) : l'attribut `data-hf-theme`, sur lequel `base.css` articulait déjà ses trois blocs, est posé par un script inline en `head-inline` — avant le premier paint. Referme le point *Connu* de la v0.15.0.
- **v0.17.0** — contenus embarqués (§1.11) : champ `embeds`, `getSeriesEmbeds()`, `<SeriesEmbeds>` en façade, posters exclus du scan de galerie. La construction de l'URL de lecture vit dans le composant, pas dans le schéma — §1.11 ne fige aucun gabarit d'iframe.
- **v0.17.1** — `ATTACHMENT_KINDS`, `EMBED_PLATFORMS` et leurs types exportés par l'entrée racine ; ils n'étaient atteignables que via `/helpers`, sous-chemin qui importe `astro:content` et n'est pas chargeable hors runtime Astro.
- **v0.18.0** — helpers multi-collections : la plupart des helpers acceptent un nom de collection en argument (`collectionName` pour `querySeries`), `getAllSeries()` expose la collection brute, et le cache — jusqu'ici scalaire, il servait une collection pour une autre sur un site bilingue — est indexé par collection. Besoin remonté par `mathieu-drouet.com` (une collection par locale).
- **v0.18.1** et **v0.18.2** — correctifs de sécurité, sans changement d'API : les données de contenu injectées dans un `<script>` (JSON-LD, lightbox) ne peuvent plus le refermer (`<` échappé en `\u003c`) ; `embeds[].id` ne peut plus détourner l'URL de lecture d'un embed.
- **v0.19.0** — couche 4 (ingestion) : snapshot, diff, validation (§4.10), garde de publication fail-closed côté base (§4.11), providers filesystem, Dropbox et WebDAV, états de publication, CLI `validate` / `snapshot` / `diff`. Le frontmatter y est lu en schéma YAML 1.2 *core*, comme §4.10 le demande.
- **v0.20.0** (publiée le 2026-10-21) — spec 2.11 : originaux (§1.9), projection publiable et `guard-originals-excluded` (§4.11), preset `project` (G.12). Corrige au passage `.tif` et les extensions d'image en majuscules, classées en documents joints. `ORIGINAL_EXTENSIONS` et `PROJECT_STATUSES` exportés à la racine.
- **v0.21.0** (2026-10-24) — spec 2.12 : `seriesLoader` (`/loader`) et résolveur de médias (`/media`) hors de `src/content/` ; ordre éditorial d'une source distante dans `images:` du frontmatter (§1.5.1). Besoin remonté par `mathieu-drouet.com`.
- **v0.22.0** (2026-10-24) — option `prepare` du `seriesLoader` (replis du contrat appliqués avant `parseData`), `sections`.
- **v0.23.0** (2026-10-24) — i18n des 9 composants (`locale`, `labels`, dictionnaires `fr`/`en`), jetons `--hf-*` sans couleur en dur, options par instance.
- **v0.24.0** (2026-10-25) — `SeriesAttachments` : variante `inline`, attributs par document, nom accessible, feuille émise à la demande (`componentStyles`) et importable en cascade layer.
- **v0.25.1** (2026-10-27) — correctifs sans changement du contrat : composants du barrel `/components`, types du module virtuel ([plugin#148](https://github.com/izo/hyperfocale-astro-plugins/issues/148), [#149](https://github.com/izo/hyperfocale-astro-plugins/issues/149)).
- **v0.25.0** (2026-10-25) — alignement sur la 2.15 : pagination sous `page/` avec redirection de l'ancienne forme, tri par date calendaire, ordre canonique NFC, sous-séries à travers rangement et section ; **retrait du preset `project`**.
- **v0.26.0** (2026-10-31, **non publiée**) — flux RSS, JSON Feed et sitemap de l'Annexe E (option `feeds`) ; composants alimentés par des images déjà résolues (`ResolvedImage`, `imageProvider`), `SeriesPagination` et `SeriesLineup` ; fichiers système de `media/` exclus des documents joints ; schémas d'URL refusés dans `embeds[].url` et `files[].url` ; cache de hash (§4.4). `sort: 'title'` suit l'ordre canonique et non plus la collation locale.
- **v0.27.0** (2026-11-18, **non publiée**) — spec 2.17 et 2.18 : modèle de confiance (§1.12, en partie), jour écrit (§1.3), seuils de garde par défaut (§4.11), `publishable()` sans `source`, fixtures de la couche 1 ; `_responses/`, `writeResponse`, `/delivery` et `SeriesPoll` (G.13). Plusieurs ruptures, listées à son CHANGELOG.
- **v0.28.0** (2026-12-27, **non publiée**) — spec 2.19 et 2.20 : `hyperfocale.json`, dossiers en `_` jamais lus, contrôles de sécurité sur tout ce qui est publié, provider iCloud Drive, ETag faible ignoré (§4.4), redirections WebDAV sans identifiants hors de l'origine (§4.0). Extension du plugin : `x-mdx-forbidden` pour un `.mdx` autre qu'un index sous une racine `pages`.
- Socle : **Astro 7** (`peerDependencies` : `^7.0.0`), TypeScript 7, Zod 4.

**Presets vs Annexe G — écart refermé en v0.12.0** :

Le plugin expose un preset par profil de l'annexe, sous le nom de l'annexe : `series`, `portfolio`, `music`, `catalog`, `press`, `recipe` depuis la v0.12.0, `event`, `app`, `book`, `place`, `screen` depuis la v0.14.0 (et `project` de la v0.20.0 à la v0.24.x, retiré en v0.25.0). Quatre d'entre eux — `portfolio`, `music`, `catalog`, `press` — y ont été standardisés par la v2.7, à partir de cette implémentation ; `series` s'appelait `photo` jusqu'à la v0.12.0.

| Preset plugin | Prefix plugin | Profil Annexe G | État |
|---------------|---------------|-----------------|------|
| `series` | `/series` | `series` → `/series` | ✅ nom conforme depuis la v0.12.0 ; `photo` reste un alias déprécié, retiré en 1.0 |
| `recipe` | `/recettes` | `recipe` → `/recipes` | ✅ nom conforme ; prefix localisé |
| `portfolio` | `/projets` | `portfolio` → `/portfolio` | ✅ nom conforme ; prefix localisé |
| `music` | `/discographie` | `music` → `/music` | ✅ nom conforme ; prefix localisé |
| `catalog` | `/catalogue` | `catalog` → `/catalog` | ✅ nom conforme ; prefix localisé |
| `press` | `/presse` | `press` → `/press` | ✅ nom conforme ; prefix localisé |
| `event` | `/evenements` | `event` → `/events` | ✅ v0.14.0 ; prefix localisé |
| `app` | `/applications` | `app` → `/apps` | ✅ v0.14.0 ; prefix localisé |
| `book` | `/livres` | `book` → `/books` | ✅ v0.14.0 ; prefix localisé |
| `place` | `/lieux` | `place` → `/places` | ✅ v0.14.0 ; prefix localisé |
| `screen` | `/ecrans` | `screen` → `/screens` | ✅ v0.14.0 ; prefix localisé |
| ~~`project`~~ | ~~`/suivi`~~ | ~~`project` → `/projects`~~ | ⛔ **retiré en v0.25.0** (décision du propriétaire, 2026-10-25). Il avait été ajouté en v0.20.0 (collection `work`). G.12 est passé dans Hyperfocus en 2.14 ; le plugin ne prend pas Hyperfocus en charge (D18 d'Hyperfocus, §7.4) et son schéma refuse `type: project`. Le bloc `project:` du schéma et `PROJECT_STATUSES` restent exportés, sans rendu |

Les prefix divergents ne sont pas des non-conformités — la colonne de l'Annexe G est un **prefix recommandé**, et un preset PEUT fixer le sien (§2.0.1) ; le plugin les a simplement localisés en français. Le squelette, le slug regex et les champs core sont préservés, conformément aux interdits de §2.0.1.

Les dix profils hors noyau de l'annexe (onze avec `series`) sont couverts depuis la v0.14.0. Depuis la 2.14, le profil `project` n'est plus dans l'annexe : G.12 est passé dans Hyperfocus. Le preset correspondant (v0.20.0) est **retiré en v0.25.0** ; le plugin ne prend pas Hyperfocus en charge (D18 d'Hyperfocus, §7.4). Le nom de collection d'un preset n'est pas normé par l'annexe : `work` pour `project` n'est pas un écart.

**Extensions au-delà du contrat** :
- `featured: boolean` (boost ranking) — pattern utile, officialisé en §1.3 v2.1
- `tags: string[]` — pattern utile, officialisé en §1.3 v2.1
- `published: boolean` — redondant avec `draft` ; arbitré en v0.14.0 au profit de `draft`, seul champ standardisé par §1.3. Déprécié, retiré en 1.0
- Module virtuel Vite `virtual:hyperfocale/collection` — pattern d'implémentation Astro

### Site `mathieu-drouet.com` (dépôt `izo/mdr-monorepo`)

**Conformité** : ⚠️ Couche 4 conforme v2.11 ; couche data **largement refermée depuis le passage au plugin** (`seriesLoader`, `resolveSeriesMedia`) : il reste le tri (§1.6, 2.15), et deux écarts assumés, le `.tif` et les documents joints. Relevé le 2026-12-30 sur `mdr-monorepo@4ed453f` (2026-12-29), par lecture du code ; rien exécuté. Plugin `0.25.1`, version exacte : les apports des 0.26.0 à 0.28.0, non publiées, n'y sont pas. Les obligations de §1.12 (2.17) n'ont pas été relevées. Précédent relevé : 2026-10-25, [mdr#331](https://github.com/izo/mdr-monorepo/issues/331). Anciens écarts, fermés : [mdr#307](https://github.com/izo/mdr-monorepo/issues/307), [#308](https://github.com/izo/mdr-monorepo/issues/308).

> Le site vivait dans `izo/mathieu-drouet.com` jusqu'au 2026-08-22. Ce dépôt est archivé ; contenu et site sont dans `izo/mdr-monorepo`, organisé autour du contenu (`content/`) et consommé par le site Astro, les apps iOS/tvOS et Android, et un serveur MCP. Migration v2.1 terminée le 2026-05-19 (`docs/migration-spec-v2.1.md`).

| Obligation | Statut | Note |
|------------|--------|------|
| Slug regex | ✅ | |
| `title` + `date` requis | ✅ | `baseSeriesSchema({ dateRequired: true })` appliqué par `seriesLoader` (`parseData`) ; `series_id` et `description`, que le corpus n'a pas toujours, sont posés par `prepare` (replis signalés au build) |
| Passthrough (champs inconnus) | ✅ | Le loader maison et sa liste blanche de 13 champs sont remplacés par `seriesLoader` ; le schéma du socle est `looseObject` à la racine, et `serializeSeries` sélectionne explicitement les champs publiés |
| Dossier `media/` | ✅ | Médias hors dépôt (disque local + bucket R2 privé), servis par le Worker |
| Manifeste d'images (§1.5.1) | ✅ | Séries : `resolveSeriesMedia` du plugin (`images:` > `images.json` > `media/`, ordre du tableau, formes courte et longue). Reste hors spec et assumé : `listMedia` (boutique, portfolio) range encore la couverture en tête puis trie par `localeCompare` |
| Couverture par défaut (§1.6) | ✅ | Première entrée rendue par le résolveur du plugin (séries) |
| Pas de récursion (§1.8) | ✅ | Le repli sur `media/` passe par `resolveSeriesMedia` (`withFileTypes`, fichiers seulement) |
| Formats images (`.tif`, `.tiff`) | ⚠️ | Écart **assumé** : le TIFF reste une image pour l'ingestion (R2) mais est écarté des galeries (`isGalleryImagePath`) ; la garde l'annonce par `x-mdr-tiff-not-displayed` (warning) pour que le contributeur exporte en JPEG |
| Documents joints (§1.9), mode distant (§1.5) | ⚠️ | Écart **assumé** (décision du 2026-11-21, [mdr#308](https://github.com/izo/mdr-monorepo/issues/308)) : un document de `media/` (PDF…) part dans R2 mais n'est ni listé ni affiché — la page de série ne garde que les images (`isGalleryImagePath`), et `SeriesAttachments` du plugin ne sert qu'au ZIP (`download: true`, badge « ↓ ZIP »). Inchangé au 2026-12-30 : [mdr#319](https://github.com/izo/mdr-monorepo/issues/319) (tout passer par le plugin), fermée le 2026-12-16, ne les affiche pas. Mode distant : le site et l'API des apps lisent `images:` par `resolveSeriesMedia` ([mdr#462](https://github.com/izo/mdr-monorepo/issues/462), 2026-12-16) ; `files[]` n'est pas exercé. Relevé le 2026-11-21 sur `mdr-monorepo@25b7bbd`, puis le 2026-12-16 pour l'API des apps |
| Page d'index de section (§1.10) | ✅ | 18 fichiers `index*.md` en `type: section`, sur 859 (2026-12-30) |
| `draft` respecté | ✅ | |
| Bloc `iptc.*` | ✅ | 548 `index*.md` le portent ; le site en retire les métadonnées des séries privées (ADR-012) |
| Contenus embarqués (§1.11) | — | Non exercés : aucune série ne porte `embeds:` |
| Ingestion (couche 4) | ✅ | Runner local (agent launchd) sur `@regrets/hyperfocale/ingest` et `/ingest/fs` (plugin `0.25.1`) : snapshot, diff, validation, garde. **Source éditoriale : iCloud Drive depuis le 2026-12-27** (ADR-025 du dépôt), lue comme un dossier local ; le code Dropbox reste, une seule source active. La 0.25.1 n'a pas de provider iCloud : le site ajoute sa propre garde, qui bloque avant toute écriture sur un marqueur `.<nom>.icloud` (§4.8), à retirer à la montée de version. Les copies de conflit iCloud d'un média ne sont pas détectées. Gardes propres au site sous des codes `x-mdr-*` (§4.10) |
| Racines et dossiers non publiés (§1.2, §1.13, v2.20) | ⚠️ | Tenus par le site et non par le plugin (`tree-guard.ts`, ADR-026 au statut *proposée*) : lecture de `hyperfocale.json`, `roots-invalid` sans repli, `entry-outside-roots`, dossiers en `_`, `node_modules` et `__MACOSX` jamais publiés ; sans fichier, huit racines par défaut. **Les fixtures `roots/` ne sont pas rejouées.** Deux différences avec la spec : `hyperfocale.json` n'est pas publié (§1.13 en fait une entrée ordinaire), et une exclusion qui retirerait un contenu en ligne demande une relecture (`x-mdr-excluded-published`). À remplacer par le plugin 0.28 une fois publié |
| Originaux (§1.9, v2.11) | ✅ | Non exercés — le corpus n'en contient pas —, mais protégés depuis le 2026-10-20 ([mdr-monorepo#246](https://github.com/izo/mdr-monorepo/pull/246)) : diff, garde et snapshot publié passent par `publishable()` du plugin 0.20.0 |
| Livraison (G.13, v2.18) | ✅ | Extension de site en place **avant** le profil, qui en est issu (ADR-018 du dépôt), puis alignée sur lui. Relevé le 2026-11-18 sur `mdr-monorepo@01b8f28` (fusionné dans `main`, **pas encore déployé**), suite de tests exécutée. Bloc `delivery:` à booléens stricts (le schéma refuse une autre valeur au build) ; `download: true` à la racine reste lu pour les séries publiques, forme propre au site. Notes entières de 1 à 5, une par photo, toutes requises (`src/lib/poll.ts`), document de réponse v1 dont `series` est le chemin depuis la racine du corpus (`archives/<chemin>`), refus du téléchargement côté serveur tant qu'aucune réponse n'est enregistrée, échec fermé si l'état ne se lit pas (`/api/private-download`). Le site garde ses propres copies des primitives et du formulaire tant que le plugin qui les porte (0.27.0) n'est pas publié — toujours le cas au 2026-12-30 ; déploiement non revérifié |
| Données de retour (§4.2, v2.18) | ✅ | Relevé le 2026-11-18 avec la ligne précédente, revu le 2026-12-30. Les réponses vivent dans le stockage objet privé du site (`polls/<chemin>.json`, servi par aucune URL) et le runner local en dépose une copie dans la source : `_responses/archives/<chemin>/poll.json` et `poll.md` à côté. Le site est sur une version du plugin antérieure à l'exclusion par défaut : il écarte `_responses/` par sa propre règle (`MDR_EXCLUSIONS`, premier segment, casse ignorée), à retirer à la montée de version. Depuis le passage à iCloud Drive, l'export écrit dans le dossier local, sans jeton ; en mode Dropbox, il demanderait la portée `files.content.write` (§4.0). Un échec d'export ne bloque pas la publication : les réponses restent dans le stockage du site |
| Tri date desc | ⚠️ | `sortSeriesByDate` (`src/lib/utils.ts`) trie sur `getTime()` **sans départage**, et les sous-séries (`page-series.astro`) comme l'API des apps (`generate-api.ts`) départagent par chemin en `localeCompare`, sans le titre : la 2.15 demande la date calendaire seule, puis titre croissant, puis chemin, sur les octets (§1.6). Le cas est réel, 62 dates étant partagées par plusieurs séries d'archives ; aucune ne porte d'heure, la règle du jour écrit est donc sans effet. Inchangé au 2026-12-30. Le `compareSeriesOrder` du plugin n'est exporté dans aucune version, 0.28.0 comprise ; `compareCanonical` l'est (`/ingest`) |

**Extensions strictement site-spécifiques (hors spec)** :
- `private` + `password_hash` — séries protégées par mot de passe (connues de la garde §4.11 comme extension de site)
- `download: true` à la racine du frontmatter — ZIP d'une série publique ; précurseur de `delivery.download` (G.13, 2.18), que le site lit aussi. `poll` n'est plus lu qu'en `delivery.poll`
- `artist`, `bio_source`, `genres` — pipeline de génération de bios via LLM
- Routage par collection (`series`, `series_fr`, `projects_*`, `store_*`) — pattern i18n documenté en Annexe F stratégie 3. Conventions de nommage des locales divergentes selon le type de contenu (archives : `index.md` = FR ; pages : `{slug}.md` = EN)
- Champs e-commerce (`price`, `paage_url`, `source_url`, `format`, `edition`, `available`) — strictement hors spec

### Site `laurenceguenoun.com`

**Conformité** : ✅ Conforme v2.8 (mise en conformité du 2026-08-23) sur le format. Plugin en **couche data seule** : `baseSeriesSchema`, `seriesLoader` et helpers, `injectRoutes: false`, `theme: 'none'`, pages et design entièrement maison. Relevé le 2026-12-30 sur `main@c2d245c` (2026-12-27), par lecture du code ; rien exécuté. `package.json` déclare `^0.25.0`, le verrou installe la **0.25.1**. Depuis [laurenceguenoun#27](https://github.com/izo/laurenceguenoun/pull/27), fusionnée le 2026-12-27, le contenu s'écrit dans iCloud Drive avec Hyperfocale CMS et se recopie dans le dépôt par une commande lancée à la main. Les obligations de §1.12 (2.17) n'ont pas été relevées.

| Obligation | Statut | Note |
|------------|--------|------|
| Structure §1.2 | ✅ | `galleries/<slug>/index.md` + `media/` depuis le 2026-08-23 (193 médias) |
| `title` + `date` | ✅ | `date` posée sur les 8 séries — la même pour toutes : galeries thématiques sans chronologie. Le site trie par `order`, puis, pour une galerie qui n'en porte pas, par date décroissante, titre et chemin en ordre canonique. À date égale, le tri par défaut de §1.6 rend l'ordre des titres, pas celui de l'auteur : un autre consommateur doit lire `order` |
| `type` | ✅ | `series` partout ; la nature d'une galerie se lit à la présence de `images[]` ou `embeds[]` |
| Contenus embarqués (§1.11) | ✅ | 11 embeds Vimeo à la forme §1.11 depuis le 2026-08-12 — l'ancien bloc `videos[]` a servi de prototype à §1.11 |
| Bloc `iptc.*`, `tags`, `location` | ✅ | Renseignés depuis le 2026-08-23 |
| `draft` respecté | ✅ | Écart refermé le 2026-12-27 : toute page qui liste ou rend des galeries passe par `src/lib/galleries.ts`, qui écarte `draft: true` (et `published: false`, `private: true`) ; les photos d'une série masquée ne sont pas importées, donc pas copiées dans la sortie. Aucune des 8 galeries n'est en brouillon |
| Ingestion (couche 4) | ⚠️ | `content:sync`, simulation par défaut, sur `/ingest` et `/ingest/fs` du plugin : listing complet exigé, `validateSnapshot`, `publishable`, diff et garde à seuils propres au site. Il ne commite ni ne déploie rien. **Couverture non établie** : le relevé n'a pas confronté la commande aux règles de §4.10 et §4.11, et elle a ses propres tests, pas les fixtures de la spec |
| Racines et dossiers non publiés (§1.2, §1.13, v2.20) | ⚠️ | Tenus par le site : `hyperfocale.json` lu sans repli (`roots-invalid`), `entry-outside-roots`, dossiers en `_`, `node_modules` et `__MACOSX` ignorés. **Plus strict que §1.13** : le site ne sait lire que `galleries` (séries) et `pages`, refuse toute autre racine de ces deux genres, et refuse deux racines de même chemin là où la spec garde la première. Fixtures `roots/` non rejouées |

**Écart assumé** : `images[].url` et `embeds[].poster` sont surchargés en `image()` d'Astro (validation au build, WebP responsive) ; `getSeriesEmbeds()` et `<SeriesEmbeds>` ne sont donc pas utilisés.

### Hyperfocale CMS (Swift — CLI, macOS, iOS)

**Conformité** : ⚠️ Vise **v2.12-draft** hors couche 4 (`Hyperfocale.specVersion`, depuis le 2026-10-24). Relevé le 2026-10-25 sur `main@ac59e39`, par lecture du code et de son `CLAUDE.md` : rien n'a été compilé ni exécuté.

- Noyau `HyperfocaleCore` sans accès au système de fichiers : **lecture tolérante, écriture stricte** (champs inconnus, ordre des clés et style YAML préservés ; n'émet que du Hyperfocale conforme).
- Couvre le core, `iptc.*`, documents joints, manifeste `images.json`, `embeds` (§1.11), profils de l'Annexe G (date optionnelle selon le profil), validation (`hyperfocale check`).
- **Non implémentée** : la couche 4. Décision du 2026-09-29 : le CMS écrit dans Dropbox, la synchro du site publie. Les apps et le CLI n'ouvrent plus qu'un **dossier** (local, Dropbox ou iCloud Drive) ; un dossier Dropbox ou iCloud est reconnu au chemin comme une source distante (`CloudWorkspace`, première tranche de [cms#77](https://github.com/izo/hyperfocale-cms/issues/77)). Pas d'accès à l'API Dropbox ni de File Provider complet.
- **Écriture pour une cible distante** : refermée le 2026-10-24 ([cms#93](https://github.com/izo/hyperfocale-cms/pull/93), spec 2.12) — jamais d'`images.json` dans une source distante, l'ordre non alphabétique va dans `images:` ; `series_id` toujours écrit ; `draft: true` par défaut. Validation alignée sur §4.10 et 31 fixtures de la spec rejouées ([cms#92](https://github.com/izo/hyperfocale-cms/pull/92)). Les contraintes du site (`MDR Content/` : exclusions, média de plus de 40 Mio écarté, TIFF signalé) sont codées en dur.
- **Originaux (§1.9)** : portés dans `HyperfocaleCore` ([cms#86](https://github.com/izo/hyperfocale-cms/pull/86), [#91](https://github.com/izo/hyperfocale-cms/pull/91)) ; `swift test` rendait 1 315 tests verts le 2026-10-24, avant le retrait du code GitHub. **Profil `project` (G.12)** : repris par Hyperfocus depuis la 2.14, le CMS ne l'a pas relevé.
- **Écarts relevés à la lecture le 2026-10-25** (§4.2, §1.8) : le magasin **liste** les fichiers cachés et l'inventaire de `media/` (`MediaResolver.inventory`) ne filtre aucun fichier système — un `.DS_Store` ressort comme pièce jointe, et `Thumbs.db`, `desktop.ini` et `Icon\r` ne sont nulle part nommés. Seuls les dossiers cachés et le calcul des collisions écartent les chemins à point. Correctif fusionné le 2026-10-25 ([cms#106](https://github.com/izo/hyperfocale-cms/pull/106), `SystemFile.isSystem` appliqué à l'inventaire de `media/`) — **non compilé ni testé**, à vérifier par `swift test --filter SystemFileTests`. `ContentDiscovery` ne traite jamais une section comme un conteneur (`ContentDiscovery.swift:124-129`) ; ce que la 2.16 de §1.8 dit aussi. Non relevé sur une série rangée sous une section dans un conteneur.
- **Canal GitHub retiré** ([cms#78](https://github.com/izo/hyperfocale-cms/issues/78), étapes 1 à 5, fusionné le 2026-10-24) : plus de connexion, de jeton, de `publish` ni de `status`. ⚠️ Le retrait a été fait par grep et relecture : **ni `swift build`, ni `swift test`, ni `xcodebuild` n'ont été lancés depuis**, et rien n'a jamais tourné sur un vrai `MDR Content/` ni sur appareil (de l'aveu du `CLAUDE.md` du dépôt).

### hyperfocale-vault (macOS)

**Conformité** : ✅ Vise **v2.11-draft** — c'est le besoin qui a fondé les originaux (§1.9) et le profil Projet (G.12) ; ADR-034 du dépôt.

- **Producteur G.12** : un projet est un dossier `<slug>/index.md` + `media/` portant les originaux ; `draft: true` toujours écrit, aucun `type`, bloc `project:` et `iptc:`. Le fichier fait foi, les champs inconnus et le body sont préservés.
- **Export vers une série** (« Exporter en série web… ») : nouveau dossier `<slug>/`, `media/` d'images rendues seulement, sans bloc `project:` — la voie de publication que la v2.11 prescrit.
- **Écart** : vérifié contre les règles de §0 et G.12, pas contre les fixtures de `fixtures/ingestion/`, absentes du dépôt.
- **Hyperfocus (2.14)** : G.12 est repris par Hyperfocus ([`spec-hyperfocus.md`](https://github.com/izo/hyperfocus/blob/main/spec-hyperfocus.md)). Relevé le 2026-10-25 sur `main@41ff8f5`, par lecture du code : le vault produit un dossier **sans** `type: project` (Hyperfocus en fait l'unique discriminant) ; son `ProjectStatus` connaît `prospect`, `en-cours`, `livre`, `archive` et un cas `other(String)`, contre sept statuts (`en-pause` et `abandonne` manquent) ; aucune trace des opérations `set-next`, `add-journal-entry`, `capture` / `file-note` (`inbox/`) ni `adopt-project` n'a été trouvée à la recherche (`inbox`, `adopt`, `journal`, `en-pause`, `abandonne` : seuls des journaux d'audit sans rapport). Aucune des fixtures d'Hyperfocus n'a été rejouée. Le vault est donc un producteur G.12, pas encore un outil Hyperfocus. **Décision du propriétaire (2026-10-25)** : il devient `hyperfocale-photos`, utilise la spec Hyperfocus et se spécialise dans les projets photographiques ([vault#189](https://github.com/izo/hyperfocale-vault/issues/189)) ; le dépôt n'est pas encore renommé.

### Site `hyperfocale.app`

**Conformité** : ✅ Site de l'écosystème, lui-même une archive Hyperfocale, refait de zéro le 2026-10-27 ([hyperfocale.app#14](https://github.com/izo/hyperfocale.app/pull/14)) sur le plugin `@regrets/hyperfocale`, en **0.25.1** depuis le 2026-10-29 : Astro 7.4, Tailwind v4, bilingue FR/EN. Relevé le 2026-12-30 sur `main@48ae85c` (2026-11-18), par lecture du code ; rien exécuté. Les quatorze fiches projets sont des contenus du profil Application (G.3) rangés dans `src/content/projects/<slug>/`, `index.md` (FR) et `index.en.md` (EN), lus par `seriesLoader` avec repli de locale (Annexe F, stratégies 2 et 3). Deux séries photo de démonstration (`src/content/demo/`, `seriesSchema`) font tourner `SeriesList`, `SeriesMasonry` et `SeriesGallery` sur la page du plugin. Onze profils, G.12 renvoyé à Hyperfocus, qui a sa page. Le site affiche la **2.18-draft** : la 2.19 et la 2.20 n'y sont pas, et la page Format ne montre pas le profil Livraison (G.13).

Deux écarts du plugin y ont été relevés et corrigés en amont (0.25.1, [plugin#148](https://github.com/izo/hyperfocale-astro-plugins/issues/148), [#149](https://github.com/izo/hyperfocale-astro-plugins/issues/149)) : le barrel `/components` n'exportait aucun composant, et `virtual:hyperfocale/collection` n'avait pas de déclaration de type. Le site a monté la 0.25.1 et retiré ses deux contournements le 2026-10-29 ([hyperfocale.app#20](https://github.com/izo/hyperfocale.app/pull/20)). **Pas en ligne** au 2026-12-30 : le nom `hyperfocale.app` n'a pas d'adresse dans le DNS. Déploiement prévu, manuel : Cloudflare Workers, assets statiques ([hyperfocale.app#16](https://github.com/izo/hyperfocale.app/pull/16)).

> Le dépôt `izo/hyperforcale-site` (graphie sic, contenu vitrine sans code) a été repris dans `hyperfocale.app` le 2026-10-20 et est à archiver.

### Exporter Lightroom (SwiftUI, v0.1.0)

**Conformité** : ⚠️ Conforme v2.1 sur le format ; les écarts originaux (RAW) et date sont corrigés dans le code depuis la fusion de [exporter-app#98](https://github.com/izo/hyperfocale-exporter-app/pull/98) (2026-10-20, `main@25344d5`), **non compilés ni testés** ; le slug legacy est encore produit — **décision du 2026-10-25 : slug pur du titre**, implémentée et fusionnée le jour même ([exporter#102](https://github.com/izo/hyperfocale-exporter-app/pull/102), `generateSlug(title:)`), **non compilée ni testée** ; sans suffixe automatique de collision (l'export écrase un dossier existant), ni garantie de la regex pour un titre non latin. Relevé le 2026-10-25 par lecture du code. La version Tauri est abandonnée depuis le 2026-10-20 ([exporter-app#100](https://github.com/izo/hyperfocale-exporter-app/issues/100)) : son backend Rust n'a jamais été versionné.

| Obligation | Statut | Note |
|------------|--------|------|
| Dossier `media/` | ✅ | |
| Slug regex | ✅ | Slug pur du titre depuis [exporter#102](https://github.com/izo/hyperfocale-exporter-app/pull/102) (fusionnée le 2026-10-25, **non compilée**) ; le format `hyperfocale-{year}-{slug}-{seq}` n'est plus produit ([exporter#45](https://github.com/izo/hyperfocale-exporter-app/issues/45)). Reste non traité : titre non latin (lettres hors ASCII acceptées par `slugify`), titre sans lettre (slug vide) |
| `date` (§2.7) | ✅ | `seriesDate` prend le jour de capture le plus récent (`days.max()`), repli sur le jour d'export ; correctif de [exporter-app#98](https://github.com/izo/hyperfocale-exporter-app/pull/98), **non compilé** ([#44](https://github.com/izo/hyperfocale-exporter-app/issues/44)). Sans aucune date de capture le repli est silencieux : la saisie manuelle que §2.7 prévoit n'existe pas dans le formulaire |
| Frontmatter core | ✅ | |
| Bloc `iptc.*` | ✅ | Mapping complet depuis le catalogue Lightroom |
| Dual naming mode | ✅ | `original` ou `sequential` (01.jpg, 02.jpg...) — officialisé en §2.7 v2.1 |
| Tri images | ⚠️ | Ordre de la collection Lightroom (`positionInCollection`, puis `captureTime`), pas alphabétique — divergence intentionnelle préservant l'ordre éditorial |
| Bloc `translations:` | ✅ | Pattern officialisé en §2.7 v2.1 |
| Originaux (§1.9, v2.11) | ✅ | Un master RAW (liste fermée de §1.9, `ExportService.rawExtensions`, insensible à la casse) est converti en JPEG pleine définition, nom de base conservé, `cover` comprise ([exporter-app#98](https://github.com/izo/hyperfocale-exporter-app/pull/98), [#96](https://github.com/izo/hyperfocale-exporter-app/issues/96)). **Non éprouvé sur Mac** ([#99](https://github.com/izo/hyperfocale-exporter-app/issues/99)) |
| Destination projet (Hyperfocus §10) | — | L'exporter n'écrit que des séries (§2.7). Décision du 2026-10-25 : la destination projet n'est pas le sujet de l'exporter ; Hyperfocus §10 est à réconcilier avec la spécialisation du vault en `hyperfocale-photos` ([vault#189](https://github.com/izo/hyperfocale-vault/issues/189)) |

---

## Philosophie

### Principes fondateurs

1. **Markdown-first** — Le contenu est du Markdown standard avec frontmatter YAML. Lisible par un humain, éditable dans n'importe quel éditeur.
2. **Filesystem = API** — La structure de dossiers EST la base de données. Pas de base externe requise, pas de config à maintenir.
3. **Core petit, extensions standardisées** — Le frontmatter obligatoire tient sur 2 champs. Le reste suit le vocabulaire IPTC pour l'interopérabilité.
4. **Portabilité totale** — Un même dossier de contenu fonctionne dans Astro, Next.js, Hugo, Obsidian, ou n'importe quel outil qui lit du Markdown.
5. **La série est l'atome** — L'unité de contenu est la série photo, pas l'image individuelle. Une série = un dossier autonome.

### Ce que cette spec définit

- Le **format de contenu** (fichiers, frontmatter, conventions)
- Les **règles métier** (tri, couverture, pagination)
- Le **contrat d'adaptateur** (ce que chaque plateforme doit implémenter)
- Le **vocabulaire d'extension** (champs IPTC supportés)
- Le **contrat d'ingestion** (couche 4) : comment un corpus édité dans une source — locale, synchronisée ou distante — devient un snapshot validé et publié

### Ce que cette spec NE définit PAS

- L'implémentation des adaptateurs (chacun a sa propre spec)
- Le design visuel (libre, seul le contrat de données est spécifié)
- Le travail à la source — projets, originaux, sélection, chaîne de développement : c'est le périmètre d'**Hyperfocus**, qui découle de cette spec et n'en est pas un profil
- Le workflow d'édition (chaque outil a le sien) — la couche 4 fixe seulement ce qui passe d'une source éditoriale à un snapshot publié, et §1.5.1 ce qu'un éditeur ne doit pas écrire dans une source distante ; ni l'une ni l'autre ne prescrit la façon d'éditer
- L'infrastructure de production (hébergeur, CDN, stockage des médias) — choix du consommateur

---

## Architecture en couches

```
┌─────────────────────────────────────────────┐
│  Couche 1 : FORMAT DE CONTENU               │
│  Frontmatter · Filesystem · Règles métier   │
│  → Universel, aucune dépendance             │
├─────────────────────────────────────────────┤
│  Couche 2 : ADAPTATEURS PLATEFORME          │
│  Astro · Next.js · Hugo · 11ty · Obsidian   │
│  · CMS headless (Strapi, Sanity, Payload)   │
│  → Un par plateforme, implémente le contrat │
├─────────────────────────────────────────────┤
│  Couche 3 : COMPOSANTS UI (optionnel)       │
│  SeriesCard · Gallery · Lightbox · Map      │
│  → Par framework (React, Astro, Web Comp.)  │
└─────────────────────────────────────────────┘
┌─────────────────────────────────────────────┐
│  Couche 4 : INGESTION (outils)              │
│  Source → Snapshot → Diff → Publication     │
│  → En amont : alimente le filesystem lu     │
│    par les couches 1 à 3                    │
└─────────────────────────────────────────────┘
```

La couche 1 est normative. La couche 2 l'est par son **contrat d'adaptateur** (§2.0), que tout adaptateur qui se dit conforme remplit ; ses descriptions par plateforme (§2.1 à §2.7) sont des **exemples**. La couche 3 est une recommandation. La couche 4 est normative **pour les outils d'ingestion** — ce qui transforme un état de source éditoriale en snapshot publié — et ne change rien à ce qu'un lecteur doit faire : un adaptateur lit toujours un corpus matérialisé sur un filesystem.

---

## Couche 1 — Format de contenu

### 1.1 — La série

Une **série** est l'unité de contenu fondamentale. Elle regroupe un ensemble de photographies autour d'un sujet, d'un lieu ou d'un moment cohérent.

Chaque série est **autonome** : toutes ses données (métadonnées + médias) vivent dans un seul dossier. Déplacer le dossier = déplacer la série.

### 1.2 — Structure filesystem

```
<content-root>/series/<slug>/
├── index.md          ← métadonnées + texte libre (frontmatter YAML + body Markdown)
└── media/            ← images de la série (pas de sous-dossiers)
    ├── 01.jpg
    ├── 02.jpg
    └── ...
```

#### Règles

| Élément | Contrainte |
|---------|-----------|
| `<content-root>` | Libre selon la plateforme. Exemples : `src/content/` (Astro), `content/` (Next.js), racine du vault (Obsidian). |
| `<slug>` | Identifiant unique. Minuscules, chiffres, tirets uniquement. Regex : `^[a-z0-9]+(-[a-z0-9]+)*$`. Utilisé dans les URLs. |
| `index.md` | Obligatoire. Contient le frontmatter YAML et le body Markdown. Encodage UTF-8. **`index.mdx` est interdit** *(v2.17)* : seul `index.md` porte une série, et un corpus qui contient un `index.mdx` est invalide (§1.12, `index-mdx-forbidden`, §4.10). Les variantes de langue `index.<lang>.md` relèvent de l'Annexe F. |
| `media/` | Plat — pas de sous-dossiers. Porte les fichiers locaux de la série ; PEUT être absent quand il n'y en a aucun (voir *Absence de `media/`*). |
| Images | Formats alimentant la galerie : `.jpg`, `.jpeg`, `.png`, `.webp`, `.avif`, `.tif`, `.tiff`. Pas de récursion dans `media/`. |
| Originaux | RAW et sidecars de développement (liste fermée, §1.9) : acceptés dans `media/`, ignorés par les lecteurs. |
| Documents joints | Tout autre type de fichier est accepté dans `media/` (PDF, vidéo, audio, archives…) et traité en document joint — voir §1.9. |
| Nommage des images | Libre, mais recommandé : `01.jpg`, `02.jpg`... (padding 2+ chiffres pour l'ordre). |

#### Absence de `media/` *(clarifié v2.13)*

`media/` porte les fichiers locaux d'une série. Une série qui n'en a aucun PEUT ne pas avoir de `media/` :

- images listées par `images:` (§1.5) ou par un manifeste `images.json` (§1.5.1) ;
- médias embarqués seulement (§1.11) ;
- conteneur sans galerie propre (§1.8) ;
- brouillon encore vide.

| Règle | Description |
|-------|-------------|
| Lecture | Un lecteur DOIT traiter un `media/` absent comme un `media/` vide : aucune image, aucun document joint, aucune erreur. |
| Écriture | Un outil qui crée une série PEUT créer un `media/` vide ; aucun lecteur ne DOIT dépendre de sa présence. |
| Raison | Ni Git ni un snapshot (§4.5) ne conservent un dossier vide : seuls des fichiers en sont des entrées. Un `media/` obligatoire mais vide disparaîtrait au premier commit ou à la première ingestion. |

Un corpus PEUT résider sur un filesystem distant ou synchronisé (Dropbox, iCloud Drive, WebDAV…) : sa sémantique reste celle d'un filesystem, indépendamment du transport — la couche 4 définit comment un tel corpus devient un snapshot publiable.

#### Profondeur de rangement *(clarifié v2.6)*

`<content-root>/series/<slug>/` est la forme **canonique**, pas une contrainte de profondeur. Un dossier de série PEUT être rangé à une profondeur arbitraire sous `<content-root>` :

```
<content-root>/archives/music/concerts/2010/<slug>/
├── index.md
└── media/
```

Les segments situés **au-dessus** du dossier de série sont des **sections de rangement** : des dossiers de classement, propres au routage du site, sans existence dans le format.

| Élément | Contrainte |
|---------|-----------|
| Section de rangement | Dossier **sans** `index.md` propre. Profondeur libre. N'est pas un contenu : pas de slug, pas de frontmatter, absente de tout listing. |
| `<slug>` | Le **dernier** segment du chemin. Suit la regex §1.2. Les segments de rangement ne font pas partie du slug. |
| Découverte | Un adaptateur DOIT découvrir les séries par **parcours récursif** de `<content-root>` — tout dossier portant un `index.md` est un contenu, hors les dossiers non publiés (*Noms de dossier*, ci-dessous). Un listing du seul premier niveau est non conforme. |
| Identité | Le chemin relatif à `<content-root>` est la clé de routage. Le slug seul PEUT ne pas être unique dans le corpus (deux sections peuvent porter un `bretagne-2024/`) ; c'est le chemin qui l'est. |

> **Rangement ≠ imbrication.** La limite d'un seul niveau posée en §1.8 porte sur l'**imbrication** — une série à l'intérieur d'une série — et non sur la profondeur de rangement. Le critère est mécanique et unique : **un dossier parent qui est une série — il porte un `index.md` sans `type: section`, §1.10 — est un conteneur** (§1.8, un seul niveau) ; **un dossier parent sans `index.md` est une section de rangement** (profondeur libre), et une page de section (`type: section`) range sans contenir : elle est **transparente**, comme un rangement (§1.8, *parent d'une série*).

#### Noms de dossier *(introduit v2.20)*

| Règle | Description |
|-------|-------------|
| Segments de rangement | Le dernier segment d'une série est son slug (ci-dessus). Les segments de rangement entrent eux aussi dans son URL (§1.6) : ils DEVRAIENT s'écrire de la même façon. L'ingestion signale un segment qui porte autre chose que `a-z`, `0-9` et `-` sous une racine `series` (`segment-invalid`, §4.10) — un avertissement, car bloquer casserait des corpus existants. |
| Dossiers non publiés | Un **dossier** dont le nom commence par `_`, à toute profondeur, est à l'auteur : modèles, brouillons, rebuts. Ni lui ni ce qu'il contient n'est lu comme contenu ou publié (§4.2), sans configuration et sans qu'aucune la lève. Même règle pour les dossiers `node_modules` et `__MACOSX`. La règle porte sur les dossiers, pas sur les fichiers, et sur les seuls segments relatifs à la racine du corpus : un corpus rangé dans `_contenus/` reste entier. |
| Noms réservés | `media` (§1.2), `page` (§1.6), tout nom en `_`, et ceux que le corpus ajoute dans `reserved` (§1.13). Un outil qui écrit NE DOIT PAS donner un de ces noms à une série, une rubrique ou un rangement qu'il crée : il suffixe (`media-2`, puis `media-3`…), en comparant après minuscule simple (§4.1). Il ne crée pas de nom en `_` pour du contenu. |
| Écrire dans un rangement | Un outil qui crée une série DOIT proposer, comme emplacements, les rangements qui contiennent déjà des séries, au même titre que les rubriques (§1.10). |

#### Variante : médias externes

Pour les CMS headless ou les CDN, les images peuvent être des URLs plutôt que des fichiers locaux — dans le frontmatter (§1.5) ou dans un manifeste annexe `images.json` (§1.5.1). Voir [§1.5 — Mode distant](#15--mode-distant).

### 1.3 — Frontmatter

Le frontmatter est en YAML, délimité par `---`. Il se divise en deux niveaux : **core** (standardisé) et **extension** (vocabulaire IPTC).

#### Core (2 champs obligatoires, 3 optionnels)

| Champ | Type | Requis | Description |
|-------|------|--------|-------------|
| `title` | `string` | **oui** | Titre de la série |
| `date` | `date` (ISO 8601) | **oui**, sauf collection `dateRequired: false` | Date de la série, utilisée pour le tri. Format : `AAAA-MM-JJ`, éventuellement suivi d'une heure et d'un fuseau (§4.10, règle 8) ; **seule la date calendaire sert au tri**, l'heure est ignorée. Le jour est celui **écrit** : les dix premiers caractères, `AAAA-MM-JJ`, sans conversion de fuseau — `2026-06-15T23:30:00-05:00` est le 15 juin, pas le 16 *(précisé en v2.17)*. |
| `description` | `string` | non | Description courte. Utilisée dans les cards, le SEO, les previews. |
| `cover` | `string` | non | Chemin relatif vers l'image de couverture (`./media/01.jpg`). Si absent : première image par ordre alphabétique. |
| `location` | `string` | non | Lieu associé à la série. Texte libre. |

#### Date requise ou optionnelle *(clarifié v2.13)*

`date` est requise par défaut. Une collection PEUT la rendre optionnelle pour **tous** ses contenus en se déclarant `dateRequired: false` : par son preset (§2.0.1) ou, pour un outil d'ingestion, par sa racine de validation (§4.10). Chaque profil de l'Annexe G indique la valeur de son preset.

| Règle | Description |
|-------|-------------|
| Propriété de la collection | Le caractère requis de `date` se déclare pour une collection, jamais dans le fichier : un contenu ne peut pas s'en dispenser lui-même. |
| Défaut | Sans déclaration, `dateRequired` vaut `true` : un lecteur qui ne connaît pas la collection exige `date`. |
| Série sans date | Dans une collection où `date` est requise, une série sans `date` est invalide (`date-missing`, §4.10). |
| Date présente | Dans une collection `dateRequired: false`, la `date` d'une série, si elle est présente, DOIT rester une date valide (`date-invalid`, §4.10). |
| Section | Une page d'index de section (§1.10) n'est jamais soumise à la règle, quelle que soit la collection : elle se distingue par `type: section`, pas par l'absence de `date`. |
| `title` | Toujours requis, dans toute collection. |

#### Champs de workflow et de nature

| Champ | Type | Requis | Description |
|-------|------|--------|-------------|
| `draft` | `boolean` | non | `true` = série masquée en production. Défaut : `false`. |
| `lang` | `string` | non | Code de langue : deux lettres ISO 639-1, éventuellement suivies d'une région (`fr`, `en`, `pt-BR`) — la forme que la couche 4 reconnaît dans `index.<lang>.md` (§4.10). Pour les sites multilingues. |
| `featured` | `boolean` | non | `true` = série mise en avant (boost dans les listings, sections "à la une"). Défaut : `false`. *Officialisé en v2.1 à partir du pattern observé dans plusieurs implémentations.* |
| `tags` | `string[]` | non | Tags éditoriaux libres. **Distincts** de `iptc.keywords` (qui suit le vocabulaire IPTC normalisé). Voir note ci-dessous. *Officialisé en v2.1.* |
| `type` | `string` | non | Nature du contenu. Défaut : `series`. Seule autre valeur normative : `section` — le fichier est alors une page d'index de section et non une série (§1.10). *Introduit en v2.6.* La valeur `project` est **réservée à Hyperfocus** : elle désigne un dossier de travail qui ne se publie pas. Un lecteur de cette spec ne la lit pas comme une série : l'ingestion la refuse (`type-invalid`, §4.10) et un adaptateur DEVRAIT la refuser explicitement plutôt que d'afficher le dossier. *Réservée en v2.14.* |
| `embeds` | `object[]` | non | Médias hébergés par une plateforme tierce et joués dans la page (Vimeo, YouTube, SoundCloud…). Distincts des documents joints §1.9, qui vivent dans `media/`. Voir §1.11. *Introduit en v2.8.* |

> **Relation `tags` ↔ `iptc.keywords`** : `tags` est un vocabulaire éditorial libre, géré par l'auteur (ex : `featured`, `portrait`, `intimite`). `iptc.keywords` suit le standard IPTC et peut être peuplé automatiquement depuis les métadonnées image (ex : depuis Lightroom). Les deux peuvent coexister. Les adaptateurs DEVRAIENT permettre la recherche par les deux.

#### Extension IPTC

Les champs d'extension suivent le vocabulaire [IPTC Photo Metadata Standard](https://iptc.org/standards/photo-metadata/). Ils sont regroupés sous la clé `iptc` pour éviter les collisions avec le core.

```yaml
iptc:
  # Créateur
  creator: "Mathieu Drouet"
  credit: "Mathieu Drouet / Hyperfocale"
  copyright: "© 2024 Mathieu Drouet. Tous droits réservés."

  # Mots-clés
  keywords:
    - paysage
    - bretagne
    - côte

  # Lieu structuré (complète `location` du core)
  city: "Brest"
  province: "Finistère"
  country: "France"
  country_code: "FR"

  # Technique
  camera: "Fujifilm X-T5"
  lens: "XF 16-55mm f/2.8"
  film: null          # pour l'argentique : "Kodak Portra 400"

  # Éditorial
  headline: "Côtes sauvages du Finistère"
  instructions: "Usage éditorial uniquement"
  source: "Hyperfocale"
```

##### Champs IPTC reconnus

Tous les champs ci-dessous sont optionnels. Un adaptateur DOIT les ignorer sans erreur s'il ne les supporte pas.

| Clé IPTC | Type | Description |
|-----------|------|-------------|
| `creator` | `string` | Nom du photographe / auteur |
| `credit` | `string` | Ligne de crédit (peut différer du creator) |
| `copyright` | `string` | Mention de droits d'auteur |
| `keywords` | `string[]` | Mots-clés / tags libres |
| `city` | `string` | Ville |
| `province` | `string` | Région / État / Province |
| `country` | `string` | Pays |
| `country_code` | `string` | Code pays ISO 3166-1 alpha-2 |
| `camera` | `string` | Boîtier utilisé |
| `lens` | `string` | Objectif utilisé |
| `film` | `string` | Pellicule (argentique) ou profil de simulation |
| `headline` | `string` | Titre court pour syndication (si différent de `title`) |
| `instructions` | `string` | Instructions d'utilisation |
| `source` | `string` | Source originale du contenu |
| `gps` | `object` | Coordonnées GPS : `{ lat: number, lng: number }`. **Opt-in, précision limitée** *(v2.17)* : un outil ne l'écrit pas sans choix explicite de l'auteur, et la précision recommandée est de 2 décimales — voir §1.12, *Données de localisation*. |

> **Extensibilité** : des champs hors de ce vocabulaire peuvent être ajoutés sous `iptc.custom.*` ou à la racine du frontmatter. Les adaptateurs DOIVENT les transmettre sans modification (passthrough).

### 1.4 — Exemple complet

```yaml
---
title: "Bretagne 2024"
date: 2024-06-15
description: "Côtes sauvages du Finistère"
cover: "./media/01.jpg"
location: "Finistère, France"
draft: false
lang: fr

iptc:
  creator: "Mathieu Drouet"
  copyright: "© 2024 Mathieu Drouet"
  keywords:
    - paysage
    - bretagne
    - mer
  camera: "Fujifilm X-T5"
  lens: "XF 16-55mm f/2.8"
  city: "Brest"
  province: "Finistère"
  country: "France"
  country_code: "FR"
  gps:
    lat: 48.39
    lng: -4.49
---

Texte libre affiché **avant** la galerie de photos.

Paragraphes, liens, emphases — tout le Markdown standard est supporté.
```

### 1.5 — Mode distant

Pour les CMS headless (Strapi, Sanity, Payload...) ou les CDN, les images ne sont pas locales. Le format supporte un champ `images` explicite dans le frontmatter :

```yaml
---
title: "Bretagne 2024"
date: 2024-06-15
description: "Côtes sauvages du Finistère"
cover: "https://cdn.example.com/series/bretagne-2024/01.jpg"

images:
  - url: "https://cdn.example.com/series/bretagne-2024/01.jpg"
    alt: "Phare de la Pointe Saint-Mathieu"
    width: 3000
    height: 2000
  - url: "https://cdn.example.com/series/bretagne-2024/02.jpg"
    alt: "Rochers à marée basse"
    width: 3000
    height: 2000
---
```

#### Règles du mode distant

- Si `images` est présent dans le frontmatter, il a priorité sur le dossier `media/`.
- Si `images` est absent, l'adaptateur scanne `media/` (mode local, comportement par défaut).
- Les deux modes sont mutuellement exclusifs par série. Ne pas mélanger.
- Chaque entrée `images` : `url` (requis), `alt` (optionnel), `width`/`height` (optionnels).

#### 1.5.1 — Manifeste d'images externalisé *(introduit v2.6)*

Le tableau `images:` du frontmatter suppose que la liste des images est **écrite à la main**. Dès qu'elle est **générée** — synchronisation vers un CDN, pipeline d'optimisation, export depuis un catalogue — l'inscrire dans le frontmatter mélange une donnée dérivée à une donnée éditoriale. Deux conséquences pratiques : chaque resynchronisation réécrit `index.md` et pollue son historique Git, et tout éditeur du fichier doit préserver à l'octet un tableau qu'il n'a pas produit.

Le format accepte donc une troisième forme : un **manifeste d'images** dans un fichier annexe `images.json`, à côté de `index.md`.

```
<slug>/
├── index.md
└── images.json
```

**Forme courte** — l'ordre du tableau porte l'ordre de la galerie :

```json
{ "images": [
  "/content/bretagne-2024/media/01.jpg",
  "/content/bretagne-2024/media/02.jpg"
] }
```

**Forme longue** — mêmes clés qu'une entrée `images:` du frontmatter :

```json
{ "images": [
  { "url": "https://cdn.example.com/bretagne-2024/01.jpg", "alt": "Phare de la Pointe Saint-Mathieu", "width": 3000, "height": 2000 }
] }
```

Un adaptateur DOIT accepter les deux formes : une entrée de type chaîne équivaut à `{ "url": <chaîne> }`.

##### Règles du manifeste

| Règle | Description |
|-------|-------------|
| Priorité | `images:` du frontmatter > `images.json` > scan de `media/`. |
| Exclusivité | Les trois modes sont mutuellement exclusifs **par série**. Une série qui porte un `images.json` ne DOIT pas porter aussi un tableau `images:` — un outil qui lint DOIT le signaler (l'ingestion le fait par `images-conflict`, §4.10). |
| Ordre | L'ordre du tableau fait foi. Le tri alphabétique de §1.6 ne s'applique pas : le manifeste est une donnée ordonnée, pas un scan. |
| Résolution des URLs | Une entrée est soit une URL absolue (`https://…`), soit un chemin absolu au site (`/…`), soit un chemin relatif à `index.md` (`./media/01.jpg`). L'adaptateur DOIT supporter les trois. |
| Couverture | `cover` du frontmatter, sinon **première entrée du tableau** (et non la première par ordre alphabétique). |
| Documents joints | Une clé `files` optionnelle complète `images`, avec les mêmes entrées qu'en §1.9 mode distant. |
| Robustesse | JSON illisible, clé `images` absente ou non-tableau : l'adaptateur DOIT se rabattre sur `media/` et DEVRAIT signaler l'anomalie. Jamais d'échec de build. |
| `images.json` | N'est jamais un média ni un document joint — c'est un fichier de métadonnées, au même titre qu'`index.md`. Il reste une donnée dérivée quand le corpus vient d'une source distante : un outil d'ingestion le classe `derived` (§4.3) et PEUT le régénérer depuis le snapshot plutôt que le reprendre de la source. Il NE DOIT PAS en produire pour une série dont l'`index.md` porte `images:` — l'outil violerait lui-même la règle d'exclusivité (`images-conflict`, §4.10). *(v2.12)* |
| Ordre éditorial dans une source distante | Un éditeur qui écrit dans une source distante (§1.2, couche 4) NE DOIT PAS y écrire d'`images.json` : l'ingestion le classe `derived` et PEUT le régénérer, si bien que l'ordre posé par l'auteur serait perdu sans diagnostic. Un ordre de galerie qui n'est pas l'ordre alphabétique des noms s'écrit dans le frontmatter, champ `images:`, avec des entrées relatives à `index.md` (`./media/03.jpg`) ; à défaut, par le nommage des fichiers (§1.6). Un ordre alphabétique ne s'écrit pas : le scan de `media/` le donne. *(v2.12)* |
| Entrées locales de `images:` | La règle *Résolution des URLs* ci-dessus s'applique aussi aux entrées du tableau `images:` du frontmatter (§1.5) : une entrée relative (`./media/01.jpg`) désigne un fichier de `media/`, et un adaptateur DOIT la résoudre comme une entrée relative du manifeste. *(v2.12)* |

##### Pourquoi un fichier annexe plutôt que le frontmatter

| | `images:` (§1.5) | `images.json` (§1.5.1) |
|---|---|---|
| Liste écrite à la main | ✅ naturel | ⚠️ un fichier de plus |
| Liste générée par un outil | ⚠️ réécrit `index.md` à chaque sync | ✅ isole la donnée dérivée |
| Diff Git d'une modification éditoriale | bruité par la liste d'images | propre |
| Contrat d'un éditeur (CMS) | doit préserver un tableau qu'il n'a pas écrit | n'a pas à toucher au fichier |

Les deux formes restent normatives : une série dont la liste d'images est éditoriale a toute raison de la garder dans son frontmatter.

##### Compatibilité

Un adaptateur antérieur à v2.6 ignore le fichier et ne trouve aucune image (`media/` absent) : la série s'affiche sans galerie, sans erreur — c'est le comportement de §1.9 pour un fichier inconnu, appliqué à un dossier vide. Aucun contenu existant n'est cassé. La prise en charge du manifeste est requise pour la conformité v2.6.

### 1.6 — Règles métier

#### Images

| Règle | Description |
|-------|-------------|
| Scan | Mode local : les fichiers situés directement dans `media/` dont l'extension — partie du nom qui suit son dernier point, comparée en minuscules (§4.1) — est `jpg`, `jpeg`, `png`, `webp`, `avif`, `tif` ou `tiff`. Pas de récursion. Les fichiers système (§4.2 : nom commençant par `.`, `Thumbs.db`, `desktop.ini`, `Icon\r`) sont ignorés. Un glob littéral `media/*.{jpg,…}` ne suffit pas : il est sensible à la casse sur la plupart des systèmes de fichiers et manque `DSCF0001.JPG`. |
| Tri | Alphabétique par nom de fichier, défini comme l'ordre canonique de §4.1 : comparaison des octets UTF-8 du nom normalisé en NFC, casse préservée — ni collation locale, ni tri « naturel » des nombres. `10.jpg` précède `9.jpg`, `B.jpg` précède `a.jpg`, `DSCF0002.JPG` précède `dscf0001.jpg`. D'où le nommage recommandé `01.jpg`, `02.jpg`, à padding constant. |
| Couverture | `cover` du frontmatter. Fallback : première image par ordre alphabétique. |
| Alt text | Mode local : l'adaptateur PEUT extraire depuis EXIF/IPTC embarqué ou utiliser le nom de fichier. Mode distant : champ `alt` de chaque image. |

#### Affichage d'une série

| Règle | Description |
|-------|-------------|
| Body | Le contenu Markdown s'affiche **avant** la galerie. |
| Pagination | La galerie est paginée. Taille de page configurable par l'adaptateur (défaut recommandé : 12). |
| Lightbox | La visionneuse plein écran **connaît toutes** les images de la série — la navigation ne s'arrête pas à la page courante — mais les **charge à la demande** : l'image affichée, puis ses voisines (précédente et suivante, préchargées). Elle ne télécharge jamais d'avance les octets de toute la série *(précisé en v2.17 : « charge toutes » se lisait aussi « télécharge toutes »)*. |

#### Tri des séries

| Règle | Description |
|-------|-------------|
| Défaut | Date décroissante (les plus récentes en premier). Seule la date calendaire compte, lue **telle qu'écrite** — sans conversion de fuseau ni d'heure d'été ; l'heure éventuelle est ignorée (§1.3). Un lecteur qui convertit d'abord en UTC trie différemment à date écrite égale, sauf sur un seul fuseau. |
| À date égale | Titre croissant, puis chemin (§1.2) : deux comparaisons sur les octets UTF-8 du texte en NFC, comme l'ordre canonique de §4.1. Deux lecteurs rendent ainsi le même listing. |
| Sans date | Dans une collection `dateRequired: false` (§1.3), les séries sans `date` viennent **après** les séries datées, triées par titre puis chemin. |
| Draft | En production, une série `draft: true` n'a ni page de détail, ni entrée de listing, ni entrée de flux (Annexe E) ni de sitemap. En développement elle PEUT être visible. **`draft` masque une série ; il ne protège pas ses fichiers** : l'ingestion (couche 4) copie ceux d'un brouillon comme ceux de toute série. Pour restreindre l'accès, un site utilise un mécanisme à lui (`private`, §4.11). |

#### URLs (pour les plateformes web)

| Route | Description |
|-------|-------------|
| `/<prefix>/` | Liste de toutes les séries |
| `/<prefix>/<chemin>/` | Page d'une série (body + galerie) |
| `/<prefix>/<chemin>/page/<n>/` | Pages suivantes de la galerie, `<n>` ≥ 2 |

Le `<prefix>` est configurable par l'adaptateur (défaut recommandé : `series`). `<chemin>` est le chemin du dossier de la série relatif à la racine de la collection, segments de rangement compris (§1.2) ; il peut donc compter plusieurs segments. Pour la forme canonique `<content-root>/series/<slug>/`, il se réduit au slug.

| Règle | Description |
|-------|-------------|
| Identité *(v2.13)* | Une route se construit sur le chemin, jamais sur le slug seul, qui PEUT ne pas être unique (§1.2) : `concerts/bretagne-2024/` et `festivals/bretagne-2024/` ont deux routes distinctes. |
| Pagination *(v2.13)* | La page 1 est la route de la série elle-même ; `/page/1/` n'est pas une route (un adaptateur PEUT la rediriger). Le segment `page` sépare la pagination des sous-séries (§1.8), dont le slug peut être un nombre : `/<conteneur>/2/` est une sous-série, `/<conteneur>/page/2/` la page 2 de la galerie du conteneur. |
| Segment réservé *(v2.13)* | Un dossier nommé `page` situé directement dans un dossier de série est réservé : une série rangée sous `<série>/page/2/` aurait la route de la page 2 de `<série>`. Un outil qui lint DEVRAIT le signaler (Annexe A). Un outil qui écrit ne crée de dossier `page` nulle part (§1.2, *Noms réservés*, v2.20). |
| Fixtures *(v2.17)* | `fixtures/format/` : tri des séries (`sort-series.json`), parent d'une série (`series-parent.json`, §1.8) et résolution des routes (`routes.json`). Elles sont normatives au même titre que ce texte. |
| Ancienne forme | Jusqu'à la v2.12, la pagination s'écrivait `/<prefix>/<slug>/<page>/`. Un adaptateur qui l'a servie DEVRAIT rediriger une telle URL vers `/<prefix>/<chemin>/page/<n>/` quand aucune série n'occupe ce chemin. |

### 1.7 — Ajout d'une série

Pour n'importe quelle plateforme, la procédure est :

1. Créer le dossier `<content-root>/series/<slug>/`
2. Créer `index.md` avec au minimum `title` et `date`
3. Ajouter les photos dans `media/`
4. La série apparaît automatiquement (après build ou refresh selon la plateforme)

### 1.8 — Séries imbriquées (conteneur)

Une **série conteneur** est une série dont le dossier contient, en plus de son `index.md` et de son `media/`, d'autres dossiers de séries. Elle se comporte comme une série normale (frontmatter + body + galerie propre éventuelle), mais elle **regroupe** un ensemble de sous-séries liées sur un plan éditorial.

Cas d'usage typiques :

- **Festival → performances** : un festival regroupe les séries photo de chaque artiste / set qui y a joué.
- **Évènement multi-temps** : un mariage ou une exposition se décompose en plusieurs moments distincts, chacun méritant sa propre série.
- **Reportage chapitré** : un sujet long déroulé en plusieurs séries indépendantes mais liées.

> **Ne pas confondre avec le rangement (§1.2).** `archives/music/concerts/2010/<slug>/` est une série rangée à quatre segments de profondeur — pas une sous-série de quatrième niveau. Aucun des dossiers traversés ne porte d'`index.md` : ce sont des sections de routage propres au site, invisibles du format. L'imbrication commence quand un dossier **qui est une série** — porteur d'un `index.md` sans `type: section` — en contient un autre ; c'est cette imbrication-là qui est limitée à un niveau. Un dossier de rangement et une page de section (§1.10) ne comptent pas.

#### Structure filesystem

```
<content-root>/series/<slug-conteneur>/
├── index.md                  ← série conteneur (frontmatter + body)
├── media/                    ← optionnel : photos propres au conteneur (équipe, lieu vide, etc.)
├── <sous-slug-1>/
│   ├── index.md
│   └── media/
├── <sous-slug-2>/
│   ├── index.md
│   └── media/
└── ...
```

#### Règles

| Élément | Contrainte |
|---------|-----------|
| `index.md` du conteneur | Obligatoire. Mêmes règles que pour une série standard (`title` requis ; `date` selon la collection, §1.3). |
| `media/` du conteneur | **Optionnel**. Si absent, le conteneur n'a pas de galerie propre — il sert uniquement de point d'entrée vers ses sous-séries. |
| Sous-séries | Chacune est une série complète et autonome (au sens des §1.1–1.6). Une sous-série ne peut **pas** elle-même contenir des sous-séries (pas de récursion au-delà d'un niveau). |
| Ce qu'est un conteneur | Un dossier de série **dont un descendant est une série**, sans autre série entre eux (*Rangement dans un conteneur*, ci-dessous). Un dossier sans `index.md` traversé pour atteindre une série est une section de rangement (§1.2), et une page `type: section` (§1.10) une section : ni l'une ni l'autre n'est un conteneur — leur profondeur est libre. |
| Rangement dans un conteneur *(v2.15)* | Un dossier de rangement PEUT se trouver **entre** un conteneur et une sous-série (`<conteneur>/lots/<sous-slug>/`). La sous-série garde le conteneur pour parent : le parent d'une série est son plus proche dossier ancêtre **qui est une série** *(précisé en v2.16)* — un dossier de rangement n'en est pas un (il ne porte pas d'`index.md`), et une page de section (§1.10) non plus : elle range, elle ne contient pas, elle est donc transparente. `<conteneur>/rubrique/<sous-slug>/`, où `rubrique/index.md` est `type: section`, donne bien `<sous-slug>` pour sous-série de `<conteneur>`. Son chemin, donc sa route (§1.6), compte les segments de rangement. La limite d'un niveau (`nesting-too-deep`, §4.10) ne les compte pas. |
| `<slug-conteneur>` et `<sous-slug>` | Suivent les mêmes règles de slug que §1.2. Le slug d'une sous-série est local : il n'a pas besoin d'inclure le slug du conteneur. |
| Tri des sous-séries | Date décroissante par défaut (idem listing standard). L'adaptateur PEUT exposer un tri alternatif via un champ `lineup_order: number` dans le frontmatter des sous-séries. |

#### Cover du conteneur

Le champ `cover` du conteneur PEUT pointer vers une image d'une sous-série, en chemin relatif depuis l'index du conteneur :

```yaml
# series/printemps-bourges-2008/index.md
cover: "./the-wombats/media/01.jpg"
```

Cette résolution traverse les sous-dossiers — c'est une dérogation explicite à la règle "pas de récursion dans `media/`" (§1.6), justifiée par le besoin éditorial.

#### URLs

| Route | Description |
|-------|-------------|
| `/<prefix>/<chemin-conteneur>/` | Page du conteneur : body + galerie propre éventuelle + liste des sous-séries (line-up). |
| `/<prefix>/<chemin-conteneur>/<sous-slug>/` | Page d'une sous-série : comportement standard (body + galerie). |

L'adaptateur DOIT générer ces deux niveaux d'URL automatiquement à partir de la structure filesystem. `<chemin-conteneur>` suit la règle *Identité* de §1.6 ; la pagination de l'une ou l'autre page passe par le segment `page` (§1.6), si bien qu'une sous-série nommée `2` ne se confond jamais avec la page 2 du conteneur.

#### Listing global

Lorsque l'adaptateur génère le listing de toutes les séries (`/<prefix>/`), il PEUT au choix :

- **Aplatir** : exposer conteneurs et sous-séries au même niveau (toutes apparaissent dans la grille).
- **Hiérarchiser** : n'afficher que les conteneurs ; les sous-séries n'apparaissent qu'en navigant dans le conteneur.

Ce choix DOIT être explicite dans la config de l'adaptateur. Aplatir est le défaut recommandé pour préserver la rétro-compatibilité avec les implémentations qui n'ont pas la notion de conteneur.

#### Frontmatter de la sous-série — recommandations

Pour faciliter la navigation et le SEO, une sous-série DEVRAIT :

- Mentionner le conteneur dans son `title` (ex : `"The Wombats - Le Printemps de Bourges 2008"`) ;
- Hériter de tags pertinents du conteneur (lieu, édition) en plus de ses propres tags.

Ces conventions sont **éditoriales**, pas normatives — un adaptateur ne doit pas les imposer.

#### Compatibilité

Les adaptateurs qui ne supportent pas (encore) les séries imbriquées DOIVENT au minimum :

- Ne pas crasher sur la présence de sous-dossiers à côté de `media/`.
- Indexer le conteneur comme une série normale (et ignorer les sous-séries) — perte d'information acceptable en attendant l'implémentation.

### 1.9 — Documents joints (tous types de médias) *(introduit v2.5)*

Une série n'est pas limitée aux images : `media/` accepte **tous les types de documents** (PDF, vidéo, audio, archives, tracés GPX…). Tout fichier de `media/` qui n'est ni une image au sens de §1.2, ni un original (voir *Originaux* ci-dessous), est un **document joint** (*attachment*).

#### Classes de médias

La classification se fait par extension de fichier — partie du nom qui suit son dernier point (§4.1) —, comparée en minuscules : `01.JPG` est une `image`, `Notes.PDF` un `document`. Un adaptateur PEUT affiner (détection MIME) mais DOIT rester prévisible. Les fichiers système (§4.2) ne sont classés dans aucune classe : un lecteur les ignore.

| Classe | Extensions | Rendu recommandé |
|--------|-----------|------------------|
| `image` | `.jpg`, `.jpeg`, `.png`, `.webp`, `.avif`, `.tif`, `.tiff` | Galerie (comportement §1.6, inchangé) |
| `video` | `.mp4`, `.webm`, `.mov`, `.m4v` | Lecteur intégré (`<video>`) dans ou après la galerie |
| `audio` | `.mp3`, `.m4a`, `.ogg`, `.wav`, `.flac` | Lecteur intégré (`<audio>`) après la galerie |
| `document` | `.pdf`, `.epub`, `.txt`, `.md` (hors `index.md`) | Lien de téléchargement / visionneuse |
| `original` | RAW et sidecars — liste fermée, voir *Originaux* | **Aucun** : ni galerie, ni document joint |
| `file` | Tout le reste (`.zip`, `.gpx`, `.svg`…) | Lien de téléchargement |

`original` n'est pas une classe de document joint : c'est la troisième catégorie de fichiers de `media/`, à côté des images et des documents joints. Elle n'apparaît ni dans `attachments:`, ni dans `files:`, ni dans l'interface `Attachment` (§3.2).

#### Règles

| Règle | Description |
|-------|-------------|
| Galerie | Seule la classe `image` alimente la galerie et la lightbox. Les invariants §0 / §1.6 sont inchangés. |
| Pièces jointes | Les autres classes sont exposées en **liste de documents joints**, affichée **après** la galerie. Tri alphabétique par nom de fichier, au sens de §1.6. |
| Couverture | `cover` DOIT référencer une image. Les documents joints ne sont jamais candidats au fallback de couverture. |
| Lecteurs | Un adaptateur PEUT rendre `video` / `audio` en lecteurs intégrés ; à défaut, il les liste en pièces jointes. |
| Robustesse | Un lecteur NE DOIT jamais échouer sur un fichier de type inconnu dans `media/` : il le classe `file` et le liste en document joint. |
| `index.md` | N'est jamais un document joint (c'est le fichier de métadonnées de la série). |
| Service *(v2.17)* | `media/` accepte tout type de fichier : un `.html` ou un `.svg` déposé là s'exécuterait sur l'origine du site s'il était servi avec le site. Les documents joints se servent de façon isolée (§1.12, *Documents joints*). |

#### Originaux *(introduit v2.11)*

Un dossier de travail — un projet photo géré à la source dès la prise de vue (Hyperfocus, [`spec-hyperfocus.md`](https://github.com/izo/hyperfocus/blob/main/spec-hyperfocus.md)) — porte dans `media/` les fichiers sortis du boîtier et ceux des logiciels de développement : les RAW, et les fichiers annexes (*sidecars*) qui décrivent leurs réglages. Ce sont des **originaux**. Ils ne sont pas faits pour être montrés : un RAW ne s'affiche pas dans un navigateur, un `.xmp` n'est lisible que par un logiciel, et ni l'un ni l'autre n'a vocation à sortir du dossier.

| Catégorie | Extensions (liste fermée, insensible à la casse) |
|-----------|--------------------------------------------------|
| RAW | `.raf` `.cr2` `.cr3` `.nef` `.nrw` `.arw` `.srf` `.sr2` `.orf` `.rw2` `.pef` `.dng` `.3fr` `.iiq` `.x3f` `.srw` `.rwl` `.erf` `.mos` `.mef` `.kdc` `.dcr` |
| Sidecars | `.xmp` `.pp3` `.dop` `.cos` |

| Règle | Description |
|-------|-------------|
| Ignorés | Un lecteur DOIT ignorer les originaux : ils n'alimentent ni la galerie, ni la lightbox, ni la liste des documents joints. |
| Couverture | Un original n'est jamais candidat au fallback de couverture. `cover` DOIT désigner une image : un `cover` vers un original est une erreur (`cover-not-image`, §4.10). |
| `attachments:` | Une entrée `attachments:` qui désigne un original ne désigne pas un document joint : un outil qui lint DEVRAIT la signaler (`attachment-not-found`, §4.10) et le rendu l'ignore. |
| Extension | La partie du nom qui suit son **dernier** point, comparée en minuscules (§4.1) : `DSCF0001.RAF` est un original, `DSCF0001.raf.jpg` une image, un fichier nommé `raf` un document joint. |
| Liste fermée | La liste est fermée et versionnée avec la spec, sans renvoi à une source externe : deux implémentations doivent classer un fichier de la même façon. Une extension RAW absente de la liste reste un document joint de classe `file` ; elle s'ajoute par PR contre cette spec. `.dng` est toujours un original, même issu d'une conversion. |
| À plat | Les originaux vivent **à plat** dans `media/`, à côté de leurs images. Un sous-dossier `media/originals/` casserait la règle « pas de récursion » (§1.2) ; il n'est pas une variante admise. |
| Ingestion | Un outil d'ingestion retire les originaux du snapshot publié et en rapporte le nombre et le poids (§4.11). |

##### Compatibilité

Un lecteur antérieur à v2.11 classe les originaux en documents joints de classe `file` et les **propose en téléchargement** après la galerie. Aucun contenu publié n'est cassé — une série publiée n'a aucune raison de porter un RAW — mais un dossier de travail lu par un tel lecteur laisse fuir ses originaux. La règle qui en découle ne dépend d'aucune version d'adaptateur : **un dossier de travail ne se publie jamais directement**, il se publie par export (Hyperfocus, §5). La garde de publication v2.11 (§4.11) protège en plus contre l'erreur, mais seulement quand l'outil d'ingestion la connaît. La prise en charge des originaux est requise pour la conformité v2.11 (§2.0).

#### Métadonnées des documents joints (optionnel)

Le nom de fichier sert de libellé par défaut. Le frontmatter PEUT enrichir les pièces jointes via un bloc `attachments:` :

```yaml
attachments:
  - file: "./media/dossier-de-presse.pdf"
    title: "Dossier de presse"
    description: "Version print, 12 pages"
  - file: "./media/interview.mp3"
    title: "Interview de l'artiste"
```

Les fichiers non listés dans `attachments:` restent des pièces jointes valides (libellé = nom de fichier). Une entrée `attachments:` dont le fichier est absent de `media/` DEVRAIT être signalée par un outil qui lint (`attachment-not-found`, §4.10) et ignorée au rendu.

#### Mode distant

En mode distant (§1.5), le champ `files` complète `images` pour les pièces jointes hébergées sur un CDN :

```yaml
files:
  - url: "https://cdn.example.com/series/bretagne-2024/dossier.pdf"
    title: "Dossier de presse"
    kind: document
    size: 2400000
```

`url` est requis ; `title`, `kind` (une classe du tableau ci-dessus) et `size` (octets) sont optionnels. Mêmes règles d'exclusivité que §1.5 : si `files` est présent, il a priorité sur les documents joints de `media/`.

#### Compatibilité

Les adaptateurs antérieurs à v2.5 globbent les extensions image et ignorent déjà de facto les autres fichiers : **aucun contenu existant n'est cassé**. Un adaptateur qui n'implémente pas encore les documents joints DOIT au minimum ne pas échouer sur leur présence ; l'exposition des pièces jointes est requise pour la conformité v2.5 (§2.0).

### 1.10 — Page d'index de section *(introduit v2.6)*

Un corpus un peu grand range ses contenus par **sections** : des dossiers de classement (`archives/music/`, `portfolio/`) qui regroupent des séries sans être eux-mêmes des séries. Ces sections ont besoin d'un titre et d'un texte de présentation — c'est ce qui s'affiche en tête de la page de listing.

Le format n'offrait aucune forme pour cela. Un `index.md` posé à cet emplacement était lu comme une série et échouait sur `date` manquante, alors qu'une section n'a pas de date : elle n'est pas un moment, c'est un rangement.

Une **page d'index de section** est un `index.md` qui déclare `type: section`. **Ce n'est pas une série** : pas de galerie, pas de `date`, pas de présence dans les listings de séries.

#### Structure filesystem

```
<content-root>/archives/music/
├── index.md            ← page d'index de section (type: section)
├── concerts/
│   └── <slug>/
│       ├── index.md    ← série
│       └── media/
└── festivals/
    └── <slug>/…
```

#### Frontmatter

```yaml
---
type: section
title: "Musique"
description: "Concerts, festivals et portraits d'artistes depuis 2005."
---

Texte libre affiché **avant** la liste des contenus de la section.
```

| Champ | Type | Requis | Description |
|-------|------|--------|-------------|
| `type` | `string` | **oui** | Valeur `section`. C'est ce champ, et lui seul, qui distingue une page d'index d'une série. |
| `title` | `string` | **oui** | Nom de la section. |
| `date` | — | **non** | Non requise. Une section n'est pas datée. Si présente, elle est ignorée (aucun tri ne s'appuie dessus). |
| `description`, `cover`, `lang`, `draft` | | non | Même sens qu'en §1.3. |

Un `index.md` placé à la racine de `<content-root>` doit lui aussi déclarer `type: section` *(v2.15)* : sans cela il est lu comme une série, le corpus entier devient son conteneur (§1.8), et tout conteneur qu'il porte déjà dépasse la limite d'un niveau (`nesting-too-deep`, §4.10).

Le champ `type` est **réservé** au niveau du core. Son absence vaut `type: series` — la valeur par défaut, et le comportement de tout le contenu antérieur à v2.6.

#### Règles

| Règle | Description |
|-------|-------------|
| Ce n'est pas un contenu de collection | Une page d'index de section est **exclue** des listings de séries, des flux de syndication (Annexe E) et du tri par date (§1.6). Un adaptateur PEUT lui générer une page de section, avec son body en tête et la liste de ses contenus en dessous. |
| Pas de galerie | La section ne porte pas de `media/`. Un `cover` PEUT être renseigné pour l'illustrer dans une navigation ; il pointe alors vers une image d'un contenu de la section, en chemin relatif — même dérogation qu'en §1.8. |
| Discriminant explicite | La distinction série / section se lit **uniquement** dans `type`. Un adaptateur ne DOIT jamais la deviner (par l'absence de `date`, par la présence de sous-dossiers, ou autrement) : dans une collection où `date` est requise (§1.3), une série sans `date` reste une série invalide. |
| Pas de contenu direct | Les contenus d'une section vivent dans ses sous-dossiers. Une section ne « contient » rien au sens de §1.8 : elle ne les regroupe pas éditorialement, elle les range. |
| Imbrication | Une section PEUT contenir d'autres sections. Contrairement à §1.8, la profondeur n'est pas limitée : ce sont des dossiers de classement, pas des contenus. |
| Rubrique vide *(v2.20)* | Une page de section sous laquelle aucune série n'existe encore est permise. Un site PEUT ne pas la rendre ; il NE DOIT alors pas créer de lien vers elle. |
| Robustesse | Un adaptateur qui n'implémente pas §1.10 DOIT **ignorer** un `index.md` portant `type: section` — sans erreur, et sans tenter de le valider comme série (validation qui échouerait sur `date`). |

#### Distinction avec la série conteneur (§1.8)

Les deux formes rassemblent des séries ; elles ne sont pas interchangeables.

| | Conteneur §1.8 | Page d'index de section §1.10 |
|---|---|---|
| Nature | Une **série** qui en regroupe d'autres | Un **rangement**, pas un contenu |
| Intention | Éditoriale (un festival, un reportage chapitré) | Structurelle (une rubrique du site) |
| `date` | Selon la collection (§1.3) | Sans objet |
| Galerie propre | Possible (`media/` optionnel) | Non |
| Dans les listings de séries | Oui | Non |
| Profondeur | Un seul niveau d'imbrication | Libre |
| Déclaration | `type` absent (ou `series`) | `type: section` |

#### Compatibilité

Le champ `type` est nouveau : aucun contenu antérieur ne le porte, donc tout contenu antérieur reste une série. Un adaptateur antérieur à v2.6 qui rencontre un `type: section` le traite comme un champ inconnu (passthrough §1.3) et échoue sur `date` — c'est précisément le comportement que cette section corrige, et la raison pour laquelle la prise en charge de §1.10 est requise pour la conformité v2.6 (§2.0).

### 1.11 — Contenus embarqués *(introduit v2.8)*

§1.9 couvre le média qu'on **possède** : un fichier posé dans `media/`. Il ne dit rien du média qu'on **héberge ailleurs** — une vidéo Vimeo ou YouTube, un morceau SoundCloud, un set Bandcamp. Or c'est le cas majoritaire dès qu'il y a de la vidéo : un documentaire de 74 minutes ne vit pas dans un dépôt Git.

Rien dans le format ne savait le décrire. Les trois formes existantes échouent chacune pour une raison différente :

| Forme | Pourquoi elle ne convient pas |
|-------|-------------------------------|
| `attachments:` (§1.9) | Ne référence que des fichiers de `media/`. Une URL Vimeo n'en est pas un. |
| `files:` (§1.9 mode distant) | Accepte une URL, mais n'a ni vignette, ni dimensions, ni identifiant de plateforme. Un adaptateur ne peut qu'en faire un lien. |
| `images:` (§1.5) | Une vidéo n'est pas une image et n'a rien à faire dans la galerie ni dans la lightbox. |

Un **contenu embarqué** (*embed*) est un média hébergé par une plateforme tierce, désigné par son URL et destiné à être joué **dans** la page.

#### Frontmatter

```yaml
embeds:
  - url: "https://vimeo.com/123831041"
    platform: vimeo
    id: "123831041"
    title: "O Jardim da Esperança"
    description: "Documentaire, 74 min"
    poster: "./media/o-jardim-poster.jpg"
    width: 1920
    height: 1080
```

| Champ | Type | Requis | Description |
|-------|------|--------|-------------|
| `url` | `string` | **oui** | URL canonique du média chez son hébergeur. Toujours suffisante pour faire un lien, ce qui garantit la dégradation (voir *Règles*). |
| `platform` | `string` | non | Identifiant d'hébergeur en minuscules. Vocabulaire reconnu : `vimeo` · `youtube` · `dailymotion` · `soundcloud` · `bandcamp` · `spotify`. Toute autre valeur est licite et traitée comme inconnue. |
| `id` | `string` | non | Identifiant du média **chez cet hébergeur** (`123831041`), pas l'URL. |
| `title` | `string` | non | Libellé. À défaut, l'adaptateur PEUT afficher l'URL. |
| `description` | `string` | non | Texte court accompagnant le média. |
| `poster` | `string` | non | Vignette. Même résolution d'URL qu'en §1.5.1 : URL absolue, chemin absolu au site, ou chemin relatif à `index.md`. |
| `width`, `height` | `number` | non | Dimensions natives, en pixels. Servent à réserver le ratio et éviter un décalage de mise en page au chargement. |

#### Règles

| Règle | Description |
|-------|-------------|
| Hors galerie | Un embed n'alimente **ni la galerie ni la lightbox** (§1.6). Il se rend dans sa propre zone, après le body. Un adaptateur PEUT l'intercaler dans la galerie s'il sait le faire proprement, mais ne DOIT jamais le compter comme une image. |
| **Le poster n'est pas une photo de la série** | Une image de `media/` référencée par un `poster` est **exclue** du scan de galerie (§1.6). Sans cette règle, une série de trois vidéos afficherait trois vignettes parasites dans sa galerie. C'est la seule exception au principe « toute image de `media/` alimente la galerie ». |
| Dégradation | `url` seule suffit à un rendu valide : un lien. Construire un lecteur exige `platform` **et** `id` ; à défaut l'adaptateur DOIT se rabattre sur le lien, sans erreur. |
| Construction de l'URL de lecture | Elle appartient à l'adaptateur, pas au format. La spec ne fige aucun gabarit d'iframe : les hébergeurs changent les leurs, une spec ne se réédite pas au même rythme. |
| Restriction de domaine | Beaucoup d'hébergeurs restreignent leurs lecteurs au domaine déclaré. Un embed qui ne se lance pas en local n'est pas nécessairement un défaut de contenu — c'est un point à vérifier en production, pas au build. |
| Couverture | `cover` DOIT rester une image (§1.9). Le `poster` d'un embed est un candidat légitime, à condition d'être désigné explicitement. |
| Série sans image | Une série PEUT ne porter que des embeds : ni `media/` d'images, ni `images:`. Elle s'affiche alors sans galerie, ce qui n'est pas une erreur. |
| Ordre | L'ordre du tableau fait foi. Aucun tri n'est appliqué. |
| Robustesse | Une entrée sans `url` DOIT être ignorée au rendu ; un outil qui lint DOIT la signaler (`embed-url-missing`, §4.10). Une `platform` inconnue ne DOIT jamais faire échouer un build. |

#### Frontière avec §1.9

Le critère est **où vit l'octet**, pas ce que le média représente.

| | Document joint §1.9 | Contenu embarqué §1.11 |
|---|---|---|
| Emplacement | Fichier dans `media/`, ou `files:` en mode distant | Chez un hébergeur tiers |
| Désignation | Nom de fichier, ou URL du CDN | URL canonique de la plateforme |
| Une vidéo `.mp4` locale | ✅ classe `video` | ✗ |
| Une vidéo Vimeo | ✗ | ✅ |
| Un `.mp4` sur son propre CDN | ✅ `files:` avec `kind: video` | ✗ — on sert le fichier, pas un lecteur tiers |
| Rendu | `<video>` / `<audio>` natif, ou lien | Lecteur de la plateforme, ou lien |

Un `.mp4` posé sur son propre CDN reste un document joint : on en sert l'octet et on le lit avec une balise native. L'embed commence là où c'est **le lecteur de quelqu'un d'autre** qui rend le média.

#### Compatibilité

`embeds` est un champ nouveau. Aucun contenu antérieur ne le porte, et un adaptateur antérieur à v2.8 le traite en champ inconnu (passthrough §1.3) : il ne rend rien, sans erreur. Aucun contenu existant n'est cassé.

L'exclusion des posters du scan de galerie ne s'applique qu'aux séries portant un `embeds:` — donc à aucun contenu antérieur. Un adaptateur qui ignore §1.11 et rencontre une série d'embeds affichera les posters comme des photos : dégradation visible mais non destructrice, et raison pour laquelle la prise en charge de §1.11 est requise pour la conformité v2.8 (§2.0).

### 1.12 — Modèle de confiance *(introduit v2.17)*

Le contenu d'un corpus partagé n'est pas fiable. Toute personne qui peut déposer un fichier dans le dossier source — contributeur, client, outil de synchronisation, dépôt Git — écrit à la fois des métadonnées (frontmatter), du texte (body), des noms de fichiers et des fichiers de `media/`. Un lecteur, un adaptateur, un outil d'ingestion ou un exporter DOIT traiter tout cela comme des **données** : jamais comme du code à exécuter, ni comme une adresse à suivre sans contrôle. Le format ne définit aucun rôle d'administrateur : ces garde-fous valent pour toute source partagée, et un projet qui édite seul son dossier les applique aussi, par prudence.

Cette section réunit les règles de la couche 1. Celles de la couche 4 sont en §4.0 (providers), §4.2 (données de retour), §4.10 (diagnostics) et §4.11 (garde).

#### Contenu exécutable et rendu du body

| Règle | Description |
|-------|-------------|
| `index.mdx` interdit | Seul `index.md` (et ses variantes `index.<lang>.md`, Annexe F) porte une série. Un fichier MDX est du JavaScript exécuté au build : qui peut écrire dans le dossier source exécuterait du code dans la chaîne de publication. Un lecteur NE DOIT PAS compiler, évaluer ni importer un fichier `index.mdx` ou `index.<lang>.mdx` d'un corpus ; un outil d'ingestion le refuse (`index-mdx-forbidden`, §4.10, qui vaut pour toute racine de validation — et, avec des racines déclarées, pour tout fichier publié *(v2.20)*) ; un outil qui écrit (CMS, exporter) NE DOIT PAS en créer. La compatibilité MDX par plateforme, admise jusqu'à la v2.16, disparaît : un site MDX lit son contenu en Markdown. |
| Rendu du body assaini | Le HTML produit à partir du body — qu'il vienne du Markdown ou du HTML brut que le moteur laisse passer — DOIT être assaini : le rendu retire les éléments exécutables ou qui changent le document (`script`, `iframe`, `object`, `embed`, `style`, `link`, `meta`, `base`, `form`), tout attribut d'événement (`on…`), et tout attribut `href`, `src`, `srcset`, `action`, `formaction`, `poster` ou `xlink:href` dont la valeur n'a pas une forme admise (*Schémas d'URL*, ci-dessous). Un adaptateur PEUT à la place désactiver le HTML brut de son moteur Markdown, pourvu que les liens et images qui restent suivent la même liste blanche. |
| Données injectées | Toute donnée de contenu insérée dans une page — titre, description, JSON-LD, attribut, champ de profil — est échappée selon son contexte : une chaîne qui contient `</script>` ne ferme pas le script qui la porte. |

#### Schémas d'URL

| Règle | Description |
|-------|-------------|
| Champs concernés | `cover` ; `images[].url`, `files[].url`, `embeds[].url` et `embeds[].poster`, dans le frontmatter comme dans le manifeste `images.json` (§1.5.1) ; les champs d'URL des profils de l'Annexe G (`url`, `repository`, `archive_url`, `streaming.*`…) ; les liens et images du body Markdown. |
| Formes admises | (1) un chemin relatif à `index.md` (`./media/01.jpg`) ; (2) un chemin absolu au site (`/content/…`), avec un seul `/` initial ; (3) une URL de schéma `http:` ou `https:`, schéma comparé sans tenir compte de la casse. Pour `embeds[].url`, seule la forme (3) est admise : un embed désigne un hébergeur. |
| Refusé | Tout autre schéma — `javascript:`, `data:`, `file:`, `blob:`, `vbscript:`, `ftp:`… —, une URL à schéma implicite (`//hôte/…`), un chemin absolu qui contient `\`, une valeur qui contient un caractère de contrôle (U+0000–U+001F, U+007F) ou commence par une espace : les navigateurs ignorent ces caractères avant de lire le schéma (`java<tab>script:` est un `javascript:`). `mailto:` n'est admis que dans un champ qui désigne un contact et se rend en lien ; aucun champ du format n'en désigne un, et jamais une ressource (`src`). |
| Au rendu | Un lecteur DOIT refuser une valeur refusée avant de produire un `href` ou un `src` : il omet le lien ou la ressource, sans échec de build, et DEVRAIT le signaler. La valeur se lit telle qu'écrite : elle n'est jamais décodée ni normalisée avant le contrôle. |
| À l'ingestion | `url-scheme-forbidden` (§4.10, règle 15) pour les champs du core. Les champs des profils ne sont pas validés par la couche 4 (Annexe G) : le contrôle du rendu les couvre. |
| Identifiants d'embed | Un adaptateur ne construit l'URL de lecture d'un embed que si `platform` appartient au vocabulaire reconnu (§1.11) et si `id` vérifie `^[A-Za-z0-9_-]{1,128}$` ; sinon il se rabat sur le lien (`url`, déjà contrôlée). L'`id` ne se concatène jamais à une URL sans ce contrôle. |

#### Bornes de lecture

Un fichier de quelques centaines d'octets peut épuiser un lecteur sans contenir de code : le YAML se prête à l'expansion exponentielle par alias, et un simple `JSON.stringify` du résultat ne se termine plus (mesuré : 359 octets, dix niveaux d'alias, `js-yaml` 5.5.0 l'accepte en 6 ms puis ne finit pas de le sérialiser).

| Borne | Valeur | Effet au-delà |
|-------|--------|---------------|
| Taille d'un fichier index ou d'un `images.json` | 1 048 576 octets (1 Mio) | le fichier n'est pas lu : il est illisible |
| Profondeur d'imbrication | 32 collections (mapping ou séquence ; la racine compte pour 1 ; un scalaire ne compte pas) | illisible |
| Nombre de nœuds après expansion des alias | 100 000 — chaque scalaire (clé comprise), séquence et mapping compte pour 1, un alias pour autant que le nœud qu'il désigne | illisible |
| Alias circulaire | un alias qui désigne l'un de ses ancêtres | illisible |

Un lecteur DOIT appliquer ces bornes avant de construire la structure ; un fichier « illisible » se traite comme un frontmatter illisible (§4.10, règle 6) ou un manifeste illisible (§1.5.1) : le contenu n'est pas lu, le build n'échoue pas pour autant. Une implémentation PEUT choisir des bornes plus strictes pour son propre usage, jamais plus larges. L'ingestion les applique à l'identique (§4.10, règles 4 et 6) : un fichier dépassant une borne produit `frontmatter-invalid` ou `images-json-invalid`.

#### Données de localisation

Un frontmatter est public. `iptc.gps` publié avec la précision d'un récepteur GPS (4 décimales : une dizaine de mètres) peut désigner un domicile, un hébergement ou un lieu de tournage privé ; c'était pourtant la valeur par défaut d'un export depuis Lightroom.

| Règle | Description |
|-------|-------------|
| Opt-in | `iptc.gps` — comme `place.gps` (G.5) et tout champ de coordonnées — n'est **jamais écrit sans choix explicite** de l'auteur, par série. Un exporter (§2.7), un CMS ou un plugin ne le déduit pas des EXIF par défaut. Sans choix : le champ est absent. |
| Précision | Un outil qui écrit `iptc.gps` l'arrondit à **2 décimales** (≈ 1,1 km en latitude) et DEVRAIT avertir l'auteur dès qu'il en écrit davantage : la précision supérieure se réserve à un lieu public (monument, site, salle). |
| Fichiers images | Les images exportées ne portent pas de coordonnées GPS dans leurs EXIF ou XMP, sauf choix explicite : le fichier `media/01.jpg`, servi tel quel, publierait ce que le frontmatter ne dit plus. Un exporter DEVRAIT les retirer. |
| Cartes | Un composant de carte (§3.1, plugin Obsidian §2.5) ne demande à son fournisseur de tuiles que des coordonnées de **tuiles** (`z/x/y`), jamais la position d'une série ; le fournisseur apprend la zone consultée et l'adresse IP du visiteur, ce que le site déclare. |
| À l'ingestion | `gps-precision-excessive` (§4.10, règle 18, *warning*) pour un `iptc.gps` à plus de 2 décimales. La couche 4 ne valide pas les coordonnées des profils (Annexe G). |

#### Récupération d'URL au build ou en edge *(introduit v2.17)*

Toute URL de contenu est licite (§1.12, *Schémas d'URL*) : l'auteur choisit l'hôte que l'optimiseur d'images, l'extraction d'EXIF ou un téléchargement ira lire. Sans borne, c'est une requête forgée côté serveur (SSRF) — métadonnées d'un hébergeur cloud, hôtes internes, amplification de trafic.

| Règle | Description |
|-------|-------------|
| Liste blanche d'hôtes | Tout outil qui **récupère** une URL de contenu — optimiseur d'images (§2.0, §2.2), extraction d'EXIF ou de dimensions, téléchargement, vérification de lien — DOIT n'accéder qu'aux hôtes d'une liste blanche que **le site configure** (`remotePatterns` pour `next/image`). La liste est **vide par défaut** : sans configuration, rien n'est récupéré à distance. Un motif est un hôte exact (`cdn.example.org`) ou `*.example.org`, qui désigne tout sous-domaine d'au moins un niveau, pas le domaine lui-même ; un port autre que 80 et 443 doit figurer dans le motif (`cdn.example.org:8443`). Les hôtes se comparent en minuscules, point final retiré. |
| Formes refusées | Quelle que soit la liste : un schéma autre que `http:` et `https:`, une URL sans schéma (`//hôte`), un identifiant dans l'URL (`utilisateur:mot@hôte`), un `\`, un caractère de contrôle ou une espace initiale, un hôte littéral IP **dans toute écriture** (`127.0.0.1`, `2130706433`, `0x7f.1`, `[::1]`), `localhost` et les noms en `.localhost`, `.local`, `.localdomain`, `.internal`. |
| Adresses refusées | L'adresse **résolue** DOIT être vérifiée à chaque connexion — y compris après chaque redirection et à chaque résolution DNS, pas seulement sur le nom — et refusée si elle est privée, locale ou réservée : `0.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16` (dont les métadonnées cloud `169.254.169.254`), `172.16.0.0/12`, `192.0.0.0/24`, `192.168.0.0/16`, `198.18.0.0/15`, `224.0.0.0/4`, `240.0.0.0/4`, `::`, `::1`, `fc00::/7`, `fe80::/10`, `ff00::/8`, `2001:db8::/32`, et toute adresse IPv4 portée par `::ffff:0:0/96` jugée sur l'adresse IPv4. |
| Redirections et bornes | Au plus 3 redirections, chacune contrôlée comme une première requête. Délai d'attente, taille de réponse et type de contenu attendu (`image/*` pour une image) sont bornés ; la réponse n'est jamais interprétée au-delà. Aucun cookie ni en-tête d'autorisation du site n'est envoyé. |
| Fixtures | `fixtures/security/` : décision syntaxique (`remote-hosts.json`) et adresses refusées (`addresses.json`). |

#### Références de fichiers

| Règle | Description |
|-------|-------------|
| Sous la racine | Toute référence relative qui désigne un fichier — `cover`, `attachments[].file`, `embeds[].poster`, entrées relatives de `images:` et de `images.json`, champs de profil qui désignent un fichier (Annexe G) — DOIT, une fois résolue, rester sous `<content-root>`. La borne vaut pour **tout** lecteur, adaptateur ou exporter, au moment de lire, copier, résoudre une image ou construire un glob : pas seulement pour l'outil qui valide. Une référence qui en sort n'est ni lue ni copiée. |
| Forme sûre | Une référence relative est **non sûre** si elle contient `\`, un caractère de contrôle (U+0000–U+001F, U+007F), ou une séquence `%2e`, `%2f` ou `%5c` (casse ignorée) ; ou si, résolue depuis le dossier de l'`index.md` (segments vides et `.` ignorés, `..` remonte d'un niveau), elle sort de `<content-root>`. `..\..\x` n'a ni `/` initial ni schéma : un lecteur Windows l'interpréterait comme une remontée, d'où le refus. Le chemin se compare tel qu'écrit, jamais après décodage. |
| À l'écriture | Un outil qui écrit (CMS, exporter) NE DOIT PAS produire de référence non sûre. |
| À l'ingestion | `reference-unsafe` (§4.10, règle 17). |

#### Documents joints

`media/` accepte « tout type de fichier » (§1.2, §1.9) : `.html`, `.xhtml`, `.svg`, `.js` y sont des documents joints de classe `file`. Servi depuis l'origine du site, un tel fichier s'exécute avec ses cookies et son stockage (XSS stockée, hameçonnage de confiance).

| Règle | Description |
|-------|-------------|
| Service isolé | Un site DOIT servir les fichiers de classe `file` (§1.9) de l'une de ces deux façons. **(a)** Depuis une **origine distincte** de celle des pages et de l'API : domaine ou sous-domaine dédié, sans aucun cookie du site, sans accès à ses jetons. **(b)** Depuis l'origine du site, avec `Content-Disposition: attachment`, `X-Content-Type-Options: nosniff` et `Content-Security-Policy: sandbox` : le navigateur télécharge au lieu d'interpréter. Le chemin, le nom du fichier et son extension ne suffisent jamais à les rendre inoffensifs. |
| Types actifs | Une extension de la liste fermée `.html` `.htm` `.xhtml` `.svg` `.svgz` `.xml` `.xsl` `.xslt` `.js` `.mjs` désigne un contenu **actif** : un navigateur l'exécute ou l'interprète. L'ingestion le signale (`attachment-active-content`, §4.10, *warning*) ; un site PEUT le refuser. La liste est fermée et versionnée avec la spec ; un type actif absent de la liste reste couvert par *Service isolé*. |
| Autres classes | Les classes `document`, `video` et `audio` se servent avec `X-Content-Type-Options: nosniff` et un `Content-Type` déduit de l'extension, jamais du contenu : elles PEUVENT rester en ligne (lecteur PDF, `<video>`). Les images de la galerie se servent elles aussi avec `nosniff`. |
| Pas de sniffing | Aucun type de contenu ne se devine à partir des octets : un `.txt` qui contient du HTML reste du texte. |

#### Confidentialité

| Règle | Description |
|-------|-------------|
| `private` est un booléen | `private` n'est pas un champ du core : c'est une extension de site (§4.11). Un site qui l'emploie l'écrit `private: true`, un **booléen** YAML. Toute autre valeur — la chaîne `"true"`, `yes`, `1`, `oui`, une liste — est une **erreur**, jamais un contenu public : un site qui emploie `private` DOIT refuser de publier le contenu, ou le traiter comme privé, quand `private` est présent (non `null`) sans être un booléen. Un outil d'ingestion la signale (`private-type-invalid`, §4.10) et ne publie pas sans intervention. `yes` est une chaîne en YAML 1.2 et un booléen en YAML 1.1 : deux lecteurs divergeraient, d'où le refus plutôt que l'interprétation. |
| Clés quasi-homonymes | Une clé qui ne diffère de `private` que par la casse, des espaces, `_` ou `-` (`Private`, `PRIVATE`, `private_`) n'est pas `private` : elle ne protège rien. L'ingestion la signale (`private-key-suspect`, §4.10). |

#### Données de retour *(introduit v2.18)*

Un site peut recueillir ce que ses visiteurs lui renvoient — aujourd'hui, la réponse d'un client au sondage d'une livraison (G.13). Ces données font le chemin inverse du contenu : elles entrent par un formulaire public et finissent près du corpus, dans son dossier `_responses/` (§4.2). Elles ne sont pas du contenu.

| Règle | Description |
|-------|-------------|
| Donnée du client, jamais contenu | Une réponse appartient à l'échange entre un site et son client. Elle n'est **jamais un contenu publiable** : ni page, ni listing, ni flux, ni API, ni balisage. Elle ne figure dans **aucune sortie de build**, dans aucun snapshot (§4.2) et dans aucun dépôt ou stockage servi au public. |
| `_responses/` n'est pas du contenu | Un lecteur, un adaptateur ou un exporter dont `<content-root>` porte un dossier `_responses/` à sa racine NE DOIT PAS le parcourir à la recherche de séries, ni le rendre, ni le copier dans sa sortie — y compris quand il recopie `<content-root>` tel quel. Le nom se compare sans tenir compte de la casse (§4.2). |
| Entrée non fiable | Une réponse reçue est une donnée non fiable, comme tout ce qui précède dans cette section : le serveur la valide **entièrement** avant de l'enregistrer, contre la galerie qu'il connaît (G.13). Un identifiant de note (`file`) se compare à cette liste ; il ne sert jamais à construire un chemin, une clé de stockage ou une URL. Le chemin d'une réponse dans `_responses/` se construit à partir du chemin de la série que le serveur a résolue, jamais d'une valeur envoyée. |
| Relecture | Un outil qui affiche une réponse relue dans `_responses/` l'échappe selon son contexte (*Données injectées*, ci-dessus) : un nom de fichier y est un texte choisi par quiconque écrit dans la source. |
| Accès | Qui peut lire la source lit `_responses/` : sa confidentialité est celle du dossier source, pas davantage. Le site le dit à qui partage ce dossier. |

---

### 1.13 — Racines du corpus *(introduit v2.20)*

Rien dans les sections qui précèdent ne dit **où** un site lit ses séries : `galleries/` chez l'un, `archives/` et `portfolio/` chez l'autre. Un outil qui écrit devait le deviner, et une série posée au mauvais endroit était copiée sans être rendue nulle part. Le corpus le déclare lui-même, dans un fichier **`hyperfocale.json`** posé à sa racine :

```json
{
  "version": 1,
  "roots": [
    { "path": "galleries", "kind": "series" },
    { "path": "pages", "kind": "pages" }
  ],
  "reserved": ["bio", "contact"]
}
```

| Champ | Requis | Règle |
|-------|--------|-------|
| `version` | oui | Le nombre `1`. |
| `roots` | oui | Tableau **non vide** d'objets `{ path, kind }`. |
| `roots[].path` | oui | Chemin relatif POSIX d'un dossier du corpus, conforme à §4.1 après normalisation NFC. Sont refusés : un chemin vide ou absolu, un segment `..`, un segment qui commence par `.` ou `_`. À `path` égal, la première racine déclarée l'emporte. Le chemin se compare octet à octet, casse comprise. Le dossier PEUT ne pas exister encore : un site neuf déclare ses racines avant sa première série. |
| `roots[].kind` | oui | `series`, `pages` ou `other` (ci-dessous). |
| `reserved` | non | Tableau de chaînes : noms de dossier que ce site interdit (ses propres routes), en plus de ceux de §1.2. `null` vaut absent. |

Les clés inconnues sont ignorées, à tout niveau.

| `kind` | Ce que la racine porte |
|--------|------------------------|
| `series` | Des séries, des rubriques (§1.10) et des rangements (§1.2). La seule où un outil crée une série ou une rubrique. |
| `pages` | Des fichiers `.md`, ni séries ni rubriques (§1.14). |
| `other` | Des fichiers que le site lit pour son propre usage : publiés sans que leur format soit jugé — les contrôles de sécurité de §4.10 s'appliquent —, et un outil n'y crée rien. |

Des racines peuvent s'imbriquer : un fichier appartient à la plus longue qui le contient.

#### Lecture du fichier

| Cas | Conduite |
|-----|----------|
| Absent | Comportement antérieur à la 2.20 : le corpus ne déclare rien. Un consommateur PEUT avoir ses propres racines par défaut, de la même forme ; elles valent tant que le fichier n'est pas là. |
| Présent et valide | Il fait la déclaration, à la place des racines par défaut du consommateur. |
| Invalide | JSON illisible (au sens des bornes de §1.12 : UTF-8, 1 Mio, profondeur 32, BOM ignoré) ou racine qui n'est pas un objet, `version` autre que `1`, `roots` absent ou vide, racine sans `path` ou `kind` admis, `reserved` qui n'est pas un tableau de chaînes : erreur **`roots-invalid`** (§4.10). **Jamais de repli silencieux** — ni sur les valeurs par défaut d'un consommateur, ni sur l'absence de racines. Un outil qui écrit ne crée alors ni série ni rubrique, et le dit. |

- Seul le fichier de la **racine du corpus**, au nom exact `hyperfocale.json`, compte ; ailleurs, c'est un fichier ordinaire.
- C'est une entrée ordinaire du snapshot (`other`, §4.3), publiée comme les autres : une liste blanche d'extensions (§4.2) ou un contrôle des fichiers publiables DOIT l'admettre.
- Il vaut pour les outils qui écrivent et ceux qui ingèrent. Un adaptateur n'est pas tenu de le lire : il lit la collection qu'on lui désigne (§2.0).

#### Écrire dans un corpus

| Situation | Règle |
|-----------|-------|
| Racines déclarées | Un outil NE DOIT PAS créer de série ni de rubrique hors d'une racine `series`. S'il y en a plusieurs, il **demande laquelle** ; il ne choisit pas en silence. S'il n'y en a aucune, il n'en crée pas. |
| Aucune déclaration | Si toutes les séries existantes partagent un même premier dossier, et que ce dossier ne porte pas d'`index.md`, un outil DOIT créer sous lui. Sinon rien n'est imposé. |

#### Publier

Avec des racines déclarées, chaque fichier index (§4.10) situé hors de toutes est signalé par **`entry-outside-roots`** (avertissement). **Son dossier n'est pas publié**, ni ce qu'il contient, sauf les fichiers qui appartiennent à une racine déclarée ; **tout le reste l'est**, et le rapport nomme ce qui est écarté. Un fichier index à la racine du corpus n'emporte que les siens — les fichiers index, `media/` et `images.json` de cette racine —, jamais le corpus. Hors racines, un dossier sans fichier index reste copié sans que son format soit validé, comme auparavant ; les contrôles de sécurité de §4.10 s'y appliquent, comme à tout ce qui est publié. Un dossier déjà publié qui sort des racines apparaît en suppression au diff suivant, sous la garde de §4.11.

### 1.14 — Pages *(introduit v2.20)*

Une **page** est un fichier `.md` d'une racine `pages` (§1.13) : la biographie, le contact, les mentions légales. Ce n'est **ni une série ni une rubrique** : un fichier par page, pas de `date` requise, pas de galerie, absente de tout listing de séries. Un `index.md` posé là est une page comme une autre : les règles de format de la série ne s'y appliquent pas. Les contrôles de sécurité, eux, s'appliquent comme à tout ce qui est publié, à **tout fichier `.md`** de la racine, index ou non (§4.10, *Contrôles de sécurité*).

| Règle | Description |
|-------|-------------|
| Contenu | Frontmatter et body Markdown. Le format ne fixe aucun champ : un site déclare ceux qu'il exige (`title`, `slug`…), ainsi que son nommage des langues (Annexe F). |
| Sûreté | Une page est du Markdown, jamais du MDX : un adaptateur NE DOIT PAS compiler un `.mdx` d'un corpus, et le HTML rendu est assaini (§1.12). |
| Outils | Un éditeur qui n'édite pas les pages les laisse intactes, et ne les compte pas parmi les séries. |

---

## Couche 2 — Adaptateurs plateforme

Un adaptateur est une implémentation du format Hyperfocale pour une plateforme donnée. Chaque adaptateur DOIT respecter le contrat ci-dessous.

### 2.0 — Contrat d'adaptateur

Tout adaptateur Hyperfocale **DOIT** :

| Obligation | Description |
|-----------|-------------|
| Lire le frontmatter core | Parser `title`, `date`, `description`, `cover`, `location`, `draft`, `lang` |
| Exiger les champs requis | `title` toujours ; `date` sauf dans une collection déclarée `dateRequired: false` ; jamais pour une page d'index de section (§1.3, §1.10) |
| Ignorer les champs inconnus | Ne jamais échouer sur un champ frontmatter non reconnu |
| Transmettre les extensions | Rendre accessible `iptc.*` et tout champ supplémentaire aux templates/composants |
| Scanner `media/` | Mode local : lister les images de `media/` — extension comparée en minuscules, fichiers système (§4.2) ignorés — et les trier dans l'ordre alphabétique de §1.6 |
| Exposer les documents joints | Lister les documents joints de `media/` — ni images ni originaux — (tri alphabétique) et les rendre accessibles aux templates (§1.9) — *conformité v2.5* |
| Ignorer les originaux | Ne jamais placer un original (§1.9 — RAW, sidecars) dans la galerie, la lightbox, les documents joints ni le fallback de couverture — *conformité v2.11* |
| Supporter le mode distant | Si `images` est présent, l'utiliser à la place de `media/` ; si `files` est présent, l'utiliser pour les pièces jointes |
| Distinguer les sections | Ne pas valider comme série un `index.md` portant `type: section` ; l'exclure des listings de séries (§1.10) — *conformité v2.6* |
| Supporter le manifeste d'images | Si un `images.json` accompagne `index.md`, l'utiliser à la place de `media/` en respectant l'ordre du tableau (§1.5.1) — *conformité v2.6* |
| Exposer les contenus embarqués | Rendre `embeds` accessible aux templates, et **exclure les images désignées par un `poster` du scan de galerie** (§1.11) — *conformité v2.8* |
| Respecter `draft` | Exclure les drafts en production |
| Trier par date desc | Listing par défaut : date décroissante |
| Exposer le body | Rendre le Markdown du body en HTML **assaini** (§1.12) — *conformité v2.17* |
| Refuser le contenu exécutable | Ne jamais compiler, évaluer ni importer un fichier `index.mdx` d'un corpus (§1.12) — *conformité v2.17* |
| Ne pas publier les données de retour | Ne jamais lire comme contenu, rendre ni copier dans une sortie de build le dossier `_responses/` de la racine du corpus (§1.12) — *conformité v2.18* |
| Ne pas publier les dossiers réservés | Ne jamais lire comme contenu, rendre ni copier dans une sortie de build un dossier dont le nom commence par `_`, ni `node_modules`, ni `__MACOSX`, à toute profondeur (§1.2) — *conformité v2.20* |

Tout adaptateur **PEUT** :

| Extension | Description |
|-----------|-------------|
| Optimiser les images | Générer des formats modernes, srcset, dimensions — une image distante ne se récupère que sous la liste blanche d'hôtes de §1.12 |
| Ajouter des routes | Pages de tags, flux RSS, sitemap, API JSON |
| Enrichir les métadonnées | Extraire EXIF des images, géocoder, etc. |
| Proposer un thème | CSS, tokens, design system — hors périmètre de la spec |
| Exposer des presets de domaine | Voir §2.0.1 ci-dessous |

### 2.0.1 — Presets de domaine *(officialisé v2.1)*

Un adaptateur PEUT exposer un système de **presets de domaine** permettant de pré-configurer la collection selon l'usage (galerie photo classique, recettes, fiches produits, line-up de festival, etc.) sans dupliquer la configuration manuellement.

Exemple (plugin Astro `@regrets/hyperfocale`) :

```ts
hyperfocale({ preset: 'series' })   // séries photo, prefix /series, date requise
hyperfocale({ preset: 'recipe' })   // recettes, prefix /recipes, date optionnelle
hyperfocale({ preset: 'catalog' })  // fiches produit, prefix /catalog, date optionnelle
```

#### Contraintes des presets

Tout preset DOIT respecter le contrat d'adaptateur §2.0. Un preset PEUT modifier :
- Le nom de la collection (`collectionName`)
- Le préfixe d'URL (`prefix`)
- La conditionnalité de `date`, par `dateRequired: false` (recettes intemporelles…) — seul champ du core qu'un preset peut rendre optionnel. Ce n'est pas la suppression d'une obligation : le contrat (§0, §2.0) exige `date` sauf dans une collection ainsi déclarée (§1.3)
- Le vocabulaire d'extension affiché à l'utilisateur

Un preset NE DOIT PAS :
- Modifier le slug regex
- Supprimer les obligations du contrat d'adaptateur
- Rendre `title` optionnel
- Renommer les champs core (`title`, `date`, `description`, `cover`, etc.)

Dix presets non-photo sont standardisés en **Annexe G — Profils de contenu** (`event`, `recipe`, `app`, `book`, `place`, `screen`, `portfolio`, `music`, `catalog`, `press`), comme extensions hors noyau. Le profil Projet (`project`), qui y figurait jusqu'à la v2.13 sous G.12, relève d'**Hyperfocus**. Le profil Livraison (`delivery`, G.13, *v2.18*) n'a pas de preset : il ne décrit pas un type de contenu, il s'ajoute à une série. L'ajout de nouveaux profils se discute par PR contre cette spec, en étendant cette annexe.

### 2.1 — Adaptateur Astro

**Dépôt** : https://github.com/izo/hyperfocale-astro-plugins
**Forme** : intégration Astro (package npm, privé ou public).

#### Content Collection

L'intégration enregistre la collection de son preset (par défaut `series`). L'utilisateur n'écrit pas le schéma à la main : le plugin l'exporte sous le nom `baseSeriesSchema`, qui se prolonge avec `.extend()`. Le bloc ci-dessous en donne une **forme simplifiée, à titre d'illustration** — le schéma réel est celui du plugin, et il couvre aussi `type`, `tags`, `embeds`, `attachments` et `images.json`.

```ts
// Schéma Zod simplifié (zod 4) — illustratif
const series = defineCollection({
  type: 'content',
  schema: ({ image }) =>
    z.looseObject({
      title: z.string(),
      date: z.coerce.date(),
      description: z.string().optional(),
      cover: image().optional(),
      location: z.string().optional(),
      draft: z.boolean().default(false),
      lang: z.string().optional(),
      iptc: z.looseObject({}).optional(),
      images: z.array(z.object({
        // http(s), chemin absolu au site ou relatif à index.md (§1.5.1, §1.12) :
        // z.url() seul accepterait javascript:, data: et file:
        url: z.string().refine(isAllowedUrl),
        alt: z.string().optional(),
        width: z.number().optional(),
        height: z.number().optional(),
      })).optional(),
    }),
});
```

#### Configuration

```ts
// astro.config.mjs
import hyperfocale from '@regrets/hyperfocale';

export default defineConfig({
  integrations: [
    hyperfocale({
      prefix: '/series',     // préfixe des routes
      pageSize: 12,          // images par page
      theme: 'auto',         // 'light' | 'dark' | 'auto'
    }),
  ],
});
```

#### Routes injectées

| Route | Page |
|-------|------|
| `/<prefix>/` | Liste des séries |
| `/<prefix>/[...chemin]/` | Détail série + galerie — `chemin` est un paramètre rest, qui peut compter plusieurs segments (§1.6) |
| `/<prefix>/[...chemin]/page/[n]/` | Pagination galerie, `n` ≥ 2 |

#### Composants exposés

```ts
import {
  SeriesCard,
  SeriesList,
  SeriesGallery,
  SeriesLightbox,
} from '@regrets/hyperfocale/components';
```

#### Helpers

```ts
import {
  getSeriesList,
  getSeriesBySlug,
  getSeriesImages,
  paginateImages,
} from '@regrets/hyperfocale/helpers';
```

### 2.2 — Adaptateur Next.js

**Forme** : package npm avec utilitaires + composants React.

#### Chargement du contenu

L'adaptateur fournit un loader compatible avec les bibliothèques de contenu Next.js (contentlayer, velite, ou loader custom) :

```ts
// next.config.ts ou lib/content.ts
import { createHyperfocaleLoader } from 'hyperfocale/next';

const loader = createHyperfocaleLoader({
  contentDir: './content/series',
  pageSize: 12,
});
```

#### Routes (App Router)

Structure de pages recommandée :

```
app/
├── series/
│   ├── page.tsx              ← liste des séries
│   └── [...chemin]/
│       └── page.tsx          ← détail série ; un chemin terminé par page/<n> est la page <n> de sa galerie
```

Un segment catch-all est forcément le dernier : la pagination se reconnaît donc dans la page elle-même, à ses deux derniers segments (`page`, `<n>`), selon §1.6.

#### Composants React

```tsx
import {
  SeriesCard,
  SeriesList,
  SeriesGallery,
  SeriesLightbox,
} from 'hyperfocale/react';
```

Les composants sont des Server Components par défaut, sauf `SeriesLightbox` (Client Component — interaction clavier/souris).

#### Optimisation d'images

L'adaptateur utilise `next/image` pour l'optimisation automatique ; `remotePatterns` y est la liste blanche d'hôtes de §1.12 et reste vide par défaut. En mode local, les images sont servies depuis `public/` ou via un loader custom.

### 2.3 — Adaptateur Hugo

**Forme** : module Hugo ou thème.

#### Mapping

| Concept Hyperfocale | Équivalent Hugo |
|-------------------|-----------------|
| Série | Page Bundle (`content/series/<slug>/`) |
| `index.md` | `index.md` (leaf bundle) |
| `media/` | Page resources (images dans le bundle) |
| Frontmatter core | Front matter Hugo standard |
| `iptc.*` | Front matter custom (passthrough via `.Params.iptc`) |

#### Structure Hugo

```
content/series/<slug>/
├── index.md
└── media/
    ├── 01.jpg
    └── ...
```

Hugo reconnaît nativement les leaf bundles. Les images dans `media/` sont des Page Resources accessibles via `.Resources`.

#### Shortcodes

L'adaptateur fournit des shortcodes optionnels :

```
{{</* series-gallery */>}}
{{</* series-lightbox */>}}
```

### 2.4 — Adaptateur 11ty (Eleventy)

**Forme** : plugin Eleventy.

#### Mapping

| Concept Hyperfocale | Équivalent 11ty |
|-------------------|-----------------|
| Série | Fichier dans une collection |
| `media/` | Fichiers copiés via passthrough |
| Frontmatter core | Front matter standard (data cascade) |

#### Configuration

```js
// .eleventy.js
const hyperfocale = require('hyperfocale/eleventy');

module.exports = function(eleventyConfig) {
  eleventyConfig.addPlugin(hyperfocale, {
    prefix: '/series',
    pageSize: 12,
  });
};
```

### 2.5 — Adaptateur Obsidian

L'adaptateur Obsidian opère sur **trois niveaux** progressifs, du plus simple au plus riche.

#### Niveau 1 — Source d'édition

Le format Hyperfocale est nativement compatible Obsidian sans plugin. Un vault contenant des séries est directement éditable :

```
vault/
├── series/
│   ├── bretagne-2024/
│   │   ├── index.md      ← visible et éditable dans Obsidian
│   │   └── media/
│   │       ├── 01.jpg    ← preview inline via ![[01.jpg]]
│   │       └── 02.jpg
│   └── ...
```

**Compatibilité native** :
- Le frontmatter YAML est lu par Obsidian (propriétés)
- Les images dans `media/` sont prévisualisées via `![[media/01.jpg]]` ou `![](media/01.jpg)`
- Le body Markdown est rendu normalement
- Les champs `iptc.keywords` apparaissent dans les propriétés

**Limitation** : pas de galerie, pas de navigation inter-séries.

#### Niveau 2 — Consultation enrichie

Avec les plugins communautaires Dataview et/ou DB Folder, le vault devient navigable :

**Dataview — Liste des séries** (dans une note `Series.md`) :

````markdown
```dataview
TABLE date, location, iptc.camera AS "Camera"
FROM "series"
WHERE !draft
SORT date DESC
```
````

**Dataview — Par mot-clé** :

````markdown
```dataview
TABLE date, location
FROM "series"
WHERE contains(iptc.keywords, "bretagne")
SORT date DESC
```
````

**Tags Obsidian** : ajouter un champ `tags` en miroir de `iptc.keywords` pour activer la navigation par tags native d'Obsidian. Le plugin de niveau 3 maintient cette synchronisation automatiquement.

#### Niveau 3 — Spec plugin Obsidian dédié

Un plugin Obsidian qui comprend nativement le format Hyperfocale. Il s'installe via le gestionnaire de plugins communautaires d'Obsidian.

##### Périmètre

Le plugin opère uniquement sur les dossiers qui respectent le format Hyperfocale (présence d'un `index.md` portant `title`, §0) — ni `media/` (§1.2, *Absence de `media/`*) ni `date` (§1.3) n'en sont des conditions. Il ignore silencieusement les autres fichiers du vault.

##### Vues

| Vue | Déclencheur | Description |
|-----|-------------|-------------|
| **Galerie de série** | Ouverture d'un `index.md` de série | Remplace (ou complète) la vue Markdown par une grille d'images tirées de `media/` + le body rendu au-dessus |
| **Lightbox** | Clic sur une image de la galerie | Visionneuse plein écran, navigation ← → clavier et swipe, affichage optionnel des métadonnées IPTC |
| **Panneau Séries** | Commande ou icône barre latérale | Liste toutes les séries du vault (ou d'un dossier configuré) avec cover, titre, date, nombre d'images |
| **Carte** | Commande ou onglet dans le panneau Séries | Affiche les séries géolocalisées sur une carte (OpenStreetMap), uniquement celles ayant `iptc.gps` |

##### Commandes (Command Palette)

| ID | Libellé | Action |
|----|---------|--------|
| `hyperfocale:open-panel` | Ouvrir le panneau Séries | Affiche le panneau latéral |
| `hyperfocale:open-map` | Carte des séries | Ouvre la vue carte |
| `hyperfocale:new-series` | Nouvelle série | Crée un dossier `<slug>/index.md` + `media/` avec template |
| `hyperfocale:validate` | Valider la série courante | Vérifie la conformité du frontmatter, signale les erreurs |
| `hyperfocale:sync-tags` | Synchroniser les tags | Copie `iptc.keywords` → `tags` dans le frontmatter de toutes les séries |
| `hyperfocale:set-cover` | Définir comme couverture | Sur une image ouverte : inscrit son chemin dans `cover` du `index.md` parent |

##### Paramètres du plugin

| Paramètre | Type | Défaut | Description |
|-----------|------|--------|-------------|
| `seriesRoot` | string | `series` | Dossier racine des séries dans le vault |
| `pageSize` | number | 12 | Images par page dans la galerie |
| `autoSyncTags` | boolean | false | Synchroniser `iptc.keywords` → `tags` à chaque modification |
| `showExifOnLightbox` | boolean | true | Afficher les métadonnées IPTC dans la lightbox |
| `mapProvider` | string | `osm` | Fournisseur de carte : `osm` (OpenStreetMap) ou `maptiler` |

##### Comportements

| Comportement | Description |
|-------------|-------------|
| **Détection automatique** | À l'ouverture d'un fichier `index.md` situé n'importe où sous `<seriesRoot>` (découverte récursive, §1.2), basculer en vue galerie |
| **Fallback** | Si `media/` est vide ou manquant, afficher le body Markdown normalement sans erreur |
| **Tri des images** | Identique à la spec core : alphabétique par nom de fichier |
| **Couverture** | `cover` du frontmatter ou première image alphabétique |
| **Drafts** | Les séries `draft: true` sont affichées normalement dans le vault (l'auteur les voit), mais marquées visuellement (badge ou opacité réduite) |
| **Nouveau template** | La commande `hyperfocale:new-series` génère un `index.md` avec tous les champs core commentés |

##### Interopérabilité plugins tiers

Le plugin expose une API JavaScript accessible aux autres plugins Obsidian (Templater, QuickAdd, Dataview) :

```ts
// Accessible via app.plugins.plugins['hyperfocale'].api
interface HyperfocaleAPI {
  /** Retourne toutes les séries du vault */
  getSeries(): Promise<Series[]>;
  /** Retourne une série par slug */
  getSeriesBySlug(slug: string): Promise<Series | null>;
  /** Retourne les images d'une série */
  getImages(slug: string): Promise<string[]>; // chemins relatifs
}
```

##### Non-périmètre du plugin

- Pas de sync avec Astro/Next.js (outil CLI séparé)
- Pas d'upload vers un CDN
- Pas de gestion des permissions / partage
- Pas d'édition des métadonnées EXIF des fichiers images (lecture seule)

### 2.6 — Adaptateur CMS headless

Pour Strapi, Sanity, Payload, ou tout CMS headless : l'adaptateur est un **bridge bidirectionnel** entre le format fichier et l'API du CMS.

#### Direction : fichier → CMS (import)

Un script CLI ou un webhook qui :
1. Lit les dossiers de séries
2. Parse le frontmatter
3. Upload les images vers le media library du CMS
4. Crée les entrées dans le content type correspondant

#### Direction : CMS → fichier (export)

Un script CLI ou un webhook qui :
1. Requête l'API du CMS
2. Génère les dossiers `<slug>/index.md` + télécharge les médias dans `media/`
3. Ou génère du frontmatter en [mode distant](#15--mode-distant) avec les URLs du CDN

#### Content Type générique

Le mapping vers un CMS suit ce schéma :

| Champ Hyperfocale | Content Type CMS |
|-------------------|-----------------|
| `title` | Champ texte (requis) |
| `date` | Champ date (requis) |
| `description` | Champ texte long |
| `cover` | Champ média (relation) |
| `location` | Champ texte |
| `draft` | Champ booléen |
| `iptc.*` | Composant / JSON field |
| `media/*` | Collection de médias (relation multiple) |
| Body Markdown | Champ rich text ou Markdown |

### 2.7 — Exporter Lightroom (source de contenu)

**Dépôt** : https://github.com/izo/hyperfocale-exporter-app

> **Hyperfocus (2.14).** L'exporter a deux destinations. Celle décrite ici — un dossier de **série** — reste le contrat de cette section : c'est un export vers Hyperfocale, et elle ne déménage pas. Sa seconde destination, qui dépose des images dans le `media/` d'un **projet**, relève d'Hyperfocus ([§10](https://github.com/izo/hyperfocus/blob/main/spec-hyperfocus.md)) ; aucun exporter n'est tenu de l'offrir pour rester conforme à cette spec.

L'exporter Lightroom est un **plugin d'export Adobe Lightroom Classic / Lightroom** qui génère du contenu au format Hyperfocale directement depuis le catalogue photo.

Il est traité comme un adaptateur "source" : il produit le format, il ne le consomme pas.

#### Rôle

```
Adobe Lightroom (catalogue)
    ↓  sélection de photos + export
Format Hyperfocale
    ├── <slug>/index.md   (frontmatter peuplé depuis les métadonnées LR)
    └── <slug>/media/     (fichiers exportés)
    ↓
Astro / Next.js / Obsidian / ...
```

#### Mapping Lightroom → frontmatter Hyperfocale

L'exporter lit les métadonnées du catalogue Lightroom et les inscrit dans le frontmatter. La correspondance est la suivante :

| Source Lightroom | Champ Hyperfocale | Notes |
|-----------------|-------------------|-------|
| Titre de la collection / album | `title` | Saisie manuelle si absent |
| Date de la photo la plus récente du lot | `date` | Ou saisie manuelle |
| Légende de la collection | `description` | |
| Première photo exportée | `cover` | Configurable |
| Lieu (texte libre) | `location` | Assemblage `City, Country` si absent |
| Creator | `iptc.creator` | Depuis les paramètres IPTC de LR |
| Copyright | `iptc.copyright` | Depuis les paramètres IPTC de LR |
| Mots-clés LR | `iptc.keywords` | Hiérarchie aplatie |
| Appareil (EXIF) | `iptc.camera` | Lu depuis les EXIF de la première photo |
| Objectif (EXIF) | `iptc.lens` | Lu depuis les EXIF de la première photo |
| Ville | `iptc.city` | Métadonnée IPTC LR |
| Province / État | `iptc.province` | Métadonnée IPTC LR |
| Pays | `iptc.country` | Métadonnée IPTC LR |
| Code pays | `iptc.country_code` | Métadonnée IPTC LR |
| GPS (EXIF) | `iptc.gps` | **Opt-in** : écrit seulement si l'auteur le demande (§1.12) ; centroïde arrondi à 2 décimales si plusieurs positions |

#### Paramètres de l'exporter

| Paramètre | Description |
|-----------|-------------|
| **Dossier de destination** | Chemin vers `<content-root>/series/` du projet cible |
| **Slug** | Manuel ou généré depuis le titre (slugify) |
| **Format d'export image** | JPEG / WebP / AVIF — qualité et taille configurables |
| **Nommage des fichiers** | `01.jpg`, `02.jpg`... (padding configurable) ou nom original |
| **Mode draft** | Exporter avec `draft: true` pour révision avant publication |
| **Écraser** | Si la série existe déjà : écraser, fusionner, ou erreur |
| **Body** | Texte libre injecté dans le body Markdown |
| **GPS** *(v2.17)* | Désactivé par défaut. Activé : `iptc.gps` arrondi à 2 décimales, avertissement si l'auteur choisit plus ; les GPS EXIF/XMP des images exportées sont retirés sauf choix contraire (§1.12) |

#### Dual naming mode des images *(officialisé v2.1)*

L'exporter Lightroom supporte deux modes de nommage des fichiers exportés dans `media/`, au choix de l'utilisateur à l'export :

| Mode | Description | Tri |
|------|-------------|-----|
| `sequential` | Renomme en `01.jpg`, `02.jpg`... avec padding configurable (2 chiffres < 100 photos, 3 chiffres ≥ 100) | Ordre Lightroom (`customSortOrder, captureTime`) |
| `original` | Préserve le nom de fichier original du catalogue Lightroom | Ordre alphabétique (conforme à la règle générale §1.6) |

Les deux modes produisent un format valide. Le mode `sequential` est recommandé pour préserver l'ordre éditorial défini dans Lightroom.

#### Bloc `translations:` — i18n par série *(officialisé v2.1)*

Pour les séries multilingues sans recourir à des collections séparées (cf. Annexe F stratégie 3), l'exporter peut générer un bloc `translations:` dans le frontmatter :

```yaml
---
title: "Bretagne 2024"
date: 2024-06-15
description: "Côtes sauvages du Finistère"
lang: fr

translations:
  en:
    title: "Brittany 2024"
    description: "Wild coasts of Finistère"
  es:
    title: "Bretaña 2024"
    description: "Costas salvajes de Finistère"
  ja:
    title: "ブルターニュ 2024"
    description: "フィニステールの野生の海岸"
---
```

##### Règles du bloc `translations:`

| Règle | Description |
|-------|-------------|
| Structure | `translations.<lang>.<champ>` — `<lang>` est un code de langue, de la même forme que `lang` (§1.3 : `en`, `pt-BR`) |
| Champs traduisibles | `title`, `description`, `location` (les autres champs ne sont pas traduisibles) |
| Fallback | Si la locale demandée n'est pas dans `translations`, l'adaptateur DOIT renvoyer la version dans le champ racine (canonique selon `lang`) |
| `keywords` | Les `tags` éditoriaux ne sont **pas** dans `translations` (vocabulaire stable). Les `iptc.keywords` peuvent l'être si pertinent (sous `iptc.keywords` racine, plus rarement traduits) |

##### Implémentation des adaptateurs

Tout adaptateur **PEUT** lire `translations` — c'est une extension optionnelle. Un adaptateur qui ne l'implémente pas DOIT ignorer le bloc sans erreur (passthrough). La stratégie 3 de l'Annexe F (collections séparées par locale) est une alternative équivalente — choisir l'une OU l'autre par projet, pas les deux.

#### Fichiers générés

Pour une collection LR "Bretagne 2024" exportée vers `./content/series/` :

```
content/series/bretagne-2024/
├── index.md          ← généré automatiquement
└── media/
    ├── 01.jpg
    ├── 02.jpg
    └── ...
```

`index.md` généré :

```yaml
---
title: "Bretagne 2024"
date: 2024-06-15
description: ""
cover: "./media/01.jpg"
location: "Brest, France"
draft: false

iptc:
  creator: "Mathieu Drouet"
  copyright: "© 2024 Mathieu Drouet"
  keywords: [paysage, bretagne, mer, côte]
  camera: "Fujifilm X-T5"
  lens: "XF 16-55mm f/2.8"
  city: "Brest"
  province: "Finistère"
  country: "France"
  country_code: "FR"
  gps: { lat: 48.39, lng: -4.49 }
---
```

#### Workflow type

1. Dans Lightroom, sélectionner les photos d'une série
2. File → Export → Hyperfocale
3. Choisir le dossier destination et le slug
4. Ajuster les options (qualité, draft, body)
5. Exporter → les fichiers apparaissent dans `content/series/<slug>/`
6. Dans Astro/Next/Obsidian : la série est immédiatement disponible

---

## Couche 3 — Composants UI

La couche UI est **optionnelle et par framework**. Elle définit un vocabulaire de composants commun que chaque implémentation peut adapter.

### 3.1 — Vocabulaire de composants

| Composant | Rôle | Props minimales |
|-----------|------|-----------------|
| `SeriesCard` | Card d'aperçu : cover, titre, date, description | `series: Series` |
| `SeriesList` | Grille de cards | `series: Series[]`, `columns?: number` |
| `SeriesGallery` | Galerie d'images paginée | `images: Image[]`, `page: number`, `totalPages: number`, `baseUrl: string` |
| `SeriesLightbox` | Visionneuse plein écran | `images: Image[]` |
| `SeriesMap` | Carte des séries géolocalisées | `series: Series[]` (filtrées sur celles ayant `iptc.gps`) |
| `SeriesFilter` | Filtrage par keywords, date, lieu | `series: Series[]`, `filters: FilterConfig` |
| `SeriesAttachments` | Liste des documents joints (téléchargements, lecteurs audio/vidéo) | `attachments: Attachment[]` |
| `SeriesEmbeds` | Contenus embarqués (lecteurs de plateforme, ou liens) | `embeds: Embed[]` |
| `SeriesPoll` | Sondage d'une livraison : une note de 1 à 5 pour chaque image de la galerie, puis un envoi (G.13) | `images: Image[]`, `action: string` (adresse d'envoi), `response?: PollResponse` (réponse déjà enregistrée) |

### 3.2 — Types de données partagés

Ces types sont la **lingua franca** entre les adaptateurs et les composants :

```ts
/** Série photo — objet retourné par les helpers */
interface Series {
  path: string;           // chemin relatif à la racine de la collection : identité et clé de routage (§1.2, §1.6)
  slug: string;           // dernier segment du chemin
  title: string;
  date?: Date;            // absente seulement dans une collection `dateRequired: false` (§1.3)
  description?: string;
  cover?: Image;          // absente d'une série sans image, ex. embeds seuls (§1.11)
  location?: string;
  draft: boolean;
  lang?: string;
  tags?: string[];
  featured?: boolean;
  body: string;           // Markdown brut ou HTML rendu, selon la plateforme
  iptc: IPTCMetadata;
  images: Image[];        // toutes les images de la série : leurs références (src, alt, dimensions), jamais leurs octets — la lightbox en a besoin pour naviguer, la galerie ne reçoit qu'une page (PaginatedImages)
  attachments: Attachment[]; // documents joints : ni images ni originaux (§1.9)
  embeds: Embed[];        // contenus embarqués (§1.11)
}

/** Image — mode local ou distant */
interface Image {
  src: string;            // chemin relatif (local) ou URL (distant)
  alt?: string;
  width?: number;
  height?: number;
}

/** Document joint — mode local ou distant (§1.9) */
interface Attachment {
  src: string;            // chemin relatif (local) ou URL (distant)
  kind: 'video' | 'audio' | 'document' | 'file';
  title?: string;         // libellé (frontmatter attachments: ou nom de fichier)
  description?: string;
  size?: number;          // octets, si connu
}

/** Contenu embarqué — hébergé par une plateforme tierce (§1.11) */
interface Embed {
  url: string;            // seul champ requis : suffit à faire un lien
  platform?: string;      // vocabulaire ouvert (vimeo, youtube, …)
  id?: string;            // identifiant chez l'hébergeur
  title?: string;
  description?: string;
  poster?: string;        // vignette ; exclue de la galerie (§1.11)
  width?: number;
  height?: number;
}

/** Note d'une image dans un sondage de livraison (G.13) */
interface PollScore {
  file: string;           // chemin du média relatif au dossier de la série : "media/01.jpg"
  score: 1 | 2 | 3 | 4 | 5;
}

/** Document de réponse v1 (G.13) — jamais publié (§1.12) */
interface PollResponse {
  version: 1;
  series: string;         // chemin de la série, relatif à la racine du corpus
  submitted_at: string;   // ISO 8601 UTC, premier envoi
  updated_at: string;     // ISO 8601 UTC, dernier envoi
  scores: PollScore[];    // une note par image, dans l'ordre de la galerie
}

/** Métadonnées IPTC */
interface IPTCMetadata {
  creator?: string;
  credit?: string;
  copyright?: string;
  keywords?: string[];
  city?: string;
  province?: string;
  country?: string;
  country_code?: string;
  camera?: string;
  lens?: string;
  film?: string;
  headline?: string;
  instructions?: string;
  source?: string;
  gps?: { lat: number; lng: number };
  [key: string]: unknown; // extensible
}

/** Résultat de pagination */
interface PaginatedImages {
  items: Image[];
  currentPage: number;
  totalPages: number;
  pageSize: number;
}
```

### 3.3 — Interactions requises

| Interaction | Comportement attendu |
|-------------|---------------------|
| Clic sur image (galerie) | Ouvre la lightbox sur cette image |
| Navigation lightbox | ← → au clavier, swipe tactile, boutons |
| Fermeture lightbox | Esc, clic hors image, bouton fermer |
| Pagination | Navigation entre les pages de la galerie |
| Lazy loading | Les images hors viewport ne sont pas chargées. Dans la lightbox : l'image courante et ses deux voisines seulement (§1.6) |
| Sondage : noter *(v2.18)* | `SeriesPoll` présente **toutes** les images de la galerie, pagination ignorée, et pour chacune un choix unique parmi les cinq notes 1 à 5. Aucune note n'est choisie d'avance ; une note choisie se change jusqu'à l'envoi |
| Sondage : envoyer | L'envoi est **impossible tant qu'une image n'a pas de note** : la commande d'envoi est inactive et le composant dit combien il en manque. **Rien n'est envoyé avant l'action explicite d'envoi** — ni note isolée, ni brouillon, ni mesure d'audience des choix. L'envoi part en une fois ; un refus du serveur laisse les notes saisies en place |
| Sondage : clavier | Tout se fait au clavier, sans pointeur : chaque image porte un groupe de cinq choix exclusifs nommé d'après elle (boutons radio natifs, ou `role="radiogroup"` avec flèches et espace), le focus est visible, la note choisie n'est pas signalée par la seule couleur, et l'état de l'envoi (manques, succès, échec) est annoncé aux technologies d'assistance |

---

## Couche 4 — Ingestion : sources, snapshots et publication

La couche 1 décrit un corpus au repos, sur un filesystem. Elle ne dit rien du chemin qui l'y amène quand il s'édite ailleurs — dans un dossier Dropbox, iCloud Drive, Google Drive ou WebDAV — et doit être publié sans que la production dépende de cet ailleurs. Sans contrat commun, chaque outil réinvente le listing, la comparaison et la suppression, et le premier listing incomplet devient une suppression massive en production.

La couche 4 fixe ce contrat : comment un état de source devient un **snapshot** complet, identifié et reproductible, comment deux snapshots se comparent, quels diagnostics bloquent une publication, et quel vocabulaire décrit l'état d'une publication.

> **Portée.** La couche 4 est normative **pour les outils d'ingestion** — ce qui lit une source éditoriale, en tire un snapshot, le compare, le valide et le publie. Elle ne change rien à ce qu'un lecteur doit faire (§0, §2.0) : un adaptateur lit toujours un corpus matérialisé sur un filesystem. Un projet qui édite et construit depuis le même dossier n'a besoin d'aucune de ses règles.

### 4.0 — Trois contrats, une frontière

| Contrat | Objet | Section | Qui l'implémente |
|---|---|---|---|
| **Format** | dossier de série, `index.md`, `media/`, frontmatter | §0, couche 1 | tout outil qui écrit ou lit du contenu |
| **Ingestion / snapshot** | état d'une source éditoriale → snapshot complet, validé, reproductible → publication | couche 4 | outils d'ingestion : plugin, CMS, pipeline d'un site |
| **Consommation** | lecture du snapshot publié et des artefacts qui en dérivent | couches 2 et 3 | adaptateurs, sites, applications |

La **source éditoriale** est l'endroit où des humains éditent le corpus : Dropbox, iCloud Drive, Google Drive, un partage WebDAV, un disque local, un checkout Git. Le **provider** est l'accès à cette source. Le **snapshot publié** est l'état complet, validé et reproductible que la production sert, indépendamment de la disponibilité de la source. La **révision source** (`sourceRevision`) identifie un état de la source ; la **révision publiée** (`publishedRevision`) identifie ce qui est en production. Les deux sont distinctes et ne se déduisent pas l'une de l'autre.

```
 source éditoriale (Dropbox · iCloud Drive · Google Drive · WebDAV · filesystem)
        │   provider : listing, lecture, changements
        ▼
 ContentSnapshot N+1  ── diff ──►  ContentChangeSet (contre le snapshot publié N)
        │   validation (§4.10) + garde (§4.11)
        ▼
 publication : matérialisation du corpus + transfert des objets, puis bascule
        ▼
 snapshot publié N+1  ──►  consommateurs (couches 2 et 3) — ne voient jamais le provider
```

Les choix d'infrastructure — dépôt Git pour les textes, stockage objet pour les médias, CDN, hébergeur — appartiennent au consommateur. La spec ne les standardise pas.

#### Invariants

| # | Invariant |
|---|---|
| 1 | **Provider opaque.** Un consommateur d'un snapshot publié ne connaît pas le provider qui l'a produit. Changer de provider ne modifie ni les URLs publiques, ni l'API d'un site, ni ses clients. |
| 2 | **Aucune lecture runtime.** Aucune requête de visiteur ou d'application ne contacte un provider, et aucune URL publiée ne pointe vers lui — lien temporaire compris. Le provider alimente un snapshot : il ne remplace ni le filesystem, ni le chargement de contenu d'un adaptateur. |
| 3 | **Incomplet ≠ suppression.** Un provider indisponible ou un listing incomplet ne s'interprète jamais comme une suppression. Seul un snapshot `complete: true` peut fonder la suppression d'un objet publié. |
| 4 | **N reste intact tant que N+1 n'est pas publié.** La production bascule d'un snapshot complet et validé à un autre. Elle ne se modifie jamais progressivement au fil des événements du provider ; un échec laisse N en place. |
| 5 | **Nettoyage après succès.** Les objets de N devenus inutiles ne sont supprimés qu'après la publication réussie de N+1, selon la politique de rétention du consommateur. |
| 6 | **Idempotence.** Un même état de source, hashé avec les mêmes algorithmes, donne le même snapshot et le même identifiant (§4.6) ; un événement dupliqué ne produit aucun changement. |

Un provider DOIT préserver les chemins relatifs, les octets des fichiers, les renommages et les suppressions. La sémantique d'un corpus distant est celle d'un filesystem (§1.2) : les règles de la couche 1 s'y appliquent sans exception.

#### Exigences des providers *(introduit v2.17)*

Le contenu d'une source partagée n'est pas fiable (§1.12) : un provider est la première porte par laquelle il entre.

| Règle | Description |
|---|---|
| Liens symboliques | Un provider filesystem NE DOIT PAS suivre les liens symboliques — fichiers, dossiers, alias, jonctions. Il n'ouvre pas la cible, ne descend pas dans un dossier lien et n'ajoute aucune entrée au snapshot pour lui ; il le signale par `entry-symlink` (warning, §4.10) sur le chemin du lien. Un lien qui pointe hors du corpus ajouterait au snapshot — classé `media`, haché, envoyé en stockage objet — un fichier que personne n'a décidé de publier ; une boucle de liens rendrait le parcours infini. Dropbox ne synchronise pas les liens, mais un checkout Git, iCloud ou un volume monté en posent. Un fichier que le lien désigne dans le corpus est listé à son propre chemin : le lien n'ajoute rien. |
| Portée minimale | Un outil d'ingestion demande à son provider la portée **en lecture seule** : pour Dropbox, `files.metadata.read` et `files.content.read`, jamais `files.content.write`. Un jeton en écriture est celui d'un éditeur (CMS) qui en a besoin, jamais celui du runner d'ingestion : la capacité `remoteWrite` d'un provider (§4.8) dit ce qu'il sait faire, pas ce que l'ingestion doit demander. **Seule exception** *(v2.18)* : un outil qui dépose des données de retour (§4.2) demande l'écriture pour cela, et n'écrit alors que sous `_responses/` ; quand le provider sait borner une portée à un dossier, il la borne à celui-là. Un outil qui ne dépose aucun retour reste en lecture seule. |
| Secrets | Un jeton, un mot de passe ou un secret d'application ne s'écrit jamais dans le dépôt, un snapshot, un diagnostic ou un journal ; il vit dans le trousseau du système ou l'environnement du runner, et se révoque. Quand le provider en propose, un mot de passe d'application DEVRAIT remplacer celui du compte *(v2.19)*. Aucun `message` de diagnostic ne reproduit un jeton ni une URL signée. |
| TLS | Un provider distant se joint en TLS (`https:`), WebDAV compris ; un serveur WebDAV en `http:` est refusé. La vérification du certificat n'est jamais désactivée et aucun identifiant ne part en clair. |
| Redirections *(v2.19)* | Les identifiants d'un provider (en-tête `Authorization`, jeton, cookie) ne sont **jamais** renvoyés à un autre hôte ou à un autre port que celui qui est configuré : une redirection vers l'un d'eux est suivie sans identifiants, ou refusée. |
| Listing incomplet *(v2.19)* | Un dossier ou une collection que le provider ne peut pas lire (erreur, accès refusé), ou un fichier listé dont il ne peut pas connaître la taille (`size` est requis, §4.5), rend le snapshot `complete: false`. Le fichier ou le dossier n'est pas omis d'un snapshot complet, et aucune taille n'est inventée. Le marqueur d'un fichier non téléchargé a sa propre règle (§4.8, *Dossier synchronisé*). |
| Webhook | Un webhook est un **déclencheur** : son corps n'est jamais une source de vérité. Sa signature (HMAC-SHA256 du corps brut : `X-Dropbox-Signature` pour Dropbox) se vérifie **avant** toute action, sur les octets reçus, par une comparaison **en temps constant** ; une signature absente ou invalide est rejetée. Quand le provider horodate la notification, elle est refusée au-delà de 5 minutes d'écart. L'idempotence (invariant 6) borne le rejeu : une notification rejouée provoque au pire une ingestion de plus, jamais un changement. |
| Ce que le snapshot publié ne dit pas | `source` (racine du dossier source, révision du provider) ne figure jamais dans le snapshot publié (§4.11, *projection publiable*). Un identifiant de fichier (`identity`) y figure, car le diff en a besoin ; un consommateur qui versionne son snapshot publié dans un dépôt **public** retire `identity` de son exemplaire versionné — le diff retombe alors sur le contenu (§4.7, étape 4). `publishable()` ne le fait pas à sa place. |

### 4.1 — Chemins

Un chemin d'entrée désigne un fichier relativement à la racine du corpus.

| Règle | Description |
|---|---|
| Forme | POSIX, séparateur `/`. Ni `/` initial ni final, aucun segment vide, `.` ou `..`, aucun `\`, aucun caractère de contrôle U+0000–U+001F ni U+007F. Les autres points de code (espace, U+0085, emoji…) sont admis. |
| Normalisation | Unicode **NFC**. La casse est préservée. La normalisation ne corrige rien d'autre : un chemin à `/` initial reste invalide. |
| Collision | Deux chemins égaux après NFC puis **minuscule simple** d'Unicode (`Simple_Lowercase_Mapping` de `UnicodeData.txt`, appliquée point de code par point de code, sans contexte ni locale) sont en collision. Motif : Dropbox, APFS et HFS+ dans leur configuration par défaut sont insensibles à la casse — deux tels chemins ne coexistent pas à la source. |
| Ordre canonique | Tri par la séquence d'octets **UTF-8** du chemin. Ni UTF-16, ni collation locale. |
| Extension | La partie du nom de base qui suit son dernier point, comparée en minuscules. Un nom sans point, ou dont le seul point est initial, n'a pas d'extension. |

> **Minuscule simple, en pratique.** `toLowerCase()` (JavaScript) et `lowercased()` (Swift) appliquent la correspondance **complète** et contextuelle. Appliquées à chaque point de code isolément, elles donnent la correspondance simple, à une exception près : U+0130 `İ` doit donner U+0069 `i`, et non `i` suivi de U+0307. Il n'y a pas de règle du sigma final (`Σ` donne `σ` partout), et `ß` reste `ß`. `fixtures/ingestion/paths/collision.json` couvre ces cas.
>
> **Égalité et ordre, en pratique.** En Swift, `String` compare par équivalence canonique : `"é" == "e\u{301}"` est vrai, et `<` ne suit pas l'ordre des octets UTF-8. Comparer, trier et tester la forme NFC sur les vues `unicodeScalars` ou `utf8` (par exemple `Array(chemin.utf8)`), jamais avec `==` ou `<` sur `String` — sinon un chemin non NFC passe pour valide. En JavaScript, `===` compare bien les points de code, mais `<` et `localeCompare` ne suivent pas l'ordre canonique : trier sur les octets UTF-8.

### 4.2 — Exclusions

Certains fichiers n'entrent jamais dans un snapshot, et leur présence n'est jamais une erreur :

- tout chemin dont **un segment** commence par `.` — `.DS_Store`, `.git/`, `.dropbox`, `._01.jpg`, `.gitkeep` ;
- les noms de base `Thumbs.db`, `desktop.ini` et `Icon\r` (`Icon` suivi de U+000D), comparés exactement, casse comprise ;
- tout chemin dont **un dossier** — un segment autre que le dernier — commence par `_` *(v2.20)* — `_todo/`, `_modele-serie/`, `series/_brouillon/` ; un fichier `_note.md` n'est pas concerné ;
- tout chemin dont un dossier s'appelle exactement `node_modules` ou `__MACOSX` *(v2.20, recommandé seulement auparavant)* ;
- tout chemin dont le **premier segment** est `_responses` *(v2.18)* — le dossier réservé aux données de retour, à la racine du corpus (voir *Données de retour*, ci-dessous) ;
- un consommateur PEUT ajouter ses propres exclusions (`drafts/`, `TODO.md`…). Elles modifient le contenu du snapshot : il DEVRAIT les documenter.

Seuls comptent les segments **relatifs à la racine du corpus** : le nom du dossier qui le contient ne l'exclut pas.

**Exclusions recommandées** *(v2.17)*. La racine d'un corpus n'est pas toujours un corpus : un dossier `Library/` ou une archive posés sous la racine deviendraient des entrées `other`, toutes lues, hachées (§4.4) et publiées. Un consommateur DEVRAIT, sauf besoin documenté, exclure : les fichiers `*.tmp`, `*.part` et `~$*` (verrous et fichiers temporaires d'éditeurs), et limiter les entrées `other` **hors** `media/` — que ni un adaptateur ni la validation ne lisent — à une liste blanche d'extensions qu'il documente. Ces exclusions sont les siennes : elles modifient le contenu du snapshot, donc son `id`, et ne font l'objet d'aucune fixture.

Un provider filesystem traduit le marqueur iCloud `.<nom>.icloud` en `<nom>` **avant** d'appliquer ces exclusions (§4.8, *Dossier synchronisé*) *(v2.19)*.

L'exclusion s'évalue **avant** la validité : un chemin exclu disparaît sans diagnostic, même s'il est invalide (`Icon\r` contient un caractère de contrôle). Un chemin non exclu et invalide produit `entry-path-invalid` (§4.10). Dans un snapshot, une entrée dont le chemin relève d'une exclusion est non conforme et produit elle aussi `entry-path-invalid`.

#### Données de retour : le dossier réservé `_responses/` *(introduit v2.18)*

Un corpus va de la source vers la publication. Certaines données font le chemin inverse : ce que des visiteurs renvoient au site — la réponse d'un client au sondage d'une livraison (G.13) — et que l'auteur veut retrouver là où il travaille, dans sa source. Elles y ont une place, et une seule : le dossier **`_responses/`**, à la racine du corpus.

| Règle | Description |
|---|---|
| Exclusion par défaut | Tout chemin dont le premier segment est `_responses` est exclu, au même rang que les segments commençant par `.` : ce n'est ni une exclusion recommandée ni une exclusion du consommateur, et aucune configuration ne la lève. Rien de ce dossier n'entre dans un snapshot, donc ni dans `publishable()` (§4.11), ni dans un diff, ni dans une publication ; sa présence n'est jamais une erreur et ne produit aucun diagnostic. |
| Racine seulement | Le dossier de retour est le `_responses/` du **premier segment** du chemin, relativement à la racine du corpus — celle du snapshot, non une racine de validation (§4.10). Un `_responses` plus bas (`series/bretagne-2024/_responses/poll.json`) n'est pas un dossier de retour : un outil n'y écrit pas, et il est exclu comme tout dossier en `_` *(v2.20)*. |
| Nom exact, casse ignorée | Le segment entier se compare à `_responses` après **minuscule simple** (§4.1) : `_Responses` et `_RESPONSES` sont le dossier de retour ; `_responsesX` et `_responses-2025` ne le sont pas (exclus néanmoins, comme tout dossier en `_`), et `responses` est un dossier ordinaire. La casse est ignorée — à la différence de `Thumbs.db` — parce que l'erreur coûte ici une fuite : sur une source insensible à la casse (Dropbox, APFS), une écriture vers `_responses/…` atterrit dans un dossier `_Responses` déjà créé à la main, et une comparaison exacte publierait les réponses qu'il contient. |
| Emplacement d'une réponse | La réponse au sondage d'une série se dépose à `_responses/<chemin de la série>/poll.json`, où `<chemin de la série>` est le chemin du dossier de la série relatif à la racine du corpus (§1.2) : `_responses/series/bretagne-2024/poll.json`. Son contenu est le document de réponse v1 (G.13). Un outil PEUT déposer à côté un rendu lisible, `poll.md`, que rien ne relit : `poll.json` fait foi. Tout autre nom sous `_responses/` est réservé aux versions futures de cette spec ; un outil n'en crée pas, et un lecteur ignore ceux qu'il ne connaît pas. |
| Écriture bornée | Un outil qui dépose des retours n'écrit dans la source **que sous `_responses/`**. Il n'écrit **jamais dans une série** : ni fichier voisin d'`index.md`, ni champ de frontmatter, ni `media/`. Un éditeur (CMS, exporter), lui, écrit des séries : ce n'est pas un retour, et il n'écrit pas sous `_responses/`. |
| Écriture atomique | Quand le provider le permet, une réponse s'écrit de façon atomique — fichier temporaire puis renommage sur un filesystem, téléversement en remplacement par une API — pour qu'aucun lecteur ne voie un `poll.json` à moitié écrit. Un nom temporaire reste sous `_responses/`. Un nouvel envoi remplace le fichier ; il n'y a pas d'historique. |
| Liens symboliques | Une écriture dont le chemin traverse un lien symbolique — `_responses` lui-même ou l'un de ses sous-dossiers — est **refusée** : le provider n'écrit pas à travers un lien, comme il n'en suit aucun à la lecture (§4.0). |
| Pas un changement de la source | Une écriture sous `_responses/` ne change pas le corpus (§4.8, *Écriture de retour*). |
| Pas au runtime | L'enregistrement d'une réponse par le serveur ne contacte pas le provider (invariant 2 de §4.0) : le serveur garde la réponse dans un stockage à lui, privé, et c'est cet état qui décide du téléchargement (G.13). Un outil qui tourne **hors de toute requête** — le runner d'ingestion, par exemple — la recopie ensuite dans la source. La copie de `_responses/` est faite pour être lue par l'auteur ; elle n'est pas relue par le site. |

Un consommateur qui rangeait déjà des retours ailleurs (`_sondages/`) voit ce dossier exclu sans configuration depuis la 2.20, comme tout dossier en `_` ; ce n'est pas pour autant un dossier de retour.

### 4.3 — Classification

Chaque entrée porte un `kind`, déterminé par son seul chemin, par la première règle qui s'applique :

| Ordre | Règle | `kind` |
|---|---|---|
| 1 | nom de base exactement `images.json` | `derived` — donnée dérivée, jamais éditoriale par défaut (§1.5.1) |
| 2 | dossier parent **immédiat** nommé exactement `media` | `media` |
| 3 | extension `md` ou `mdx` (casse ignorée) | `content` |
| 4 | tout le reste | `other` |

L'ordre compte : `media/images.json` est `derived`, `media/index.md` est `media`, `media/raw/01.tif` est `other` (son parent immédiat est `raw`), `Media/01.jpg` est `other`. Le `kind` d'une entrée DOIT être égal à la classification de son chemin ; un écart produit `entry-kind-mismatch`, et les règles de validation (§4.10) s'appuient toujours sur la classification recalculée.

Un fichier `index.mdx` reste `content` — le snapshot décrit tout ce que la source contient — mais n'est jamais un fichier index : il est refusé (`index-mdx-forbidden`, §4.10).

Un original (§1.9) reste une entrée `media` : le snapshot d'une source décrit tout ce qu'elle contient. C'est la publication qui l'écarte (§4.11, *Originaux et projection publiable*).

### 4.4 — Hash

Une entrée porte un objet `hashes` : `{ "<algorithme>": "<valeur>" }`.

| Algorithme | Valeur |
|---|---|
| `sha256` | SHA-256 des octets du fichier, en hexadécimal minuscule (64 caractères). |
| `dropbox` | *Content hash* Dropbox : découper le fichier en blocs de 4 194 304 octets (le dernier peut être plus court), calculer le SHA-256 de chaque bloc, concaténer les **digests binaires** (32 octets chacun), calculer le SHA-256 de cette concaténation ; hexadécimal minuscule. Un fichier vide n'a aucun bloc : son hash est le SHA-256 de la chaîne vide, `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`. |
| `x-<nom>` | Tout autre algorithme est préfixé `x-` (`x-etag`, `x-md5`) : valeur opaque, comparée à l'identique, comparable seulement à elle-même. Un ETag s'enregistre tel que le serveur le rend, guillemets compris. Un ETag **faible** (préfixe `W/`) ne garantit pas l'identité des octets : il NE DOIT PAS être enregistré et vaut un ETag absent *(v2.19)*. |

- *(v2.19)* Quand le provider ne fournit aucun hash pour une entrée matérialisée (ETag faible ou absent, par exemple), l'outil calcule les hashes sur les octets lus — alors pour **toutes** les entrées non originales, qui gardent ainsi le même jeu d'algorithmes —, ou laisse l'entrée sans hash : `entry-hash-missing` (§4.10) bloque la publication. Il n'en déduit jamais un de la taille ou de la date.
- Une entrée **matérialisée** DOIT porter au moins un hash. Une entrée `placeholder` (présente à la source mais non matérialisée) ou `conflict` (en conflit de version, §4.5) PEUT n'en porter aucun.
- Un outil qui lit les octets d'une entrée DOIT les vérifier contre son hash : le premier algorithme enregistré qu'elle porte, `sha256` puis `dropbox` (une valeur `x-*` est opaque et ne se vérifie pas). Un écart signe un fichier modifié entre le listing et la lecture : le snapshot n'est pas publiable, et un nouveau listing s'impose. La validation le signale par `entry-hash-mismatch` (§4.10) ; la garde en tire ses propres conséquences (§4.11).
- Pour comparer deux entrées, l'ordre de préférence est `sha256`, puis `dropbox`, puis les `x-*` par ordre alphabétique (octets UTF-8). On retient le **premier algorithme présent sur les deux entrées** : lui seul décide, même si un algorithme suivant diverge. Dans un snapshot, un nom d'algorithme ni enregistré ni préfixé `x-` rend l'entrée invalide (`entry-invalid`, §4.5).

#### Coût et cache *(introduit v2.17)*

Hacher est le coût dominant d'une ingestion : mesuré, `sha256` et `dropbox` traitent chacun ≈ 270 Mio/s, soit ≈ 4 s pour 512 Mio avec les deux, ≈ 13 min de CPU par passe pour 100 Go. Pour un provider sans API de hash (filesystem, iCloud), chaque passe relit tout le corpus. La spec n'impose pas ce coût : elle le borne.

| Règle | Description |
|---|---|
| Une lecture | Un outil qui calcule `sha256` **et** `dropbox` d'un même fichier les calcule en **une seule lecture** des octets. |
| Cache de hash | Un outil PEUT, et DEVRAIT, réutiliser un hash déjà calculé sans relire les octets quand `(path, size, modifiedAt, identity)` sont **tous** identiques à ceux de l'entrée pour laquelle il a été calculé (`identity` absent : comparé comme absent). Sans `modifiedAt`, aucune réutilisation. Toute différence d'un des quatre champs invalide l'entrée. |
| Portée du cache | Un cache est propre à un provider et à une racine de source : en changer le vide. Il n'est jamais une source de vérité : les octets lus pour être publiés se vérifient toujours contre le hash (§4.4) ; un écart (`entry-hash-mismatch`) vide l'entrée du cache et impose un nouveau listing. |
| Aucun effet visible | Un cache ne change aucun résultat : le snapshot est identique, entrée par entrée, à celui d'un calcul sans cache (invariant 6). |
| Originaux | Une entrée originale (§1.9) PEUT ne porter qu'**un seul** algorithme : elle n'est jamais publiée, et son hash ne sert qu'à détecter un changement de la source. Les entrées non originales d'un même snapshot portent toutes le même jeu d'algorithmes (§4.6) : l'`id` de la projection publiable (§4.11) n'en dépend donc pas. |

Pour un fichier non vide d'au plus un bloc, `dropbox` est le SHA-256 du digest binaire SHA-256 du contenu : il diffère donc de `sha256`. Pour le fichier vide, les deux valeurs sont égales. Vecteurs multi-blocs, dont 5 000 000 octets nuls : `fixtures/ingestion/hashes/vectors.json`.

### 4.5 — ContentSnapshot v1

Un snapshot est la liste complète des fichiers d'un corpus à un instant donné, avec de quoi identifier leur contenu.

```json
{
  "format": "hyperfocale.snapshot",
  "version": 1,
  "id": "sha256:<hex>",
  "createdAt": "2026-09-29T10:00:00.000Z",
  "complete": true,
  "source": { "provider": "dropbox", "revision": "<opaque>", "root": "/MDR Content" },
  "entries": [
    { "path": "archives/music/foo/index.md", "kind": "content", "size": 1234,
      "hashes": { "sha256": "…", "dropbox": "…" },
      "identity": "id:a4ayc_80_OEAAAAAAAAAXw", "modifiedAt": "2026-09-28T08:00:00Z", "state": "materialized" }
  ]
}
```

| Champ | Requis | Règle |
|---|---|---|
| `format` | oui | `"hyperfocale.snapshot"`. Un document qui porte une autre valeur n'est pas un snapshot. |
| `version` | oui | `1`. Un lecteur DOIT refuser une version inconnue (`snapshot-version-unsupported`). |
| `id` | oui | Calculé (§4.6). Un `id` qui ne correspond pas aux entrées déclarées produit `snapshot-id-mismatch`. |
| `createdAt` | oui | ISO 8601 UTC. Informatif, hors `id`. |
| `complete` | oui | `true` seulement si le listing du provider a abouti sans erreur ni page manquante. Hors `id`. |
| `source` | non | Opaque ; `provider`, `revision` et `root` facultatifs. Hors `id`. Absent du snapshot **publié** (§4.11, *projection publiable*) : un consommateur ne peut pas en dépendre. |
| `entries` | oui | Triées dans l'ordre canonique (§4.1), chemins uniques, chacun valide et non exclu. |
| `entries[].path` | oui | Chemin (§4.1). |
| `entries[].kind` | oui | Classification du chemin (§4.3). Un écart produit `entry-kind-mismatch`. |
| `entries[].size` | oui | Taille en octets, entier ≥ 0. |
| `entries[].hashes` | oui* | *Sauf `state: "placeholder"` ou `"conflict"` (§4.4). |
| `entries[].identity` | non | Identifiant stable attribué par le provider, qui survit au renommage. Hors `id`. |
| `entries[].modifiedAt` | non | Informatif. Hors `id`. |
| `entries[].state` | non | `"materialized"` (défaut) ; `"placeholder"` : présente à la source, contenu non disponible localement (fichier iCloud non téléchargé, par exemple) ; `"conflict"` : le provider signale un conflit de version sur ce fichier (copie conflictuelle Dropbox, versions concurrentes iCloud). Une entrée `placeholder` ou `conflict` rend le snapshot impubliable. La détection d'un conflit incombe au provider, qui PEUT marquer l'entrée `conflict`. Hors `id`. |

Champs inconnus : un lecteur les ignore et les transmet (passthrough) ; un écrivain NE DOIT PAS en créer hors préfixe `x-`. Un lecteur ne suppose pas l'ordre des entrées : tout calcul (§4.6, §4.7) les trie d'abord.

**Rejet structurel.** Un lecteur vérifie la structure avant tout le reste, dans cet ordre :

1. le document est un objet JSON dont `format` vaut `"hyperfocale.snapshot"` — sinon ce n'est pas un snapshot : `snapshot-invalid` ;
2. `version` vaut `1` — sinon `snapshot-version-unsupported` ;
3. `id` et `createdAt` sont des chaînes, `complete` un booléen, `entries` un tableau — sinon `snapshot-invalid`.

Chacun de ces trois diagnostics est alors le seul produit : rien d'autre n'est vérifié. Une **entrée** est ensuite structurellement invalide (`entry-invalid`) si elle n'est pas un objet, si `path` n'est pas une chaîne (le diagnostic porte alors le chemin `""`), si `kind` n'est pas l'une des quatre valeurs de §4.3, si `size` n'est pas un entier ≥ 0, si `state` porte une valeur inconnue, si `hashes` n'est pas un objet, si une valeur `sha256` ou `dropbox` n'est pas faite de 64 chiffres hexadécimaux minuscules, si une valeur `x-*` n'est pas une chaîne, ou si un algorithme n'est ni enregistré ni préfixé `x-`. Une entrée invalide est écartée de tout le reste de la validation. L'identifiant (§4.6) et le diff (§4.7) portent sur des snapshots structurellement valides.

### 4.6 — Identifiant de snapshot

```
id = "sha256:" + hex(SHA-256(utf8(L)))
```

`L` est la concaténation, dans l'ordre canonique des entrées, d'une ligne par entrée :

```
<path>\t<kind>\t<size>\t<alg1>=<valeur1>,<alg2>=<valeur2>\n
```

- `\t` est U+0009, `\n` est U+000A ; `size` s'écrit en décimal, sans signe ni zéro initial ;
- les hashes sont triés par nom d'algorithme (octets UTF-8) et séparés par `,` ; une entrée sans hash donne une liste vide (`…\t<size>\t\n`) ;
- un snapshot sans entrée a pour `L` la chaîne vide : `sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`.

Seuls `path`, `kind`, `size` et `hashes` entrent dans l'identifiant. Conséquence voulue : un même état de source hashé avec les mêmes algorithmes donne le même `id`, quels que soient l'instant, la machine ou l'implémentation. Deux snapshots d'un même état calculés avec des algorithmes différents ont des `id` différents : un changement de provider se voit. Un pipeline DEVRAIT donc choisir un jeu d'algorithmes et s'y tenir d'une ingestion à l'autre — un snapshot Dropbox (`dropbox` seul) et le même état recalculé avec `sha256` ne partagent pas d'`id`.

### 4.7 — ContentChangeSet v1

Un changeset décrit ce qui sépare un snapshot `base` (le dernier publié, ou `null` pour une première publication) d'un snapshot `target`.

```json
{
  "format": "hyperfocale.changeset",
  "version": 1,
  "base": "sha256:… | null",
  "target": "sha256:…",
  "added":    [ <entrée> ],
  "modified": [ { "path": "…", "before": <entrée>, "after": <entrée> } ],
  "deleted":  [ <entrée> ],
  "moved":    [ { "from": "…", "to": "…", "before": <entrée>, "after": <entrée>, "modified": false } ],
  "diagnostics": [ <diagnostic> ]
}
```

Les entrées y figurent telles qu'en snapshot, champs informatifs compris. L'algorithme est déterministe :

0. Si `base` n'est pas `null` et que les deux snapshots **déclarent** le même `id`, le changeset est vide. La cohérence d'un `id` déclaré avec ses entrées relève de la validation (`snapshot-id-mismatch`, §4.10), pas du diff.
1. **Chemins présents des deux côtés.** L'entrée est `modified` si `kind` ou `size` diffère. Sinon on cherche le premier algorithme commun (§4.4) : s'il n'y en a pas, l'entrée est `modified` et reçoit le diagnostic `hash-incomparable` (warning) — prudence : jamais « inchangé » par défaut ; s'il y en a un, l'entrée est `modified` si les deux valeurs diffèrent.
2. Restent `A`, les chemins présents seulement dans `target`, et `D`, les chemins présents seulement dans `base`.
3. **Déplacements par identité.** Une `identity` non vide portée par exactement une entrée de `D` et exactement une entrée de `A` apparie ces deux entrées en `moved`. `modified` vaut `true` si `size` diffère ou si le premier algorithme commun donne deux valeurs différentes ; sans algorithme commun, `modified` vaut `true`. Comme à l'étape 1, `hash-incomparable` exige que `kind` **et** `size` soient égaux : il porte alors sur le chemin `to` ; un déplacement dont la taille ou le `kind` change est `modified: true` sans diagnostic. Hors de ce diagnostic, `kind` n'entre pas dans la comparaison : il dérive du chemin, qui change par définition.
4. **Déplacements par contenu**, parmi les entrées restantes. Une entrée `d` de `D` et une entrée `a` de `A` sont **candidates** l'une de l'autre si elles ont la même `size` et un premier algorithme commun de même valeur. Si `d` n'a que `a` pour candidate et `a` n'a que `d`, l'appariement est unique : `moved`, avec `modified: false`. Toute entrée qui a au moins une candidate sans appariement unique reçoit `move-ambiguous` (info) sur son chemin, et reste en `added` ou `deleted`. *Mise en œuvre (v2.17).* La définition par paires est quadratique (mesuré : 5 000 déplacements 1 s, 20 000 16,7 s, contre 24 à 345 ms indexé) ; un calcul **équivalent** regroupe les entrées de `A` par `(algorithme, valeur, size)`, un index **par algorithme** : pour chaque entrée `d` de `D` et chaque algorithme `x` qu'elle porte, les entrées de `A` trouvées dans l'index de `x` sont candidates de `d` **si et seulement si `x` est le premier algorithme commun à `d` et à elle** (§4.4). Un index sur une seule clé est faux : `{sha256, dropbox}` face à `{dropbox}` se compare sur `dropbox`, mais `{sha256 = X, dropbox = Y}` face à `{sha256 = Z, dropbox = Y}` ne se compare que sur `sha256` — où les valeurs diffèrent — et n'est pas candidate. `fixtures/ingestion/diff/mixed-algorithms.json` couvre ces cas.
5. Le reste de `A` est `added`, le reste de `D` est `deleted`.
6. **Tri** : `added`, `modified` et `deleted` par `path`, `moved` par `to`, dans l'ordre canonique ; `diagnostics` par `path` puis `code`, au plus un par couple `(code, path)`.
7. `diff(S, S)` est vide, sans diagnostic — l'étape 0 le garantit, y compris pour des entrées `placeholder` sans hash.

Une première publication (`base: null`) range toutes les entrées de `target` en `added`. Le changeset ne dit rien de la validité du contenu : c'est le rôle de la validation (§4.10) et de la garde (§4.11).

#### Changer de provider *(introduit v2.19)*

Changer la source d'un site ne demande aucun format nouveau : le premier diff va du dernier snapshot publié, tiré de l'ancienne source, au premier snapshot de la nouvelle. Son résultat découle des étapes ci-dessus et des algorithmes que les deux snapshots partagent (§4.4).

| Nouveau snapshot, face à une base `dropbox` | Premier diff, mêmes octets aux mêmes chemins, entrées matérialisées |
|---|---|
| calcule `dropbox`, avec ou sans `sha256` (dossier synchronisé, §4.8) | **vide** : ni ajout, ni modification, ni suppression, ni diagnostic. L'`id` change si le jeu d'algorithmes change (§4.6), et `identity` présent d'un seul côté n'entre pas dans la comparaison d'un même chemin (étape 1) |
| aucun algorithme commun (`x-etag` seul, WebDAV) | chaque entrée de même `kind` et de même `size` est `modified`, avec `hash-incomparable` |

| Règle | Description |
|---|---|
| Algorithmes | Le nouveau provider DEVRAIT calculer au moins un algorithme que porte le dernier snapshot publié (§4.6). |
| Source intacte | Le changement ne modifie, ne déplace ni ne supprime rien dans l'ancienne source : le corpus est **copié** vers la nouvelle. |
| Un seul geste | La source active d'un site change en une seule opération de configuration. Un site n'a **jamais deux sources actives** : ni fusion, ni alternance, ni repli automatique sur l'ancienne quand la nouvelle échoue (la révision publiée reste servie, invariant 4). |
| Premier diff | La validation (§4.10) et la garde (§4.11) s'appliquent comme à tout diff : une copie partielle y apparaît en suppressions. Un curseur de l'ancien provider (§4.8) et un cache de hash (§4.4) ne se reprennent pas. |

`fixtures/ingestion/diff/provider-change.json` couvre le diff vide, `diff/incomparable.json` l'absence d'algorithme commun.

### 4.8 — ProviderCapabilities v1

Tous les providers ne savent pas tout faire. Un provider déclare ses capacités ; le pipeline s'y adapte.

```json
{ "localRead": true, "localWrite": false, "remoteRead": true, "remoteWrite": false,
  "incrementalChanges": true, "stableIdentity": true, "serverWebhook": true,
  "clientChangeObservation": false, "materializationAware": false,
  "hashAlgorithms": ["dropbox"] }
```

| Capacité | Sens |
|---|---|
| `localRead` / `localWrite` | lecture / écriture sur un filesystem local |
| `remoteRead` / `remoteWrite` | lecture / écriture par une API distante |
| `incrementalChanges` | changements depuis un curseur, sans listing complet |
| `stableIdentity` | `identity` qui survit au renommage (§4.5) |
| `serverWebhook` | notification de changement envoyée à un serveur |
| `clientChangeObservation` | changements observables seulement par une application cliente |
| `materializationAware` | le provider distingue un fichier présent d'un fichier matérialisé (`state: "placeholder"`) |
| `hashAlgorithms` | algorithmes que le provider fournit sans lire les octets (§4.4) |

Une capacité booléenne absente vaut `false` ; `hashAlgorithms` absent vaut `[]`. Le pipeline NE DOIT jamais supposer une capacité absente : sans webhook, il réconcilie périodiquement ; sans changements incrémentaux, il relit le listing complet ; sans identité stable, il n'infère les déplacements que par contenu (§4.7).

#### `incrementalChanges` : snapshot reconstruit depuis un état *(introduit v2.17)*

Sans description, la capacité `incrementalChanges` n'a aucun consommateur dans le contrat : le chemin sûr (relister tout) devient la norme, y compris sur un provider qui sait donner les changements. Cette section définit le chemin économique.

Un outil qui conserve le dernier snapshot **complet** `S` d'une source et le curseur du provider associé PEUT produire le snapshot suivant `S'` en appliquant à `S` les changements du provider depuis ce curseur, au lieu de relister :

```
apply(S, Δ) = ( S.entries − Δ.deleted − Δ.moved[].before − Δ.modified[].before ) + Δ.added + Δ.moved[].after + Δ.modified[].after
```

où `Δ` est le ContentChangeSet (§4.7) que décrivent les changements du provider. Les conditions suivantes sont **toutes** exigées pour que `S'` soit `complete: true` ; sinon il n'y a pas de reconstruction, l'outil relit le listing complet et `complete` est celui de ce listing :

1. `S` est `complete: true` et son curseur est valide : celui du listing qui l'a produit, ou du dernier lot de changements appliqué ;
2. les changements ont été consommés **jusqu'au bout** : aucune page restante (`has_more`), aucune erreur ;
3. chaque entrée ajoutée ou modifiée a un chemin valide et non exclu (§4.1, §4.2) et un hash, fourni par le provider ou calculé (§4.4) ; la suppression d'un dossier vaut pour tout son contenu ;
4. aucun changement ne désigne une entrée absente de `S` quand il suppose qu'elle y est (déplacement ou modification d'un chemin inconnu) ;
5. un curseur expiré ou refusé (`reset` pour Dropbox) n'est **jamais** lu comme « tout est supprimé » : il impose le listing complet (invariant 3).

Un changement du provider qui porte sur un chemin **exclu** (§4.2) n'entre pas dans `Δ` : il est écarté avant tout, comme le fichier le serait d'un listing, et ne compte pas pour la condition 3. Un lot qui ne porte que de tels chemins donne un `Δ` vide : `S'` a les entrées et l'`id` de `S`, seul le curseur avance *(précisé en v2.18)*.

**Équivalence.** `S'` DOIT avoir exactement l'`id` (§4.6) d'un listing complet de la même source au même instant (invariant 6). Un outil qui reconstruit DEVRAIT confronter périodiquement `S'` à un listing complet — quotidien, par exemple — pour détecter une dérive. Sans ce mode, `incrementalChanges` n'est qu'une optimisation du **déclenchement** : savoir qu'il y a quelque chose à relire ; le pipeline n'en dépend pas.

La même propriété se teste sans provider : pour toute fixture `diff/<cas>.json`, `apply(base, expected)` redonne les entrées de `target` (`fixtures/ingestion/README.md`) — au choix d'algorithme près : une entrée jugée inchangée (§4.7, étape 1) garde sa version de `base`, y compris quand un algorithme que la comparaison n'a pas retenu diverge ou n'existe que d'un côté (`hash-preference` et `provider-change` sont concernées).

#### Écriture de retour *(introduit v2.18)*

Déposer une donnée de retour dans la source (§4.2) est la seule écriture que ce contrat demande à un provider.

| Règle | Description |
|---|---|
| Capacité | L'écriture de retour demande `localWrite` (filesystem) ou `remoteWrite` (API), et que l'outil ait obtenu la portée correspondante (§4.0, *Portée minimale*) — pour Dropbox, à titre d'exemple non normatif, `files.content.write`. |
| Son absence ne dégrade que le retour | Sans cette capacité, ou si l'écriture échoue, les réponses restent là où le serveur les garde et l'outil le signale ; **la publication n'en dépend jamais**. Un échec d'écriture de retour n'est pas un diagnostic `error`, ne bloque ni ne retarde une ingestion, et ne fait pas passer la publication à `failed` (§4.9). L'outil réessaie au passage suivant. |
| Pas un changement de la source | Une écriture sous `_responses/` ne constitue pas un changement de la source. Un lot de changements, une notification ou un listing qui ne diffèrent du précédent que par des chemins exclus (§4.2) **ne déclenchent rien** : ni ingestion, ni validation, ni publication, et l'état reste `sourceSynced` (§4.9). L'outil avance son curseur, rien d'autre. Sans cette règle, chaque retour déposé par le runner réveillerait le runner. |
| Idempotence | Déposer deux fois la même réponse ne change rien : un outil DEVRAIT comparer la réponse à celle qu'il a déjà déposée — par un hash, par exemple — et ne rien écrire quand elle n'a pas changé. |

Valeurs de référence, indicatives :

| Provider | Capacités |
|---|---|
| Filesystem | `localRead`, `localWrite`, `hashAlgorithms: ["sha256", "dropbox"]` (calculés en une lecture, avec cache possible, §4.4) |
| Dropbox | `remoteRead`, `remoteWrite`, `incrementalChanges`, `stableIdentity`, `serverWebhook`, `hashAlgorithms: ["dropbox"]` |
| WebDAV | `remoteRead`, `remoteWrite`, `hashAlgorithms: ["x-etag"]` |
| iCloud Drive (depuis un CMS) | `localRead`, `localWrite`, `clientChangeObservation`, `materializationAware`, `stableIdentity`, `hashAlgorithms: ["sha256"]` |
| Dossier synchronisé lu par un runner *(v2.19)* | `localRead`, `localWrite`, `materializationAware`, `hashAlgorithms: ["sha256", "dropbox"]` (calculés sur les octets, comme pour un filesystem) ; ni `stableIdentity` ni `clientChangeObservation` |

Google Drive relève du même contrat — identifiants stables, jeton de changements — et reste un provider cible au même titre que les autres.

#### Dossier synchronisé lu sur un filesystem *(introduit v2.19)*

Un client de synchronisation (iCloud Drive, application de bureau kDrive ou Dropbox, etc.) tient un dossier à jour sur une machine, et un runner le lit comme un dossier local. C'est un provider filesystem : les règles de §4.0 à §4.4 s'y appliquent. Il alimente un snapshot, hors de toute requête ; la production ne lit jamais ce dossier ni le service derrière lui (invariant 2).

| Règle | Description |
|---|---|
| Matérialisation | Un fichier présent mais non téléchargé est soit **matérialisé avant d'être haché**, soit listé `state: "placeholder"`, sans hash. Il NE DOIT PAS être omis, ni haché comme un fichier vide. L'outil borne le délai : une matérialisation qui échoue ou le dépasse donne `placeholder`, donc `entry-not-materialized` (bloquant), **jamais une suppression**. |
| Taille d'un `placeholder` | `size` est la taille du fichier quand le provider la connaît, `0` sinon ; jamais celle d'un marqueur qui le remplace. |
| Marqueur iCloud | Avant macOS Sonoma, un fichier non téléchargé `photo.jpg` apparaît sous le nom `.photo.jpg.icloud`. Tout provider filesystem lit un fichier nommé `.<nom>.icloud` (`<nom>` non vide) comme le fichier `<nom>` du même dossier, **avant** d'appliquer les exclusions (§4.2) : sans cela, le segment à point ferait disparaître le fichier, et le diff le lirait comme supprimé. Le chemin obtenu suit les règles ordinaires — matérialisation ci-dessus, exclusion comprise (`..DS_Store.icloud` désigne `.DS_Store`, exclu). Si `<nom>` est aussi présent, lui seul fait l'entrée. |
| Illisible ou absent | Un dossier illisible ou dont le système refuse l'accès rend le snapshot `complete: false` (§4.0). Un dossier **racine absent** n'est pas un corpus vide : c'est une erreur, et aucune ingestion n'a lieu. |
| Quiétude | Sans curseur, l'outil ne fige un snapshot qu'après **deux relevés successifs identiques** (chemin, taille, date de modification), séparés d'un délai qu'il choisit. Tant qu'ils diffèrent, il recommence ; au-delà de sa borne, la tentative échoue et rien n'est publié. La vérification des octets lus (§4.4) reste due. La quiétude ne prouve pas que la synchronisation est terminée : la validation et la garde restent les filets. |
| Identité | Le provider NE DOIT PAS renseigner `identity` à partir d'un numéro d'inode ou d'un identifiant qui ne survit pas à une nouvelle synchronisation. |
| Conflits | Un provider qui ne peut pas voir les versions concurrentes (celles d'iCloud ne sont visibles que par les API d'Apple) le **dit dans sa documentation** ; il n'invente pas l'état `conflict`. Une copie que le client de synchronisation pose à côté de l'original est un fichier comme un autre, sauf signal que le provider sait reconnaître. |

`fixtures/ingestion/providers/icloud.json` couvre le marqueur iCloud. La quiétude, la matérialisation réussie et l'accès refusé dépendent de la plateforme : sans fixture.

### 4.9 — PublicationState

Vocabulaire commun de l'état d'une publication. Un CMS et un site PEUVENT afficher des libellés différents ; la sémantique DOIT rester celle-ci.

| État | Sens |
|---|---|
| `sourceSynced` | la source correspond au dernier snapshot publié |
| `sourceDirty` | la source a divergé du dernier snapshot publié |
| `snapshotPending` | un snapshot de la source est en construction (listing, lecture, hashes) |
| `validating` | le snapshot est construit ; diff, validation et garde en cours |
| `publishing` | le snapshot est validé ; transfert des objets et bascule en cours |
| `published` | le snapshot est la révision servie |
| `failed` | la dernière tentative a échoué ; la révision publiée précédente reste servie |
| `conflict` | le provider signale un conflit de version (fichier dupliqué en « copie en conflit », entrée `state: "conflict"`) ; la publication est bloquée |

```json
{ "format": "hyperfocale.publication", "version": 1, "state": "published",
  "sourceProvider": "dropbox", "sourceRevision": "<opaque>",
  "snapshot": "sha256:…", "publishedRevision": "<défini par le consommateur, ex. commit git>",
  "updatedAt": "2026-09-29T10:05:00.000Z", "error": { "code": "…", "message": "…" } }
```

`format`, `version` (`1`), `state` et `updatedAt` (ISO 8601 UTC) sont requis. `sourceProvider` et `sourceRevision` décrivent la source ; `snapshot` est l'`id` du snapshot concerné ; `publishedRevision` est défini par le consommateur (commit Git, identifiant de déploiement). `error` accompagne `failed` et `conflict` ; son `code` reprend un code de diagnostic (§4.10, §4.11) quand il y en a un.

Transitions — la liste est **exhaustive** : toute autre transition est interdite.

| Depuis | Vers | Quand |
|---|---|---|
| — | `sourceDirty` | état initial, avant toute publication |
| — | `sourceSynced` | amorçage depuis un snapshot déjà publié (pipeline mis en service sur une production existante) |
| `sourceDirty` | `snapshotPending` | une ingestion démarre |
| `snapshotPending` | `validating` | le snapshot est construit |
| `validating` | `publishing` | validation et garde sans erreur |
| `publishing` | `published` | la bascule a réussi |
| `published` | `sourceSynced` | la source n'a pas bougé depuis la publication |
| `sourceSynced`, `published`, `failed`, `conflict` | `sourceDirty` | la source diverge du dernier snapshot publié |
| `failed` | `snapshotPending` | nouvel essai, source inchangée (erreur transitoire du provider, par exemple) |
| tout état | `failed` | la tentative échoue — `validating` → `failed` compris ; la révision publiée précédente n'est jamais altérée |
| tout état | `conflict` | le provider signale un conflit ; aucune publication n'a lieu tant qu'il persiste |

### 4.10 — Diagnostics

```json
{ "code": "slug-invalid", "severity": "error", "path": "archives/Foo_Bar", "message": "…", "rule": "§1.2" }
```

`severity` vaut `error`, `warning` ou `info`. `message` est libre ; `rule`, facultatif, renvoie à la règle de la spec. Deux implémentations sont conformes si elles produisent les mêmes triplets **`code` + `severity` + `path`** — jamais le message. Une liste de diagnostics est triée par `path` (ordre canonique) puis par `code`, et ne contient jamais deux fois le même couple `(code, path)`. Un diagnostic qui porte sur le snapshot entier a pour `path` la chaîne vide. Un consommateur qui ajoute ses propres contrôles les code avec le préfixe `x-`. Un code PEUT définir des champs supplémentaires, normatifs pour lui seul : ils se comparent alors avec le triplet (`count` et `bytes` de `guard-originals-excluded`, §4.11).

| Code | Sévérité | Règle | `path` |
|---|---|---|---|
| `snapshot-invalid` | error | `format` ≠ `"hyperfocale.snapshot"`, ou champ requis absent ou mal typé (§4.5) | `""` |
| `snapshot-version-unsupported` | error | `version` ≠ 1 | `""` |
| `snapshot-id-mismatch` | error | `id` déclaré ≠ `id` recalculé (§4.6) à partir des entrées telles que déclarées | `""` |
| `snapshot-incomplete` | error | `complete: false` — interdit toute publication, donc toute suppression | `""` |
| `snapshot-empty` | error | aucune entrée `content` | `""` |
| `entry-invalid` | error | entrée structurellement invalide (§4.5) | l'entrée, ou `""` si `path` n'est pas une chaîne |
| `entry-path-invalid` | error | chemin non conforme à §4.1, non NFC, ou exclu (§4.2) | l'entrée |
| `entry-kind-mismatch` | error | `kind` déclaré ≠ classification du chemin (§4.3) | l'entrée |
| `entry-path-collision` | error | collision (§4.1) | le second chemin dans l'ordre canonique, et chacun des suivants |
| `entry-hash-missing` | error | entrée matérialisée sans hash (`hashes` absent ou vide) | l'entrée |
| `entry-not-materialized` | error | `state: "placeholder"` — publication impossible | l'entrée |
| `entry-hash-mismatch` | error | octets lus ≠ hash de l'entrée (§4.4) — fichier modifié entre le listing et la lecture | l'entrée |
| `entry-conflict` | error | `state: "conflict"` — le provider signale un conflit de version, publication impossible | l'entrée |
| `slug-invalid` | error | dossier porteur d'un fichier index dont le nom ne suit pas `^[a-z0-9]+(-[a-z0-9]+)*$` (§1.2) | le dossier |
| `media-nested` | error | dossier sous `media/` (§1.2) : entrée dont un segment ancêtre autre que le parent immédiat est `media` | le dossier imbriqué |
| `media-orphan` | warning | dossier `media` dont le dossier parent ne porte aucun fichier index | le dossier `media` |
| `index-default-missing` | warning | `index.<lang>.md` présent sans `index.md` | le dossier |
| `nesting-too-deep` | error | série sous une sous-série (§1.8) ; les sections `type: section` ne comptent pas | la série la plus profonde |
| `section-has-media` | warning | `type: section` et `media/` (§1.10) | le dossier |
| `frontmatter-missing` | error | fichier index sans bloc `---` initial refermé | le fichier |
| `frontmatter-invalid` | error | YAML illisible ou qui n'est pas un mapping | le fichier |
| `title-missing` | error | pas de `title` chaîne non vide | le fichier |
| `date-missing` | error | série sans `date` (sauf `type: section`, ou racine `dateRequired: false`) | le fichier |
| `date-invalid` | error | `date` qui n'est pas une date ISO 8601 valide | le fichier |
| `type-invalid` | error | `type` ∉ {`series`, `section`} | le fichier |
| `cover-not-found` | warning | `cover` relatif introuvable, dans le snapshot comme dans `images.json` | le fichier |
| `cover-not-image` | error | `cover` relatif qui désigne un fichier non image (§1.9) | le fichier |
| `images-conflict` | error | `images:` et `images.json` dans la même série (§1.5.1) | le fichier |
| `images-json-invalid` | warning | JSON illisible, racine qui n'est pas un objet, clé `images` absente ou non tableau (§1.5.1) | le `images.json` |
| `attachment-not-found` | warning | entrée `attachments[]` dont le `file` est absent de `media/` ou désigne un original (§1.9) | le fichier |
| `embed-url-missing` | error | entrée `embeds[]` sans `url` (§1.11) | le fichier |
| `gps-precision-excessive` | warning | `iptc.gps.lat` ou `iptc.gps.lng` numérique à plus de 2 décimales (§1.12) | le fichier |
| `reference-unsafe` | error | référence relative non sûre : `\`, caractère de contrôle, `%2e` `%2f` `%5c`, ou résolution hors de la racine du corpus (§1.12) | le fichier où la valeur est écrite |
| `entry-symlink` | warning | lien symbolique rencontré à l'énumération par un provider filesystem : ignoré, jamais suivi (§4.0). Produit par le provider, non par la validation d'un snapshot | le chemin du lien |
| `attachment-active-content` | warning | entrée `media` dont l'extension désigne un contenu actif : `.html`, `.htm`, `.xhtml`, `.svg`, `.svgz`, `.xml`, `.xsl`, `.xslt`, `.js`, `.mjs` (§1.12) | l'entrée |
| `private-type-invalid` | error | `private` présent (non `null`) et non booléen : `"true"`, `yes`, `1`… (§1.12) | le fichier |
| `private-key-suspect` | warning | clé qui ne diffère de `private` que par la casse, des espaces, `_` ou `-` (§1.12) | le fichier |
| `index-mdx-forbidden` | error | fichier `index.mdx` ou `index.<lang>.mdx` : MDX est du code exécutable (§1.12) | le fichier |
| `url-scheme-forbidden` | error | valeur d'un champ d'URL du core hors des formes admises : schéma autre que `http:`/`https:`, `//hôte`, caractère de contrôle (§1.12) | le fichier où la valeur est écrite |
| `hash-incomparable` | warning | diff : `kind` et `size` égaux, aucun algorithme commun (§4.7) | l'entrée (le `to` d'un déplacement) |
| `move-ambiguous` | info | diff : appariement non unique (§4.7) | l'entrée |
| `roots-invalid` | error | `hyperfocale.json` présent et invalide (§1.13) | `hyperfocale.json` |
| `entry-outside-roots` | warning | racines déclarées, fichier index hors de toutes : son dossier n'est pas publié (§1.13) | le fichier index |
| `segment-invalid` | warning | segment de rangement, sous une racine `series` déclarée, hors `[a-z0-9-]` (§1.2) | le dossier |
| `index-name-invalid` | warning | `Index.md`, `index.markdown`, `Media/`… : un nom qui ne diffère d'un fichier index ou de `media` que par la casse ou l'extension | l'entrée, ou le dossier |
| `conflicted-copy` | warning | `index 2.md`, `index.en 2.md`, dossier `<slug> 2/` : copie de conflit d'un dossier synchronisé | l'entrée, ou le dossier |

La sévérité est celle d'un **outil d'ingestion**, qui décide d'une publication automatique : elle peut être plus stricte que la règle de rendu d'un adaptateur. Un adaptateur continue d'ignorer une entrée `embeds` sans `url` (§1.11) ; l'ingestion, elle, refuse de publier sans intervention.

#### Mémoïsation *(introduit v2.17)*

Valider relit tous les fichiers index et tous les `images.json` des racines à chaque exécution, puis la garde relit ceux de `base` (§4.11) : sur un provider distant, plus d'un millier de téléchargements pour un corpus de 550 séries, alors que rien n'a changé. La lecture d'un fichier est pourtant une fonction pure de ses octets.

- Un outil PEUT mémoriser, par **hash de contenu** (`sha256` ou `dropbox` ; jamais un `x-*`, opaque), le **résultat de la lecture** d'un fichier index ou d'un `images.json` — frontmatter extrait, type, valeur de `private`, références —, et ne relire ni retélécharger un fichier dont le hash n'a pas changé. La clé est `(algorithme, valeur du hash)`.
- Les règles qui dépendent **du snapshot** — l'existence des cibles de `cover`, de `attachments[]` et du manifeste (règles 10 à 12), la structure (règle 14) — se réévaluent à chaque exécution sur les références mémorisées : elles ne lisent aucun octet. Les règles qui ne dépendent que des octets et de la racine (règles 5 à 8, 15, 17, 18) se mémorisent par `(hash, racine)`, la racine donnant `dateRequired`.
- La garde PEUT mémoriser l'état de confidentialité (§4.11) d'un fichier index de `base` par hash.
- La mémoïsation ne remplace pas la vérification des octets lus pour être **publiés** (§4.4), et elle ne produit aucun diagnostic de moins ni de plus : le résultat est identique à celui d'une lecture complète. `entry-hash-mismatch` ne se détecte qu'à une lecture.

#### Fichiers index et racines

**Fichiers index** : entrées de `kind` `content` dont le nom de base est `index.md` ou `index.<lang>.md` (Annexe F, stratégie 2), avec `<lang>` = `[a-z]{2}(-[A-Z]{2})?`. `index.english.md` ou `index.EN.md` n'en sont pas : ils sont copiés, jamais validés. Chaque fichier index est validé indépendamment. Un **dossier porteur** est un dossier qui contient directement au moins un fichier index. *(v2.17)* `index.mdx` et `index.<lang>.mdx` ne sont **pas** des fichiers index : ils ne sont jamais lus, ne rendent pas leur dossier porteur, et produisent `index-mdx-forbidden` (§1.12) dans toute racine de validation — et, avec des racines déclarées, partout dans `publishable(target)` *(v2.20, Contrôles de sécurité ci-dessous)* —, quel que soit leur état (`placeholder` et `conflict` compris : le diagnostic ne dépend que du chemin).

**Racines de validation** : la validation du contenu porte sur des racines configurées, `roots: [{ "path": "archives", "dateRequired": true }, …]` (`dateRequired` vaut `true` par défaut). Défaut : une racine unique `""` (tout le corpus), `dateRequired: true`. Un fichier appartient à la racine la plus longue qui le contient ; hors racines, les fichiers sont copiés, pas validés. Les diagnostics `snapshot-*` et `entry-*` portent sur le snapshot entier, indépendamment des racines.

**Racines déclarées** *(v2.20)* — quand le corpus porte un `hyperfocale.json` (§1.13) :

- un consommateur qui ne configure pas de racines de validation prend les racines `series` du fichier, `dateRequired: true`, à la place de la racine `""` ; dans une racine `pages` ou `other` imbriquée dans l'une d'elles, et hors racines, aucune règle de format ne s'applique — les contrôles de sécurité ci-dessous, si ;
- des racines de validation configurées par le consommateur continuent de dire quel format est jugé, et avec quel `dateRequired` ; elles ne bornent pas les contrôles de sécurité ;
- `entry-outside-roots` et `segment-invalid` suivent toujours le fichier.

**Contrôles de sécurité** *(v2.20, racines déclarées seulement)* — les règles qui appliquent §1.12 portent sur **toute entrée de `publishable(target)`** (§4.11), quels que soient sa racine, le genre de celle-ci et les racines de validation du consommateur, hors de toute racine comprise. « Publié sans être jugé » ne vise que le format : sans cela, un `index.mdx`, une URL `javascript:` ou un `private: "true"` posés dans une racine `pages` ou `other` partiraient en production.

Dans une racine `pages` (§1.13), ces contrôles portent sur **tout fichier `.md`**, qu'il soit un fichier index ou non — `pages/bio.md`, et un `.md` rangé sous un `media/` : une page n'a pas de nom imposé (§1.14), et le site la compile. Un `.md` qui n'est pas un fichier index est lu pour ces seuls contrôles : aucune règle de format ne s'y applique, même quand la racine `pages` est une racine de validation du consommateur, et il ne rend pas son dossier porteur. Hors des racines `pages`, seuls les fichiers index sont lus : un `media/index.md` est un média (§4.3), pas un fichier index.

| Code | Porte sur, dans `publishable(target)` |
|---|---|
| `index-mdx-forbidden` | tout `index.mdx` et `index.<lang>.mdx` |
| `attachment-active-content` (règle 16) | toute entrée `media` |
| `url-scheme-forbidden`, `reference-unsafe` (règles 15 et 17) | tout fichier index, tout `.md` d'une racine `pages` et tout `images.json` |
| `private-type-invalid`, `private-key-suspect` (règle 7) | tout fichier index et tout `.md` d'une racine `pages` |
| `gps-precision-excessive` (règle 18) | tout fichier index et tout `.md` d'une racine `pages` |
| `frontmatter-invalid` (règles 4 et 6) | tout fichier index et tout `.md` d'une racine `pages` dont le bloc ne se lit pas — UTF-8 invalide, YAML illisible, bornes de §1.12 dépassées : ce qui ne se lit pas ne se contrôle pas |
| `images-json-invalid` (règle 11) | tout `images.json` |

Hors des racines jugées sur le format, ces codes sont les seuls que le contenu d'un fichier produit : ni `title-missing`, ni `date-missing`, ni `cover-not-found`, ni `frontmatter-missing` — un fichier sans bloc ne déclare rien. Un `.md` qui n'est pas un fichier index ne produit jamais d'autre diagnostic de contenu. Ce que `publishable` écarte n'est pas publié : un dossier signalé par `entry-outside-roots` n'en reçoit aucun.

#### Règles d'évaluation

1. **Structure et version.** Dans l'ordre de §4.5 : `format`, puis `version`, puis les champs requis. `snapshot-invalid` ou `snapshot-version-unsupported` est alors le seul diagnostic produit ; rien d'autre n'est vérifié.
2. **Identifiant.** Si toutes les entrées sont structurellement valides, l'`id` est recalculé (§4.6) à partir des entrées telles que déclarées — `kind` déclaré compris, entrées au chemin invalide comprises. S'il diffère de l'`id` déclaré : `snapshot-id-mismatch`. La validation continue. Si une entrée est `entry-invalid`, l'`id` n'est pas recalculable et la règle est sans objet.
3. **Entrées.** Les entrées structurellement invalides (`entry-invalid`), puis les entrées au chemin invalide (`entry-path-invalid`), sont écartées de tout le reste. Pour les entrées retenues, un `kind` déclaré différent de la classification du chemin produit `entry-kind-mismatch` ; l'entrée reste dans la validation avec la classification recalculée. Les collisions se cherchent parmi les entrées retenues, `snapshot-empty` aussi. Une entrée `placeholder` produit `entry-not-materialized`, une entrée `conflict` produit `entry-conflict` ; ni l'une ni l'autre n'est jamais lue : un tel fichier index ne produit aucun diagnostic de contenu.
4. **Lecture.** Seuls sont lus `hyperfocale.json` (règle 19), les fichiers index et les `images.json` des racines — et, avec des racines déclarées, ceux de `publishable(target)` ainsi que les `.md` de ses racines `pages` (*Contrôles de sécurité*, ci-dessus) —, à l'état `materialized`. Les octets lus sont vérifiés contre le hash de l'entrée (§4.4) ; un écart produit `entry-hash-mismatch`, et le fichier est traité comme non lu : aucun diagnostic de contenu, et un manifeste non lu ne sert pas à la recherche de couverture. **Avant toute lecture**, un fichier index, un `.md` de page ou un `images.json` dont la `size` déclarée dépasse 1 048 576 octets n'est pas lu : il est illisible (§1.12, *Bornes de lecture*). Le texte est de l'UTF-8 ; un BOM initial est ignoré ; des octets qui ne forment pas de l'UTF-8 valide rendent le fichier illisible (`frontmatter-invalid`, `images-json-invalid`).
5. **Bloc de frontmatter.** La première ligne vaut exactement `---` ; le bloc se ferme à la ligne suivante qui vaut exactement `---` (fins de ligne `\n` ou `\r\n`). Sans ligne d'ouverture ou sans ligne de fermeture : `frontmatter-missing`.
6. **YAML.** Le bloc s'interprète selon le **schéma YAML 1.2 *core*** : une date non guillemetée y reste une chaîne, validée par la règle 8. Une clé dupliquée rend le YAML illisible, de même qu'un dépassement des bornes de §1.12 (profondeur de 32 collections, 100 000 nœuds après expansion des alias, alias circulaire) : le YAML est mesuré avant d'être converti en structure. Pour `images.json`, la profondeur du JSON est bornée à 32 de la même façon (`images-json-invalid`). Un bloc vide, ou dont la racine n'est pas un mapping : `frontmatter-invalid`. Après `frontmatter-missing` ou `frontmatter-invalid`, aucun diagnostic de champ n'est produit pour ce fichier.
7. **Champs.** Une clé de valeur `null` vaut absente (`type`, `date`, `cover`, `images`, `private`). `title` doit être une chaîne d'au moins un caractère. `type`, s'il est présent, vaut `series` ou `section` ; toute autre valeur produit `type-invalid`, et le fichier est traité en série. `private`, s'il est présent, vaut un booléen YAML (`true`, `True`, `TRUE`, `false`, `False`, `FALSE`) ; toute autre valeur — chaîne, entier, liste — produit `private-type-invalid`, **y compris dans une page de section** et dans un `index.<lang>.md`. Une clé distincte de `private` dont la forme normalisée (casse ignorée, espaces, `_` et `-` retirés) est `private` produit `private-key-suspect`.
8. **Date.** Une date valide est une chaîne `AAAA-MM-JJ`, éventuellement suivie de `THH:MM`, de `:SS`, d'une fraction `.S…` et d'un fuseau `Z` ou `±HH:MM`, qui forme une date calendaire réelle (heures 00–23, minutes et secondes 00–59). `2024-02-30` produit `date-invalid`. Pour une section, `date` n'est pas vérifiée (§1.10). Le jour calendaire d'une date valide est celui qui est écrit (§1.3) : l'heure et le fuseau ne le changent pas.
9. **Références relatives.** Une référence est relative si elle n'est pas vide, ne commence pas par `/` et ne porte pas de schéma (`https:`, `data:`…). Elle se résout depuis le dossier du fichier qui la porte : la référence est d'abord normalisée **NFC** (§4.1) — un `cover` saisi en NFD retrouve son fichier, dont le chemin est NFC —, puis les segments vides et `.` sont ignorés, `..` remonte d'un niveau ; une résolution qui sort de la racine du corpus n'aboutit pas, et la référence est non sûre (règle 17). Le chemin résolu se compare aux chemins du snapshot **octet à octet, casse comprise** : `./media/DSCF0001.JPG` ne désigne pas `media/dscf0001.jpg`, même si la source (Dropbox, APFS) est insensible à la casse et le fichier trouvé en local.
10. **Couverture.** Seul un `cover` relatif est vérifié. `cover-not-image` dépend de la seule extension, que le fichier existe ou non. `cover-not-found` est produit si le chemin résolu n'est pas une entrée du snapshot **et** qu'aucune entrée du manifeste `images.json` de la série (chaîne, ou `url` d'un objet) ne lui correspond : une entrée relative correspond si elle se résout au même chemin ; une entrée absolue, si elle se termine par `/` suivi du chemin résolu (`/content/<chemin résolu>`, `https://cdn.example.com/<chemin résolu>`).
11. **Manifeste.** `images-conflict` : le frontmatter porte `images` et le dossier contient un `images.json`. `images-json-invalid` s'évalue pour tout `images.json` des racines.
12. **Documents joints et embeds.** Chaque entrée de `attachments` dont `file` manque, n'est pas relatif, ou ne se résout pas vers une entrée existante située directement dans `<dossier>/media/`, ou se résout vers un original (extension de la liste fermée de §1.9), produit `attachment-not-found`. Chaque entrée de `embeds` qui n'est pas un objet portant une `url` chaîne non vide produit `embed-url-missing`.
13. **Type d'un dossier porteur.** Il se lit dans `index.md`, sinon dans le premier `index.<lang>.md` de l'ordre canonique. Un fichier illisible, aux octets divergents (§4.4), `placeholder` ou `conflict` vaut `series` : la nature de section ne se devine jamais (§1.10).
14. **Structure.** `slug-invalid` porte sur le dernier segment de chaque dossier porteur, sauf le dossier qui est lui-même la racine de validation : il n'a pas de slug, et un `index.md` à la racine du corpus est licite. `nesting-too-deep` : une série qui compte au moins deux dossiers porteurs de type série parmi ses ancêtres situés dans sa racine (le dossier racine compris) — un diagnostic par série fautive. `media-nested` : pour chaque entrée d'une racine, le dossier situé juste sous le segment `media` ancêtre le moins profond, parent immédiat exclu. `media-orphan` : tout dossier nommé `media` dont le parent ne porte aucun fichier index. Pour ces deux règles, seuls comptent les segments situés sous la racine.
15. **Schémas d'URL.** `url-scheme-forbidden` : une valeur chaîne de `cover`, de `images[].url`, `files[].url`, `embeds[].url` ou `embeds[].poster` du frontmatter, ou d'une entrée de `images.json` (chaîne, ou `url` d'un objet de `images` ou de `files`), qui n'a pas une forme admise de §1.12. Une valeur absente, `null`, vide ou qui n'est pas une chaîne n'est pas concernée (une `url` d'embed absente relève d'`embed-url-missing`). Le contrôle porte sur la valeur telle qu'écrite et vaut aussi pour un `cover` que la règle 10 ne vérifie pas (non relatif) ; une valeur refusée ne subit aucun autre contrôle (pas de `cover-not-image` ni de `cover-not-found`). Un fichier à l'état `placeholder`, `conflict` ou aux octets divergents n'est pas lu (règles 3 et 4) : aucun diagnostic de champ.
16. **Contenu actif.** `attachment-active-content` : toute entrée de `kind` `media` d'une racine — avec des racines déclarées, de `publishable(target)` — dont l'extension (§4.1) est dans la liste fermée de §1.12 (*Documents joints*). Le diagnostic ne dépend que du chemin : il vaut quel que soit l'état de l'entrée, et le fichier n'est pas lu. Un original (§1.9) n'est jamais concerné, les extensions étant disjointes.
17. **Références sûres.** `reference-unsafe` : une référence **relative** (règle 9) non sûre au sens de §1.12 — elle contient `\`, un caractère de contrôle ou `%2e`, `%2f`, `%5c` (casse ignorée), ou sa résolution sort de la racine du corpus (et non de la racine de validation). Sont contrôlées les valeurs de `cover`, `attachments[].file`, `embeds[].poster`, `images[].url` et `files[].url` du frontmatter, et les entrées relatives de `images.json`. Le diagnostic porte sur le fichier où la valeur est écrite ; une référence non sûre ne subit aucun autre contrôle (ni `cover-not-found`, ni `cover-not-image`, ni `attachment-not-found`). Une valeur qui porte un schéma, ou qui commence par `/`, n'est pas relative : elle relève de la règle 15.
18. **Coordonnées précises.** `gps-precision-excessive` : `iptc.gps` est un mapping dont `lat` ou `lng` est un nombre qui n'égale pas son arrondi à deux décimales — `|v − round(v × 100) / 100| > 10⁻⁹`. Une valeur non numérique est ignorée (`iptc` est du passthrough pour la couche 4) ; les bornes ±90 et ±180 ne sont pas vérifiées ici (Annexe A).
19. **Fichier des racines** *(v2.20)*. L'entrée `hyperfocale.json` se lit avant toute règle de contenu, dans les conditions de la règle 4. Invalide (§1.13) : `roots-invalid`. `placeholder`, `conflict` ou octets divergents : seul le diagnostic `entry-*` est produit. Dans ces deux cas les racines sont inconnues : ni `entry-outside-roots` ni `segment-invalid`, et un consommateur qui n'a pas configuré de racines de validation n'évalue **aucune** règle de contenu — il ne retombe pas sur la racine `""`. Les diagnostics `snapshot-*` et `entry-*` restent.
20. **Hors racines** *(v2.20, racines déclarées seulement)*. `entry-outside-roots` : un diagnostic par fichier index situé hors de toute racine, quel que soit son état.
21. **Segments** *(v2.20, racines déclarées seulement)*. `segment-invalid` : tout dossier situé strictement sous une racine `series`, qui n'est pas un dossier porteur mais en contient un à quelque profondeur dans cette racine, et dont le nom ne suit pas `^[a-z0-9-]+$`. Le dossier porteur lui-même relève de `slug-invalid`.
22. **Noms trompeurs** *(v2.20)*. Dans les racines de validation et les racines `pages`, sur les seuls chemins (quel que soit l'état) et sur les seuls segments situés sous la racine :
    - `conflicted-copy` : une entrée située hors d'un dossier `media`, nommée `index N.md` ou `index.<lang> N.md`, casse ignorée ; et tout dossier nommé `<slug> N` (`<slug>` selon §1.2). `N` est un entier de 2 à 99 sans zéro initial — `bretagne 2024/` n'est pas une copie ;
    - `index-name-invalid` : une entrée située hors d'un dossier `media`, dont le nom, casse ignorée, est `index.md`, `index.markdown`, `index.<lang>.md` ou `index.<lang>.markdown` sans être un fichier index (`Index.md`, `index.EN.md`, `index.markdown`) ; et tout dossier sans fichier index dont le nom est `media`, casse ignorée, sans l'être exactement (`Media/`).
    Ces diagnostics s'ajoutent aux autres : un dossier porteur `voyage 2/` reçoit aussi `slug-invalid`, qui bloque.

### 4.11 — Garde de publication

La garde est un mécanisme générique ; ses seuils appartiennent au consommateur.

```
guardChangeSet(changeSet, base, target, { read, policy, roots }) → diagnostics
```

`target` est le snapshot de la source ; `changeSet` est le diff de `base` (ou `null`) vers `publishable(target)` (§4.7), sa projection publiable — égale à `target` quand il ne porte aucun original (voir *Originaux et projection publiable*). `read(côté, chemin)` rend les octets du fichier `chemin` dans `base` (`côté = "base"`) ou dans `target` (`côté = "target"`) : la garde lit les fichiers index pour connaître la confidentialité des séries, et vérifie les octets lus contre le hash de l'entrée (§4.4). Elle n'émet pas `entry-hash-mismatch` — ce diagnostic appartient à la validation (§4.10) — mais traite un écart comme un fichier illisible (voir *Série privée*). `roots`, facultatif, porte les racines déclarées (§1.13) *(v2.20)* : celles du `hyperfocale.json` de `target` ou, sans ce fichier, les racines par défaut du consommateur — les mêmes que celles avec lesquelles la publication calcule `publishable(target)`. `policy` porte les seuils, tous facultatifs : `maxDeletedSeries` (entier), `maxDeletedMediaRatio` (nombre entre 0 et 1), `maxMovedSeries` (entier), `maxFileBytes` (objet `{ "<kind>": entier }`). Un seuil **absent** prend sa valeur par défaut (tableau ci-dessous) ; le consommateur le désactive explicitement en le déclarant `null`. Les diagnostics suivent les conventions de §4.10.

| Seuil | Valeur par défaut *(v2.17)* |
|---|---|
| `maxDeletedSeries` | 10 |
| `maxDeletedMediaRatio` | 0,25 |
| `maxMovedSeries` | 10 |
| `maxFileBytes` | `content` : 1 048 576 ; `derived` : 1 048 576 ; `media` et `other` : aucun plafond. Chaque `kind` se désactive à part (`"content": null`), ou tous à la fois (`"maxFileBytes": null`) |

Les défauts bornent le cas où personne n'a rien configuré : un runner non surveillé ne publie pas sans limite. `content` et `derived` reprennent la borne de lecture (§1.12) ; les médias n'ont pas de plafond par défaut, leur poids dépendant de l'usage.

| Code | Sévérité | Déclenchement | `path` |
|---|---|---|---|
| `guard-snapshot-incomplete` | error | `target` n'est pas `complete: true` | `""` |
| `guard-snapshot-empty` | error | `publishable(target)` n'a aucune entrée `content` ; ou `target` a des dossiers porteurs et les racines déclarées les écartent tous, même si des pages survivent *(v2.20)* | `""` |
| `guard-mass-deletion` | error | séries supprimées > `maxDeletedSeries`, ou médias supprimés > `maxDeletedMediaRatio` × médias de `base` | `""` |
| `guard-mass-move` | warning | séries déplacées > `maxMovedSeries` | `""` |
| `guard-private-exposed` | error | une série privée dans `base`, présente dans `target`, n'y est plus privée | le dossier de la série dans `target` |
| `guard-oversize` | error | entrée de `publishable(target)` dont la taille dépasse `maxFileBytes[kind]` | l'entrée |
| `guard-originals-excluded` | info | `target` porte au moins une entrée originale, retirée du snapshot publié. Le diagnostic porte `count`, le nombre d'entrées originales, et `bytes`, la somme de leurs `size` (entiers) | `""` |

- **Série** : dossier porteur d'un fichier index (§4.10). Les pages d'index de section (`type: section`, §1.10) en sont, **par prudence** *(précisé en v2.15)* : une section supprimée ou déplacée compte comme une série supprimée ou déplacée, ce qui rend les seuils `maxDeletedSeries` et `maxMovedSeries` plus stricts, jamais plus lâches. La garde ne lit ni le `type` d'un dossier ni le genre de sa racine pour compter. **Série supprimée** *(v2.20)* : dossier porteur dans `base`, qui ne l'est plus dans `publishable(target)` — un dossier que les racines écartent (§1.13) reste dans la source mais sort de la production, il se compte donc —, et dont aucun fichier index n'est la source (`from`) d'un `moved`. **Série déplacée** : dossier distinct parmi les `from` des `moved` qui désignent un fichier index. **Médias supprimés** : entrées `media` de `deleted`, rapportées au nombre d'entrées `media` de `base`. Une série déplacée n'est jamais comptée comme supprimée.
- **Série privée** : au moins un de ses fichiers index, à l'état `materialized`, déclare `private: true` — un **booléen** YAML (schéma core : `true`, `True`, `TRUE`). La chaîne `"true"` ne rend pas une série privée : la validation la refuse (`private-type-invalid`, §4.10), et la garde ne la lit pas comme un marqueur — une série privée dans `base` dont le `private` devient `"true"` ou `yes` dans `target` y est **exposée** (`guard-private-exposed`). Le frontmatter se lit selon les règles 4 à 7 de §4.10. Un fichier index est **illisible** s'il n'est pas à l'état `materialized` (`placeholder`, `conflict`), si ses octets divergent de son hash, ou si son frontmatter ne se lit pas (UTF-8 invalide, bloc absent, YAML illisible ou qui n'est pas un mapping). La garde est **fail-closed côté `base`** : un fichier index illisible y rend la série privée par prudence. Côté `target`, un fichier illisible ne déclare rien : une série privée dans `base` dont l'homologue est illisible est donc exposée. La garde lit tous les fichiers index de chaque série de `base`, puis ceux de la série homologue dans `target` quand la série de `base` est privée.
- **Exposition** : une série privée dans `base` est présente dans `target` au même chemin si le dossier y porte encore un fichier index, sinon à la destination (dossier du `to`) du premier de ses fichiers index déplacés, dans l'ordre canonique. Si elle n'y est plus privée, `guard-private-exposed` porte sur ce dossier de `target`. La **suppression** d'une série privée n'est pas une exposition.
- `private` n'est pas un champ du format : c'est une extension de site (§0.5), la seule marque de confidentialité que connaissent les consommateurs actuels. Sa valeur est un booléen (§1.12) ; la validation (`private-type-invalid`, `private-key-suspect`) est le premier garde-fou, la garde ne comparant que `base` et `target`. La garde s'applique aux corpus qui l'emploient ; un corpus qui ne l'emploie pas ne la déclenche jamais.
- `guard-snapshot-incomplete`, `guard-snapshot-empty`, `guard-private-exposed` et `guard-originals-excluded` sont toujours évaluées, sans seuil ni désactivation possible. Les gardes à seuil s'évaluent avec le défaut de leur seuil quand il est absent, et sont inactives quand il vaut `null` *(v2.17, elles étaient inactives sans seuil)*. Avec `base: null`, seules `guard-snapshot-incomplete`, `guard-snapshot-empty`, `guard-oversize` et `guard-originals-excluded` s'évaluent, et rien n'est lu.
- Le consommateur décide : un diagnostic `error`, de garde ou de validation, interdit la publication automatique.

#### Originaux et projection publiable *(introduit v2.11)*

Une **entrée originale** est une entrée dont le `kind` est `media` — classification recalculée de son chemin (§4.3) — et dont l'extension (§4.1) appartient à la liste fermée des originaux (§1.9). Une entrée `other` n'est jamais originale, même avec une extension RAW : la catégorie n'existe que dans `media/`.

Le snapshot publié ne contient jamais d'original :

```
publishable(snapshot) → snapshot
```

La **projection publiable** reprend le snapshot à l'identique — `format`, `version`, `createdAt`, `complete`, champs inconnus — **sans `source`** *(v2.17 : elle porte le chemin de la source et la révision du provider)* et sans ses entrées originales, avec un `id` recalculé (§4.6) sur les entrées restantes. Un snapshot sans original garde son `id` : sa projection ne diffère de lui que par l'absence de `source`.

- Ce qui se publie est `publishable(target)`. *(v2.20)* Avec des racines déclarées (§1.13), la projection écarte aussi, comme les originaux, les dossiers signalés par `entry-outside-roots` ; son `id` est recalculé. Le diff que reçoit la garde, et que la publication applique, va de `base` à `publishable(target)`. La garde compte les séries supprimées et juge la vacuité (`guard-snapshot-empty`) sur cette même projection. La validation (§4.10), elle, porte sur `target` tel quel — ses *Contrôles de sécurité* se bornant à ce que la projection garde : elle signale un `cover` ou une entrée `attachments:` qui désigne un original.
- `guard-oversize` s'évalue sur la projection : un RAW de 80 Mo ne bloque pas une publication dont il est exclu.
- `guard-originals-excluded` est de sévérité `info` : l'exclusion est le comportement attendu, le diagnostic en rapporte le poids — un dossier de travail confié par erreur à l'ingestion se voit à ses `bytes`.
- Un snapshot publié par un outil antérieur à v2.11 peut contenir des originaux. Le premier diff vers une projection les range en `deleted` ; ils comptent dans `maxDeletedMediaRatio`, et c'est voulu : leur retrait est une suppression réelle de la production.
- Cette exclusion est un filet, pas un mode de publication : un dossier de travail se publie par export (Hyperfocus, §5), entre autres parce que la garde ne retire pas le bloc `project:` de son `index.md`.

### 4.12 — Fixtures de conformité

`fixtures/ingestion/`, dans ce dépôt, contient les fixtures de la couche 4 : corpus d'entrée, snapshots, projections publiables, validations, diffs, gardes, identifiants, chemins, racines du corpus et vecteurs de hash, avec leurs résultats attendus. Elles sont normatives au même titre que ce texte : une implémentation est conforme si elle les passe toutes, ce qui suppose de savoir calculer `sha256` **et** `dropbox`. Leur format et leurs règles de comparaison sont décrits dans `fixtures/ingestion/README.md`. Un consommateur les copie à une ref épinglée ; toute évolution du contrat met à jour les fixtures dans la même révision que la prose.

### 4.13 — Exemples de providers *(non normatif)*

Ces exemples montrent comment des providers réels se projettent sur le contrat. Aucun n'est normatif — Dropbox pas plus que les autres : ce que la spec exige tient dans §4.1 à §4.11.

#### Dropbox

| Contrat | Projection Dropbox |
|---|---|
| Listing complet | `files/list_folder` récursif, puis `files/list_folder/continue` jusqu'à `has_more: false`. `complete: true` seulement si toutes les pages ont abouti. |
| Changements | curseur sauvegardé → `files/list_folder/continue`. Une erreur `reset` (curseur expiré) impose un listing complet — jamais une interprétation « tout supprimé ». Une suppression de dossier vaut pour tout son contenu. |
| Hash | `content_hash` → `dropbox` (§4.4), sans télécharger le fichier. |
| Identité | `id` du fichier (`id:…`) → `identity` : survit aux renommages et déplacements. |
| Chemins | `path_display` n'est fiable qu'en son dernier segment : la casse des dossiers se reconstruit depuis leurs propres entrées, puis NFC. |
| Exclusions | `.dropbox` et `.dropbox.cache` tombent sous §4.2. |
| Écriture de retour | `files/upload` en mode `overwrite` vers `_responses/<chemin de la série>/poll.json` : le fichier est remplacé d'un coup. Demande la portée `files.content.write` (§4.0, §4.8). L'écriture revient par le curseur comme tout changement ; son chemin est exclu (§4.2), elle ne déclenche rien. |
| Application | l'application Dropbox (identifiant et secret) appartient à celui qui exploite le site : une implémentation n'en partage pas une entre les sites. |
| Conflit | la détection des conflits incombe au provider : une « copie en conflit » Dropbox est le signal qu'il traduit en entrée `state: "conflict"` (`entry-conflict`, §4.5), et la publication passe à l'état `conflict` (§4.9). |
| Webhook | simple **déclencheur** : la notification ne porte aucun contenu ; sa signature (`X-Dropbox-Signature`, HMAC-SHA256 du corps avec le secret de l'application) se vérifie avant toute action, en temps constant (§4.0), puis une ingestion démarre. Aucune lecture Dropbox au runtime. |

```json
{ "path": "archives/music/concerts/2010/the-wombats-paris-2010/media/01.jpg",
  "kind": "media", "size": 2481530,
  "hashes": { "dropbox": "…" },
  "identity": "id:a4ayc_80_OEAAAAAAAAAXw", "modifiedAt": "2026-09-28T08:00:00Z" }
```

L'identifiant d'un tel snapshot ne porte que l'algorithme `dropbox` ; recalculer `sha256` à la lecture des octets donne un autre `id` (voir §4.6).

#### WebDAV

| Contrat | Projection WebDAV |
|---|---|
| Listing | `PROPFIND` en `Depth: infinity` quand le serveur l'accepte (un essai, puis repli), sinon en `Depth: 1`, dossier par dossier, avec un **parallélisme borné** (quelques requêtes à la fois, au choix de l'outil et de la charge admise par le serveur). Coût : environ deux dossiers par série (la série et `media/`), soit ≈ 700 requêtes séquentielles pour 332 séries — ≈ 70 s à 100 ms l'une. |
| Hash | `getetag` → `x-etag`, tel quel. Un ETag ne se compare qu'à un ETag : passer de Dropbox à WebDAV rend tout le corpus `hash-incomparable` au premier diff, par prudence. |
| Taille, date | `getcontentlength` → `size`, `getlastmodified` → `modifiedAt`. |
| Changements | aucun mécanisme standard : réconciliation périodique par listing complet. Sans identité stable, les déplacements ne s'infèrent que par contenu. |
| Lecture | `GET`. |
| Authentification *(v2.19)* | HTTP Basic sur TLS, avec un mot de passe d'application plutôt que celui du compte quand le serveur en propose (§4.0, *Secrets*). |
| ETag faible ou absent | pas de `x-etag` pour l'entrée (§4.4) : l'outil hache les octets lus, ou l'entrée reste sans hash et la publication est bloquée (`entry-hash-missing`). |
| Taille absente | un fichier sans `getcontentlength` rend le listing incomplet : `complete: false` (§4.0). |
| Redirection | les identifiants ne suivent jamais vers un autre hôte (§4.0). |
| Collection illisible | un `PROPFIND` refusé ou en erreur sur une collection, y compris comme statut d'une réponse `207` : `complete: false` (§4.0). |

#### kDrive (Infomaniak)

Deux voies, au choix du consommateur *(v2.19)* :

| Voie | Projection |
|---|---|
| Dossier local | le dossier de l'application kDrive sur la machine du runner : un dossier synchronisé (§4.8). La forme qu'y prennent les fichiers non téléchargés n'a **pas été éprouvée**. |
| WebDAV | `https://<ID kDrive>.connect.kdrive.infomaniak.com/<dossier>` ; l'identifiant du kDrive est le nombre qui suit `/drive/` dans son adresse web. Utilisateur : l'e-mail du compte Infomaniak ; mot de passe d'application. La projection WebDAV ci-dessus s'applique. |

Limites relevées le 2026-12-27 dans l'aide d'Infomaniak ([FAQ 2409](https://www.infomaniak.com/fr/support/faq/2409/se-connecter-a-kdrive-par-webdav), [FAQ 2504](https://www.infomaniak.com/fr/support/faq/2504)) : WebDAV est indisponible avec kSuite Free et Standard et avec my kSuite et my kSuite+ ; Infomaniak n'apporte pas d'aide pour les logiciels externes, dont la mise en place reste sous la responsabilité de l'utilisateur, et conseille WebDAV pour des usages ponctuels. **Non éprouvé** : la forme des ETags de kDrive (fort, faible ou absent) et la réponse à `Depth: infinity`.

#### iCloud Drive (depuis un CMS)

iCloud Drive n'offre pas d'API serveur : les changements ne s'observent que depuis une application cliente (`clientChangeObservation`). Un fichier peut y être présent sans être téléchargé : il entre au snapshot en `state: "placeholder"`, sans hash, et bloque la publication (`entry-not-materialized`) jusqu'à sa matérialisation. Des versions concurrentes d'un même fichier, qu'une application voit par les API d'Apple, sont signalées par le provider en `state: "conflict"` (`entry-conflict`). Les hashes (`sha256`) se calculent localement sur les octets. L'application construit le snapshot et le transmet au pipeline d'ingestion : une fois ingéré, il se publie exactement comme un snapshot Dropbox, et l'infrastructure de production ne lit jamais iCloud. Un runner sur un Mac peut aussi lire le dossier iCloud Drive comme un dossier synchronisé (§4.8) *(v2.19)*.

---

## Annexes

### A — Validation du format

Un outil CLI `hyperfocale-lint` est recommandé pour valider la conformité. L'outil est facultatif, ses vérifications non : tout outil qui lint un corpus — ce CLI, l'ingestion, un CMS — les applique, et un « le lint DOIT… » de la spec s'adresse à cet outil, l'ingestion le tenant par les diagnostics de §4.10 :

```bash
hyperfocale-lint ./content/series/
```

Vérifications :
- [ ] Chaque dossier série contient `index.md` ; aucun `index.mdx` (§1.12)
- [ ] Frontmatter contient `title`, et `date` sauf dans une collection `dateRequired: false` (§1.3) — une section ne requiert que `title` (§1.10)
- [ ] `type`, si présent, vaut `series` ou `section`
- [ ] Dans une collection où `date` est requise, un `index.md` sans `date` déclare explicitement `type: section` (une série sans date y reste une erreur)
- [ ] `date` est au format ISO 8601
- [ ] `slug` respecte le pattern `^[a-z0-9]+(-[a-z0-9]+)*$`
- [ ] Un `cover` relatif désigne un fichier existant : une image de `media/`, ou — pour un conteneur (§1.8) ou une section (§1.10) — une image d'un contenu qu'il regroupe ; une URL ou un chemin absolu au site n'est pas vérifié
- [ ] `media/` ne contient pas de sous-dossiers
- [ ] Chaque fichier de `media/` est classé (image, original ou document joint, §1.9)
- [ ] Aucun document joint de contenu actif (`.html`, `.svg`, `.js`…) sans y avoir pensé : le site les sert de façon isolée (§1.12)
- [ ] `cover` pointe vers une image (jamais un document joint ni un original)
- [ ] Chaque entrée `attachments:` du frontmatter référence un fichier existant de `media/` qui n'est pas un original
- [ ] `iptc.country_code` est un code ISO 3166-1 valide (si présent)
- [ ] `iptc.gps.lat` est entre -90 et 90, `lng` entre -180 et 180 (si présent) ; au plus 2 décimales, et écrit par choix explicite de l'auteur (§1.12)
- [ ] Pas de mélange mode local / mode distant / manifeste dans la même série
- [ ] `images.json` (si présent) est un JSON valide dont la clé `images` est un tableau (§1.5.1)
- [ ] Aucune série imbriquée au-delà d'un niveau — un conteneur §1.8 n'est jamais lui-même une sous-série (la profondeur de rangement §1.2, elle, n'est pas contrainte)
- [ ] Aucun dossier nommé `page` directement dans un dossier de série — segment réservé à la pagination (§1.6)
- [ ] Un `index.md` à la racine du corpus déclare `type: section` (§1.10)
- [ ] Chaque entrée `embeds:` porte une `url` (§1.11)
- [ ] Aucune référence relative (`cover`, `attachments[].file`, `embeds[].poster`, entrées de `images:` et de `images.json`) ne contient `\`, `%2e`, `%2f` ou `%5c`, ni ne sort de la racine du corpus (§1.12)
- [ ] Chaque champ d'URL (`cover`, `images[].url`, `files[].url`, `embeds[].url`, `embeds[].poster`) a une forme admise : chemin relatif, chemin absolu au site ou `http:`/`https:` — jamais `javascript:`, `data:` ni `file:` (§1.12) ; `embeds[].url` est en `http:`/`https:`
- [ ] Chaque `embeds[].poster` en chemin relatif pointe vers un fichier existant de `media/`
- [ ] Aucun `poster` d'embed n'est aussi listé dans `images:` ou `attachments:` — une image est une photo de la série ou la vignette d'un embed, pas les deux
- [ ] `delivery.download` et `delivery.poll`, s'ils sont présents, sont des booléens ; une série `delivery.poll: true` a au moins une image dans sa galerie, et ses identifiants d'image sont distincts (G.13)
- [ ] Aucun fichier de retour hors du dossier `_responses/` de la racine du corpus : ni `poll.json` dans un dossier de série, ni dossier `_responses` ailleurs qu'à la racine (§4.2)
- [ ] `hyperfocale.json`, s'il est présent à la racine du corpus, est valide, et aucun fichier index n'est hors de ses racines (§1.13)
- [ ] Sous une racine `series`, chaque segment de rangement ne porte que `a-z`, `0-9` et `-` (§1.2)
- [ ] Aucun nom réservé (§1.2, §1.13) pour une série, une rubrique ou un rangement
- [ ] Aucun `Index.md`, `index.markdown` ni `Media/`, aucune copie de conflit (`index 2.md`, `<slug> 2/`)

Les outils d'ingestion (couche 4) expriment la plupart de ces vérifications dans un vocabulaire de diagnostics normalisé — code, sévérité, chemin — avec des règles d'évaluation exactes et des fixtures de conformité : voir §4.10 et `fixtures/ingestion/`. Un linter PEUT adopter ce vocabulaire.

### B — Migration depuis la spec v1 (Astro-only)

Pour migrer un projet utilisant la spec v1 (Astro plugin) :

1. **Frontmatter** : déplacer `camera` sous `iptc.camera` ; les anciens `tags` qui étaient des mots-clés IPTC passent sous `iptc.keywords`, ceux qui étaient éditoriaux restent dans `tags`, champ du core depuis la v2.1 (§1.3)
2. **Structure** : aucun changement (déjà compatible)
3. **Imports** : `hyperfocale/components` → `hyperfocale/astro/components`
4. **Config** : ajouter le préfixe du package (`hyperfocale/astro`)

### C — Correspondance IPTC ↔ EXIF

Pour les adaptateurs qui extraient des métadonnées EXIF des images :

| Champ Hyperfocale | IPTC standard | Champ EXIF |
|-------------------|---------------|------------|
| `iptc.creator` | Creator | Artist |
| `iptc.copyright` | Copyright Notice | Copyright |
| `iptc.keywords` | Keywords | XMP:Subject |
| `iptc.camera` | — | Model |
| `iptc.lens` | — | LensModel |
| `iptc.city` | City | — |
| `iptc.country` | Country | — |
| `iptc.gps` | — | GPSLatitude + GPSLongitude |

### D — Thème et CSS

Le format ne prescrit pas de design. Les adaptateurs qui fournissent un thème DEVRAIENT exposer des CSS custom properties pour la personnalisation :

```css
:root {
  --hf-color-bg: #ffffff;
  --hf-color-text: #111111;
  --hf-color-accent: #0066ff;
  --hf-font-sans: system-ui, sans-serif;
  --hf-gallery-gap: 0.5rem;
  --hf-card-radius: 4px;
  --hf-lightbox-bg: rgba(0, 0, 0, 0.95);
}
```

### E — Flux RSS / JSON Feed

Les adaptateurs web DEVRAIENT exposer un flux de syndication :

| Format | URL recommandée | Contenu |
|--------|----------------|---------|
| RSS 2.0 | `/<prefix>/feed.xml` | Dernières séries, cover en enclosure |
| JSON Feed | `/<prefix>/feed.json` | Dernières séries, format JSON Feed 1.1 |
| Sitemap | `/sitemap.xml` | Toutes les séries (excluant drafts) |

### F — Internationalisation

Pour les sites multilingues, quatre stratégies sont supportées. Chaque projet choisit **une** stratégie et s'y tient — pas de mélange dans un même projet.

**Stratégie 1 — Préfixe de langue dans le chemin** :
```
content/series/fr/bretagne-2024/index.md
content/series/en/brittany-2024/index.md
```

Slug peut différer entre locales (`bretagne-2024` ↔ `brittany-2024`). Sitemap et hreflang à gérer manuellement.

**Stratégie 2 — Fichier `index.<lang>.md` dans le même dossier** :
```
content/series/bretagne-2024/
├── index.md         (lang: fr — défaut)
├── index.en.md      (lang: en)
└── media/
```

Slug commun, médias partagés, traductions côte à côte. Idéal quand la photo est la même mais le texte change.

**Stratégie 3 — Collections séparées par locale** *(officialisée v2.1)* :
```
content/series/<slug>/         (collection canonique)
content/series_fr/<slug>/      (collection FR)
content/series_es/<slug>/      (collection ES)
content/store/<slug>/
content/store_fr/<slug>/
```

Chaque locale est une collection à part avec son propre loader. Permet des slugs traduits indépendants, des hierarchies de routage distinctes (`/archives/...` en EN, `/fr/archives/...` en FR), et un travail i18n en parallèle sans collision. Adapté aux gros corpus multilingues (cf. mathieu-drouet.com avec 5 locales).

**Stratégie 4 — Bloc `translations:` dans le frontmatter** :

Documentée en §2.7 (Dual naming mode et bloc `translations:`). Utile quand l'exporter Lightroom est la source de contenu et qu'on veut un seul fichier par série multilingue.

#### Quelle stratégie choisir ?

| Cas | Stratégie recommandée |
|-----|----------------------|
| Site monolingue avec quelques traductions ponctuelles | 2 |
| Site bilingue équilibré, contenu très synchronisé | 2 ou 4 |
| Site multilingue (3+ locales), routage différencié, gros corpus | 3 |
| Slugs distincts par locale, séparation forte des contenus | 1 |
| Pipeline LR → site direct avec traductions automatisées | 4 |

L'adaptateur DOIT documenter quelle(s) stratégie(s) il supporte. Un adaptateur PEUT en supporter plusieurs (le plugin Astro `@regrets/hyperfocale` supporte 2 et 3).

### G — Profils de contenu (presets standardisés) *(officialisé v2.3)*

La section 0 décrit un **squelette universel** : un dossier autonome = `index.md` (frontmatter core + body Markdown) + `media/`. Jusqu'à la v2.2, ce squelette n'avait qu'une seule déclinaison : la **série photo**. Cette annexe officialise l'idée qu'un même squelette peut porter **d'autres types de contenu**.

> **Extensions hors noyau *(2.14)*.** Hyperfocale est une spec photo pour le web : son noyau est la série photo et son bloc `iptc:`. Les profils de cette annexe sont des **extensions** : ils restent normatifs pour qui les implémente, mais aucun adaptateur n'a à les supporter pour être conforme au noyau (§2.0). Le travail à la source n'est pas un profil : il relève d'Hyperfocus.

Un **profil de contenu** est une déclinaison du squelette pour un domaine donné. Il n'invente rien au niveau structurel — il se contente de :

1. **Réutiliser le core tel quel** (`title`, `date`, `description`, `cover`, `location`, `draft`, `lang`, `tags`, `featured`, `type`).
2. **Ajouter un bloc d'extension namespacé** propre au domaine (exactement comme `iptc:` l'est pour la photo) : `event:`, `recipe:`, `app:`, `delivery:`.
3. **Optionnellement, rendre `date` optionnelle** pour la collection du profil, par `dateRequired: false` dans son preset (§2.0.1, §1.3).

#### Règles communes à tous les profils

Ces règles garantissent qu'un profil reste un contenu Hyperfocale valide au sens de la §0.

| Règle | Description |
|-------|-------------|
| **Squelette inchangé** | `<slug>/index.md` + `media/` dès que le contenu a des fichiers locaux (§0, §1.2). Aucun profil ne modifie la structure filesystem ni le slug regex. |
| **Core préservé** | Les champs core ne sont jamais renommés. `title` reste obligatoire ; `date` peut devenir optionnelle pour toute la collection du profil (`dateRequired: false`, §1.3) — un relâchement que le contrat prévoit, pas la suppression d'une obligation (§2.0.1). |
| **Extension namespacée** | Tout vocabulaire de domaine vit sous **une** clé unique (`event`, `recipe`, `app`) pour ne jamais entrer en collision avec le core. |
| **Invariants §0 respectés** | Body avant galerie, tri alphabétique de `media/`, `cover`/fallback, `draft`, passthrough des champs inconnus s'appliquent identiquement. |
| **Rétro-compatibilité** | Un adaptateur qui ne connaît pas un profil DOIT lire le contenu comme un contenu Hyperfocale standard (core + media + body) et ignorer le bloc d'extension sans erreur (passthrough §1.3). Aucun profil ne casse un lecteur existant. |
| **Alignement externe** | Chaque profil DEVRAIT s'aligner sur un vocabulaire externe reconnu (schema.org), comme la photo s'aligne sur IPTC, pour l'interop et le balisage SEO. |
| **Ordre de tri propre** *(v2.15)* | Un profil PEUT définir un ordre canonique alternatif au tri par date, à documenter dans son preset (`screen.order`, G.6 ; les pistes de `music.tracks`, G.8). C'est une dérogation à §1.6, pas aux invariants de §0. |
| **Fichiers désignés** *(v2.15)* | Un champ d'extension qui désigne un fichier de `media/` (`catalog.datasheet`, `press.clipping`) s'écrit comme un nom de fichier ou comme `./media/<nom>` ; un adaptateur résout les deux. La couche 4 ne valide pas ces champs. |
| **Vocabulaires fermés** *(v2.15)* | Un profil nouveau écrit ses valeurs fermées en slugs ASCII (minuscules, sans accent, `_` ou `-`). Les vocabulaires déjà publiés — dont les valeurs accentuées de `recipe` — sont conservés : un lecteur les accepte tels quels. |
| **Sens de `media/`** | `media/` garde son rôle : un dossier plat de médias liés au contenu (affiches, photos du plat, captures d'écran, originaux d'un dossier de travail...). |

#### Vue d'ensemble

| Profil | Atome | Preset | Prefix recommandé | `date` | Bloc d'extension | Vocab externe |
|--------|-------|--------|-------------------|--------|------------------|---------------|
| Série (canonique) | série photo | `series` | `/series` | requise | `iptc:` | IPTC |
| Événement | un événement | `event` | `/events` | requise (= début) | `event:` | schema.org/Event |
| Recette | une recette | `recipe` | `/recipes` | optionnelle | `recipe:` | schema.org/Recipe |
| Application | une app | `app` | `/apps` | optionnelle (= sortie) | `app:` | schema.org/SoftwareApplication |
| Livre | un livre | `book` | `/books` | optionnelle | `book:` | schema.org/Book |
| Lieu | un lieu | `place` | `/places` | optionnelle | `place:` | schema.org/Place |
| Écran | un écran | `screen` | `/screens` | optionnelle | `screen:` | schema.org/HowToStep |
| Portfolio | un projet | `portfolio` | `/portfolio` | optionnelle (= livraison) | `portfolio:` | schema.org/CreativeWork |
| Musique | une sortie | `music` | `/music` | optionnelle (= sortie) | `music:` | schema.org/MusicAlbum |
| Catalogue | un produit | `catalog` | `/catalog` | optionnelle | `catalog:` | schema.org/Product |
| Presse | une parution | `press` | `/press` | requise (= parution) | `press:` | schema.org/NewsArticle |
| Livraison *(v2.18)* | une série livrée | — (s'ajoute à une série, G.13) | — | celle de la série | `delivery:` | — |
| ~~Projet~~ | *passé dans Hyperfocus (G.12)* | — | — | — | — | — |

---

### G.1 — Profil Événement (`event`)

**Cas d'usage** : agenda, dates de concerts, expositions, conférences, vernissages, ateliers. L'atome est **un événement** : une occurrence datée, située, avec un lien d'inscription ou de billetterie.

#### Mapping du core

| Champ core | Sens dans le profil |
|------------|---------------------|
| `title` | Nom de l'événement |
| `date` | Date (jour) de **début** — sert au tri. La précision horaire vit dans `event.start`. |
| `description` | Accroche / résumé |
| `cover` | Affiche de l'événement (fallback : première image de `media/`) |
| `location` | Lieu en texte libre (le lieu structuré vit dans `event.*`) |
| `media/` | Affiche(s), plan d'accès, photos du lieu ou des éditions précédentes |

#### Bloc d'extension `event:`

Tous les champs sont optionnels. Un adaptateur DOIT les ignorer sans erreur s'il ne les supporte pas.

| Clé | Type | Description |
|-----|------|-------------|
| `start` | `datetime` (ISO 8601) | Début, avec heure et fuseau si pertinent (`2026-09-12T20:30:00+02:00`) |
| `end` | `datetime` (ISO 8601) | Fin |
| `timezone` | `string` | Fuseau IANA (`Europe/Paris`) si `start`/`end` sont sans offset |
| `status` | `string` | `scheduled` (défaut) · `rescheduled` · `postponed` · `cancelled` · `sold_out` |
| `attendance` | `string` | `offline` · `online` · `hybrid` |
| `venue` | `string` | Nom du lieu (« La Brat Cave ») |
| `address` | `string` | Adresse postale |
| `city` | `string` | Ville |
| `country` | `string` | Pays |
| `country_code` | `string` | Code ISO 3166-1 alpha-2 |
| `gps` | `object` | `{ lat, lng }` — réutilise la convention §1.3 |
| `organizer` | `string` | Organisateur |
| `performers` | `string[]` | Artistes / intervenants (utile pour le line-up, cf. §1.8) |
| `url` | `string` (URL) | Page d'inscription / billetterie |
| `price` | `string` | Tarif en texte libre (« 12 € » · « Gratuit » · « Prix libre ») |
| `currency` | `string` | Code ISO 4217 si `price` est numérique ailleurs |
| `recurrence` | `string` | Règle de récurrence façon iCal RRULE (`FREQ=WEEKLY;BYDAY=TH`) |

> **Synergie avec les séries imbriquées (§1.8).** Un festival est naturellement un **événement conteneur** : son `index.md` porte le profil `event`, et chaque sous-dossier est soit une sous-série photo, soit un sous-événement (un set d'artiste). `event.performers` côté conteneur et le `lineup_order` des sous-séries se complètent.

#### Exemple

```yaml
---
title: "Daimonion Fest #28"
date: 2026-09-12
description: "Nuit black/doom à Faches-Thumesnil"
cover: "./media/affiche.jpg"
location: "Faches-Thumesnil, France"
draft: false
lang: fr
tags: [concert, metal, lille]

event:
  start: 2026-09-12T19:00:00+02:00
  end: 2026-09-13T02:00:00+02:00
  timezone: Europe/Paris
  status: scheduled
  attendance: offline
  venue: "La Cave aux Poètes"
  address: "4 Rue de l'Église"
  city: "Faches-Thumesnil"
  country: "France"
  country_code: FR
  gps: { lat: 50.59, lng: 3.07 }
  organizer: "Daimonion Prod"
  performers: ["Cantique Lépreux", "Sortilegia", "Sühnopfer"]
  url: "https://billetterie.example.com/daimonion-28"
  price: "18 € prévente / 22 € sur place"
---

Programme de la soirée, conditions d'accès, plan. Le body Markdown
s'affiche **avant** la galerie (affiche + photos du lieu).
```

#### Preset & règles métier spécifiques

```ts
hyperfocale({ preset: 'event' })  // collection 'events', prefix /events, dateRequired: true
```

| Règle | Description |
|-------|-------------|
| Tri | Par défaut date décroissante (§1.6). Un adaptateur « agenda » PEUT exposer un tri **ascendant filtré sur les événements à venir** (`start >= now`). |
| Statut | Les adaptateurs DEVRAIENT signaler visuellement `cancelled` / `postponed` / `sold_out`. Un événement annulé reste publié (≠ `draft`). |
| Balisage | Un adaptateur web DEVRAIT émettre du JSON-LD `schema.org/Event` depuis `event.*`. |

---

### G.2 — Profil Recette (`recipe`)

**Cas d'usage** : carnet de recettes, blog culinaire. L'atome est **une recette**. C'est le profil le plus structuré : ingrédients et étapes méritent un balisage machine.

#### Mapping du core

| Champ core | Sens dans le profil |
|------------|---------------------|
| `title` | Nom de la recette |
| `date` | Date de publication — **optionnelle** (une recette est intemporelle). Preset `dateRequired: false`. |
| `description` | Présentation / histoire courte du plat |
| `cover` | Photo du plat fini |
| `media/` | Photo du plat fini + photos d'étapes |

#### Bloc d'extension `recipe:`

| Clé | Type | Description |
|-----|------|-------------|
| `servings` | `number` ou `string` | Nombre de portions (« 4 personnes ») |
| `yield` | `string` | Rendement alternatif (« 12 cookies », « 1 cake ») |
| `prep_time` | `duration` (ISO 8601) | Préparation (`PT20M`) |
| `cook_time` | `duration` (ISO 8601) | Cuisson (`PT45M`) |
| `rest_time` | `duration` (ISO 8601) | Repos / pousse |
| `total_time` | `duration` (ISO 8601) | Total (sinon dérivable) |
| `difficulty` | `string` | `facile` · `moyen` · `difficile` |
| `cuisine` | `string` | Type de cuisine (« italienne », « bretonne ») |
| `course` | `string` | `entrée` · `plat` · `dessert` · `boisson` · `accompagnement` |
| `diet` | `string[]` | `vegan` · `végétarien` · `sans-gluten` · `sans-lactose`... |
| `ingredients` | `list` | Liste structurée (voir ci-dessous) |
| `steps` | `string[]` | Étapes ordonnées (Markdown autorisé par étape) |
| `equipment` | `string[]` | Matériel requis |
| `nutrition` | `object` | `{ calories, protein, carbs, fat, ... }` par portion |
| `source` | `string` | Origine / inspiration de la recette |

##### Ingrédients structurés

`ingredients` est soit une liste plate, soit groupée par section. Chaque entrée : `item` (requis), `qty`, `unit`, `note` (optionnels).

```yaml
recipe:
  ingredients:
    - group: "Pâte"
      items:
        - { item: "Farine T55", qty: 250, unit: "g" }
        - { item: "Beurre doux", qty: 125, unit: "g", note: "froid, en dés" }
        - { item: "Eau", qty: 60, unit: "ml" }
    - group: "Garniture"
      items:
        - { item: "Pommes", qty: 4, unit: "pièces" }
        - { item: "Sucre", qty: 2, unit: "c. à soupe" }
```

> **Structuré vs body.** Le bloc `recipe.ingredients` / `recipe.steps` est la source **machine** (balisage, listes de courses, conversion de portions). Le **body Markdown** reste libre pour la narration. Un adaptateur PEUT générer l'affichage des ingrédients/étapes depuis le frontmatter, ou laisser l'auteur les écrire dans le body — les deux sont valides, mais le frontmatter structuré est recommandé pour l'interop.

#### Exemple

```yaml
---
title: "Tarte aux pommes"
description: "La tarte du dimanche, pâte brisée maison"
cover: "./media/01.jpg"
tags: [dessert, classique, pommes]

recipe:
  servings: 6
  prep_time: PT30M
  cook_time: PT40M
  total_time: PT1H10M
  difficulty: facile
  cuisine: française
  course: dessert
  diet: [végétarien]
  equipment: ["Moule à tarte 28 cm", "Rouleau à pâtisserie"]
  ingredients:
    - { item: "Pâte brisée", qty: 1, unit: "rouleau" }
    - { item: "Pommes", qty: 5, unit: "pièces" }
    - { item: "Sucre", qty: 50, unit: "g" }
    - { item: "Beurre", qty: 30, unit: "g" }
  steps:
    - "Préchauffer le four à 180 °C."
    - "Étaler la pâte dans le moule, piquer le fond."
    - "Disposer les pommes en rosace, saupoudrer de sucre."
    - "Parsemer de beurre, enfourner 40 min."
---

Une note perso sur la recette, son origine, les variantes possibles.
Le body s'affiche **avant** les photos d'étapes.
```

#### Preset & règles métier spécifiques

```ts
hyperfocale({ preset: 'recipe' })  // collection 'recipes', prefix /recipes, dateRequired: false
```

| Règle | Description |
|-------|-------------|
| Tri | `date` étant optionnelle, un adaptateur PEUT trier par `title` ou par `featured` si `date` est absente. |
| Conversion de portions | Un adaptateur PEUT recalculer `qty` au prorata de `servings` (extension UI, hors spec). |
| Balisage | Un adaptateur web DEVRAIT émettre du JSON-LD `schema.org/Recipe` (éligible aux rich results Google). |

> **Note historique.** Une variante recettes existait déjà hors source canonique (`Recipes-hyperfocale/docs/spec-hyperfocale-v2.md`, cf. Changelog 2.1). Ce profil G.2 en est la version officielle et alignée sur le squelette générique — la copie projet devrait converger vers ce vocabulaire.

---

### G.3 — Profil Application (`app`)

**Cas d'usage** : portfolio d'apps, page produit logiciel, showcase de projets. L'atome est **une application** (ou un produit logiciel). `media/` porte les captures d'écran et l'icône.

#### Mapping du core

| Champ core | Sens dans le profil |
|------------|---------------------|
| `title` | Nom de l'application |
| `date` | Date de sortie / lancement — **optionnelle** (preset `dateRequired: false`) |
| `description` | Pitch / tagline |
| `cover` | Hero (capture principale) ou icône (fallback : première image) |
| `media/` | Captures d'écran, icône, mockups |

#### Bloc d'extension `app:`

| Clé | Type | Description |
|-----|------|-------------|
| `platform` | `string[]` | `ios` · `android` · `web` · `macos` · `windows` · `linux` |
| `version` | `string` | Version courante (semver, « 1.4.0 ») |
| `status` | `string` | `live` · `beta` · `alpha` · `wip` · `sunset` |
| `category` | `string` | Catégorie (« Productivité », « Photo ») |
| `pricing` | `string` | `free` · `paid` · `freemium` · `subscription` |
| `price` | `string` | Prix en texte libre (« 4,99 € », « Gratuit ») |
| `url` | `string` (URL) | Site officiel / landing page |
| `store` | `object` | Liens stores : `{ app_store, play_store, web, ... }` |
| `repository` | `string` (URL) | Dépôt source (si open source) |
| `tech` | `string[]` | Stack technique (« Swift », « Astro », « Rust ») |
| `developer` | `string` | Éditeur / développeur |
| `license` | `string` | Licence (SPDX si open source : `MIT`, `GPL-3.0`) |

#### Exemple

```yaml
---
title: "Hyperfocale Exporter"
date: 2026-03-01
description: "Export Lightroom → format Hyperfocale, en un clic"
cover: "./media/hero.png"
featured: true
tags: [lightroom, photo, export]

app:
  platform: [macos]
  version: "0.1.0"
  status: beta
  category: "Photo"
  pricing: free
  url: "https://github.com/izo/hyperfocale-exporter-app"
  store:
    web: "https://github.com/izo/hyperfocale-exporter-app/releases"
  repository: "https://github.com/izo/hyperfocale-exporter-app"
  tech: [SwiftUI]
  developer: "Mathieu Drouet"
  license: MIT
---

Présentation de l'app, fonctionnalités clés, captures d'écran.
Le body s'affiche **avant** la galerie de screenshots.
```

#### Preset & règles métier spécifiques

```ts
hyperfocale({ preset: 'app' })  // collection 'apps', prefix /apps, dateRequired: false
```

| Règle | Description |
|-------|-------------|
| Tri | Date desc si présente, sinon `featured` puis `title`. |
| Statut | `sunset` DEVRAIT être signalé visuellement ; l'app reste publiée (≠ `draft`). |
| Balisage | Un adaptateur web DEVRAIT émettre du JSON-LD `schema.org/SoftwareApplication` depuis `app.*`. |

---

### G.4 — Profil Livre (`book`)

**Cas d'usage** : bibliothèque, fiches de lecture, catalogue d'éditions, suivi de lectures. L'atome est **un livre** (une œuvre ou une édition précise).

#### Mapping du core

| Champ core | Sens dans le profil |
|------------|---------------------|
| `title` | Titre du livre |
| `date` | Date de **lecture** ou d'ajout à la bibliothèque — **optionnelle** (preset `dateRequired: false`). La date de parution vit dans `book.published`. |
| `description` | Résumé / quatrième de couverture / avis |
| `cover` | Couverture du livre |
| `location` | Sans objet en général (peut servir au lieu d'achat / bibliothèque physique) |
| `media/` | Couverture, pages scannées, photos de l'exemplaire |

#### Bloc d'extension `book:`

| Clé | Type | Description |
|-----|------|-------------|
| `authors` | `string[]` | Auteur(s) |
| `translators` | `string[]` | Traducteur(s) |
| `isbn` | `string` | ISBN-13 (ou ISBN-10) |
| `publisher` | `string` | Éditeur |
| `published` | `date` (ISO 8601) | Date de parution de l'édition |
| `language` | `string` | Langue de l'ouvrage (ISO 639-1) |
| `original_language` | `string` | Langue d'origine (si traduction) |
| `pages` | `number` | Nombre de pages |
| `format` | `string` | `broché` · `relié` · `poche` · `ebook` · `audio` |
| `genre` | `string[]` | Genres littéraires |
| `series` | `string` | Série / cycle littéraire (ex : « Le Trône de fer ») |
| `series_index` | `number` | Position dans la série |
| `status` | `string` | `to_read` · `reading` · `read` · `abandoned` |
| `rating` | `number` | Note de lecture (échelle libre, ex : 0–5) |
| `read_date` | `date` (ISO 8601) | Date de fin de lecture |
| `url` | `string` (URL) | Lien éditeur / achat / fiche |

> **`book.series` ≠ série photo.** Le champ `series` est ici la **collection littéraire** d'un livre ; il est namespacé sous `book.` et n'a aucun rapport avec la série photo canonique. Aucune collision possible.

#### Exemple

```yaml
---
title: "Le Nom de la rose"
date: 2026-04-10
description: "Relecture annuelle. Toujours aussi dense."
cover: "./media/couverture.jpg"
tags: [roman, médiéval, polar]

book:
  authors: ["Umberto Eco"]
  translators: ["Jean-Noël Schifano"]
  isbn: "9782253033134"
  publisher: "Grasset"
  published: 1982-01-01
  language: fr
  original_language: it
  pages: 640
  format: poche
  genre: [roman, policier, historique]
  status: read
  rating: 5
  read_date: 2026-04-10
  url: "https://www.grasset.fr/livres/le-nom-de-la-rose"
---

Notes de lecture, citations marquantes, contexte. Le body s'affiche
**avant** la galerie (couverture, pages photographiées).
```

#### Preset & règles métier spécifiques

```ts
hyperfocale({ preset: 'book' })  // collection 'books', prefix /books, dateRequired: false
```

| Règle | Description |
|-------|-------------|
| Tri | `date` (lecture) desc si présente, sinon `book.published` desc, sinon `title`. |
| Statut | Un adaptateur « bibliothèque » PEUT filtrer/grouper par `book.status` (à lire / en cours / lu). |
| Balisage | Un adaptateur web DEVRAIT émettre du JSON-LD `schema.org/Book` depuis `book.*`. |

---

### G.5 — Profil Lieu (`place`)

**Cas d'usage** : guide d'adresses, carnet de lieux, points d'intérêt (POI), repérages photo, sélection de restaurants / musées / cafés. L'atome est **un lieu**.

#### Mapping du core

| Champ core | Sens dans le profil |
|------------|---------------------|
| `title` | Nom du lieu |
| `date` | Date de visite / découverte — **optionnelle** (preset `dateRequired: false`) |
| `description` | Présentation / avis |
| `cover` | Photo principale du lieu |
| `location` | Adresse en texte libre (le détail structuré vit dans `place.*`) |
| `media/` | Photos du lieu |

#### Bloc d'extension `place:`

| Clé | Type | Description |
|-----|------|-------------|
| `category` | `string` | Type de lieu (« restaurant », « musée », « café », « parc », « hôtel ») |
| `address` | `string` | Adresse postale |
| `city` | `string` | Ville |
| `province` | `string` | Région / État / Province |
| `country` | `string` | Pays |
| `country_code` | `string` | Code ISO 3166-1 alpha-2 |
| `gps` | `object` | `{ lat, lng }` — **réutilise la convention §1.3** |
| `url` | `string` (URL) | Site web |
| `phone` | `string` | Téléphone |
| `hours` | `string` | Horaires d'ouverture (texte libre ou OSM `opening_hours`) |
| `price_range` | `string` | Gamme de prix (`$` · `$$` · `$$$` · `$$$$`) |
| `rating` | `number` | Note personnelle (échelle libre) |
| `amenities` | `string[]` | Équipements / commodités (« terrasse », « wifi », « accessible PMR ») |
| `status` | `string` | `open` · `closed` (temporaire) · `permanently_closed` |

> **Synergie carte (§3.1).** `place.gps` réutilise exactement la convention de `iptc.gps`. Le composant `SeriesMap` (et la vue Carte du plugin Obsidian, §2.5) peut donc cartographier les contenus `place` sans adaptation, en filtrant sur la présence de `place.gps`.

#### Exemple

```yaml
---
title: "Café de la Presse"
date: 2026-05-22
description: "Bon petit déj, calme le matin, terrasse au sud."
cover: "./media/01.jpg"
location: "12 rue de la Monnaie, Lille"
tags: [café, lille, petit-déjeuner]

place:
  category: café
  address: "12 rue de la Monnaie"
  city: "Lille"
  country: "France"
  country_code: FR
  gps: { lat: 50.64, lng: 3.06 }
  url: "https://example.com/cafe-presse"
  phone: "+33 3 20 00 00 00"
  hours: "Mar-Dim 08:00-18:00"
  price_range: "$$"
  rating: 4
  amenities: ["terrasse", "wifi"]
  status: open
---

Avis détaillé, ce qu'il faut commander, le bon moment pour venir.
Le body s'affiche **avant** la galerie de photos du lieu.
```

#### Preset & règles métier spécifiques

```ts
hyperfocale({ preset: 'place' })  // collection 'places', prefix /places, dateRequired: false
```

| Règle | Description |
|-------|-------------|
| Tri | `date` (visite) desc si présente, sinon `title`. Un adaptateur PEUT trier/filtrer par `place.category`. |
| Carte | Réutiliser `SeriesMap` sur les lieux ayant `place.gps`. |
| Statut | `permanently_closed` DEVRAIT être signalé ; le lieu reste publié (≠ `draft`). |
| Balisage | Un adaptateur web DEVRAIT émettre du JSON-LD `schema.org/Place` (ou un sous-type `LocalBusiness`) depuis `place.*`. |

---

### G.6 — Profil Écran (`screen`)

**Cas d'usage** : expérience interactive narrative découpée en écrans/étapes — séquence de boot, environnements applicatifs, parcours onboarding, kiosque, démo produit pas-à-pas. L'atome est **un écran** (une étape de l'expérience). C'est le premier profil dont le contenu n'est pas une « collection d'objets » mais une **séquence ordonnée**.

> **Origine** : observé dans le projet `mdr-terminal-portfolio` (portfolio dual-persona simulant des OS rétro — boot BIOS → sélection persona → ascenseur → desktop). Le contenu de chaque écran y était dispersé et hardcodé ; le profil `screen` l'unifie au format Hyperfocale.

#### Mapping du core

| Champ core | Sens dans le profil |
|------------|---------------------|
| `title` | Nom de l'écran |
| `date` | **Optionnelle** — un écran est intemporel (preset `dateRequired: false`). La séquence est portée par `screen.order`, pas par la date. |
| `description` | Pitch court de l'écran |
| `cover` | Visuel / capture de l'écran (fallback : première image de `media/`) |
| `location` | Sans objet en général |
| `media/` | Captures d'écran, assets visuels de l'écran |

#### Bloc d'extension `screen:`

`order` et `kind` sont **requis** (squelette de séquence) ; tout le reste est optionnel.

| Clé | Type | Description |
|-----|------|-------------|
| `order` | `number` | **Requis.** Position dans la séquence globale |
| `kind` | `string` | **Requis.** Nature de l'écran. Vocabulaire suggéré : `boot` · `persona` · `app` · `terminal` · `step` · `easter-egg` (libre selon le domaine) |
| `stage_id` | `string` | Identifiant technique reliant l'écran au code (enum d'états, id d'app) |
| `persona` | `string` | Identité / rôle associé à l'écran, si l'expérience est multi-persona |
| `theme` | `string` | Thème visuel actif sur l'écran |
| `duration` | `duration` (ISO 8601) | Durée d'affichage des écrans temporisés (`PT2.5S`) |
| `skippable` | `boolean` | L'utilisateur peut-il sauter cet écran ? Défaut `false` |
| `next` | `string[]` | Chemins des écrans suivants possibles (graphe de navigation) |
| `prev` | `string` | Chemin de l'écran précédent |
| `llm_context` | `string` | Chemin vers un contexte LLM lu par un assistant conversationnel quand l'écran est actif (base de connaissance contextuelle) |

> **`next` et `prev` sont des indications de navigation, pas des jointures.** Ils désignent un écran par son chemin (§1.2) ; un chemin qui ne désigne rien est ignoré, et aucune lecture du contenu n'en dépend. Le principe de §0 (« pas de relations entre séries ») reste vrai.

> **`screen` est une séquence, pas une collection.** Contrairement aux profils G.1–G.5 (tri par date desc), l'ordre canonique d'un contenu `screen` est `screen.order` ascendant. Le champ `next`/`prev` permet d'exprimer un graphe de navigation non-linéaire (branches, easter-eggs) au-delà de l'ordre plat.

#### Exemple

```yaml
---
title: "BIOS Screen"
description: "Écran BIOS rétro-corporate"
draft: false
lang: en
tags: [boot, bios]

screen:
  order: 1
  kind: boot
  stage_id: BIOS
  theme: lumon
  duration: PT8S
  skippable: true
  next: ["02-os9-boot"]
  llm_context: /personas/01-mathieu-d/llm.txt
---

Texte de l'écran (affiché **avant** ses captures). Le body Markdown
décrit le contenu narratif de l'étape.
```

#### Preset & règles métier spécifiques

```ts
hyperfocale({ preset: 'screen' })  // collection 'screens', prefix /screens, dateRequired: false
```

| Règle | Description |
|-------|-------------|
| Tri | **`screen.order` ascendant** (dérogation au tri date desc §1.6, justifiée par la nature séquentielle). `date` absente n'empêche pas l'ordonnancement. |
| Navigation | Un adaptateur PEUT exposer la navigation `next`/`prev` comme un parcours guidé (boutons précédent/suivant, deep-linking par slug). |
| Balisage | Un adaptateur web DEVRAIT émettre du JSON-LD `schema.org/HowToStep` pour les écrans séquencés (`kind: boot`/`step`), ou `schema.org/WebPageElement` pour les écrans-pages. |
| Assistant LLM | `screen.llm_context` est un pointeur de contexte ; l'adaptateur PEUT le charger comme system prompt / base de connaissance d'un chat contextuel. Champ optionnel, ignoré sans erreur. |

---

### G.7 — Profil Portfolio (`portfolio`)

**Cas d'usage** : book de créatif, agence, studio, indépendant — présenter des réalisations livrées. L'atome est **un projet** : une réalisation, pour un commanditaire ou en propre, dont les visuels sont la trace.

> **Distinction avec la série canonique.** Une série documente un **corpus d'images** — les images *sont* le contenu. Un projet documente une **réalisation** dont les images sont la *preuve*. Un book de photographe reste donc une collection de séries ; un book de graphiste ou de développeur relève de `portfolio`.

#### Mapping du core

| Champ core | Sens dans le profil |
|------------|---------------------|
| `title` | Nom du projet |
| `date` | Date de livraison ou de mise en ligne — sert au tri. Optionnelle : un travail en cours ou un projet ancien non daté reste valide. |
| `description` | Accroche / pitch du projet |
| `cover` | Visuel principal (fallback : première image de `media/`) |
| `location` | Lieu de réalisation, si pertinent |
| `media/` | Visuels du projet : rendus, captures, photos de mise en situation, planches |

#### Bloc d'extension `portfolio:`

Tous les champs sont optionnels. Un adaptateur DOIT les ignorer sans erreur s'il ne les supporte pas.

| Clé | Type | Description |
|-----|------|-------------|
| `client` | `string` | Commanditaire |
| `role` | `string[]` | Rôles tenus (« direction artistique », « développement », « photographie ») |
| `discipline` | `string[]` | Champs d'intervention (« identité visuelle », « web », « édition », « motion ») |
| `team` | `string[]` | Collaborateurs, studio, agence |
| `year` | `number` | Année, quand `date` est absente et que seule l'année est connue |
| `status` | `string` | `delivered` (défaut) · `wip` · `concept` · `archived` |
| `url` | `string` (URL) | Projet en ligne |
| `repository` | `string` (URL) | Dépôt public, le cas échéant |
| `awards` | `string[]` | Distinctions |
| `tools` | `string[]` | Outils et technologies |
| `duration` | `string` | Durée en texte libre (« 6 semaines ») |
| `confidential` | `boolean` | Si `true`, l'adaptateur NE DOIT PAS rendre ni émettre `client` (voir *Règles*) |

#### Exemple

```yaml
---
title: "Identité visuelle — Librairie Ptyx"
date: 2026-03-14
description: "Refonte complète : logotype, signalétique, site"
cover: "./media/logotype.jpg"
draft: false
lang: fr
tags: [identite, edition]

portfolio:
  client: "Librairie Ptyx"
  role: ["direction artistique", "design graphique"]
  discipline: ["identité visuelle", "signalétique"]
  team: ["Studio Corbeau"]
  status: delivered
  url: "https://ptyx.example.com"
  tools: ["Illustrator", "Astro"]
  duration: "6 semaines"
---

Contexte, contraintes, parti pris. Le body s'affiche **avant** la galerie.
```

#### Preset & règles métier spécifiques

```ts
hyperfocale({ preset: 'portfolio' })  // collection 'portfolio', prefix /portfolio, dateRequired: false
```

| Règle | Description |
|-------|-------------|
| Tri | Date décroissante (§1.6). Les projets sans `date` se rangent après les projets datés, `portfolio.year` servant de clé secondaire. |
| Statut | Un adaptateur DEVRAIT distinguer visuellement `wip` et `concept` d'un projet `delivered`. Un projet `archived` reste publié (≠ `draft`). |
| Confidentialité | Si `confidential: true`, `portfolio.client` NE DOIT PAS être rendu ni émis dans le balisage. |
| Balisage | Un adaptateur web DEVRAIT émettre du JSON-LD `schema.org/CreativeWork` depuis `portfolio.*`. |

---

### G.8 — Profil Musique (`music`)

**Cas d'usage** : discographie d'artiste, catalogue de label, page de sortie. L'atome est **une sortie** : un album, un EP, un single ou une compilation.

#### Mapping du core

| Champ core | Sens dans le profil |
|------------|---------------------|
| `title` | Titre de la sortie |
| `date` | Date de sortie — sert au tri. Optionnelle : démos et sorties non datées restent valides. |
| `description` | Note d'intention, présentation |
| `cover` | Pochette (fallback : première image de `media/`) |
| `location` | Lieu d'enregistrement, si pertinent |
| `media/` | Pochette, verso, photos de studio, pages de livret |

#### Bloc d'extension `music:`

Tous les champs sont optionnels.

| Clé | Type | Description |
|-----|------|-------------|
| `artist` | `string` | Artiste principal |
| `album_type` | `string` | `album` · `ep` · `single` · `compilation` · `live` · `demo` |
| `label` | `string` | Label |
| `catalog_number` | `string` | Référence catalogue du label |
| `release_date` | `date` | Date de sortie, si `date` porte autre chose (réédition, enregistrement) |
| `formats` | `string[]` | `vinyl` · `cd` · `cassette` · `digital` |
| `genre` | `string[]` | Genres |
| `tracks` | `object[]` | `{ position, title, duration?, isrc? }` — voir la règle de tri |
| `duration` | `string` | Durée totale, ISO 8601 (`PT42M13S`) |
| `upc` | `string` | Code-barres |
| `credits` | `string[]` | Musiciens, production, mastering |
| `streaming` | `object` | URLs par plateforme (`{ bandcamp?, spotify?, apple? }`) |

> **Les pistes ne sont pas des contenus.** `music.tracks` est une liste de métadonnées, pas une arborescence : une sortie reste **un** dossier. Un coffret ou une intégrale qui justifie une page par disque relève du conteneur §1.8, chaque disque étant alors une sortie à part entière.

#### Exemple

```yaml
---
title: "Fragments"
date: 2026-05-02
description: "Second album, enregistré en deux sessions hivernales"
cover: "./media/pochette.jpg"
location: "Studio Nord, Lille"
lang: fr
tags: [ambient, drone]

music:
  artist: "Hélène Varn"
  album_type: album
  label: "Nord Records"
  catalog_number: "NR-042"
  formats: [vinyl, digital]
  genre: ["ambient", "drone"]
  duration: "PT42M13S"
  tracks:
    - { position: 1, title: "Seuil", duration: "PT7M04S" }
    - { position: 2, title: "Fragments", duration: "PT12M31S" }
  credits: ["Mastering : A. Rouvier"]
  streaming: { bandcamp: "https://helenevarn.bandcamp.com/album/fragments" }
---

Genèse du disque, intentions, matériel. Body avant galerie.
```

#### Preset & règles métier spécifiques

```ts
hyperfocale({ preset: 'music' })  // collection 'music', prefix /music, dateRequired: false
```

| Règle | Description |
|-------|-------------|
| Tri des sorties | Date décroissante (§1.6). `music.release_date` prime sur `date` s'il est présent. |
| Tri des pistes | `music.tracks` est rendu par `position` **ascendant**, jamais dans l'ordre du fichier ni alphabétique. |
| Balisage | Un adaptateur web DEVRAIT émettre du JSON-LD `schema.org/MusicAlbum`, chaque piste en `schema.org/MusicRecording`. |

---

### G.9 — Profil Catalogue (`catalog`)

**Cas d'usage** : catalogue de gamme, showroom, matériauthèque, fiches produit d'un fabricant. L'atome est **un produit**.

> **Hors périmètre.** Ce profil décrit un produit, pas une boutique : la spec ne définit ni panier, ni stock temps réel, ni paiement (§0 — « ce que cette spec NE définit PAS »). `availability` et `price` sont des métadonnées éditoriales, pas une source de vérité transactionnelle.

#### Mapping du core

| Champ core | Sens dans le profil |
|------------|---------------------|
| `title` | Nom du produit |
| `date` | Mise au catalogue — sert au tri. Optionnelle : un catalogue se range plus souvent par gamme que par date. |
| `description` | Accroche produit |
| `cover` | Visuel principal (fallback : première image de `media/`) |
| `location` | Lieu de fabrication, si revendiqué |
| `media/` | Photos produit, détails, plans, échantillons de matière, fiche technique (§1.9) |

#### Bloc d'extension `catalog:`

Tous les champs sont optionnels.

| Clé | Type | Description |
|-----|------|-------------|
| `sku` | `string` | Référence interne |
| `brand` | `string` | Marque |
| `category` | `string[]` | Catégories, du général au spécifique |
| `price` | `string` | Tarif en texte libre (« 240 € », « sur devis ») |
| `currency` | `string` | Code ISO 4217 |
| `availability` | `string` | `in_stock` · `out_of_stock` · `preorder` · `made_to_order` · `discontinued` |
| `materials` | `string[]` | Matériaux |
| `dimensions` | `object` | `{ width?, height?, depth?, unit }` |
| `weight` | `object` | `{ value, unit }` |
| `colors` | `string[]` | Coloris disponibles |
| `gtin` | `string` | Code-barres (EAN / UPC) |
| `url` | `string` (URL) | Fiche ou point de vente externe |
| `datasheet` | `string` | Nom d'un document joint de `media/` (§1.9) |

> **Synergie avec les documents joints (§1.9).** Une fiche technique PDF vit dans `media/` et se référence via `catalog.datasheet` ; elle est rendue par `<SeriesAttachments>` ou équivalent, après la galerie.

#### Exemple

```yaml
---
title: "Étagère Ligne — chêne massif"
description: "Étagère murale, trois plateaux, assemblage sans vis apparentes"
cover: "./media/etagere-face.jpg"
location: "Atelier de Roubaix"
lang: fr
tags: [mobilier, chene]

catalog:
  sku: "ETG-LIG-03"
  brand: "Atelier Ligne"
  category: ["mobilier", "rangement", "étagère"]
  price: "340 €"
  currency: EUR
  availability: made_to_order
  materials: ["chêne massif", "huile-cire"]
  dimensions: { width: 90, height: 32, depth: 22, unit: cm }
  weight: { value: 6.4, unit: kg }
  colors: ["naturel", "fumé"]
  datasheet: "fiche-technique.pdf"
---

Fabrication, finitions, entretien. Body avant galerie.
```

#### Preset & règles métier spécifiques

```ts
hyperfocale({ preset: 'catalog' })  // collection 'catalog', prefix /catalog, dateRequired: false
```

| Règle | Description |
|-------|-------------|
| Tri | Date décroissante par défaut (§1.6). Un adaptateur « catalogue » PEUT exposer un tri par `catalog.category` puis `title` alphabétique, plus pertinent pour une gamme. |
| Disponibilité | Un adaptateur DEVRAIT signaler `discontinued` et `out_of_stock`. Un produit arrêté reste publié (≠ `draft`) — le catalogue fait mémoire. |
| Prix | `catalog.price` est **informatif**. Un adaptateur NE DOIT PAS le présenter comme un prix transactionnel engageant. |
| Balisage | Un adaptateur web DEVRAIT émettre du JSON-LD `schema.org/Product`, `availability` mappé sur `schema.org/ItemAvailability`. |

---

### G.10 — Profil Presse (`press`)

**Cas d'usage** : revue de presse, retombées médias, communiqués. L'atome est **une parution** : un article publié dans un média, ou un communiqué émis.

#### Mapping du core

| Champ core | Sens dans le profil |
|------------|---------------------|
| `title` | Titre de la parution |
| `date` | Date de parution — **requise**, sert au tri. Une retombée sans date n'est pas exploitable. |
| `description` | Chapô ou résumé |
| `cover` | Une du média, capture de l'article (fallback : première image de `media/`) |
| `location` | Zone de diffusion, si pertinent |
| `media/` | Scans, captures d'écran, PDF de la parution (§1.9) |

#### Bloc d'extension `press:`

Tous les champs sont optionnels.

| Clé | Type | Description |
|-----|------|-------------|
| `publication` | `string` | Nom du média |
| `author` | `string` | Signature de l'article |
| `kind` | `string` | `article` · `interview` · `review` · `mention` · `broadcast` · `press_release` |
| `url` | `string` (URL) | Article en ligne |
| `archive_url` | `string` (URL) | Copie archivée, contre la disparition du lien |
| `issue` | `string` | Numéro ou édition |
| `page` | `string` | Pagination (« p. 34-36 ») |
| `language` | `string` | Langue de la parution, si différente de `lang` |
| `paywall` | `boolean` | L'article en ligne est-il payant |
| `excerpt` | `string` | Citation courte de la parution |
| `clipping` | `string` | Nom d'un document joint de `media/` (§1.9) |

> **Émis ou subi.** `kind: press_release` désigne un contenu **émis par soi** ; toutes les autres valeurs désignent une **retombée**, écrite par un tiers. Un adaptateur PEUT séparer les deux flux — ils ne se valent pas éditorialement.

#### Exemple

```yaml
---
title: "Le silence photographié"
date: 2026-04-18
description: "Portrait dans la rubrique Culture"
cover: "./media/une.jpg"
lang: fr
tags: [presse, portrait]

press:
  publication: "La Voix du Nord"
  author: "C. Delmas"
  kind: interview
  url: "https://lavoixdunord.example.com/le-silence-photographie"
  archive_url: "https://web.archive.org/web/2026/https://lavoixdunord.example.com/le-silence-photographie"
  issue: "n° 24 812"
  page: "p. 18"
  paywall: true
  excerpt: "Une écriture du vide qui refuse l'anecdote."
  clipping: "parution-2026-04-18.pdf"
---

Contexte de la parution. Body avant galerie.
```

#### Preset & règles métier spécifiques

```ts
hyperfocale({ preset: 'press' })  // collection 'press', prefix /press, dateRequired: true
```

| Règle | Description |
|-------|-------------|
| Tri | Date décroissante (§1.6) — la retombée la plus récente en premier. |
| Lien mort | Si `press.url` et `press.archive_url` sont tous deux présents, un adaptateur DEVRAIT exposer le second en secours. La presse en ligne disparaît. |
| Paywall | Un adaptateur DEVRAIT signaler `paywall: true` avant d'envoyer le lecteur sur un mur payant. |
| Citation | `press.excerpt` reste une **citation courte**, au sens du droit de citation. Un adaptateur NE DOIT PAS reproduire un article intégral dans le body sans droits. |
| Balisage | Un adaptateur web DEVRAIT émettre du JSON-LD `schema.org/NewsArticle` pour les retombées ; `press_release` relève de `schema.org/PressRelease`. |

---

### G.11 — Créer un nouveau profil

Pour proposer un profil supplémentaire (livre, lieu, produit e-commerce...), une PR contre cette annexe DOIT préciser :

1. **L'atome** et le cas d'usage.
2. **Le mapping du core** (sens de `title`/`date`/`cover`/`media`, `dateRequired` ou non).
3. **Le bloc d'extension namespacé** (clé unique, table de champs, tous optionnels — sauf les champs que le profil déclare requis explicitement, comme `screen.order` et `screen.kind`).
4. **Le vocabulaire externe** d'alignement (schema.org ou équivalent).
5. **Le preset d'adaptateur** (collection, prefix) — dans le respect des contraintes §2.0.1.
6. La démonstration que les **invariants §0** restent satisfaits.

Un profil décrit un contenu **publié** : un travail en cours, avec son suivi, relève d'Hyperfocus et non d'un profil.

Un profil ne DOIT jamais : renommer un champ core, modifier le slug regex, supprimer une obligation du contrat d'adaptateur (§2.0), ou exiger une récursion dans `media/`.

---

### G.12 — Profil Projet : passé dans Hyperfocus *(introduit v2.11, retiré en v2.14)*

Le profil Projet décrivait un dossier de travail — un projet photo suivi à la source, avec ses originaux, son client et ses échéances. Ce n'est pas un contenu publié : il relève d'**Hyperfocus** ([`spec-hyperfocus.md`](https://github.com/izo/hyperfocus/blob/main/spec-hyperfocus.md)), qui découle de cette spec.

| Ce que décrivait G.12 | Où le trouver |
|---|---|
| Le bloc `project:` et ses champs | Hyperfocus §2.2 |
| Les statuts | Hyperfocus §2.3 (les quatre de G.12, plus `en-pause` et `abandonne`) |
| Le nom du dossier, le titre, `date` | Hyperfocus §1.3, §1.4, §2.1 |
| La publication par export | Hyperfocus §5 |
| Les règles d'un outil de gestion | Hyperfocus §4 |
| Migrer un dossier G.12 | Hyperfocus §7 : ajouter `type: project` |

**Ce qui reste normatif ici**, parce que les lecteurs et la publication en ont besoin :

- les **originaux** (§1.9) : un lecteur les ignore, la liste fermée est dans cette spec ;
- la **projection publiable** et la garde (§4.11), qui retirent les originaux d'un snapshot — mais pas le contenu de l'`index.md` ;
- la règle qu'**un dossier de travail ne se publie jamais directement** : il se publie par export ;
- la valeur `type: project`, réservée à Hyperfocus (§1.3).

Un dossier G.12 existant reste lisible par Hyperfocus : c'est un projet auquel il manque `type: project`. Le corpus `fixtures/ingestion/corpora/originals/` en reste le témoin pour la couche 4 : un dossier de travail avec RAW, sidecars et JPEG, tel que la garde le traite.

---

### G.13 — Profil Livraison (`delivery`) *(introduit v2.18)*

**Cas d'usage** : remise d'un travail à son destinataire — un mariage, une commande, un reportage. L'atome est **une série livrée** : une série que le client consulte, dont il note les photos, et qu'il télécharge.

> **Un profil qui s'ajoute.** Les profils G.1 à G.10 déclinent le squelette pour un autre type de contenu. Livraison ne décrit pas un type de contenu : il s'ajoute à une série — ou au contenu d'un autre profil — sans en changer le core, la galerie ni la route. Il n'a donc ni preset, ni prefix, ni collection à lui (§2.0.1).

> **Contrôle d'accès.** Une livraison suppose un contrôle d'accès, et c'est **le site** qui le fournit : le format n'en définit aucun. `private` reste une extension de site (§0.5, §1.12, §4.11) ; ce profil y renvoie sans la promouvoir ni la redéfinir. Sans contrôle d'accès, une série qui porte `delivery:` est une série publique comme une autre, et son sondage est ouvert à qui la trouve.

#### Mapping du core

| Champ core | Sens dans le profil |
|------------|---------------------|
| `title` | Nom de la livraison — celui de la série |
| `date` | Celle de la série ; requise ou non selon sa collection (§1.3). Le profil ne change pas `dateRequired`. |
| `description` | Mot d'accompagnement court |
| `cover` | Inchangé (fallback : première image de la galerie) |
| `media/` | Les images livrées : ce sont elles que le client note, et elles que l'archive contient |

#### Bloc d'extension `delivery:`

Deux champs, tous deux optionnels. Un adaptateur DOIT les ignorer sans erreur s'il ne les supporte pas.

| Clé | Type | Description |
|-----|------|-------------|
| `download` | `boolean` | `true` = la série se télécharge en archive. Défaut : `false`. |
| `poll` | `boolean` | `true` = le client doit noter les photos (voir *Sondage*). Défaut : `false`. |

| Règle | Description |
|-------|-------------|
| Absent vaut `false` | Un bloc `delivery:` absent, une clé absente ou une clé de valeur `null` valent `false`. |
| Booléens stricts | Les valeurs sont des booléens YAML, comme `private` (§1.12). Une valeur présente qui n'en est pas un — `"true"`, `yes`, `1` — est une erreur : un adaptateur qui honore le profil n'expose alors **aucun téléchargement** pour cette série, et un outil qui lint DEVRAIT la signaler (Annexe A). Dans le doute, rien ne sort. La couche 4 ne valide pas le bloc (règles communes). |
| Champs indépendants | `download` seul : l'archive est offerte sans sondage. `poll` seul : le sondage est recueilli, aucune archive n'est produite. Les deux : l'archive ne s'ouvre qu'après le sondage (*Règle de téléchargement*). |
| Contenu de l'archive | L'archive contient au moins les images de la galerie. Son format, son nom et ce qu'elle porte en plus appartiennent à l'adaptateur ; elle ne contient jamais d'original (§1.9) ni de donnée de retour (§1.12). |
| Téléchargement | Dans ce profil, *téléchargement* désigne l'archive de `delivery.download` **et** tout autre moyen que le site attache à la série pour en remettre les fichiers en bloc (un lien de livraison externe, par exemple). L'affichage de la galerie n'en est pas un. |

#### Exemple

```yaml
---
title: "Mariage — Élise & Tom"
date: 2026-06-20
description: "Votre reportage complet. Notez les photos, puis téléchargez-les."
cover: "./media/01.jpg"
private: true              # extension du site, pas du profil : son contrôle d'accès

delivery:
  download: true
  poll: true
---

Un mot pour le client. Le body s'affiche **avant** la galerie.
```

#### Sondage

Le sondage demande au client une note pour chacune des photos livrées. Il n'a qu'une forme.

| Règle | Description |
|-------|-------------|
| Échelle fixe | Une note est un **entier de 1 à 5**, 5 étant la meilleure. Ni zéro, ni demi-note, ni « sans avis ». L'échelle ne se règle ni par série, ni par site, ni par adaptateur. |
| Une note par image, toutes requises | Une réponse porte une note pour **chaque** image de la galerie de la série, et rien d'autre. La galerie est celle de §1.6, entière — toutes ses pages, dans son ordre (§1.5.1 pour un manifeste) : ni les posters d'embeds (§1.11), ni les documents joints, ni les originaux (§1.9) n'en font partie. Une réponse à laquelle il manque une image, ou qui en note une qui n'est pas dans la galerie, est invalide en entier. |
| Identifiant d'une note | Le champ `file` : le **chemin du média relatif au dossier de la série**, sans `./` initial, en NFC — `media/01.jpg`. C'est le chemin par lequel la galerie désigne déjà l'image : celui de l'entrée du snapshot (§4.5) privé du chemin de la série, et celui auquel se résout une entrée relative de `images:` ou d'`images.json` (§1.5.1 ; §4.10, règle 9). Une entrée absolue du manifeste qui correspond à un fichier de la série au sens de la règle 10 de §4.10 (`/content/<chemin de la série>/media/01.jpg`) a pour identifiant ce chemin relatif (`media/01.jpg`). Une image purement distante, que rien ne rattache à un fichier de la série, a pour identifiant son URL telle qu'écrite. L'identifiant se compare octet à octet, casse comprise. |
| Identifiants distincts | Les identifiants d'une galerie sont distincts. Si deux images ont le même, le sondage n'est pas réalisable : l'état est illisible (*Règle de téléchargement*). |
| Une réponse par série | Il y a **une** réponse par série, sans identité de répondant : ni nom, ni adresse, ni identifiant de session n'y figurent. Le site sait seulement que la personne a franchi son contrôle d'accès. |
| Nouvel envoi | Un nouvel envoi **remplace** le précédent, en entier ; il n'y a ni fusion ni historique. Il **conserve la date du premier** (`submitted_at`) et pose celle du dernier (`updated_at`). |
| Validation côté serveur | Un adaptateur qui recueille une réponse la valide côté serveur, contre la galerie qu'il connaît lui-même, avant de l'enregistrer : tout ou rien. Ce qu'un navigateur a contrôlé ne compte pas (§1.12, *Données de retour*). |
| Série sans image | Une série `delivery.poll: true` dont la galerie est vide ne peut recevoir aucune réponse : son téléchargement reste fermé. Un outil qui lint DEVRAIT le signaler. |
| Galerie modifiée après coup | Une réponse enregistrée le reste si la galerie change ensuite. La règle de téléchargement porte sur l'existence d'une réponse, pas sur sa concordance avec la galerie du jour ; un site PEUT redemander le sondage en retirant la réponse. |

#### Document de réponse (v1)

Une réponse est un document JSON, en UTF-8. Cette forme est **normative** : c'est celle qu'un serveur enregistre et celle qui se dépose dans la source, à `_responses/<chemin de la série>/poll.json` (§4.2).

```json
{
  "version": 1,
  "series": "series/mariage-2026",
  "submitted_at": "2026-06-25T09:12:00.000Z",
  "updated_at": "2026-06-26T18:40:00.000Z",
  "scores": [
    { "file": "media/01.jpg", "score": 4 },
    { "file": "media/02.jpg", "score": 2 }
  ]
}
```

| Champ | Requis | Règle |
|---|---|---|
| `version` | oui | `1`. Un lecteur DOIT refuser une version qu'il ne connaît pas : le document est alors illisible. |
| `series` | oui | Chemin du dossier de la série relatif à la racine du corpus (§1.2, §4.1) — le `<chemin de la série>` de son emplacement dans `_responses/`. |
| `submitted_at` | oui | Date et heure du **premier** envoi, ISO 8601 en UTC, suffixe `Z`. |
| `updated_at` | oui | Date et heure du **dernier** envoi, même forme. Égale à `submitted_at` tant que la réponse n'a pas été remplacée. |
| `scores` | oui | Tableau non vide d'objets `{ "file", "score" }`, **dans l'ordre de la galerie** : `file` est l'identifiant de l'image (chaîne), `score` un entier de 1 à 5. |

Un document est **illisible** s'il n'est pas du JSON, si sa racine n'est pas un objet, si `version` ne vaut pas `1`, ou si un champ requis manque ou n'a pas le type et les valeurs ci-dessus. Champs inconnus : un lecteur les ignore ; un écrivain n'en crée pas hors préfixe `x-`.

#### Règle de téléchargement

| Règle | Description |
|-------|-------------|
| Refus côté serveur | Un adaptateur qui honore `delivery.poll` DOIT **refuser le téléchargement** d'une série `delivery.poll: true` tant qu'aucune réponse n'est enregistrée pour elle. Le refus se décide **côté serveur**, à chaque demande, sur l'état que le serveur détient : masquer un bouton, ou tenir l'adresse de l'archive secrète, n'est pas un refus. |
| Échec fermé | Si l'état est **illisible** — stockage injoignable, document illisible, série ou galerie que le serveur ne sait pas résoudre, `delivery.poll` non booléen —, l'adaptateur DOIT refuser le téléchargement. Jamais d'ouverture par défaut. |
| En plus du contrôle d'accès | La règle s'ajoute au contrôle d'accès du site, elle ne le remplace pas : qui n'a pas accès à la série n'a accès ni au sondage, ni à l'archive, ni à la réponse. |
| Adaptateur sans serveur | Un adaptateur sans serveur — un build statique pur — ne peut ni recueillir une réponse ni refuser une demande. Il NE DOIT PAS exposer le téléchargement d'une série `delivery.poll: true` : ni archive produite au build, ni lien de livraison rendu. Il PEUT ignorer le profil entièrement. |
| La réponse ne se publie pas | Une réponse n'est jamais un contenu : aucune page, aucun flux, aucune sortie de build ne la porte (§1.12). Le serveur la garde dans un stockage qu'aucune URL publique ne sert ; un outil la dépose dans la source sous `_responses/` (§4.2). |

#### Preset & règles métier spécifiques

Pas de preset : le profil se lit dans le frontmatter de toute série, quelle que soit sa collection.

| Règle | Description |
|-------|-------------|
| Tri, routes, galerie | Inchangés : ceux de la série (§1.6). |
| Composant | Le sondage se rend par `SeriesPoll` ou équivalent (§3.1), avec les interactions de §3.3. |
| Balisage | Aucun : une livraison n'est pas un contenu public. Un adaptateur NE DOIT PAS émettre de JSON-LD, de flux ni de sitemap à partir de `delivery.*` ou d'une réponse. C'est pourquoi le profil ne s'aligne sur aucun vocabulaire externe (règles communes : DEVRAIT). |
| Invariants §0 | Body avant galerie, tri de `media/`, `cover`, `draft`, passthrough : inchangés. Le profil n'ajoute aucun fichier au dossier de la série — une réponse vit hors d'elle. |

#### Compatibilité

`delivery` est un bloc nouveau. Un adaptateur qui ne le connaît pas le traite en champ inconnu (passthrough §1.3) : il rend une série ordinaire, sans archive ni sondage — et **sans contrôle d'accès** s'il ignore aussi l'extension du site qui le porte. Un corpus de livraison ne se confie donc qu'à un site qui protège ses séries. Un outil d'ingestion antérieur à la v2.18 n'exclut pas `_responses/` (§4.2) : il publierait les réponses déposées dans la source.

Le site `mathieu-drouet.com`, dont ce profil est issu, écrivait `download: true` et `poll: true` à la racine du frontmatter ; il emploie désormais le bloc `delivery:` et ne garde à la racine que `download: true`, pour ses séries publiques (§0.5). Cette forme lui est propre : elle n'est pas une variante admise du profil, et un adaptateur n'a pas à la lire.

---

## Changelog

### 2.20-draft — 2026-12-27

Aucun fichier ne disait où un site lit ses séries : la spec acceptait toute profondeur, et chaque outil inventait sa règle — une application écrivait à la racine du corpus, un site copiait la série sans la rendre nulle part, un autre refusait alors toute la publication. Décisions du propriétaire du 2026-12-27 : un fichier dans le corpus, les dossiers en `_` jamais publiés, un dossier mal rangé écarté avec un avertissement.

#### Arborescences : racines, noms, dossiers réservés, pages (§0, §0.5, §1.2, §1.6, §1.10, §1.13, §1.14, §2.0, §4.2, §4.10, §4.11, Annexe A)

**Ajouts** :
- **§1.13 (*Racines du corpus*)** : `hyperfocale.json` (`version`, `roots[].path`, `roots[].kind` `series` / `pages` / `other`, `reserved`), lecture sans repli silencieux, écriture dans une racine `series`, repli sans fichier, dossiers hors racines non publiés.
- **§1.14 (*Pages*)** : fichiers `.md` d'une racine `pages`, ni série ni rubrique.
- **§1.2 (*Noms de dossier*)** : écriture des segments de rangement, dossiers non publiés, noms réservés (`media`, `page`, `_*`, `reserved`), rangements proposés à la création.
- **§1.10** : une rubrique vide est permise, sans lien obligé vers elle.
- **§4.2** : tout dossier en `_`, `node_modules` et `__MACOSX` exclus, à toute profondeur.
- **§4.10** : `roots-invalid` (error) ; `entry-outside-roots`, `segment-invalid`, `index-name-invalid`, `conflicted-copy` (warning) ; règles 19 à 22.
- **§4.11** : la projection publiable écarte les dossiers hors racines ; les séries supprimées et `guard-snapshot-empty` se jugent sur cette projection, et `guard-snapshot-empty` se lève aussi quand les racines écartent tous les dossiers porteurs.
- **§4.10, *Contrôles de sécurité*** : `index-mdx-forbidden`, `attachment-active-content`, `url-scheme-forbidden`, `reference-unsafe`, `private-type-invalid`, `private-key-suspect`, `gps-precision-excessive` (et l'illisibilité qui les rendrait aveugles) portent sur tout ce qui est publié, quelle que soit la racine ; sous une racine `pages`, tout `.md` est lu pour eux, index ou non (`pages/bio.md`), sans qu'aucune règle de format s'y applique.
- **§0.5** : version du plugin de `laurenceguenoun.com` corrigée.

**Décisions normatives** :
- **Un fichier plutôt qu'une déduction.** Écartée : déduire les racines des dossiers existants, qui laisse un site neuf à deviner.
- **Écarter plutôt que tout bloquer.** Une série mal rangée ne retient pas les autres ; elle est nommée dans le rapport. Écarté aussi : se taire.
- **`_` sur les dossiers seulement**, à toute profondeur. Écartée : une liste d'exclusions par site, que chaque outil devait connaître.
- **Avertir, sans bloquer**, pour un segment, un nom ou une copie de conflit : ces formes existent dans des corpus publiés.
- **Les racines de validation configurées par un consommateur gardent la main** sur le format jugé ; le fichier les remplace quand il n'y en a pas, et commande toujours `entry-outside-roots` et `segment-invalid`.
- **La sécurité ne se range pas par racine.** Écarté : limiter les contrôles de §1.12 aux racines jugées — `pages`, `other` et les dossiers hors racines sont publiés, un fichier y aurait échappé à tout contrôle, alors que la racine `""` par défaut le voyait. Écarté aussi : ne lire sous une racine `pages` que les fichiers index, qui laissait `pages/bio.md` — la forme ordinaire d'une page — sans aucun contrôle.
- **La garde compte ce qui sort de la production**, pas ce qui sort de la source : compté sur `target`, un `hyperfocale.json` qui oublie une racine retirait ses séries sans jamais atteindre `maxDeletedSeries`. Et parce qu'un petit corpus reste sous ce seuil et que ses pages survivent, la perte de tous les dossiers porteurs suffit à `guard-snapshot-empty`.

**Rupture assumée** : un dossier en `_` (ou `node_modules`, `__MACOSX`) qui était publié sort du snapshot — supprimé de la production au diff suivant, sous la garde de §4.11 —, et un snapshot qui en porte encore une entrée est invalide (`entry-path-invalid`). Cela vaut aussi pour `_responses` ailleurs qu'à la racine, que la 2.18 publiait.

**Fixtures** : famille `roots/` (lecture du fichier, dossiers écartés, noms et emplacement à l'écriture) ; corpus `galleries`, `security-roots` (contrôles de sécurité hors des racines `series`, pages qui ne sont pas des index, `media/index.md`) et un corpus `invalid-<code>` par nouveau code, avec leurs snapshots et validations ; `guard/roots-deletion.json`, `guard/roots-empty.json` et `guard/roots-empty-pages.json` ; `validation/conflicted-copy-folder.json` ; `paths/folders.json` et `providers/folders.json`. **Modifiées** : `paths/responses.json`, `providers/responses.json`, `validation/responses-in-snapshot.json`. Une fixture de validation dont le corpus porte un `hyperfocale.json` n'a pas de champ `roots`.

### 2.19-draft — 2026-12-27

La v1 de l'écosystème prend iCloud Drive comme source éditoriale (décision du propriétaire) ; Dropbox vient ensuite, WebDAV et kDrive se précisent. Jusqu'ici la couche 4 ne décrivait iCloud que lu par une application, et rien ne disait ce qu'un runner doit faire d'un dossier synchronisé, ni ce qui arrive quand un site change de source.

#### Dossier synchronisé, changement de provider, WebDAV et kDrive (§0.5, §4.0, §4.2, §4.4, §4.7, §4.8, §4.13)

**Ajouts** :
- **§4.8 (*Dossier synchronisé lu sur un filesystem*)** : matérialisation ou `placeholder`, marqueur iCloud `.<nom>.icloud` lu comme `<nom>` avant les exclusions, dossier illisible (`complete: false`) et racine absente (pas d'ingestion), quiétude par deux relevés identiques, pas d'`identity` instable, conflits invisibles documentés ; capacités de référence. §4.2 y renvoie.
- **§4.7 (*Changer de provider*)** : diff vide quand un algorithme est partagé et les octets sont les mêmes, `hash-incomparable` sinon ; ancienne source intacte, un seul geste, jamais deux sources actives.
- **§4.0** : redirections sans identifiants vers un autre hôte ou port ; dossier illisible ou taille inconnue : `complete: false` ; mot de passe d'application (DEVRAIT).
- **§4.4** : un ETag faible vaut absent ; sans hash fourni, hacher les octets (toutes les entrées non originales) ou laisser `entry-hash-missing`.
- **§4.13** (non normatif) : WebDAV complété ; projection kDrive (dossier local ou WebDAV) ; l'application Dropbox appartient à celui qui exploite le site ; iCloud Drive renvoie au dossier synchronisé.

**Décisions normatives** :
- **Aucun provider n'est normatif.** Le choix d'iCloud Drive pour la v1 est une décision de produit : le contrat reste celui des providers.
- **`placeholder` plutôt qu'omission.** Écartées : omettre un fichier non téléchargé (lu comme une suppression) ; le hacher comme vide (lu comme une modification vers un fichier vide, et publié). Écartée aussi : exiger la matérialisation, qu'un runner hors ligne ne peut pas garantir.
- **Le marqueur iCloud se traduit dans le provider**, pas dans les exclusions de §4.2 : un snapshot qui porte `.photo.jpg.icloud` reste invalide (`entry-path-invalid`). La règle vaut pour tout provider filesystem, qui n'a pas à deviner d'où vient le dossier, et pour les fixtures.
- **Quiétude par deux relevés.** Écartée : un simple délai d'attente, qui ne constate rien.
- **Un seul geste, une seule source active.** Écartés : la lecture de deux sources et leur fusion, ou le repli automatique sur l'ancienne, qui republierait un état périmé.
- **ETag faible ignoré.** Écarté : l'enregistrer tel quel, qui donnerait « inchangé » à des octets différents. Écartée aussi : un hash tiré de la taille et de la date.

**Rupture assumée** : un fichier réellement nommé `.<nom>.icloud`, jusqu'ici exclu comme tout fichier à point, devient l'entrée `<nom>` en `placeholder` et bloque la publication. Un outil WebDAV qui enregistrait un ETag faible change d'`id`, et son premier diff peut donner `hash-incomparable`.

**Fixtures** : `providers/icloud.json`, avec un champ facultatif `expected.placeholders` ; `diff/provider-change.json` (base `dropbox` avec `identity`, cible `sha256` et `dropbox` sans : changeset vide). La propriété de recomposition `apply(base, diff)` se compare sur `path`, `kind` et `size` pour ce cas comme pour `hash-preference` : un test qui ne nommait que celui-ci doit l'ajouter. Les autres fixtures sont inchangées ; les règles WebDAV et de quiétude dépendent d'un serveur ou de la plateforme et n'en ont pas.

### 2.18-draft — 2026-11-18

Livrer une série à un client, et retrouver sa réponse dans la source. Le site `mathieu-drouet.com` a écrit la fonctionnalité avant la spec (ADR-018 de `izo/mdr-monorepo`) : une série privée dont le client note chaque photo, et dont l'archive ne se télécharge qu'ensuite. Deux choses y manquaient au format — un vocabulaire pour la livraison, et une place dans la source pour ce qui en revient. Sans elles, le CMS et le plugin auraient chacun inventé les leurs.

#### Profil Livraison (`delivery`) et sondage (§0.5, §2.0.1, §3.1, §3.2, §3.3, Annexe A, G.13) — [#62](https://github.com/izo/hyperfocale-spec/issues/62)

**Ajouts** :
- **G.13 — Livraison** (`delivery`) : bloc `delivery:` à deux booléens, `download` (la série se télécharge en archive) et `poll` (le client doit noter les photos) ; absents, ils valent `false`. Le profil s'ajoute à une série : ni preset, ni prefix, ni vocabulaire externe. Vue d'ensemble de l'annexe et §2.0.1 complétés ; G.12 garde son numéro de renvoi.
- **Sondage** : échelle fixe, entiers de 1 à 5 ; une note pour chaque image de la galerie, toutes requises, rien d'autre ; identifiant = chemin du média relatif au dossier de la série (`media/01.jpg`) ; une réponse par série, sans identité de répondant ; un nouvel envoi remplace le précédent et conserve la date du premier.
- **Document de réponse v1**, normatif : `version`, `series`, `submitted_at`, `updated_at`, `scores` dans l'ordre de la galerie.
- **Règle de téléchargement** : un adaptateur qui honore `delivery.poll` DOIT refuser le téléchargement, côté serveur, tant qu'aucune réponse n'est enregistrée, et DOIT échouer fermé si l'état est illisible. Un adaptateur sans serveur NE DOIT PAS exposer le téléchargement d'une telle série ; il PEUT ignorer le profil.
- **§3.1, §3.2, §3.3** : composant `SeriesPoll`, types `PollScore` et `PollResponse`, interactions requises — une note par image, envoi impossible tant qu'il en manque, rien n'est envoyé avant l'action explicite d'envoi, tout au clavier.
- Annexe A : booléens de `delivery`, galerie non vide pour un sondage.
- §0.5 : le site `mathieu-drouet.com` écrit `download` et `poll` à la racine du frontmatter — extension en place, migration vers `delivery:` à venir, forme non normative.

**Décisions normatives** (prises par le propriétaire) :
- **Un profil d'Annexe G, hors noyau, et non des champs du core.** Écarté : `download` et `poll` dans le core. Une livraison suppose un serveur — pour recueillir une réponse, pour refuser une demande — qu'un adaptateur statique ne peut pas honorer ; un champ du core aurait créé une obligation que la moitié des adaptateurs ne peuvent pas tenir, ou qu'ils auraient « tenue » en exposant l'archive sans condition.
- **`private` reste une extension de site.** Le profil dit qu'une livraison suppose un contrôle d'accès fourni par le site, et renvoie à §0.5, §1.12 et §4.11. La promotion de `private` dans le core reste hors périmètre, comme en 2.17.
- **Échelle fixe, 1 à 5.** Écartée : une échelle réglable (bornes, pas, libellés par série ou par site). Deux réponses ne se compareraient plus, le document de réponse devrait porter son échelle, et chaque lecteur — CMS, tableur, export — devrait l'interpréter. Une échelle unique rend le document lisible sans la série.
- **Toutes les images, sinon rien.** Une réponse partielle n'est pas enregistrée : la condition du téléchargement serait sinon « au moins une note », ce qui ne dit rien du travail demandé au client.
- **Une réponse par série, sans identité.** Le format ne définit pas de compte : le contrôle d'accès du site est la seule chose qui sépare un client d'un autre.
- **Refus côté serveur, échec fermé.** Un bouton masqué n'est pas un refus ; un stockage injoignable n'ouvre rien.
- **Numéro G.13.** G.12 reste un renvoi vers Hyperfocus et n'est pas réutilisé ; G.11 (« Créer un nouveau profil ») ne bouge pas, pour ne casser aucun renvoi.

**Fixtures** : aucune pour le profil — la couche 4 ne valide pas les blocs de l'Annexe G, et le sondage relève d'un serveur. Le corpus `responses` porte un bloc `delivery:` et vérifie qu'il ne produit aucun diagnostic.

#### Données de retour dans la source : `_responses/` (§0, §1.12, §2.0, §4.0, §4.2, §4.8, §4.13) — [#63](https://github.com/izo/hyperfocale-spec/issues/63)

**Ajouts** :
- **§4.2** : le dossier **`_responses/`**, à la racine du corpus, est réservé aux données de retour et **exclu par défaut**, au même rang que les segments commençant par `.` — jamais dans un snapshot, jamais dans `publishable()`. Emplacement d'une réponse : `_responses/<chemin de la série>/poll.json` (document v1) ; un outil PEUT déposer à côté un rendu lisible, `poll.md`.
- **Contrat d'écriture (§4.2)** : un outil n'écrit dans la source que sous `_responses/`, jamais dans une série ; écriture atomique quand le provider le permet ; un chemin qui traverse un lien symbolique est refusé (§4.0) ; l'enregistrement d'une réponse par le serveur ne contacte pas le provider (invariant 2).
- **§4.8 (*Écriture de retour*)** : elle demande `localWrite` ou `remoteWrite` ; son absence ne dégrade que le retour, jamais la publication ; une écriture sous `_responses/` ne constitue pas un changement de la source — un lot qui ne porte que des chemins exclus ne déclenche rien. Reconstruction d'un snapshot : un changement sur un chemin exclu n'entre pas dans `Δ`.
- **§4.0 (*Portée minimale*)** : la lecture seule reste la règle de l'ingestion ; seule exception, l'outil qui dépose des retours demande l'écriture et n'écrit que sous `_responses/`. §4.13 : projection Dropbox (`files.content.write`), non normative.
- **§1.12 (*Données de retour*)** : une réponse est une donnée du client, jamais un contenu publiable, jamais dans une sortie de build ; un lecteur ne parcourt, ne rend ni ne copie `_responses/`. §0 (règles invariantes) et §2.0 (obligation *Ne pas publier les données de retour*, conformité v2.18) alignés.

**Décisions normatives** :
- **Exclusion par défaut, pas recommandée.** Une exclusion « recommandée » (§4.2, v2.17) est au choix du consommateur : un outil qui ne l'aurait pas configurée publierait les réponses de clients. Celle-ci ne se configure pas et ne se lève pas.
- **Racine seulement.** Seul le premier segment du chemin compte. Écarté : réserver le nom à tout niveau, qui retirerait du snapshot, sans diagnostic, un dossier de série ou de rangement nommé ainsi, et rendrait l'exclusion dépendante du reste du chemin.
- **Casse ignorée** (minuscule simple de §4.1), à la différence de `Thumbs.db`. Sur une source insensible à la casse, une écriture vers `_responses/` atterrit dans un `_Responses` déjà créé à la main : une comparaison exacte publierait ce qu'il contient. Dans le doute, l'exclusion l'emporte.
- **Le nom `_responses/`.** Écarté : `_sondages/`, le nom qu'emploie le site d'origine. Il est français dans un format dont les noms réservés sont anglais (`media`, `index`, `images.json`), et il ne nomme qu'un cas : le dossier est fait pour les retours à venir, pas seulement les sondages. D'où `poll.json` **sous** un dossier par série, plutôt qu'un fichier par sondage à plat.
- **Le serveur n'écrit pas dans la source.** Écartée : l'écriture directe, par le serveur qui reçoit la réponse, dans la source éditoriale. Elle mettrait des identifiants du provider dans le runtime et un appel au provider dans une requête de visiteur, contre l'invariant 2 de §4.0 ; et la règle de téléchargement demande de toute façon un état que le serveur lit sans le provider. Le serveur garde la réponse, un outil hors requête la recopie.
- **JSON qui fait foi, Markdown facultatif.** `poll.json` est le document ; `poll.md` n'est qu'un rendu pour qui ouvre le dossier, que rien ne relit.
- **Un échec de retour ne bloque rien.** L'écriture de retour est hors du chemin de publication : ni diagnostic `error`, ni état `failed`.

**Rupture assumée** : un corpus qui portait un dossier `_responses/` à sa racine pour un autre usage le voit sortir du snapshot — donc supprimé de la production au diff suivant, sous la garde de §4.11. Aucun corpus connu n'est concerné. Un snapshot existant qui en porte des entrées devient invalide (`entry-path-invalid`).

**Écarts ouverts** (§0.5) : aucun dans le code — le plugin Astro et `mathieu-drouet.com` suivent la 2.18 depuis leur `main` du 2026-11-18. Restent la publication du plugin, le déploiement du site, puis le remplacement par le plugin des copies que le site garde.

**Fixtures** : corpus `responses` (un `_responses/…/poll.json` et son `poll.md` à côté d'une série de livraison) avec `snapshots/responses.json` — trois entrées, aucune sous `_responses/` — et `validation/responses.json`, sans diagnostic ; `paths/responses.json` (premier segment, casse, `_responsesX`, `a/_responses/x`, `_sondages`) ; `providers/responses.json` (énumération d'un filesystem) ; `validation/responses-in-snapshot.json` (`entry-path-invalid`). Les fixtures existantes sont inchangées. Aucune famille ne décrit un lot de changements d'un provider : la règle « ne déclenche rien » de §4.8 n'a pas de fixture propre, elle découle de l'exclusion (deux listings de part et d'autre d'une écriture de retour ont le même `id`).

### 2.17-draft — 2026-10-30

Durcissement issu de l'audit du 2026-10-29 (sécurité, coût imposé, fixtures) : la spec n'avait **aucun modèle de menace**, alors que sa raison d'être est de laisser des contributeurs non développeurs publier depuis un dossier partagé. Une seule version regroupe les correctifs de l'audit, détaillés ci-dessous au fil des issues.

#### Schémas d'URL et modèle de confiance (§0, §1.12, §2.1, §4.10, Annexe A) — SPEC-S-02, [#49](https://github.com/izo/hyperfocale-spec/issues/49)

- **§1.12 (nouveau)** : le contenu d'un corpus partagé n'est pas fiable ; les champs d'URL n'admettent que `http:`, `https:`, un chemin absolu au site ou un chemin relatif. `javascript:`, `data:`, `file:` et tout autre schéma sont refusés, ainsi que `//hôte` et les valeurs à caractère de contrôle. Contrat minimum d'un lecteur (§0, point 9) et invariants de §0 alignés.
- **§4.10** : nouveau diagnostic `url-scheme-forbidden` (error, règle 15) pour les champs d'URL du core, frontmatter et `images.json`.
- **§2.1** : l'exemple Zod n'utilise plus `z.url()`, qui accepte `javascript:`, `data:` et `file:` (mesuré avec Zod 4.6.7) et rejetait déjà les entrées relatives de §1.5.1.
- **Identifiants d'embed** : `id` borné à `^[A-Za-z0-9_-]{1,128}$` avant toute construction d'URL de lecture ; sinon repli sur le lien (la classe de défaut de plugin 0.18.2).

**Décisions normatives** : *liste blanche* plutôt qu'une liste noire de schémas dangereux (la liste noire oublie le suivant) ; `mailto:` refusé dans les champs du core, aucun n'en désigne un contact ; la valeur se lit telle qu'écrite, sans décodage, pour qu'aucun contournement par encodage ne passe le contrôle ; les champs des profils G restent hors de la validation de la couche 4 (règle commune de G) mais sous le contrôle du rendu.

**Fixtures** : corpus `invalid-url-scheme-forbidden` (deux fichiers fautifs, une série aux formes admises).

#### `index.mdx` interdit, rendu assaini (§0, §1.2, §1.12, §2.0, §4.3, §4.10, Annexe A) — SPEC-S-01, [#50](https://github.com/izo/hyperfocale-spec/issues/50)

- **`index.mdx` est interdit** : seul `index.md` (et `index.<lang>.md`) porte une série. Décision du propriétaire du 2026-10-29 ([Hyper-F#15](https://github.com/izo/Hyper-F/issues/15)), qui **remplace** la règle de la 2.15 (« `index.mdx` admis, `index.md` fait foi »). §1.2, §0 (invariants), §2.0 (contrat d'adaptateur) et l'Annexe A alignés.
- **§1.12** : un lecteur ne compile, n'évalue ni n'importe jamais un `.mdx` de corpus ; un outil qui écrit n'en crée pas ; le HTML rendu depuis le body est **assaini** (éléments exécutables, attributs `on…`, attributs d'URL hors liste blanche) ; les données injectées dans une page sont échappées selon leur contexte (la faille corrigée en 0.18.1 devient une règle).
- **§4.10** : nouveau diagnostic `index-mdx-forbidden` (error). `index.mdx` n'est plus un fichier index : il ne rend pas son dossier porteur, n'est jamais lu, et la règle 13 (type d'un dossier porteur) ne le consulte plus. §4.3 : il reste `content` (le snapshot décrit tout ce que la source contient).

**Décisions normatives** : *interdire* plutôt qu'exiger l'assainissement du MDX — un fichier MDX est du code, aucun filtre ne le rend inoffensif ; l'assainissement du Markdown s'ajoute quand même, car le HTML brut d'un body passe par le moteur de rendu ; *diagnostic d'erreur* plutôt qu'un fichier ignoré en silence, pour qu'un `index.mdx` déposé par erreur ne soit pas publié comme une page vide ; le diagnostic vaut dans toute racine de validation, `placeholder` et `conflict` compris (il ne dépend que du chemin).

**Fixtures** : corpus `invalid-index-mdx-forbidden` (`index.md` + `index.mdx`, `index.en.mdx`, `index.mdx` seul). Les validations existantes sont inchangées.

#### `private` strictement booléen (§1.12, §4.10, §4.11) — SPEC-S-04, [#51](https://github.com/izo/hyperfocale-spec/issues/51)

La confidentialité ne reposait que sur la frappe exacte d'un booléen dans un fichier édité à la main : `private: "true"`, `private: yes` ou une clé `Private` laissaient partir une série en public, sans diagnostic, notamment à la première publication (`base: null`, rien n'est lu).

- **§1.12 (Confidentialité)** : `private` est un booléen YAML ; toute autre valeur est une erreur, jamais un contenu public. Un site qui emploie `private` refuse de publier un contenu dont `private` n'est pas un booléen, ou le traite comme privé.
- **§4.10** : `private-type-invalid` (error) pour une valeur non booléenne, page de section et `index.<lang>.md` compris ; `private-key-suspect` (warning) pour une clé qui ne diffère de `private` que par la casse, des espaces, `_` ou `-`. `null` vaut absent, comme pour `type`, `date`, `cover`.
- **§4.11** : la garde ne lit pas un `private` non booléen comme un marqueur : une série privée dans `base` dont le `private` devient `"true"`, `yes`, `1` ou `Private` dans `target` est exposée. Le comportement de la garde ne change pas, la règle était déjà « booléen strict » ; elle est maintenant écrite et testée.

**Décisions normatives** : *erreur* plutôt qu'interprétation (`yes` est un booléen en YAML 1.1 et une chaîne en 1.2 : deux lecteurs divergeraient) ; *refus côté site* plutôt que « traiter comme public » ; clés quasi-homonymes en *warning*, car une clé `Private` n'est pas une erreur de format, seulement une protection qui n'en est pas une.

**Hors périmètre de cette version** (non décidé, à reprendre à part) : promouvoir `private` (ou `visibility`) dans le core avec un effet normatif sur le snapshot publié ; faire retirer `portfolio.client` du fichier publié par `confidential` (G.7), pas seulement du rendu.

**Fixtures** : corpus `invalid-private-type-invalid` et `invalid-private-key-suspect` ; garde `private-type-changed`.

#### Documents joints servis de façon isolée (§1.9, §1.12, §4.10, Annexe A) — SPEC-S-03, [#52](https://github.com/izo/hyperfocale-spec/issues/52)

`media/` accepte « tout type de fichier », donc `.html`, `.svg`, `.js` : classés `file`, proposés au téléchargement, et servis, sur `mathieu-drouet.com`, par le Worker depuis R2 — c'est-à-dire depuis l'origine du site. Un SVG ou un HTML déposé là s'exécutait sur cette origine, sans aucun diagnostic.

- **§1.12 (Documents joints)** : les fichiers de classe `file` se servent de façon **isolée** — soit depuis une origine distincte des pages et de l'API (sans cookie du site), soit avec `Content-Disposition: attachment`, `X-Content-Type-Options: nosniff` et `Content-Security-Policy: sandbox`. Les autres classes et les images se servent avec `nosniff` et un `Content-Type` déduit de l'extension, jamais du contenu. §1.9 renvoie à cette règle.
- **§4.10** : nouveau diagnostic `attachment-active-content` (warning, règle 16) pour une entrée `media` dont l'extension est dans la liste fermée `.html` `.htm` `.xhtml` `.svg` `.svgz` `.xml` `.xsl` `.xslt` `.js` `.mjs`.

**Décisions normatives** : *service isolé exigé* plutôt qu'un diagnostic seul, car l'exposition est une propriété du service, pas du fichier ; *deux voies* (origine distincte ou trio d'en-têtes) plutôt qu'une, pour ne pas imposer un second domaine à un petit site ; *warning* et non erreur à l'ingestion, parce qu'un `.svg` joint peut être légitime tant que le service est isolé ; `.xml` est dans la liste (XHTML, XSLT) ; les PDF, vidéos et audios peuvent rester en ligne.

**Fixtures** : corpus `invalid-attachment-active-content` (`.svg`, `.HTML`, `.JS` ; un PDF sain).

#### Liens symboliques et références hors racine (§1.12, §4.0, §4.10, Annexe A) — SPEC-S-05 et SPEC-S-06, [#53](https://github.com/izo/hyperfocale-spec/issues/53)

- **Liens symboliques (S-05)** : la spec n'en disait rien. §4.0 (*Exigences des providers*, nouveau) : un provider filesystem NE DOIT PAS suivre un lien symbolique, il l'ignore et le signale par `entry-symlink` (warning, produit par le provider à l'énumération). Un lien vers l'extérieur ajoutait au snapshot, classé `media` et envoyé en stockage objet, un fichier que personne n'avait décidé de publier ; une boucle rendait le parcours infini.
- **Références hors racine (S-06)** : la borne de la règle 9 ne valait que pour l'outil qui valide. §1.12 (*Références de fichiers*) la généralise : toute référence relative résolue reste sous `<content-root>`, pour tout lecteur, adaptateur ou exporter, à la lecture comme à la copie ; `\`, caractères de contrôle et `%2e` `%2f` `%5c` sont refusés, la comparaison se fait sans décodage. §4.10 : nouveau diagnostic `reference-unsafe` (error, règle 17), qui remplace `cover-not-found` / `attachment-not-found` pour une telle référence ; `embeds[].poster` et les entrées relatives de `images:` et `images.json` sont désormais contrôlés.

**Décisions normatives** : *ignorer et signaler* un lien plutôt que le suivre dans le corpus ou échouer l'ingestion (un lien vers un fichier du corpus n'apporte rien : le fichier est déjà listé) ; *erreur* pour `reference-unsafe` (une tentative de sortie de la racine n'est pas un fichier manquant) ; un seul diagnostic par valeur fautive, pour qu'une référence non sûre ne soit pas aussi « introuvable ».

**Écart de comportement** : la règle 9 disait seulement qu'une résolution hors racine « n'aboutit pas » ; la lecture naturelle de la règle 9 donnait `cover-not-found` ou `attachment-not-found`. Aucune fixture antérieure n'exerçait ce cas.

**Fixtures** : corpus `invalid-reference-unsafe` ; `providers/symlink.json` (cas créé par le test : un dépôt ne conserve pas les liens de façon portable), nouveau dossier `fixtures/ingestion/providers/`.

#### Bornes de lecture et seuils actifs par défaut (§1.12, §4.10, §4.11) — SPEC-S-07, [#54](https://github.com/izo/hyperfocale-spec/issues/54)

Un frontmatter de 359 octets (dix niveaux d'alias de neuf éléments) est accepté en 6 ms par `js-yaml` 5.5.0, dépendance du plugin, puis ne se sérialise plus en 100 s ; `yaml` 2.9.1 le refuse. La spec ne bornait ni les alias, ni la profondeur, ni la taille, et les gardes à seuil étaient inactives par défaut : un contributeur pouvait faire boucler un runner non surveillé.

- **§1.12 (Bornes de lecture)** : fichier index ou `images.json` ≤ 1 Mio (jamais lu au-delà, d'après la `size` du snapshot), profondeur ≤ 32 collections, ≤ 100 000 nœuds après expansion des alias, alias circulaire refusé. Une implémentation peut être plus stricte, jamais plus large. Le YAML est mesuré avant d'être converti.
- **§4.10** : règles 4 et 6 — un dépassement produit `frontmatter-invalid` ou `images-json-invalid` (pas de nouveau code : le fichier est illisible).
- **§4.11** : **un seuil absent prend sa valeur par défaut** — `maxDeletedSeries` 10, `maxDeletedMediaRatio` 0,25, `maxMovedSeries` 10, `maxFileBytes` 1 Mio pour `content` et `derived` — et se désactive par `null`. Jusqu'ici les gardes à seuil étaient inactives sans seuil.

**Décisions normatives** : une borne *sur le nombre de nœuds développés* plutôt que sur le nombre d'alias (la bombe de l'audit n'a que 90 alias, sous la limite de 100 proposée) ; pas de plafond par défaut pour `media` et `other`, leur poids dépendant de l'usage ; les défauts reprennent la borne de lecture pour `content` et `derived`, afin qu'un fichier illisible soit aussi hors garde ; `null` pour désactiver, car « absent » doit vouloir dire « défaut ».

**Rupture assumée** : un consommateur qui n'avait fixé aucun seuil voit maintenant `guard-mass-deletion`, `guard-mass-move` ou `guard-oversize` apparaître sur des volumes que la spec ne bornait pas. Les trois fixtures de garde sans seuils explicites (`private-*`) les désactivent désormais par `null`.

**Fixtures** : `validation/frontmatter-limits.json` ; `guard/defaults-mass-deletion`, `defaults-mass-move`, `defaults-oversize`, `defaults-disabled` ; `policy` de `guard/private-exposed`, `private-fail-closed` et `private-type-changed` rendues explicites.

#### Récupération d'URL et secrets des providers (§1.12, §2.0, §2.2, §4.0, §4.5, §4.11, §4.13) — SPEC-S-08 et SPEC-S-09, [#55](https://github.com/izo/hyperfocale-spec/issues/55)

- **Récupération d'URL (S-08)** : avec SPEC-S-02, toute URL était licite et l'auteur de contenu choisissait l'hôte que l'optimiseur d'images ou l'extraction d'EXIF irait lire (SSRF en build ou en edge). §1.12 (*Récupération d'URL au build ou en edge*) : liste blanche d'hôtes configurée par le site, **vide par défaut** ; refus quelle que soit la liste d'un schéma autre que http(s), d'un identifiant dans l'URL, de `\`, d'un hôte littéral IP dans toute écriture, de `localhost`, `.local`, `.internal`… ; adresse **résolue** vérifiée à chaque connexion et à chaque redirection (liste des plages privées, locales et réservées, métadonnées cloud comprises) ; trois redirections au plus, bornes de délai, de taille et de type. §2.0 et §2.2 y renvoient (`remotePatterns`).
- **Providers (S-09)** : §4.0, *Exigences des providers* — portée en **lecture seule** pour l'ingestion (Dropbox : `files.metadata.read` et `files.content.read`, pas d'écriture) ; secrets jamais dans le dépôt, le snapshot, un diagnostic ni un journal ; TLS obligatoire, WebDAV en `http:` refusé ; webhook = simple déclencheur, signature HMAC vérifiée avant toute action, **en temps constant**, notification horodatée refusée au-delà de 5 minutes d'écart. §4.13 y renvoie.
- **Projection publiable sans `source` (§4.11, §4.5)** : le chemin de la source (`/MDR Content`) et la révision du provider ne figurent plus dans le snapshot publié. `identity` y reste, car le diff en a besoin ; un snapshot versionné dans un dépôt public en retire `identity` de son exemplaire (§4.0), au prix de la détection de déplacement par identité.

**Décisions normatives** : *liste blanche vide par défaut* plutôt qu'une liste noire d'hôtes dangereux ; les IP littérales sont refusées **même listées** (un nom DNS est exigé : le contrôle de l'adresse résolue le rend vérifiable) ; `identity` **conservée** dans la projection, alors que l'audit proposait de la retirer — la retirer priverait le diff de son seul moyen d'apparier un renommage sans relire les octets ; pas de protection contre le rejeu au-delà de l'horodatage quand le provider n'en fournit pas (Dropbox n'en fournit pas) : l'idempotence suffit, le webhook ne porte aucun contenu.

**Fixtures** : `fixtures/security/remote-hosts.json` (36 cas) et `addresses.json` (43 adresses), nouveau dossier `fixtures/security/` ; `publishable/source-removed.json`. La fixture ne teste ni DNS ni redirections, qui dépendent du réseau.

#### Coordonnées GPS : opt-in et précision limitée (§1.3, §1.4, §1.12, §2.7, §4.10, Annexe A) — SPEC-S-10, [#56](https://github.com/izo/hyperfocale-spec/issues/56)

`iptc.gps` publiait par défaut la position d'un récepteur GPS (4 décimales, une dizaine de mètres) : l'adresse d'un domicile, d'un client ou d'un lieu privé pouvait finir dans un frontmatter public, sans avertissement ni opt-in, et les EXIF des images exportées la contenaient encore.

- **§1.12 (Données de localisation)** : `iptc.gps` n'est jamais écrit sans choix explicite de l'auteur, par série ; il est arrondi à **2 décimales** (≈ 1,1 km) et l'outil avertit s'il en écrit davantage ; les images exportées ne portent pas de GPS EXIF/XMP sauf choix explicite (DEVRAIT) ; un composant de carte ne demande au fournisseur que des coordonnées de tuiles.
- **§2.7** : le mapping Lightroom → `iptc.gps` devient opt-in et un paramètre « GPS » (désactivé par défaut) est ajouté à l'exporter ; **§1.3**, **§1.4** : champ marqué opt-in, exemple ramené à 2 décimales.
- **§4.10** : nouveau diagnostic `gps-precision-excessive` (warning, règle 18) au-delà de 2 décimales ; Annexe A alignée.

**Décisions normatives** : *opt-in* plutôt qu'un avertissement seul — une position précise publiée est irréversible (CDN, caches, archives) ; *2 décimales* comme seuil d'écriture et de diagnostic, valeur de l'audit ; *warning* et non erreur, car un lieu public peut justifier plus de précision ; le retrait des GPS des images est un DEVRAIT (la spec ne définit pas le traitement d'image d'un exporter).

**À reprendre côté implémentations** : l'exporter Lightroom écrit aujourd'hui `iptc.gps` par défaut ; un corpus existant à 4 décimales produira ce `warning` à l'ingestion (`mathieu-drouet.com` a 549 `index*.md` portant `iptc:`).

**Fixtures** : corpus `invalid-gps-precision-excessive`.

#### Coût imposé : hash, mise à jour incrémentale, racine sans filtre (§4.2, §4.4, §4.8) — SPEC-P-01, SPEC-P-04 et SPEC-P-06, [#57](https://github.com/izo/hyperfocale-spec/issues/57)

La spec imposait, sans le dire, le coût le plus lourd : tout hacher (deux algorithmes, originaux compris), tout relister, tout publier — sans qu'aucune phrase autorise un cache ni définisse le chemin incrémental. Mesuré : ≈ 270 Mio/s par algorithme, ≈ 13 min de CPU par passe pour 100 Go.

- **§4.4 (Coût et cache)** : les deux hashes d'un fichier se calculent en **une lecture** ; un **cache de hash** indexé par `(path, size, modifiedAt, identity)` est admis (DEVRAIT) avec ses règles d'invalidation, propre à un provider et à une racine, jamais source de vérité (les octets publiés restent vérifiés) ; une entrée **originale** peut ne porter qu'un seul algorithme, puisqu'elle n'est jamais publiée.
- **§4.8 (`incrementalChanges`)** : un snapshot peut être **reconstruit depuis un état** — `apply(S, Δ)` — à cinq conditions exigées pour `complete: true` (curseur valide, changements consommés jusqu'au bout, hashes et chemins valides, aucune incohérence, `reset` jamais lu comme une suppression) ; il a le même `id` qu'un listing complet ; sans ce mode, la capacité n'est qu'une optimisation du déclenchement.
- **§4.2 (Exclusions recommandées)** : `node_modules`, `__MACOSX`, `*.tmp`, `*.part`, `~$*`, et une liste blanche d'extensions pour les `other` hors `media/` (DEVRAIT, au choix du consommateur).

**Décisions normatives** : *autoriser et encadrer* un cache plutôt que l'interdire (un cache qui change un résultat est un bug, pas une règle) ; *décrire* le mode reconstruit plutôt qu'assumer que `incrementalChanges` n'est qu'un déclencheur, car c'est le seul chemin économique sur Dropbox — la description est assortie d'une équivalence d'`id` testable ; exclusions *recommandées* et non imposées, car elles modifient le contenu du snapshot, donc son `id`, et dépendent du consommateur.

**Fixtures** : `publishable/originals-single-hash.json` ; propriété de recomposition `apply(base, diff) = target` documentée et vérifiée sur les quinze fixtures `diff/` (README). Le cache et les exclusions recommandées ne changent aucun résultat prescrit : sans fixture.

#### Fixtures : la couche 1 en a désormais, les cas fins aussi (§1.6, `fixtures/format/`, `fixtures/ingestion/`) — SPEC-C-02 et SPEC-C-04, [#58](https://github.com/izo/hyperfocale-spec/issues/58)

Quatre bumps normatifs de la couche 1 (2.13 à 2.16) — tri, pagination, parent d'une sous-série, `dateRequired`, `index.md` racine de type section — répétaient « aucune fixture ne change » : « conforme v2.16 » était un jugement par relecture de code, et le site `mathieu-drouet.com` avait déjà un tri non conforme. Les règles les plus fines de la couche 4 (YAML, date) — celles où `js-yaml`, Yams et Foundation diffèrent — n'avaient aucun cas, bien que les 41 codes de diagnostic en aient un chacun.

- **`fixtures/format/` (nouveau, SPEC-C-02)** : les fonctions pures de la couche 1 — `sort-series.json` (date calendaire, titre, chemin, sans date, octets UTF-8), `series-parent.json` (conteneur, rangement, page de section transparente, section racine), `routes.json` (pagination `page/<n>`, sous-série numérique, segment réservé, identité par le chemin). §1.6 y renvoie.
- **Corpus de la couche 4** : `container-section` et `nesting-through-section` (conteneur → rangement et section → sous-série, et la limite d'un niveau à travers une section) ; six cas fins (SPEC-C-04) — `edge-bom`, `edge-crlf`, `edge-duplicate-key`, `edge-utf8-invalid` (sur disque : inexprimable en JSON), `edge-date-time`, `edge-date-hour24`. Les deux autres cas relevés par l'audit — `index.mdx` et `private` non booléen dans `index.en.md` — sont couverts par les corpus de #50 et #51.

**Décision normative** : *oui, la couche 1 a un jeu de conformité*, mais seulement pour ce qui se décrit par des entrées et des sorties ; le **rendu** (body avant la galerie, lightbox, composants, flux) n'est pas testable mécaniquement, ce que `fixtures/format/README.md` écrit noir sur blanc. Alternative écartée : déclarer toute la couche 1 non testable, ce qui aurait laissé le tri et le parent — les deux règles qui ont dérivé — sans garde-fou.

**Fixtures** : `fixtures/format/` (3 fichiers, 17 cas) ; 8 corpus. Aucune règle ne change : les fixtures confirment les règles 2.13 à 2.16 et les règles 4 à 8 de §4.10.

#### Dette P2 de l'audit (§0, §1.2, §1.3, §1.5.1, §1.6, §1.8, §1.9, §3.2, §3.3, §4.7, §4.10, §4.13, G.7, README, §0.5) — [#59](https://github.com/izo/hyperfocale-spec/issues/59)

- **SPEC-C-01 — critère « conteneur »** : une seule formulation, celle de la 2.16 — un conteneur est un dossier **qui est une série** ; un rangement et une page de section sont transparents (§1.2, §1.8). Fixtures déjà posées en #58 (`container-section`, `series-parent`).
- **SPEC-C-03 — références relatives** : sortie de racine → `reference-unsafe` (#53) ; la référence est normalisée **NFC** avant la comparaison ; la comparaison est **octet à octet, casse comprise** (§4.10, règle 9). Fixture `references-nfc-case`.
- **SPEC-C-05 — date calendaire** : le jour est celui **écrit**, sans conversion de fuseau (§1.3, §1.6, §4.10 règle 8). Fixture `format/sort-series` (`fuseau-ecrit`). §0.5 : le plugin, qui lit le jour en UTC, passe en ⚠️.
- **SPEC-C-06 — obligation portée par un outil « recommandé »** : « le lint DOIT » devient « un outil qui lint DOIT », avec renvoi au diagnostic d'ingestion (§1.5.1, §1.6, §1.9, §1.11, Annexe A).
- **SPEC-C-07 — mots-clés** : `confidential` (G.7) tranché sur la règle stricte, *NE DOIT PAS rendre ni émettre `client`* ; `SHOULD` → DEVRAIT (§1.8) ; paragraphe « Mots-clés normatifs » en tête (singulier et pluriel).
- **SPEC-C-08 — §0.5** : une passe de cohérence — plugin `0.25.1` (vérifié sur npm), `mdr-monorepo` en `^0.24.0` (vérifié sur `main`), onze profils dont `series` (dix hors noyau), comptes de fixtures datés par leur commit, mentions de G.12 renvoyées vers Hyperfocus, date de dernière mise à jour de §0.5 distincte de celle du format.
- **SPEC-C-09 — README** : onze profils ; le paragraphe Projet est remplacé par un renvoi vers Hyperfocus.
- **SPEC-C-10 — table des matières** : liens Markdown standard (les `[[#…]]` ne se rendent pas sur GitHub), numérotation des sections (`§1.x`, `§4.x`) au lieu d'items de liste décalés.
- **SPEC-C-11 et SPEC-P-07 — lightbox** : elle *connaît* toutes les images et les *charge à la demande* (image courante, voisines préchargées) ; `Series.images` porte des références, jamais des octets, et la galerie reçoit une page (§1.6, §3.2, §3.3).
- **SPEC-P-02 — diff par contenu** : mise en œuvre équivalente et linéaire de l'étape 4 (un index par algorithme, premier algorithme commun) ; fixture `diff/mixed-algorithms`. Équivalence avec la définition par paires vérifiée par un test différentiel sur 20 000 tirages aléatoires (hors dépôt).
- **SPEC-P-03 — relectures** : mémoïsation par hash de contenu admise pour la validation et la garde, règles qui dépendent du snapshot réévaluées à chaque passage (§4.10).
- **SPEC-P-05 — WebDAV** : `Depth: infinity` quand le serveur l'accepte, parallélisme borné, coût documenté (§4.13).

**Décisions normatives** : G.7 tranché sur la lecture **stricte** (la plus protectrice, et la seule qui ne laisse pas un DEVRAIT contredire un NE DOIT PAS sur une donnée confidentielle) — réversible ; jour de la date **tel qu'écrit** plutôt qu'UTC (la valeur que l'auteur lit dans son fichier, et le seul calcul identique en TypeScript et en Swift sans bibliothèque de fuseaux) ; comparaison de référence **sensible à la casse** plutôt qu'insensible (une source insensible à la casse ne s'impose pas à un site déployé sur un filesystem qui l'est) — ce qui marche en local sur macOS peut donc échouer en production, et c'est maintenant dit.

**Fixtures** : `validation/references-nfc-case.json`, `diff/mixed-algorithms.json`, cas `fuseau-ecrit` de `format/sort-series.json`.

### 2.16-draft — 2026-10-25

Précision de §1.8 ([#45](https://github.com/izo/hyperfocale-spec/issues/45)) : **le parent d'une série est son plus proche ancêtre qui est une série**, et non son plus proche ancêtre porteur d'un `index.md`. **Aucune fixture ne change** : la couche 4 comptait déjà ainsi (§4.10, `nesting-too-deep` : « les sections `type: section` ne comptent pas » ; règle 14 : dossiers porteurs *de type série*) ; c'est la couche 1 qui ne le disait pas.

**Décisions normatives**, choisie par le propriétaire parmi trois lectures, réversible :

- **Une page de section est transparente pour le parent** (§1.8). Alternatives écartées : *parent = la section* (lecture littérale de la 2.15) — une section deviendrait un conteneur de line-up, ce que §1.10 ne prévoit pas (« une section range, elle ne contient pas ») et que §4.10 contredit en ne la comptant pas dans la profondeur ; *interdire une série sous une section* — rejette des corpus valides (une rubrique intercalée dans un festival) et ajouterait une règle de validation, donc une fixture, pour un gain nul.

**Écarts consignés** (§0.5) : le plugin Astro implémente cette lecture depuis la 0.25.0 ; le CMS ne traite pas une section comme un conteneur et n'a pas été relevé sur ce cas.

### 2.15-draft — 2026-10-25

Suite de la revue de cohérence de la 2.12 ([#37](https://github.com/izo/hyperfocale-spec/issues/37)) : les points restants. **Aucune fixture ne change** et la couche 4 garde son comportement ; plusieurs règles de la couche 1 se précisent.

#### Listing, brouillons, identité (§0, §1.3, §1.6, §1.8, §1.10)

- **Tri** : seule la date calendaire compte (l'heure éventuelle est ignorée) ; à date égale, titre croissant puis chemin, sur les octets UTF-8 en NFC ; les séries sans date viennent après les datées (points 9).
- **`draft`** : en production, ni page, ni listing, ni flux, ni sitemap ; **ce n'est pas une protection d'accès aux fichiers** — l'ingestion copie ceux d'un brouillon (10).
- **Un rangement peut s'intercaler entre un conteneur et une sous-série** ; le parent d'une série est son plus proche ancêtre porteur d'un `index.md` ; `nesting-too-deep` ne compte pas les rangements (11).
- **Un `index.md` à la racine du corpus déclare `type: section`** (12). **`index.mdx`** est admis, `index.md` fait foi (13).
- **Codes de langue** : deux lettres, région possible (`pt-BR`), pour `lang` comme pour `translations` (15).

#### Annexes et profils (Annexes A, B, F, G ; §2.5)

- Annexe A : `cover` vérifié selon le cas (image de `media/`, ou d'un contenu regroupé) ; Annexe B : les anciens `tags` ne migrent pas tous sous `iptc.keywords` ; Annexe F : « quatre » stratégies (16 à 18).
- **Règles communes de G** : ordre de tri propre à un profil, fichiers désignés par un nom ou `./media/<nom>`, vocabulaires fermés en slugs ASCII pour les profils nouveaux ; G.11 : un profil peut déclarer des champs requis ; `type` rangé dans le core (4, 19, 20, 21).
- **G.6** : `next` et `prev` désignent un écran par son chemin et ne sont pas des jointures (4).
- §2.5 : le plugin Obsidian découvre les séries récursivement (24).

#### Architecture, périmètre, types (Architecture, Philosophie, §3, §2.1)

- La couche 2 est normative par son **contrat d'adaptateur** ; ses descriptions par plateforme sont des exemples ; la couche 3 est une recommandation (3).
- Périmètre : §1.5.1 est cité comme borne de l'éditeur (5).
- **Types partagés** : `Series.path`, `date` et `cover` optionnels, `tags`, `featured`, `embeds` ; interface `Embed` et composant `SeriesEmbeds` (14).
- §2.1 : noms de paquet réels (`@regrets/hyperfocale`), schéma présenté comme illustratif ; exemple G.3 sans Tauri (23).

#### Garde de publication (§4.11)

- Les sections comptent comme des séries dans les seuils, **par prudence** : le choix est maintenant écrit, le comportement ne change pas (22).

**Décisions normatives**, toutes **prises sur recommandation et réversibles** : l'égalité de date départagée par titre puis chemin ; l'absence de page d'un brouillon ; la sous-série à travers un rangement ; `index.md` qui fait foi sur `index.mdx` ; les codes de langue avec région.

**Écart consigné** : le plugin Astro ne retient pas, dans `getSubSeries()`, une série atteinte à travers un rangement (§0.5).

### 2.14-draft — 2026-10-25

#### Hyperfocale, spec photo pour le web ; le travail à la source passe dans Hyperfocus

**Modifications** :
- En-tête, §0 (*Ce que n'est PAS le format*) et Philosophie : Hyperfocale est une spec de **séries photo pour le web**. Le travail qui précède la publication relève d'**Hyperfocus** ([`spec-hyperfocus.md`](https://github.com/izo/hyperfocus/blob/main/spec-hyperfocus.md)), qui découle de cette spec.
- **G.12 — Profil Projet est retiré** de l'annexe et remplacé par un renvoi vers Hyperfocus (tableau de correspondance). §1.9, §2.0.1, §4.11, G.11 et la vue d'ensemble de l'Annexe G alignés ; §2.0.1 compte désormais **dix** presets non photo.
- **Annexe G** : les profils sont des **extensions hors noyau** — normatifs pour qui les implémente, jamais requis pour la conformité au noyau (§2.0).
- **§1.3** : la valeur `type: project` est **réservée à Hyperfocus**. L'ingestion la refuse déjà (`type-invalid`) ; un adaptateur DEVRAIT la refuser explicitement plutôt que d'afficher le dossier.
- §2.7 : note de renvoi — la chaîne Lightroom relève à terme d'Hyperfocus, la section reste le contrat de l'exporter d'ici là.
- §0.5 : hyperfocale-vault repris par Hyperfocus (non relevé) ; preset `project` du plugin Astro, qui refuse `type: project`.

**Décisions normatives** :
- **Ce qui reste dans Hyperfocale** : la série publiée et son `iptc:`, les images et la galerie, le classement des originaux (§1.9, un lecteur et la garde en ont besoin), la couche 4. La ligne passe **à l'export**.
- **Un dossier de travail ne se publie jamais directement** : règle conservée ici, sous le nom d'Hyperfocus.
- **`type: project` est refusé, pas ignoré.** Le comportement de l'ingestion et du plugin de référence devient la règle ; il évite qu'un dossier de travail s'affiche comme une série.
- **§2.7 n'est pas déménagée** : Hyperfocus ne définit pas encore comment la chaîne Lightroom alimente un projet. Déplacer le texte avant aurait retiré à l'exporter son contrat.

**Aucune fixture ne change.** `invalid-type-invalid` (valeur `galerie`) n'est pas concernée ; le corpus `originals` reste le témoin de la garde.

**Dépendances** : la 2.13 ([#38](https://github.com/izo/hyperfocale-spec/pull/38)) est fusionnée. Cette version renvoie à **Hyperfocus**, une spec distincte qui a son **propre dépôt**, [izo/hyperfocus](https://github.com/izo/hyperfocus) : les renvois nomment Hyperfocus et ses sections (`Hyperfocus §5`) et pointent vers lui. Aucune fusion simultanée n'est requise.

**Justification** : cadrage du 2026-10-25 ([#36](https://github.com/izo/hyperfocale-spec/issues/36)) — Hyperfocus reprend la gestion de projet et le côté photo en amont ; Hyperfocale reste la spec photo pour le web.

### 2.13-draft — 2026-10-24

Corrections de cohérence issues de la relecture intégrale de la 2.12-draft ([#37](https://github.com/izo/hyperfocale-spec/issues/37)).

#### Caractère requis de `date` (§0, §1.3, §2.0, §2.0.1, Annexes A et G)

**Ajouts** :
- §1.3 — *Date requise ou optionnelle* : `date` est requise par défaut ; une collection la rend optionnelle pour tous ses contenus en se déclarant `dateRequired: false`, par son preset (§2.0.1) ou par sa racine de validation (§4.10).
- §2.0 — obligation « Exiger les champs requis », jusqu'ici écrite au seul §0.

**Modifications** :
- §0 (frontmatter minimal, point 2 du contrat minimum), §1.8, §1.10, §2.0.1, Annexe A et règles communes de l'Annexe G alignés sur cette règle. §2.0.1 : un preset NE DOIT PAS rendre `title` optionnel.
- §0.5 — l'option `dateRequired` du plugin Astro n'est plus notée comme un écart.

**Décisions normatives** :
- **Le caractère requis de `date` appartient à la collection, jamais au fichier.** Un contenu ne peut pas s'en dispenser lui-même ; sans déclaration, `dateRequired` vaut `true`.
- **`dateRequired: false` n'est pas la suppression d'une obligation** : le contrat exige `date` sauf dans une collection ainsi déclarée. `date` est le seul champ du core qu'un preset peut rendre optionnel ; `title` ne l'est jamais.
- **Une section échappe à la règle par `type: section`**, dans toute collection. Le changelog 2.6 justifiait §1.10 par l'impossibilité de relâcher `date` par preset ; la raison qui tient est autre : un preset vaut pour une collection entière, alors qu'une section vit **parmi** des séries datées — il fallait un discriminant par fichier.
- **Aucune fixture ne change** : `date-missing` (§4.10) appliquait déjà cette règle (`type: section` ou racine `dateRequired: false`).

**Justification** : la 2.12 se contredisait. §0 et l'Annexe A exigeaient `date` de tout contenu qui n'est pas une section, huit profils de l'Annexe G la rendaient optionnelle par preset, et le changelog 2.6 affirmait qu'un preset ne pouvait pas le faire. Un lecteur qui suivait §0 à la lettre rejetait une recette valide.

#### `media/` facultatif sans fichier local (§0, §1.2, §2.5, Annexe G)

**Ajouts** :
- §1.2 — *Absence de `media/`* : une série sans fichier local PEUT ne pas avoir de `media/` ; un lecteur DOIT traiter un `media/` absent comme un `media/` vide.

**Modifications** :
- §0 (anatomie, point 3 du contrat minimum), §1.2, périmètre du plugin Obsidian (§2.5, qui exigeait aussi `date`) et règle commune *Squelette inchangé* de l'Annexe G alignés.

**Décisions normatives** :
- **`media/` porte les fichiers locaux d'une série ; sans fichier local, il est facultatif.** Cas couverts : `images:` ou manifeste `images.json`, embeds seuls, conteneur sans galerie propre, brouillon vide.
- **Absent vaut vide** : ni image, ni document joint, ni erreur. Un outil PEUT créer un `media/` vide à la création d'une série ; aucun lecteur ne DOIT en dépendre.
- **Aucune fixture ne change** : la couche 4 n'a jamais exigé `media/` — `manifest/series/concert-2019` n'en a pas et se valide sans diagnostic.

**Justification** : la 2.12 déclarait `media/` obligatoire (§0, §1.2) tout en décrivant des séries qui n'en ont pas : manifeste (§1.5.1 — 309 séries sur 332 de `mathieu-drouet.com` au 2026-07-26), conteneur sans galerie (§1.8), série d'embeds (§1.11). L'obligation était en outre intenable : ni Git ni un snapshot ne conservent un dossier vide, si bien que le `media/` vide d'un brouillon disparaissait au premier commit ou à la première ingestion.

#### Ordre alphabétique, casse des extensions et fichiers système (§0, §1.6, §1.9, §2.0)

**Modifications** :
- §1.6 — *Tri* : l'ordre « alphabétique » des fichiers de `media/` est l'ordre canonique de §4.1 (octets UTF-8 du nom en NFC, casse préservée). *Scan* : le glob littéral est remplacé par une règle — extension comparée en minuscules, fichiers système ignorés.
- §0 (règles invariantes, point 3 du contrat minimum), §1.9 (classification, tri des documents joints) et §2.0 (obligation *Scanner `media/`*) renvoient à cette définition. Nouvelle règle invariante *Fichiers système*.
- §1.9 — *Robustesse* : un fichier de type inconnu est classé `file` et listé en document joint, comme le dit le tableau des classes — et non « ignoré ».

**Décisions normatives** :
- **« Alphabétique » veut dire octets UTF-8, pas collation.** `10.jpg` précède `9.jpg`, `B.jpg` précède `a.jpg`. Le tri « naturel » des nombres et la collation locale sont écartés : ni l'un ni l'autre ne donne le même résultat en TypeScript et en Swift, et la couverture par défaut en dépend. L'ordre est celui que la couche 4 fixe déjà pour les chemins (§4.1) ; le nommage à padding constant (`01.jpg`) reste la façon d'imposer un ordre lisible.
- **L'extension se compare en minuscules partout**, scan de galerie compris : `DSCF0001.JPG` est une image. Un glob littéral sensible à la casse n'est pas conforme.
- **Les fichiers que la couche 4 exclut (§4.2) ne sont jamais des médias.** Sans cette règle, un `.DS_Store` ou un `._01.jpg` d'un volume macOS tombait dans « tout le reste » et devenait un document joint proposé au téléchargement.
- **Aucune fixture ne change** : la couche 4 ne trie pas la galerie et classait déjà par extension en minuscules ; l'ordre canonique y est déjà exercé (identifiants §4.6 dans `snapshot-id/`, collisions dans `paths/collision.json`).

**Justification** : la 2.12 triait « alphabétiquement » sans dire comment, et décrivait le scan par un glob `media/*.{jpg,…}` qui, pris à la lettre, manque `DSCF0002.JPG` — la couverture de l'exemple G.12. Le plugin Astro avait corrigé la casse de lui-même en v0.20.0 ; la spec, non. Deux lecteurs conformes pouvaient ainsi ordonner la même galerie différemment et choisir une couverture différente.

#### Routes construites sur le chemin, pagination sous `page/` (§1.6, §1.8, §2.1, §2.2, Annexe A)

**Modifications** :
- §1.6 — *URLs* : `/<prefix>/<chemin>/` pour une série, `/<prefix>/<chemin>/page/<n>/` (`<n>` ≥ 2) pour la pagination, et quatre règles : *Identité*, *Pagination*, *Segment réservé*, *Ancienne forme*.
- §1.8 (routes du conteneur), §2.1 (routes injectées), §2.2 (arborescence Next.js) et Annexe A (dossier `page` réservé) alignés.
- §0.5 — plugin Astro : routes déjà construites sur le chemin ; pagination à l'ancienne forme, écart ouvert.

**Décisions normatives** :
- **Une route se construit sur le chemin, jamais sur le slug seul.** §1.2 l'affirmait depuis la v2.6 (« le chemin relatif est la clé de routage ») ; §1.6 routait encore par `<slug>`. Pour la forme canonique `series/<slug>/`, rien ne change.
- **La pagination passe sous un segment `page`.** L'ancienne forme `/<slug>/<page>/` se confondait avec une sous-série dont le slug est un nombre — `2` est un slug valide. Écarté : interdire les slugs numériques, qui casse des contenus existants pour un problème de routage.
- **`page` est réservé directement dans un dossier de série**, seul cas où une série rangée pourrait encore prendre une route de pagination. Le lint le signale ; aucun diagnostic de couche 4 n'est ajouté.
- **L'ancienne forme se redirige** quand aucune série n'occupe le chemin, pour ne pas casser les liens publiés.
- **Aucune fixture ne change** : la couche 4 ne construit pas de route.

**Justification** : §1.6 routait par slug alors que §1.2 dit le slug non unique, et sa route de pagination entrait en collision avec les sous-séries de §1.8. Le cas est réel dans le plugin Astro (`main@f8d1a52`) : dès que la galerie d'un conteneur `festival` dépasse une page, sa page 2 et sa sous-série `2` produisent toutes deux `/series/festival/2/`.

### 2.12-draft — 2026-10-24

#### Ordre éditorial des images dans une source distante (§1.5.1)

**Ajouts** :
- §1.5.1 — trois règles du manifeste : un outil d'ingestion NE DOIT PAS produire d'`images.json` pour une série qui porte `images:` ; un éditeur NE DOIT PAS écrire d'`images.json` dans une source distante, un ordre éditorial s'écrit dans `images:` du frontmatter ou par le nommage ; les entrées relatives de `images:` se résolvent comme celles du manifeste.

**Décisions normatives** :
- **Dans une source distante, l'ordre éditorial vit dans `index.md`, jamais dans `images.json`.** Le manifeste y est une donnée dérivée (§4.3) que l'ingestion PEUT régénérer : un ordre qu'un éditeur y écrirait serait écrasé sans diagnostic. L'alternative — obliger l'ingestion à conserver un manifeste édité — est écartée : elle imposait de distinguer un manifeste éditorial d'un manifeste dérivé, donc de revoir la classification, le hash et les fixtures de la couche 4. L'alternative du nommage seul aussi : chaque réordonnancement renommerait les médias, donc changerait leurs clés de stockage.
- **Aucune fixture ne change.** La couche 4 ne fixe pas la génération du manifeste ; le seul diagnostic concerné, `images-conflict`, existe déjà et s'applique tel quel.

**Justification** : constaté le 2026-10-24 sur la chaîne Hyperfocale CMS → Dropbox → `mathieu-drouet.com` ([#33](https://github.com/izo/hyperfocale-spec/issues/33)). En nommage d'origine, le CMS écrivait un `images.json` pour porter un ordre non alphabétique ; l'ingestion du site l'ignorait comme donnée dérivée puis le régénérait en ordre alphabétique. La spec suggérait déjà la voie retenue (§1.5.1, *Pourquoi un fichier annexe* : « une série dont la liste d'images est éditoriale a toute raison de la garder dans son frontmatter ») sans la rendre obligatoire.

### 2.11-draft — 2026-10-15

#### Originaux dans `media/` (§1.9), garde de publication (§4.11) et profil Projet (G.12)

**Ajouts** :
- §1.9 — **Originaux** : troisième catégorie de fichiers de `media/`, à côté des images et des documents joints. Liste fermée, insensible à la casse : RAW `.raf .cr2 .cr3 .nef .nrw .arw .srf .sr2 .orf .rw2 .pef .dng .3fr .iiq .x3f .srw .rwl .erf .mos .mef .kdc .dcr`, sidecars `.xmp .pp3 .dop .cos`. Classe `original` ajoutée au tableau des classes de médias.
- §0 — règles invariantes (ligne « Originaux », ligne « Documents joints » restreinte) et contrat minimum du lecteur (points 3 et 4) ; §1.2, §1.9 *Mode distant*, §2.0 (obligation « Ignorer les originaux », conformité v2.11), §3.2 et Annexe A alignés : un fichier de `media/` qui n'est pas une image n'est plus d'office un document joint.
- §4.11 — **projection publiable** `publishable(snapshot)` : le snapshot sans ses entrées originales, `id` recalculé. Diagnostic `guard-originals-excluded` (info, toujours évalué) avec deux champs normatifs, `count` et `bytes`. `guard-oversize` s'évalue sur la projection. §4.10 — un code PEUT porter des champs supplémentaires ; règle 12 : une entrée `attachments:` vers un original produit `attachment-not-found`.
- `fixtures/ingestion/` — corpus `originals` (RAW, XMP, JPEG, devis), `snapshots/originals.json`, `validation/originals.json`, `validation/originals-references.json`, nouveau dossier `publishable/` (trois cas), `guard/originals.json`.
- **G.12 — Projet** (`project`, `/projects`, `schema.org/CreativeWork`) : bloc `project:` (`status`, `stage`, `client`, `contact`, `start`, `end`, `due`, `deliverables`, `tasks`), statuts `prospect` · `en-cours` · `livre` · `archive`, publication par export, règles d'un outil de gestion. Vue d'ensemble de l'annexe et §2.0.1 complétés.
- §0.5 — deux obligations rouvertes pour le plugin Astro (originaux, garde), profil `project` non couvert.

**Décisions normatives** :
- **Un original n'est ni une image ni un document joint.** Un lecteur l'ignore : ni galerie, ni pièces jointes, jamais candidat à `cover`. Le critère est l'extension — partie qui suit le dernier point, en minuscules —, comme pour les autres classes.
- **La liste est fermée et vit dans la spec**, sans renvoi à une source externe : deux implémentations doivent classer le même fichier de la même façon. Une extension RAW manquante reste un document joint `file` jusqu'à son ajout par PR.
- **Les originaux restent à plat dans `media/`.** L'alternative d'un sous-dossier `media/originals/` est écartée : elle casse la règle « pas de récursion ».
- **Le snapshot d'une source garde ses originaux ; le snapshot publié n'en a jamais.** La classification de §4.3 ne change pas — un original reste une entrée `media` —, c'est la projection qui l'écarte. La validation porte sur la source, le diff et la garde sur la projection. Un snapshot sans original est sa propre projection : aucune fixture existante ne change.
- **L'exclusion se voit** : `guard-originals-excluded` rapporte nombre et octets, en `info` — c'est le comportement attendu, pas une faute.
- **Rétro-compatibilité** : un lecteur antérieur à v2.11 classe les originaux en documents joints `file` et les propose en téléchargement. Aucun contenu publié n'est cassé, mais un dossier de travail ne doit donc jamais être publié directement : il se publie par **export** vers un nouveau `<slug>/` de type série, images seules, sans bloc `project:`. La garde v2.11 reste un filet, pas un mode de publication.
- **Les données de gestion vivent dans `index.md`, sous `project:`**, et non dans un fichier voisin (`project.yml`) : un projet reste un dossier autonome. Un outil de gestion qui réécrit `index.md` DOIT préserver les champs inconnus et le body.
- **`draft: true` est écrit, jamais supposé** : un lecteur qui ignore le profil applique le défaut du core, `false`.
- **`date` est requise** (date de prise de vue ou de début) ; **`stage` est libre** ; les statuts sont des slugs ASCII, et un statut absent ne se déduit pas des dates.
- **`rating_min` est écarté** de la proposition initiale : la sélection publiable se décide image par image — notes des sidecars, choix de l'export —, pas par un seuil inscrit dans le projet.
- **Pas de `type: project`** : `type` reste `series` | `section`, et le profil se déclare par preset, comme les autres.

**Justification** : l'application macOS [hyperfocale-vault](https://github.com/izo/hyperfocale-vault) veut faire du format la base de la gestion de ses projets photo, dès la prise de vue : un dossier par projet, un `index.md` qui porte toutes ses informations, et `media/` qui contient les originaux sortis du boîtier ([hyperfocale-vault#127](https://github.com/izo/hyperfocale-vault/issues/127)). Lu par un lecteur v2.10, un tel dossier proposait ses `.RAF` et ses `.xmp` en téléchargement, puisque tout fichier non image de `media/` était un document joint ; et aucun profil ne décrivait un travail en cours avec son client et ses échéances. Issue [#26](https://github.com/izo/hyperfocale-spec/issues/26).

### 2.10-draft — 2026-09-29

#### Couche 4 (§4.0 à §4.13) et fixtures d'ingestion

**Ajouts** :
- **Couche 4** — contrat des outils d'ingestion : chemins (§4.1), exclusions (§4.2), classification (§4.3), hash dont l'algorithme Dropbox (§4.4), `ContentSnapshot` v1 (§4.5) et son identifiant (§4.6), `ContentChangeSet` v1 et son algorithme (§4.7), `ProviderCapabilities` v1 (§4.8), `PublicationState` (§4.9), table des diagnostics et règles d'évaluation (§4.10), garde de publication (§4.11), fixtures (§4.12), exemples Dropbox, WebDAV et iCloud Drive non normatifs (§4.13).
- §4.0 — séparation des trois contrats (format, ingestion/snapshot, consommation) et six invariants : provider opaque, aucune lecture runtime, incomplet ≠ suppression, N intact tant que N+1 n'est pas publié, nettoyage après succès, idempotence.
- `fixtures/ingestion/` — premier contenu du dépôt hors prose : 26 corpus, leurs snapshots, 44 cas de validation, 15 diffs, 5 cas de garde, 7 identifiants, 5 jeux de chemins, vecteurs de hash. Normatives au même titre que le texte.
- Architecture en couches (quatre couches), table des matières, « Ce que cette spec définit / NE définit PAS ».
- §1.2 — un corpus PEUT résider sur un filesystem distant ou synchronisé ; §1.5.1 — `images.json` reste dérivé à l'ingestion ; Annexe A — renvoi vers §4.10.

**Décisions normatives** :
- **Égalité et ordre sur les octets** : une implémentation Swift compare et trie les chemins sur `unicodeScalars`/`utf8`, jamais sur `String`, qui compare par équivalence canonique. Toute implémentation conforme sait calculer `sha256` et `dropbox` ; un pipeline DEVRAIT garder le même jeu d'algorithmes d'une ingestion à l'autre (§4.6).
- **La couche 4 ne touche pas au format.** Elle est normative pour les outils d'ingestion et ne change rien à ce qu'un lecteur doit faire. Aucun champ n'est ajouté au frontmatter ; la couche 1 ne reçoit que deux phrases.
- **Incomplet ≠ suppression.** Seul un snapshot `complete: true` fonde une suppression ; la garde bloque tout snapshot incomplet ou vide, sans désactivation possible.
- **L'identifiant ne dépend que de `path`, `kind`, `size` et `hashes`** — ni de l'instant, ni de la source, ni de l'identité attribuée par le provider. Même état, mêmes algorithmes, même `id`.
- **Le diff est prudent.** Sans algorithme de hash commun, une entrée est `modified`, jamais « inchangée ». Les déplacements s'infèrent par identité, puis par contenu, et seulement sur appariement unique.
- **Minuscule simple pour les collisions, octets UTF-8 pour le tri** : les deux points où JavaScript et Swift divergent si l'on s'en remet à leurs bibliothèques (`toLowerCase()` applique le sigma final, les chaînes JavaScript se comparent en UTF-16).
- **Le frontmatter se lit sous le schéma YAML 1.2 core.** Une date non guillemetée reste une chaîne, validée par un motif ISO 8601 et par le calendrier. Sans cette règle, `2024-02-30` passait avec le schéma par défaut de js-yaml (débordement silencieux vers le 1ᵉʳ mars) et échouait avec d'autres parseurs.
- **Les transitions de `PublicationState` sont exhaustives** : état initial `sourceDirty` (ou `sourceSynced` pour un amorçage depuis un snapshot déjà publié), et `failed` → `snapshotPending` pour un nouvel essai sur une source inchangée ; toute transition absente de la table est interdite.
- **La garde est fail-closed côté `base`** : un fichier index de `base` illisible, aux octets divergents, `placeholder` ou en conflit rend la série privée par prudence ; côté `target`, un fichier illisible ne déclare rien. La garde vérifie les octets mais n'émet pas `entry-hash-mismatch`, qui appartient à la validation.
- **La garde connaît la confidentialité** : signature `guardChangeSet(changeSet, base, target, { read, policy })` ; une série est privée si au moins un de ses fichiers index déclare `private: true` (booléen YAML, la chaîne `"true"` ne compte pas) ; l'exposition suppose une série présente dans `target`, au même chemin ou déplacée — une série privée supprimée n'est pas exposée. `private` reste une extension de site.
- **Les octets lus se vérifient** : un outil DOIT comparer ce qu'il lit au hash de l'entrée (premier algorithme enregistré qu'elle porte). Un écart (`entry-hash-mismatch`) signe un fichier modifié entre le listing et la lecture : le snapshot n'est pas publiable, il faut un nouveau listing.
- **Un fichier en conflit bloque la publication** : `state` admet `"conflict"` (copie conflictuelle Dropbox, versions concurrentes iCloud) ; l'entrée n'est jamais lue et produit `entry-conflict`.
- **Un document mal formé est rejeté avant d'être interprété** : `snapshot-invalid` (format, champ requis absent ou mal typé) arrête la validation comme `snapshot-version-unsupported` ; `entry-invalid` écarte une entrée mal typée (taille, `kind`, `state`, hashes, algorithme inconnu) du reste de la validation.
- **`hash-incomparable` exige `kind` et `size` égaux**, y compris pour un déplacement par identité : un move dont la taille change est `modified: true` sans diagnostic. L'étape 0 du diff compare les `id` **déclarés** ; leur cohérence relève de `snapshot-id-mismatch`.
- **L'exclusion précède la validité** ; dans un snapshot, un chemin non NFC ou exclu est invalide.
- **Un snapshot se vérifie, il ne se croit pas sur parole** : un `id` qui ne correspond pas aux entrées (`snapshot-id-mismatch`) et un `kind` qui contredit le chemin (`entry-kind-mismatch`) sont des erreurs. La validation continue dans les deux cas, et s'appuie sur la classification recalculée.
- **`cover-not-found` consulte `images.json` en plus du snapshot**, par résolution d'un chemin relatif ou par suffixe d'une URL absolue — sans quoi un corpus dont les médias ne vivent que dans le manifeste produirait un avertissement par série.
- **La sévérité est celle de l'ingestion**, qui décide d'une publication automatique : une entrée `embeds` sans `url` reste ignorée au rendu (§1.11) mais bloque la publication (`embed-url-missing`, error).
- **Dropbox n'est jamais normatif.** Son algorithme de hash et ses identifiants sont des cas du contrat, au même titre que ceux de WebDAV, d'iCloud Drive ou de Google Drive.

**Justification** : le site `mathieu-drouet.com` doit laisser des contributeurs non développeurs gérer le corpus depuis un dossier synchronisé, puis publier sans intervention ([mdr-monorepo#129](https://github.com/izo/mdr-monorepo/issues/129)) ; le CMS Swift doit faire de même depuis iCloud Drive ([hyperfocale-cms#77](https://github.com/izo/hyperfocale-cms/issues/77)). Sans contrat commun, le plugin TypeScript et le CMS Swift auraient chacun inventé leur snapshot, leur diff et leurs règles de suppression — et le premier listing incomplet serait devenu une suppression massive en production. La couche 4 fige ce contrat avant toute implémentation profonde : c'est le Gate W0 de l'epic [#23](https://github.com/izo/hyperfocale-spec/issues/23), atteint quand TypeScript et Swift peuvent l'implémenter sans inventer de champ ni de sémantique (issue [#22](https://github.com/izo/hyperfocale-spec/issues/22)).

### 2.9-draft — 2026-08-22

#### Extension `.tif` reconnue comme image

**Ajout** :
- `.tif` rejoint les extensions d'image partout où la liste apparaît : contrat minimum (§0 — Règles invariantes), règles de structure (§1.2), glob de scan (§1.6 — `media/*.{jpg,jpeg,png,webp,avif,tif,tiff}`) et classe `image` des documents joints (§1.9).

**Décision normative** :
- `.tif` et `.tiff` désignent le même format (TIFF) et sont traités identiquement. La liste ne portait que la graphie longue : un fichier `.tif` — graphie par défaut de nombreux outils, dont l'export TIFF de Lightroom — tombait en classe `file` (§1.9) au lieu d'alimenter la galerie. Non cassant : aucun fichier valide ne change de classe, des fichiers jusqu'ici mal classés en gagnent une meilleure. (Issue [#8](https://github.com/izo/hyperfocale-spec/issues/8).)

#### §0.5 — plugin en v0.18.0, §1.11 refermée

- Le plugin Astro `@regrets/hyperfocale` implémente **§1.11 (contenus embarqués) depuis la v0.17.0** — la dernière obligation ouverte du contrat est refermée. La v0.17.1 exporte les vocabulaires à la racine, la v0.18.0 apporte les helpers multi-collections (besoin de `mathieu-drouet.com`, une collection par locale), la v0.16.0 avait rendu `theme: 'light'`/`'dark'` effectifs.
- `laurenceguenoun.com` reste ⚠️ : son bloc `videos[]` local est à migrer vers `embeds:` maintenant que le plugin le porte.

### 2.8-draft — 2026-08-12

#### §1.11 — Contenus embarqués

**Ajout** :
- **§1.11 — Contenus embarqués** : le champ `embeds`, pour les médias hébergés par une plateforme tierce (Vimeo, YouTube, SoundCloud…) et joués dans la page. `url` est le seul champ requis ; `platform`, `id`, `title`, `description`, `poster`, `width` et `height` sont optionnels.
- `embeds` rejoint la table des champs de workflow (§1.3), le contrat d'adaptateur (§2.0) et la liste de vérifications du lint (Annexe A).

**Décisions normatives** :
- **La frontière avec §1.9 est l'emplacement de l'octet, pas la nature du média.** Un `.mp4` dans `media/` — ou sur son propre CDN via `files:` — reste un document joint : on en sert le fichier et une balise native le lit. L'embed commence là où c'est le lecteur d'un tiers qui rend le média. Un même documentaire relève donc de §1.9 ou de §1.11 selon qui l'héberge.
- **Un poster n'est pas une photo de la série.** Une image de `media/` référencée par `embeds[].poster` est exclue du scan de galerie — seule exception au principe « toute image de `media/` alimente la galerie » (§1.6). Sans elle, une série de trois vidéos afficherait trois vignettes parasites. Le lint interdit aussi qu'une image soit à la fois poster et entrée d'`images:`.
- **`url` seule doit suffire.** Construire un lecteur exige `platform` et `id` ; à défaut l'adaptateur se rabat sur un lien. C'est ce qui rend le champ utilisable avec un hébergeur que la spec ne connaît pas.
- **La spec ne fige aucun gabarit d'iframe.** Les hébergeurs changent les leurs plus vite qu'une spec ne se réédite : la construction de l'URL de lecture appartient à l'adaptateur. Le vocabulaire de `platform` est une liste reconnue, pas une énumération fermée.
- **Une série peut n'avoir aucune image.** Ni `media/` d'images, ni `images:` — elle s'affiche sans galerie, ce n'est pas une erreur. Le format supposait jusqu'ici qu'une série était d'abord un corpus d'images.

**Justification** : le site `laurenceguenoun.com`, premier consommateur du plugin Astro à monter le format en couche data, porte **onze vidéos Vimeo réparties sur trois de ses huit séries** — des pages entières dont le média n'est pas une image. Aucune des trois formes existantes ne les décrit : `attachments:` ne référence que `media/`, `files:` n'a ni vignette ni dimensions, `images:` mettrait une vidéo dans la lightbox. Le site a donc dû étendre le schéma localement, avec un bloc `videos[]` propriétaire — exactement la divergence en silence que §2.0.1 cherche à éviter. Le cas n'a rien de particulier à ce site : dès qu'une série documente de la vidéo, l'octet est ailleurs.

### 2.7-draft — 2026-07-27

#### Quatre profils de contenu (Annexe G)

**Ajouts** :
- **G.7 — Portfolio** (`portfolio`, `/portfolio`, `schema.org/CreativeWork`) : l'atome est un projet livré, pas un corpus d'images.
- **G.8 — Musique** (`music`, `/music`, `schema.org/MusicAlbum`) : l'atome est une sortie (album, EP, single).
- **G.9 — Catalogue** (`catalog`, `/catalog`, `schema.org/Product`) : l'atome est un produit, sans dimension transactionnelle.
- **G.10 — Presse** (`press`, `/press`, `schema.org/NewsArticle`) : l'atome est une parution, émise ou subie.
- « Créer un nouveau profil » passe de G.7 à **G.11**.
- Vue d'ensemble de l'Annexe G complétée : les quatre nouveaux profils, **et `screen` (G.6) qui y manquait** depuis son ajout.

**Décisions normatives** :
- Ces quatre profils ne touchent ni au squelette, ni au slug regex, ni aux champs core : ils n'ajoutent qu'un bloc d'extension namespacé, conformément aux règles communes de l'Annexe G. Un lecteur qui les ignore lit le contenu comme une série standard.
- **Portfolio n'est pas la série canonique.** Une série documente un corpus d'images — les images *sont* le contenu ; un projet documente une réalisation dont les images sont la *trace*. Un book de photographe reste une collection de séries.
- **Les pistes d'une sortie ne sont pas des contenus** : `music.tracks` est une liste de métadonnées, pas une arborescence. Un coffret justifiant une page par disque relève du conteneur §1.8.
- **Le profil catalogue ne fait pas de commerce** : `price` et `availability` sont éditoriaux, jamais une source de vérité transactionnelle (§0 — ce que la spec ne définit pas).
- **Presse distingue l'émis du subi** : `kind: press_release` est produit par soi, toute autre valeur est une retombée tierce. `excerpt` reste une citation courte, au sens du droit de citation.
- Deux dérogations de tri sont explicitées : `music.tracks` se rend par `position` ascendant, et un adaptateur catalogue PEUT trier par catégorie plutôt que par date.

**Justification** : le plugin Astro `@izo/hyperfocale` a livré en v0.8.0 six presets de domaine dont quatre — `portfolio`, `music`, `catalog`, `press` — ne correspondaient à aucun profil standardisé, l'annexe n'en décrivant aucun équivalent. §2.0.1 prévoit explicitement cette voie (« L'ajout de nouveaux profils se discute par PR contre cette spec ») : plutôt que de laisser une implémentation de référence diverger en silence, les quatre profils sont décrits ici. L'écart qui subsistait alors — `photo` au lieu de `series` — portait sur un profil **déjà** standardisé et relevait donc d'une correction côté plugin, pas d'une évolution de la spec ; elle a été livrée en v0.12.0. Son préfixe francisé (`/recettes` là où l'annexe recommande `/recipes`) n'a jamais été un écart : la colonne `prefix` est une recommandation, et §2.0.1 autorise un preset à fixer le sien — voir §0.5.

### 2.6-draft — 2026-07-26

Clarifications issues d'une même mesure : le round-trip du 2026-07-26 sur les **332 séries** de `mathieu-drouet.com`, qui a confronté la spec à un corpus réel pour la première fois. Aucune n'est une rupture — chacune nomme une forme que le réel pratiquait déjà sans que le format sache la décrire.

---

#### Page d'index de section (§1.10)

Comblement d'une lacune du format : un dossier de **rangement** n'avait aucune façon de porter un titre et un texte de présentation.

**Ajouts** :
- §1.10 — Page d'index de section : `type: section`, frontmatter sans `date`, règles de rendu et d'exclusion des listings, tableau de distinction avec le conteneur §1.8.
- §1.3 — Champ core `type` (défaut `series`, valeur normative alternative `section`).
- §0 — Contrat minimum d'un lecteur : ne pas traiter comme une série un `index.md` déclarant `type: section`.
- §2.0 — Nouvelle obligation du contrat d'adaptateur (conformité v2.6).
- Annexe A — Vérifications lint correspondantes.

**Décisions normatives** :
- Une page d'index de section **n'est pas un contenu Hyperfocale** : elle est exclue des listings de séries, des flux et du tri par date. Les invariants §0 sur les séries sont donc inchangés.
- Le discriminant est **explicite et unique** : le champ `type`. Un adaptateur ne DOIT jamais deviner la nature d'un `index.md` par l'absence de `date` ou par la présence de sous-dossiers — une série sans `date` reste une série invalide.
- `type` absent vaut `series` : rétro-compatibilité totale, aucun contenu antérieur n'est requalifié.
- Contrairement au conteneur §1.8, une section PEUT en contenir une autre sans limite de profondeur — ce sont des dossiers de classement, pas des contenus.

**Justification** : mesuré sur le corpus de `mathieu-drouet.com` le 2026-07-26 — **5 fichiers** (`archives/corporate`, `archives/experiments`, `archives/fashion`, `archives/food-and-wine`, `archives/music`) portent `title` + `description` sans `date`. Ce sont les **seuls points bloquants** de tout le corpus, et ce ne sont pas des séries. Aucune forme du format ne les couvrait : `date` est obligatoire au §0, un conteneur §1.8 doit en avoir une, et aucun des six profils de l'Annexe G ne décrit un rangement. Le §2.0.1 interdisant à un preset de supprimer une obligation du contrat d'adaptateur, la lacune ne pouvait pas se contourner par preset.

---

#### Rangement et imbrication (§1.2, §1.8)

Clarification d'une ambiguïté de la §1.8 : la spec confondait **profondeur de rangement** et **imbrication de séries**.

**Ajouts** :
- §1.2 — « Profondeur de rangement » : notion de **section de rangement** (dossier sans `index.md`, profondeur libre), slug = dernier segment, découverte par parcours récursif, chemin relatif comme clé de routage.
- §1.8 — Encadré « Ne pas confondre avec le rangement » + ligne de règle définissant mécaniquement ce qu'est un conteneur.
- Annexe A — Vérification lint : imbrication limitée à un niveau, profondeur de rangement non contrainte.

**Décisions normatives** :
- La limite d'un seul niveau de la §1.8 porte sur l'**imbrication** (une série dans une série), **pas** sur la profondeur de rangement, qui est libre.
- Le discriminant est mécanique : un dossier parent porteur d'un `index.md` est un conteneur §1.8 ; sans `index.md`, c'est une section de rangement §1.2.
- La découverte des séries est un **parcours récursif** de `<content-root>`. Un adaptateur qui liste le seul premier niveau est non conforme.
- Le slug seul PEUT ne pas être unique dans un corpus ; c'est le chemin relatif à `<content-root>` qui identifie une série.

**Justification** : mesuré sur le corpus de `mathieu-drouet.com` le 2026-07-26 — **303 séries sur 332** sont rangées 2 à 4 segments au-dessus de leur slug (`archives/music/concerts/2010/<slug>/`), profondeur maximale 5. Lues à la lettre de la §1.8, ces séries violaient la limite d'un niveau ; elles n'imbriquent pourtant rien — aucun dossier traversé ne porte d'`index.md`. Le même corpus compte par ailleurs **11 vrais conteneurs §1.8** portant 41 sous-séries, tous conformes : les deux formes coexistent et méritaient d'être nommées séparément.
---

#### Manifeste d'images externalisé (§1.5.1)

Officialisation du **manifeste d'images externalisé** : la liste des images d'une série peut vivre dans un fichier annexe `images.json` plutôt que dans le frontmatter.

**Ajouts** :
- §1.5.1 — Manifeste d'images externalisé : formes courte et longue, ordre de priorité `images:` > `images.json` > `media/`, résolution des URLs, couverture, robustesse.
- §1.2 — La variante « médias externes » mentionne les deux formes.
- §2.0 — Nouvelle obligation du contrat d'adaptateur : prendre en charge le manifeste (conformité v2.6).
- Annexe A — Vérifications lint correspondantes (exclusivité des trois modes, validité du JSON).

**Décisions normatives** :
- Les trois modes (scan de `media/`, `images:` du frontmatter, `images.json`) sont **mutuellement exclusifs par série**, dans cet ordre de priorité inverse.
- L'ordre du manifeste **fait foi** — le tri alphabétique de §1.6 ne s'applique qu'au scan de `media/`. Le fallback de couverture devient « première entrée du tableau ».
- `images.json` n'est ni un média ni un document joint (§1.9) : c'est un fichier de métadonnées, comme `index.md`.
- Rétro-compatibilité : un adaptateur antérieur ignore le fichier et rend une série sans galerie, sans erreur. Aucun contenu existant n'est cassé.

**Justification** : mesuré sur le corpus de `mathieu-drouet.com` le 2026-07-26 — **309 séries sur 332** portent un `images.json` par série, aucune n'utilise le mode distant §1.5, et **aucune n'a de dossier `media/` local** (les images vivent sur Cloudflare R2, synchronisées par un manifeste). Le format n'offrait aucune forme normative pour une liste d'images **générée** : l'inscrire dans le frontmatter fait réécrire `index.md` à chaque synchronisation et impose à tout éditeur de préserver une donnée dérivée qu'il n'a pas produite.

### 2.5-draft — 2026-07-09

Extension de `media/` à **tous les types de documents** : une série peut embarquer des documents joints (PDF, vidéo, audio, archives…) aux côtés de ses images.

**Ajouts** :
- §1.9 — Documents joints : classes de médias (`image` / `video` / `audio` / `document` / `file`), règles de rendu (galerie inchangée, pièces jointes après la galerie), bloc frontmatter optionnel `attachments:`, champ `files[]` en mode distant.
- §2.0 — Nouvelle obligation du contrat d'adaptateur : exposer les documents joints (conformité v2.5).
- §3.1 — Composant `SeriesAttachments` ; §3.2 — `Series.attachments` et interface `Attachment`.
- Annexe A — Vérifications lint correspondantes (classification des fichiers, `cover` = image, cohérence du bloc `attachments:`).

**Décisions normatives** :
- La galerie et la lightbox restent réservées à la classe `image` ; `cover` DOIT être une image. Les invariants §0 / §1.6 sont inchangés.
- Rétro-compatibilité totale : les lecteurs existants globbent les extensions image et ignorent déjà les autres fichiers — aucun contenu ni adaptateur existant n'est cassé. L'exposition des pièces jointes devient une obligation à partir de la conformité v2.5.
- `index.md` n'est jamais un document joint.
- Contrat minimum (§0) : ajout de l'exigence « ne jamais échouer sur un fichier de type inconnu dans `media/` ».

**Justification** : le plugin SPIP `spip2astro` (export SPIP → format Hyperfocale) doit exporter **tous** les documents liés à un contenu SPIP — PDF, sons, vidéos, archives — et pas seulement les images. Plus largement, une série photo réelle s'accompagne souvent de pièces (dossier de presse, tracé GPX, enregistrement) qui n'avaient pas de place normative dans le format.

### 2.4-draft — 2026-06-11

Ajout du profil **Écran** (`screen`) — premier profil **séquentiel** (l'atome n'est plus une collection d'objets triée par date, mais une étape ordonnée par `screen.order`).

**Ajouts** :
- G.6 — Profil **Écran** (`screen`) : bloc `screen:` (`order`/`kind` requis, `stage_id`/`persona`/`theme`/`duration`/`skippable`/`next`/`prev`/`llm_context` optionnels), alignement schema.org/HowToStep (écrans séquencés) et schema.org/WebPageElement (écrans-pages).
- G.7 — « Créer un nouveau profil » (renommé depuis G.6).

**Décisions normatives** :
- Un profil PEUT définir un **ordre canonique alternatif** au tri date desc (§1.6) quand sa nature le justifie — `screen` trie par `screen.order` ascendant. C'est une dérogation explicite, à documenter dans le preset.
- Les invariants §0 restent satisfaits : core non renommé, extension namespacée sous `screen:`, passthrough (§1.3). Un lecteur qui ignore le profil lit un contenu Hyperfocale valide.
- `date` reste optionnelle (`dateRequired: false`), comme `recipe`/`app`/`book`/`place`.

**Justification** : le projet `mdr-terminal-portfolio` (portfolio dual-persona, séquence de boot rétro-OS) modélisait chaque écran de son expérience en contenu hardcodé et dispersé. Le profil `screen` les fait converger vers le squelette Hyperfocale, en généralisant le format aux expériences narratives multi-écrans (onboarding, kiosque, démo pas-à-pas) au-delà des collections d'objets.

### 2.3-draft — 2026-06-08

Officialisation des **profils de contenu** : le squelette universel (dossier + `index.md` + `media/`) n'est plus réservé à la série photo. Cinq profils non-photo sont standardisés comme presets de domaine, chacun avec son bloc d'extension namespacé (à l'image de `iptc:` pour la photo).

**Ajouts** :
- Annexe G — Profils de contenu (presets standardisés) : cadre générique + règles communes + vue d'ensemble.
- G.1 — Profil **Événement** (`event`) : bloc `event:`, alignement schema.org/Event, synergie avec les séries imbriquées (§1.8).
- G.2 — Profil **Recette** (`recipe`) : bloc `recipe:` avec ingrédients/étapes structurés, `dateRequired: false`, alignement schema.org/Recipe.
- G.3 — Profil **Application** (`app`) : bloc `app:`, alignement schema.org/SoftwareApplication.
- G.4 — Profil **Livre** (`book`) : bloc `book:`, alignement schema.org/Book.
- G.5 — Profil **Lieu** (`place`) : bloc `place:`, `gps` réutilisé (compatible `SeriesMap`), alignement schema.org/Place.
- G.6 — Procédure de création d'un nouveau profil.

**Décisions normatives** :
- Un profil réutilise le core **sans le renommer** et n'ajoute que sous une clé d'extension unique. Aucun profil ne casse la rétro-compatibilité : un lecteur qui l'ignore lit toujours un contenu Hyperfocale valide (passthrough §1.3).
- Les invariants §0 (body avant galerie, tri alphabétique de `media/`, cover/fallback, draft) s'appliquent identiquement à tous les profils.
- Seule la conditionnalité de `date` peut varier par preset (`dateRequired: false` pour `recipe` et `app`), dans le respect des contraintes §2.0.1.

**Justification** : plusieurs implémentations du dépôt (preset `recipe` du plugin Astro, variante recettes hors source canonique, agenda d'événements de mathieu-drouet.com) divergeaient faute de vocabulaire officiel. L'Annexe G les fait converger vers un cadre unique, dérivé de la spec générique.

### 2.2-draft — 2026-05-19

Officialisation des **séries imbriquées** (séries conteneur + sous-séries) après observation du pattern dans le site `mathieu-drouet.com` (festivals 2026 : `dragatypie-3-la-brat-cave-lille/` et `daimonion-fest-28-fev-2026-faches/` regroupant les performances d'artistes en sous-dossiers).

**Ajouts** :
- §1.8 — Séries imbriquées (conteneur) : structure filesystem, règles, cover du conteneur, URLs, listing global, recommandations de frontmatter, compatibilité.

**Décisions normatives** :
- Une seule profondeur d'imbrication autorisée (pas de récursion infinie).
- Le champ `cover` du conteneur PEUT traverser un sous-dossier vers une image d'une sous-série — dérogation explicite à la règle "pas de récursion dans `media/`" (§1.6).
- Le listing global PEUT aplatir ou hiérarchiser ; ce choix est de la responsabilité de l'adaptateur, à expliciter en config.

**Justification** : permettre de représenter proprement les évènements à line-up multiple (festivals, expositions collectives, reportages chapitrés) sans dupliquer le contexte du conteneur dans chaque sous-série.

### 2.1-draft — 2026-05-15

Première révision normative après audit de conformité des implémentations de référence (plugin Astro, site mathieu-drouet.com, exporter Lightroom SwiftUI + Tauri).

**Ajouts** :
- §0.5 — État des implémentations de référence (tableau de conformité)
- §1.3 — Champs `featured` et `tags` (officialisation de patterns observés)
- §1.3 — Clarification de la relation `tags` ↔ `iptc.keywords`
- §2.0.1 — Presets de domaine (officialisation du pattern Astro)
- §2.7 — Dual naming mode des images (`sequential` vs `original`)
- §2.7 — Bloc `translations:` pour i18n par série
- Annexe F — Stratégie 3 (collections séparées par locale)
- Annexe F — Stratégie 4 (bloc `translations:` dans frontmatter)
- Annexe F — Tableau d'aide au choix de stratégie i18n

**Décisions normatives** :
- Le nom canonique du dossier d'images reste `media/` (et non `images/`). Le site `mathieu-drouet.com` utilise `images/` par héritage historique — un plan de migration est documenté dans son propre dépôt (`docs/migration-spec-v2.1.md`).
- Le nom canonique du champ texte d'introduction reste `description` (et non `intro`). Même remarque que ci-dessus.
- Les implémentations qui divergent restent fonctionnelles, mais la cible de convergence est cette spec.

**Suppression des copies internes** :
- `hyperfocale-astro-plugins/spec-hyperfocale.md` (copie partielle, masquait des omissions) — remplacée par une note pointant vers cette spec.
- `Recipes-hyperfocale/spec-hyperfocale.md` (copie obsolète) — remplacée par une note pointant vers cette spec. La variante recettes vit dans `Recipes-hyperfocale/docs/spec-hyperfocale-v2.md` (extension projet, hors source canonique).

### 2.0-draft — antérieur à 2026-05-15

Première rédaction de la spec multi-plateforme (Astro, Next.js, Hugo, 11ty, Obsidian, CMS headless, Exporter Lightroom). Architecture en trois couches (format, adaptateurs, composants UI).
