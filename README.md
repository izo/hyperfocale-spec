# hyperfocale-spec

**Source de vérité canonique** du format Hyperfocale — standard ouvert pour la gestion de séries photo, portable entre tous les outils.

> Toute évolution du format passe d'abord par une PR contre ce dépôt. Les implémentations (plugin Astro, site mathieu-drouet.com, exporter Lightroom, projet Recipes) suivent cette spec — elles ne la précèdent pas.

## Qu'est-ce que le format Hyperfocale ?

Un **contenu Hyperfocale** est une série photo : un dossier autonome contenant des images et un fichier Markdown avec frontmatter.

```
bretagne-2024/
├── index.md
└── media/
    ├── 01.jpg
    ├── 02.jpg
    └── ...
```

Un corpus peut dire où vivent ses séries et ses pages dans un fichier `hyperfocale.json` à sa racine (§1.13) ; les dossiers dont le nom commence par `_` ne sont jamais publiés.

Deux champs suffisent pour être valide :

```yaml
---
title: "Bretagne 2024"
date: 2024-06-15
---
```

Le reste (métadonnées IPTC, GPS, couverture, mots-clés...) est optionnel et standardisé.

## Pourquoi ce format ?

- **Portable** — le même dossier fonctionne dans Astro, Next.js, Hugo, Obsidian, ou un CMS headless
- **Markdown-first** — lisible et éditable dans n'importe quel éditeur
- **Filesystem = API** — pas de base de données, pas de config à maintenir
- **IPTC-compatible** — les métadonnées photo suivent le standard professionnel de l'industrie

## Écosystème

| Outil | Dépôt | Rôle |
|-------|-------|------|
| `@regrets/hyperfocale` (v0.25.1 sur npm ; v0.28.0 sur `main`, non publiée) | https://github.com/izo/hyperfocale-astro-plugins | Plugin Astro 7 — schéma Zod, collections, presets, composants ; outils d'ingestion de la couche 4 (snapshot, diff, validation, garde, providers filesystem, Dropbox, WebDAV ; iCloud Drive à partir de la 0.28.0) |
| Exporter Lightroom | https://github.com/izo/hyperfocale-exporter-app | Export LR → format Hyperfocale avec métadonnées IPTC |
| Hyperfocale CMS | https://github.com/izo/hyperfocale-cms | Éditeur Swift (CLI, macOS, iOS) — ouvrir et éditer une série sans écrire de YAML. Le CMS écrit dans un dossier de travail synchronisé (iCloud Drive pour la v1, Dropbox ensuite) et ne publie pas : un outil d'ingestion (couche 4) publie |
| hyperfocale-vault | https://github.com/izo/hyperfocale-vault | Gestion de projets photo macOS — producteur du dossier de travail (G.12, repris par Hyperfocus) |
| `mathieu-drouet.com` | https://github.com/izo/mdr-monorepo | Archive photo grandeur nature, premier pipeline d'ingestion (couche 4) |
| `laurenceguenoun.com` | https://github.com/izo/laurenceguenoun | Portfolio, plugin en couche data seule, contenu synchronisé depuis iCloud Drive |
| `hyperfocale.app` | https://github.com/izo/hyperfocale.app | Site de l'écosystème, lui-même une archive Hyperfocale |

L'état de conformité de chacun est en **§0.5** de la spec.

> **Site vitrine.** `hyperfocale.app` présente l'écosystème. Le dépôt `izo/hyperforcale-site` (graphie sic) y a été repris le 2026-10-20 et est à archiver.

## Lire la spec

→ [`spec-hyperfocale.md`](./spec-hyperfocale.md)

La spec est organisée en quatre couches, précédées d'une spec générique :

| Couche | Contenu |
|--------|---------|
| **0 — Spec générique** | Description normative autosuffisante — lire ça pour implémenter un adaptateur |
| **1 — Format de contenu** | Filesystem, frontmatter, règles métier, types de données |
| **2 — Adaptateurs** | Astro, Next.js, Hugo, 11ty, Obsidian (+ plugin), CMS headless, Lightroom |
| **3 — Composants UI** | Vocabulaire partagé (SeriesCard, Gallery, Lightbox...) |
| **4 — Ingestion** | Contrat des outils qui publient un corpus édité dans Dropbox, iCloud Drive, WebDAV… : snapshot, diff, diagnostics, garde de publication. Ne change rien à ce qu'un lecteur doit faire |

La couche 4 s'accompagne de **fixtures de conformité** cross-language, dans [`fixtures/ingestion/`](./fixtures/ingestion/) : corpus d'entrée et résultats attendus que toute implémentation — TypeScript, Swift ou autre — doit reproduire à l'identique. La couche 1 a les siennes pour ses fonctions pures (tri, parent d'une série, routes) dans [`fixtures/format/`](./fixtures/format/), et la récupération d'URL dans [`fixtures/security/`](./fixtures/security/).

Au-delà de la série photo, l'**Annexe G** standardise **onze profils de contenu** réutilisant le même squelette — la série (`series`) et dix extensions hors noyau : Événement (`event`), Recette (`recipe`), Application (`app`), Livre (`book`), Lieu (`place`), Écran (`screen`), Portfolio (`portfolio`), Musique (`music`), Catalogue (`catalog`), Presse (`press`). Un douzième, Livraison (`delivery`, G.13), ne décrit pas un type de contenu : il s'ajoute à une série remise à un client — archive à télécharger, sondage noté de 1 à 5 — et ses réponses reviennent dans la source sous `_responses/`, dossier que l'ingestion ne publie jamais (§4.2).

Le travail qui **précède** la publication — projets, originaux (RAW, sidecars `.xmp`), sélection — relève d'**[Hyperfocus](https://github.com/izo/hyperfocus)** ([`spec-hyperfocus.md`](https://github.com/izo/hyperfocus/blob/main/spec-hyperfocus.md)), qui découle de cette spec : l'ancien profil Projet (G.12) y est passé en 2.14. Un dossier de travail ne se publie jamais tel quel, mais par export vers une série ; ici, les lecteurs ignorent les originaux et la publication les écarte (§1.9, §4.11).

## Statut

`v2.20-draft` — spécification active, source de vérité canonique. Voir le **Changelog** en fin de `spec-hyperfocale.md` pour l'historique des révisions.
