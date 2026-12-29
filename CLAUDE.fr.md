# Yggdrasil Archive

## Cahier des charges fonctionnel et technique

| | |
|---|---|
| **Version** | 1.0 (brouillon pour revue) |
| **Statut** | En cours de définition |
| **Langues** | Français (ce document · `CLAUDE.fr.md`) · English : `CLAUDE.en.md` |
| **Destinataires** | Équipe de développement et agents de codage IA (Claude Code) |

> **Utilisation avec Claude Code** : copier ce fichier en `CLAUDE.md` à la racine du dépôt. Claude Code le lit à chaque session. Pour avancer par étapes : « Implémente la Phase 1, module par module, en cochant les cases au fur et à mesure. »

## Sommaire

1. [Vision et principes](#1-vision-et-principes)
2. [Politique de contenu](#2-politique-de-contenu)
3. [Système de classification (fandoms et tags)](#3-système-de-classification-fandoms-et-tags)
4. [Règles de travail pour les agents de codage](#4-règles-de-travail-pour-les-agents-de-codage)
5. [Architecture, stack et coûts maîtrisés](#5-architecture-stack-et-coûts-maîtrisés)
6. [Exigences transversales](#6-exigences-transversales)
7. [Feuille de route et fonctionnalités](#7-feuille-de-route-et-fonctionnalités)
8. [Journal des décisions techniques](#8-journal-des-décisions-techniques)
9. [Critères d'acceptation globaux](#9-critères-dacceptation-globaux)
10. [Annexe : glossaire](#10-annexe--glossaire)

---

## 1. Vision et principes

**Yggdrasil Archive** est une plateforme de fanfiction consacrée aux récits de **scénario, de worldbuilding et de systèmes de pouvoir** : AU, crossovers, fusion fics et what ifs. La romance y est bienvenue comme sous-intrigue, jamais comme cœur du récit. Elle reprend les fonctions de fanfiction.net, corrige ses défauts (interface vieillissante, bots, sécurité faible, publicités intrusives, messagerie archaïque) et évite l'excès de tags d'AO3.

Principes directeurs :

1. **Pertinence** : vocabulaire de classification fermé, crossovers limités, aucun tag libre.
2. **Sécurité et vie privée par conception** : séparation identité/pseudonyme, éditeur fermé, zéro connaissance par défaut.
3. **Accessibilité native** : mode sombre, polices adaptées, affichage simplifié, lecteurs d'écran, braille, DAISY.
4. **Modération proactive** : outils de blocage, triage prioritaire des signalements, équipe active.
5. **Aucune friction commerciale intrusive** : pas de publicité dans les chapitres, abonnement strictement cosmétique.

---

## 2. Politique de contenu

### 2.1 Contenu accepté

Yggdrasil Archive accueille des récits dont **le cœur de l'intrigue n'est pas la romance**. On y vient pour un scénario, du worldbuilding et des systèmes de pouvoir, notamment :

- **AU** (univers alternatifs) ;
- **crossovers** (voir section 3.2) ;
- **fusion fics** ;
- **what ifs** (uchronies et divergences de canon).

### 2.2 Contenu interdit

| Catégorie | Description |
|---|---|
| **NSFW** | Contenu sexuellement explicite ou pornographique, sous toute forme (texte, couverture, image, profil). |
| **Lemons** | Scènes sexuelles ou érotiques, explicites ou suggestives. |
| **Fics centrées sur la romance** | Récits dont **le cœur de l'intrigue** est une romance, quelle que soit l'orientation des personnages ou le sous-genre (slash, femslash, hétéro, AU à prémisse romantique comme les coffee shop AU, etc.). Le genre « Romance » et les tags de couple (« A/B ») n'existent pas sur le site. |
| **Guerres de ships** | Promotion agressive, dénigrement ou comparaison conflictuelle de ships dans les commentaires, forums, messages publics et notes d'auteur. |
| **Monétisation individuelle** | Tout lien ou appel au financement personnel (Patreon, Ko-fi, PayPal, Tipeee, boutiques en ligne, commissions payantes) dans les chapitres, notes d'auteur, résumés ou profils. La fanfiction relève strictement de la culture du don gratuit. |
| **Commercialisation d'œuvres dérivées (*Filing off the serial numbers*)** | Toute tentative de retirer une fanfiction pour la republier à des fins commerciales (auto-édition, Amazon KDP, librairie) ou d'utiliser la plateforme comme tremplin promotionnel vers une version payante. Toute infraction entraîne le retrait immédiat de l'œuvre et le bannissement définitif du compte. |
| **Quests et récits pilotés par vote** | Récits interactifs où l'intrigue dépend de votes ou d'enchères des lecteurs entre les chapitres. L'auteur doit porter une structure narrative construite. |

### 2.3 Zones de tolérance

- Les romances **canon ou non canon** peuvent être développées et mises en scène en **sous-intrigue**, pour des personnages principaux comme secondaires, **à condition que le cœur du récit reste le scénario, le worldbuilding ou les systèmes de pouvoir**.
- **Critère de modération** (test de suppression) : si l'on retire le fil romantique, l'intrigue principale doit tenir debout. La règle s'applique **à l'identique quelle que soit l'orientation** des personnages.
- Les scènes romantiques (déclarations, baisers, vie de couple) sont acceptées ; les scènes **sexuelles** restent interdites (section 2.2).
- Les relations **non romantiques** (amitié, famille, rivalité, famille choisie) sont acceptées et encouragées.
- La **violence** est autorisée selon la classification et les avertissements de contenu (section 3.4).
- Les abonnements cosmétiques et les dons **à la plateforme elle-même** (section 7, Phase 4) ne relèvent pas de la monétisation individuelle interdite.

### 2.4 Application

- [ ] **Contrôle automatique à la publication, strictement limité** à : (1) tout contenu **sexuellement explicite (NSFW)** dans les textes, résumés, notes d'auteur et images ; (2) les **mentions explicites de couple** (« A/B », « A x B ») dans les métadonnées et les résumés. Confiance élevée : publication bloquée avec explication. Confiance moyenne : envoi en file de revue humaine. L'auteur peut contester.
- [ ] **Règle « intrigue principale non romantique »** (test de suppression, section 2.3) : évaluée **exclusivement par la modération humaine, sur signalement**, et jamais par blocage automatique, afin d'éviter les faux positifs sur les récits d'amitié forte ou de famille choisie.
- [ ] **Catégories de signalement dédiées** : « Contenu interdit (NSFW / fic centrée sur la romance) », « Guerre de ships », « Monétisation ou commercialisation » et « Récit piloté par vote ».
- [ ] **Règle des commentaires et forums** : les pressions pour imposer une relation à l'auteur et le dénigrement de ships sont retirés et sanctionnables.
- [ ] **Sanctions graduées** : avertissement, retrait, suspension temporaire, bannissement, avec procédure d'appel.
- [ ] **Guide de modération** documenté dans `docs/moderation-guidelines.md`, avec exemples de cas limites (définition du « cœur de l'intrigue » et test de suppression).
- [ ] **Conséquences techniques** : aucun genre « Romance », aucun tag de couple, aucun niveau de classification autorisant du contenu sexuel (le niveau 16+ est strictement sans contenu sexuel). L'avertissement « Sous-intrigue romantique » (section 3.4) permet aux lecteurs de filtrer ces récits.

---

## 3. Système de classification (fandoms et tags)

### 3.1 Principes

- Le système fonctionne comme des **dossiers de briques intelligentes et pré-rangées** : légers, logiques, intuitifs.
- Le **vocabulaire est fermé**. L'utilisateur **ne crée aucun tag libre** : il choisit parmi les fandoms, personnages et tags fournis par le site.
- Une **boîte** (dossier) regroupe des **briques** (fandoms ou tags) selon des règles : choix unique ou multiple, plafond, exclusions, implications.
- Un utilisateur peut **proposer** une brique manquante via un formulaire ; seuls les modérateurs la créent.
- Interface : navigation par dossiers repliables **et** recherche instantanée, entièrement utilisable au clavier et au lecteur d'écran.

### 3.2 Fandoms parents et enfants

**Définition d'un crossover :**

> **Un crossover est une fanfiction de 2 fandoms ou plus d'univers différents. Les œuvres mélangeant plusieurs itérations et licences d'un même univers (ex. : Batman et Arrow de DC Comics) ne seront pas comptées comme telles.**

Chaque fandom appartient à une arborescence :

- **Fandom racine** (ou « fandom mère ») : représente un **univers**.
- **Sous-fandom** (ou « fandom enfant ») : itération, jeu, saison, adaptation ou licence appartenant au même univers.

| Racine | Sous-fandoms (exemples) |
|---|---|
| Xenoblade Chronicles | Xenoblade Chronicles 1, 2, 3, X |
| DC Comics | Batman, Superman, Arrow, The Flash, Justice League, etc. |
| Dragon Ball | Dragon Ball Z, Dragon Ball Super, etc. |
| RWBY | (aucun) |

#### Règles de normalisation

À l'enregistrement d'une œuvre, la sélection de fandoms est **normalisée** :

1. **R1.** Regrouper les fandoms sélectionnés par racine.
2. **R2.** Si un groupe contient **au moins deux briques distinctes** (deux sous-fandoms, ou la racine et l'un de ses sous-fandoms), il est **remplacé par la racine**.
3. **R3.** Si un groupe contient **une seule brique**, elle est **conservée telle quelle** (sous-fandom ou racine).
4. **R4.** L'œuvre est un **crossover** si et seulement si le résultat contient **au moins deux racines distinctes**. Le tag « Crossover » est attribué automatiquement.
5. **R5.** Après normalisation, une œuvre comporte **de 1 à 4 fandoms racines au maximum** (2 à 3 recommandés dans l'interface). Au-delà, la saisie est refusée avec un message clair. **Aucun tag de type « Multi-Crossover »** ou équivalent ne peut contourner cette limite.
6. **R6.** L'interface **informe** l'auteur de la normalisation (« Xenoblade Chronicles 1 et 2 ont été regroupés sous Xenoblade Chronicles »).
7. **R7. Recherche** : choisir une racine retourne toutes les œuvres de ses sous-fandoms ; choisir un sous-fandom retourne les œuvres qui le portent, ainsi que celles dont l'auteur l'avait déclaré avant regroupement (conservé en base mais non affiché).
8. **R8. Personnages** : chaque personnage est rattaché au sous-fandom le plus précis ; les sélecteurs et filtres les affichent **groupés par fandom**.
9. **R9. Plafond de personnages** : une œuvre déclare **4 à 6 personnages principaux au maximum** (plafond dur : 6 ; 4 suggérés par l'interface), sur le modèle de FanFiction.net, afin d'éviter la pollution de l'index de recherche.

#### Cas de test obligatoires

| Sélection de l'auteur | Fandoms affichés | Crossover ? |
|---|---|---|
| Xenoblade Chronicles 2 + Dragon Ball | Xenoblade Chronicles 2 × Dragon Ball | Oui |
| Xenoblade Chronicles 2 + Xenoblade Chronicles 3 | Xenoblade Chronicles | Non |
| Xenoblade Chronicles 1 + 2 + RWBY | Xenoblade Chronicles × RWBY | Oui |
| Xenoblade Chronicles + Xenoblade Chronicles 2 | Xenoblade Chronicles | Non |
| Xenoblade Chronicles 2 seul | Xenoblade Chronicles 2 | Non |
| Batman + Arrow | DC Comics | Non |
| Batman + Arrow + Star Wars | DC Comics × Star Wars | Oui |
| Cinq racines différentes | Refus (maximum 4) | Sans objet |

#### Modèle de données (extrait)

```sql
CREATE TABLE fandom (
  id         BIGSERIAL PRIMARY KEY,
  slug       TEXT   NOT NULL UNIQUE,
  name       JSONB  NOT NULL,                       -- {"fr": "...", "en": "..."}
  parent_id  BIGINT REFERENCES fandom(id),
  root_id    BIGINT NOT NULL REFERENCES fandom(id), -- égal à id pour une racine
  path       LTREE  NOT NULL,
  status     TEXT   NOT NULL DEFAULT 'active'
);

CREATE TABLE work_fandom (
  work_id    BIGINT NOT NULL,
  fandom_id  BIGINT NOT NULL REFERENCES fandom(id),
  kind       TEXT   NOT NULL CHECK (kind IN ('declared', 'displayed')),
  PRIMARY KEY (work_id, fandom_id, kind)
);
```

```text
normalize(selection):
    groups    = group_by(selection, node -> node.root)
    displayed = []
    for root, nodes in groups:
        distinct = unique(nodes)
        displayed.add(distinct[0] if len(distinct) == 1 else root)
    assert 1 <= len(displayed) <= 4
    is_crossover = len(displayed) >= 2
```

La validation s'effectue **côté API et côté base de données** (contrainte ou déclencheur), jamais uniquement dans l'interface.

### 3.3 Gestion de l'arborescence

- [ ] Création, fusion, déplacement et archivage des fandoms réservés aux modérateurs, avec journal d'audit.
- [ ] Profondeur maximale de 3 niveaux (racine, sous-fandom, sous-sous-fandom éventuel).
- [ ] Fusion d'un fandom : redirection des œuvres, personnages et abonnements.
- [ ] Alias et noms alternatifs (traductions, abréviations : « XC2 », « DBZ ») pour la recherche instantanée.

### 3.4 Tags : boîtes et règles

| Boîte | Choix | Plafond | Exemples |
|---|---|---|---|
| **Type de récit** | Multiple | 3 | AU, Fusion fic, What if, Canon Divergence, Self-Insert (SI), Original Character (OC-centric) (« Crossover » est attribué automatiquement) |
| **Genre** | Multiple | 3 | Aventure, Drame, Humour, Mystère, Fantasy, Science-fiction |
| **Tropes** (arborescence) | Multiple | 5 | Voyage dans le temps → Peggy Sue ; Réincarnation → Isekai ; Famille choisie ; Progression / Power System ; Rational / Competent Protagonist |
| **Ton** | Unique | 1 | Léger, Sombre, Épique |
| **Avertissements de contenu** | Multiple | Aucun | Violence graphique, Mort de personnage majeur, Thèmes sensibles, **Sous-intrigue romantique** |

Règles du moteur de tags :

- [ ] **Plafond global** : environ 10 briques hors avertissements.
- [ ] **Implications** : choisir « Peggy Sue » ajoute automatiquement « Voyage dans le temps » (non affiché en double).
- [ ] **Exclusions** : certaines briques s'excluent mutuellement (configurable par le modérateur).
- [ ] **Sans spoiler** : le vocabulaire décrit la prémisse, jamais le dénouement. Les briques à risque sont rangées dans la boîte « Avertissements », repliable par défaut côté lecteur.
- [ ] **Classification** : trois niveaux officiels : **Tous publics**, **13+** et **16+** (Mature : violence et thèmes sombres uniquement, **strictement sans contenu sexuel**).
- [ ] **Statut** et **longueur** sont des champs de l'œuvre, pas des tags.

---

## 4. Règles de travail pour les agents de codage

1. **Procéder par phases** (section 7). Ne pas entamer une phase avant que les tests de la précédente soient au vert.
2. **Tests** pour chaque module (unitaires et intégration). Les règles de sécurité, de confidentialité et de normalisation des fandoms ont des tests dédiés.
3. **Sécurité par défaut** : aucune entrée affichée sans validation ni sanitisation ; requêtes SQL paramétrées ; aucun secret dans le dépôt (variables d'environnement et `.env.example`).
4. **Accessibilité** : chaque composant respecte WCAG 2.2 AA.
5. **Internationalisation** : toute chaîne d'interface passe par le système i18n (français par défaut, anglais ensuite).
6. **Petits commits** avec messages clairs ; décisions d'architecture dans `docs/adr/`.
7. **Ne jamais simuler** une fonctionnalité de sécurité. Si elle est impossible telle quelle (section 8), implémenter l'alternative décrite et documenter la limite.
8. **Dépendances** : vérifier qu'elles sont maintenues et sans vulnérabilité connue avant ajout.

---

## 5. Architecture, stack et coûts maîtrisés

| Couche | Choix recommandé |
|---|---|
| Frontend | Next.js (App Router), TypeScript, Tailwind CSS (rendu serveur pour le SEO et le Mode Lecture) |
| Backend | NestJS (TypeScript) ou Django ; API REST et WebSocket |
| Base de données | PostgreSQL (`ltree`, `pg_trgm`) ; **deux bases ou schémas séparés : identité et public** |
| Recherche | **PostgreSQL Full-Text Search natif** (`tsvector` et `pg_trgm`) avec indexation sur entiers (`BIGINT`) pour le MVP et les premières centaines de milliers d'œuvres ; aucun serveur de recherche séparé à maintenir |
| Éditeur riche | TipTap (contenu JSON structuré, pas de HTML brut) |
| Temps réel | WebSocket (ou Matrix) et Web Push (VAPID) |
| Fichiers | Stockage compatible S3 (Cloudflare R2) ; traitement d'images avec `sharp` |
| Authentification | WebAuthn / Passkeys (SimpleWebAuthn) et TOTP |
| CDN et protection | Cloudflare (Free ou Pro), Turnstile, règles WAF |
| Tâches asynchrones | BullMQ (Redis) ou Celery |
| Déploiement et hébergement | Architecture **monolithique modulaire** sous Docker Compose (VPS + Cloudflare R2) ; GitHub Actions pour la CI/CD |

**Cache périphérique et compression**
- [ ] Chapitres et index : `Cache-Control: public, s-maxage=86400, stale-while-revalidate=3600`.
- [ ] **Purge ciblée** via l'API Cloudflare lors de l'édition d'un chapitre ou d'une œuvre.
- [ ] Compression **Zstd** et **Brotli**.
- [ ] Les contenus personnalisés (bibliothèque, messages, brouillons) ne sont jamais mis en cache public (`Cache-Control: private, no-store`).

---

## 6. Exigences transversales

### 6.1 Sécurité et vie privée

- **Séparation identité / pseudonyme** : la base « identité » (e-mail, passkey, 2FA, facturation) est physiquement séparée de la base publique (pseudonyme, œuvres). Seul un identifiant opaque (HMAC, clé hors base) les relie. Une injection SQL sur la base publique ne doit jamais révéler d'adresse e-mail.
- **Zéro connaissance par défaut** : l'historique et la progression de lecture restent dans le navigateur (IndexedDB) ; ils ne sont envoyés au serveur que sur activation explicite.
- **HTML jamais brut** : contenu stocké en JSON (schéma TipTap) et rendu par composants ; tout HTML passe par un sanitiseur strict (liste blanche). Pas de CSS personnalisé.
- **En-têtes de sécurité** : CSP stricte, HSTS, `X-Content-Type-Options`, `Referrer-Policy` ; cookies `HttpOnly`, `Secure`, `SameSite`.
- **Journalisation** des actions de modération et d'administration, sans donnée personnelle superflue.
- **Âge** : âge minimal d'inscription selon la juridiction (13 ans pour COPPA ; 15 ans pour le consentement RGPD en France), par **déclaration** à l'inscription, sans pièce d'identité. Le site ne contenant aucun contenu sexuel, la déclaration d'âge sert au consentement RGPD/COPPA et au masquage par défaut du contenu **16+** pour les comptes déclarant moins de 16 ans *(hypothèse à valider)*.

### 6.2 Accessibilité

Voir section 7, Phase 1 (« Lecture et accessibilité ») et Phase 4 (« Formats accessibles »). Cible : WCAG 2.2 AA minimum.

---

## 7. Feuille de route et fonctionnalités

### Phase 0 : Fondations

- [ ] Monorepo, CI, linting, formatage, tests, Docker Compose.
- [ ] Deux bases PostgreSQL (identité / public) et migrations.
- [ ] Authentification : e-mail, Passkeys, TOTP.
- [ ] Sessions sécurisées, protection CSRF, limitation de débit de base.
- [ ] Cloudflare Turnstile sur inscription, connexion et commentaires.
- [ ] Système de design : thèmes clair et sombre, typographie, composants accessibles.

### Phase 1 : MVP de publication et de lecture

**Classification** (spécification complète en section 3)
- [ ] Arborescence de fandoms, normalisation R1 à R9 et jeu de tests de la section 3.2.
- [ ] Personnages rattachés à leur fandom et groupés par fandom dans les filtres.
- [ ] Boîtes de tags, règles d'implication et d'exclusion, plafonds, aucune création libre.
- [ ] Formulaire de proposition de brique, file de validation pour modérateurs.

**Écriture et import**
- [ ] Éditeur de chapitres TipTap, enregistrement automatique, historique de versions.
- [ ] **Copier-coller depuis Google Docs et Word** avec conservation de la mise en forme (gras, italique, titres, listes, séparateurs). Aucun « Document Manager ».
- [ ] Éditeur riche **fermé** : aucun HTML, CSS ou JS brut.
- [ ] Séries, ordre des chapitres, notes d'auteur, statut (en cours, terminé, abandonné).
- [ ] **Import par glisser-déposer** de fichiers `.docx`, `.odt` et `.md`.
- [ ] Bouton **« Aperçu lecteur réel »** avant publication (Mode Sombre, Mode Lecture Chrome, Mobile, Affichage Simplifié).
- [ ] **Planification de publication** (date et heure programmées).

**Contrôle de conformité**
- [ ] Contrôle à la publication (section 2.4).
- [ ] Nettoyage **EXIF** automatique de toute image importée (GPS, date, modèle d'appareil).
- [ ] **Alerte de liaison** : si une note d'auteur ou un profil contient un lien potentiellement identifiant (wishlist, LinkedIn, réseau personnel), la publication est bloquée avec un avertissement privé.

**Lecture et accessibilité**
- [ ] **Mode sombre natif** (système et bascule manuelle).
- [ ] Options de police : taille, interligne, largeur de colonne ; **Luciole** et **OpenDyslexic** intégrées (auto-hébergées).
- [ ] Compatibilité avec le **Mode Lecture de Chrome** : balisage sémantique, rendu serveur, aucun bruit injecté dans le texte.
- [ ] Navigation clavier complète.

**Confort de lecture (« Le Sanctuaire »)**
- [ ] **Barre de progression** et **temps de lecture restant** en haut de chapitre.
- [ ] **Notes d'auteur** dans des encarts distincts, repliés automatiquement au-delà de 4 lignes.
- [ ] Option **« Mode Focus Paragraphe »** (atténuation des paragraphes adjacents).
- [ ] **Navigation clavier** (flèches gauche et droite) et **gestes mobiles** entre chapitres.

**Affichage simplifié, lecteurs d'écran et braille**
- [ ] Mode **« Affichage simplifié »** en un clic : colonne unique, sans image décorative ni animation, navigation réduite (précédent, table des matières, suivant), cibles tactiles d'au moins 44 × 44 px, langage d'interface clair. La lecture d'un chapitre **fonctionne sans JavaScript**.
- [ ] Respect de `prefers-reduced-motion`, `prefers-contrast`, `prefers-color-scheme` ; zoom jusqu'à 400 % ; espacement du texte modifiable (WCAG 1.4.12).
- [ ] **Lecteurs d'écran** : repères (landmarks), hiérarchie de titres cohérente (le titre du chapitre est le `h1`), lien d'évitement, table des matières navigable, aucun piège clavier, `aria-live` pour notifications et erreurs, libellés explicites, séparateurs de scène avec `role="separator"`.
- [ ] **Texte alternatif obligatoire** pour couvertures et images, avec aide à la rédaction.
- [ ] **Afficheurs braille** : pas d'ASCII art, pas d'emojis ou de symboles décoratifs comme séparateurs sans équivalent textuel, noms accessibles courts, ordre de lecture identique à l'ordre visuel.
- [ ] Tests : axe-core en CI, parcours clavier automatisés (Playwright), tests manuels avec NVDA, VoiceOver et TalkBack (JAWS si possible).
- [ ] **Déclaration d'accessibilité** publique et contact dédié.

**Basse vision**
- [ ] **Palettes cliniques prédéfinies** : contraste inversé pur (`#FFFFFF` sur `#000000`), sépia doux, jaune ambré (`#FFD700`) sur bleu nuit (`#0A1128`).
- [ ] Réglages **séparés** : taille du texte (jusqu'à **300 %**), interligne, espacement des lettres et des mots, largeur de colonne.
- [ ] Option **Règle de lecture** (*Reading Ruler*).
- [ ] Bouton global en barre supérieure **« Masquer toutes les décorations »**.

**Lecteurs d'écran (compléments)**
- [ ] **Liens d'évitement rapides** à l'ouverture d'un chapitre : Texte, Notes, Chapitre suivant, Commentaires.
- [ ] **Conversion automatique dans TipTap** des séparateurs (`***`, `---`) en `<hr role="separator" aria-label="Changement de scène">`, libellé personnalisable par l'auteur.
- [ ] Annonces `aria-live="polite"` pour les actions.
- [ ] **Ordre DOM des cartes d'histoires** optimisé pour la synthèse vocale : résumé lu avant les tags, ces derniers placés dans un bloc repliable `<details>`.

**Synthèse vocale intégrée**
- [ ] Lecteur audio minimaliste en haut de chapitre, basé sur la **Web Speech API** native (aucun coût serveur), vitesse réglable de 0,8x à 2,5x, surlignage du paragraphe lu.

**Auteurs malvoyants et non-voyants**
- [ ] **Barre d'outils TipTap** pilotable intégralement au clavier (*roving tabindex*), avec annonces d'état.
- [ ] **Sélecteurs de classification** (fandoms, personnages, tags) conformes au patron **WAI-ARIA Combobox**.
- [ ] **Vérificateur d'accessibilité pré-publication** : alternatives textuelles manquantes, paragraphes tout en majuscules, séparateurs non sémantiques.
- [ ] Raccourcis clavier complets du mode suggestion bêta (voir Phase 3).

**Exploration et Recherche (inspiré de l'UX Minkly)**
- [ ] **Bandeau de navigation rapide** : barre horizontale accessible au clavier listant les types de récit (`AU`, `Crossover`, `Fusion fic`, `What if`) et genres principaux (`Action`, `Aventure`, `Fantasy`, `Sci-Fi`, `Mystère`) pour un filtrage en un clic.
- [ ] **Onglets structurels** en tête de liste : `Tout`, `One-Shots`, `Séries longues`, `Crossovers`, `Avec Codex`.
- [ ] **Vitrine éditoriale (« Fictions du mois »)** en haut de la page Explorer mettant en avant les œuvres primées et leurs fanarts commandés (masquable via « Masquer toutes les décorations » et désactivé en Affichage simplifié).
- [ ] **Double mode d'affichage** avec bascule persistante :
  - **Vue Affiche (grille)** : couverture ratio `2:3` (ou couverture typographique générée automatiquement par défaut selon le fandom), titre, fandoms normalisés, 2 genres max, badge de classification (`Tous publics`, `13+`, `16+`).
  - **Vue Détaillée (archive)** : (1) titre et fandoms normalisés ; (2) statut, mots totaux, ratio mots/chapitre, temps de lecture, classification ; (3) résumé tronqué à 4 lignes avec « Lire la suite » ; (4) briques colorées par catégorie, **avertissements masqués par défaut**.
- [ ] **Tri explicite** (sans métrique de popularité passive) : *Dernière mise à jour*, *Nouveautés*, *Nombre de mots*, *Commentaires construits*.
- [ ] **Panneau de filtres avancés** : fandom (parents/enfants), personnage, type de récit, genre, tropes, ton, longueur, statut, langue, classification, ratio mots/chapitre, fraîcheur et régularité des mises à jour, et filtres d'exclusion (tags, avertissements).

**SEO et URLs canoniques**
- [ ] **Routes de crossovers canoniques** : `/crossovers/[slugA]-x-[slugB]`, slugs classés dans l'**ordre alphabétique strict** ; redirection **permanente 301** si l'ordre est inversé. Toute œuvre de 3 ou 4 fandoms apparaît automatiquement dans les pages de toutes les paires correspondantes.
- [ ] **Rendu côté serveur** (Next.js App Router) avec `<title>` et `<h1>` calibrés : `[Fandom A] × [Fandom B] Crossovers — Yggdrasil Archive`.
- [ ] Données structurées **JSON-LD** (Schema.org `Book` / `CreativeWork`).
- [ ] **Sitemaps XML dynamiques** découpés, excluant les paires sans œuvre publiée.

**Publicité**
- [ ] Aucune bannière dans le texte des chapitres.

### Phase 2 : Communauté, modération, statistiques

**Commentaires et blocage**
- [ ] Commentaires (invités et membres), réponses imbriquées limitées.
- [ ] **Blocage absolu** : un utilisateur bloqué ne peut plus commenter, envoyer de messages, citer l'auteur dans des listes publiques ni (connecté) lire ses œuvres. Limite documentée : une œuvre publique reste lisible déconnecté, sauf option « lecture réservée aux membres ».
- [ ] **Mode Bouclier** en un clic : commentaires invités fermés, approbation obligatoire des comptes de moins de 30 jours.
- [ ] **Commentaires cloisonnés par chapitre** (« Au point où j'en suis ») : un lecteur ne voit que les commentaires des chapitres qu'il a déjà lus, pour éviter tout spoiler dans les œuvres longues (calcul côté client à partir de la progression locale).

**Codex / Lore / Glossaire**
- [ ] Onglet **« Codex »** par histoire : l'auteur crée des fiches (personnages, factions, règles d'univers).
- [ ] Chaque fiche est **indexée par chapitre de déblocage** : anti-spoiler automatique selon la progression du lecteur (calcul côté client à partir de la progression locale).
- [ ] **Infobulles latérales** optionnelles dans le texte, reliant aux fiches débloquées.

**Encourager les retours aux auteurs**
- [ ] **Rappel doux** : après 30 jours sans commentaire, bannière discrète **non bloquante** en fin de chapitre, jamais pendant la lecture ; une fois par session et par semaine au maximum ; boutons « Fermer » et « Ne plus me le rappeler » accessibles.
- [ ] **Commentaire rapide** en fin de chapitre, avec aides facultatives (« Ce que j'ai aimé », « Ma scène préférée », « Une question »).
- [ ] **Pacte du lecteur (opt-in)** : objectif choisi par le lecteur (par exemple un commentaire par mois), rappel sur le canal de son choix. Un commentaire de **150 signes ou plus** compte pour le Pacte ; ce seuil ne conditionne jamais la publication.
- [ ] **Récompenses gratuites** : badge « Lecteur généreux », cosmétiques offerts, indicateur dans les statistiques de l'auteur.
- [ ] **Anti-contournement** : les commentaires de remplissage (répétés, copiés, aléatoires) ne comptent pas.
- [ ] **Règles absolues** : ne jamais bloquer la lecture, la bibliothèque, les messages, les paramètres ou la suppression du compte ; aucune modale bloquante ; aucun piège clavier ; pas de rappel pour les lecteurs qui ne peuvent pas commenter (commentaires fermés, Bouclier, utilisateur bloqué).
- [ ] **Option auteur** : message personnalisé de demande de retour en fin de chapitre.

**Modération**
- [ ] Signalement par catégories : menaces, doxxing, contenu non consensuel, harcèlement, spam, **contenu interdit (NSFW / fic centrée sur la romance)**, **guerre de ships**, **monétisation ou commercialisation**, **récit piloté par vote**.
- [ ] **Triage assisté par IA** : classification de l'urgence ; les cas critiques (menaces de mort, doxxing, contenu non consensuel) vont en file prioritaire avec objectif de **traitement humain sous 2 heures**. L'IA ne sanctionne jamais seule.
- [ ] Tableau de bord de modération : files, historique, décisions, appels.
- [ ] **Kill Switch** : en cas de pic anormal (par exemple +500 % de commentaires négatifs ou de signalements en une heure), gel temporaire des commentaires, retrait des tendances et **alerte aux modérateurs** (pas de masquage définitif automatique).
- [ ] **Détection de comptes multiples** : similarité stylistique, empreintes techniques raisonnables, regroupement en grappes ; blocage **proposé puis validé par un humain**, avec recours.

**Statistiques en temps réel**
- [ ] Tableau de bord auteur : vues par chapitre, pays, évolution mensuelle, lecteurs uniques, abandon par chapitre.
- [ ] Agrégation quasi temps réel, sans donnée individuelle.

**Forum et communauté**
- [ ] Espace de discussion moderne de type Reddit ou Discord (fils, réponses, réactions), accessible depuis l'accueil et les commentaires. Les anciens « Forums » ne sont pas repris.

### Phase 3 : Bêta-lecteurs

**Annuaire**
- [ ] Profil bêta : fandoms maîtrisés, types de relecture (orthographe, cohérence, lore, combats), disponibilités.
- [ ] **Filtres de compétences croisées** : pour un crossover, le bêta doit maîtriser **tous les fandoms racines** de l'œuvre (opération ET).
- [ ] **Filtres de sensibilité** : le bêta indique ce qu'il refuse (violence graphique, mort de personnage, sous-intrigue romantique, etc.) et ce qu'il recherche (voyage dans le temps, scènes de combat).
- [ ] **Badge d'activité** : temps de réponse moyen et taux d'activité sur 90 jours ; un bêta inactif est **masqué automatiquement** (réactivable par lui).

**Fiabilité**
- [ ] **Contrat d'engagement moral** : à l'acceptation, le bêta valide un délai (par exemple 7 jours).
- [ ] **Score de fiabilité interne invisible** : baisse en cas de silence répété sans annulation ; réduit la visibilité dans l'annuaire ; remise à zéro progressive et recours possible.

**Collaboration sur le brouillon**
- [ ] **Mode suggestion unilatéral** : surlignage, commentaires en marge et corrections proposées ; **aucune modification directe** du texte ; l'auteur accepte ou rejette chaque suggestion.
- [ ] **Raccourcis clavier complets** du mode suggestion : `Alt+N` suggestion suivante, `Alt+A` accepter, `Alt+R` rejeter, avec annonces d'état pour les lecteurs d'écran.
- [ ] **Anonymisation** : pseudonymes uniquement, aucune adresse e-mail ni donnée personnelle dans le document.
- [ ] **Chiffrement du brouillon** : AES-256-GCM au repos, clés gérées par KMS, stockage séparé, **non indexé**.
- [ ] **Traçabilité par bêta** (voir section 8) : copie marquée de façon unique par des **micro-variations typographiques standard** (par exemple des espaces insécables) et **journaux d'accès** détaillés, limitation du copier-coller dans l'interface, preuve de traçabilité en cas de fuite. **Aucun caractère Unicode invisible n'est inséré** (ils cassent les lecteurs d'écran, les afficheurs braille et Ctrl+F). La sanction est validée par un modérateur.
- [ ] **Révocation en un clic** : l'auteur retire l'accès à tout moment ; invalidation immédiate des jetons et sessions de partage.
- [ ] **Crédit à la publication** : l'auteur peut créditer son bêta ; le lien « Bêtaté par [Pseudo] » s'affiche en haut de l'histoire et valorise le profil du bêta.

### Phase 4 : Messagerie, bibliothèque, recommandations

**Messagerie et notifications**
- [ ] Chat moderne (conversations, accusés de lecture, pièces jointes limitées).
- [ ] Notifications **Web Push** (et push mobile ultérieurement) : messages, commentaires, nouveaux chapitres, demandes de bêta.
- [ ] **Messages privés chiffrés en transit (TLS) et au repos** (chiffrement en base de données) ; la modération n'accède qu'aux messages signalés, avec journalisation de chaque accès (section 8).

**Bibliothèque, Étagères et Découverte (remplacent les « Favoris »)**
- [ ] Étagères par défaut : *À lire*, *En cours*, *Terminé*, *En pause*, *Abandonné* ; étagères personnalisées illimitées (nom, couleur, description, ordre réorganisable avec **alternative clavier**).
- [ ] Une histoire peut figurer sur plusieurs étagères ; ajout en un clic depuis la page de l'œuvre, la recherche et les recommandations.
- [ ] Étagères **privées par défaut** ; partage public optionnel par lien ; Hard Block respecté.
- [ ] Tri et filtres : dernière mise à jour, progression, fandom, statut, chapitres non lus.
- [ ] Import et export (JSON, CSV), dont import de listes de favoris fournies depuis FFN ou AO3.
- [ ] **Signets de passages privés** : citations surlignées, enregistrées **localement** (IndexedDB) avec lien de retour direct vers le passage.
- [ ] **Recherches sauvegardées** (*Saved Searches*) avec badge de nouveautés.
- [ ] **Collections publiques** curatées par les lecteurs (Hard Block respecté, modération applicable).

**Suivi de progression de lecture**
- [ ] Mémorisation du **dernier chapitre lu** et de la **position précise** ; bouton « Reprendre la lecture ».
- [ ] **Indicateur visuel** : barre de progression, pastille par chapitre (*non lu, en cours, lu*), badge « N nouveaux chapitres ».
- [ ] **Indicateur textuel équivalent**, jamais dépendant de la couleur seule : « Chapitre 7 sur 12 lu, vous en êtes au chapitre 8 (40 %) », exposé aux lecteurs d'écran (`role="progressbar"`, `aria-valuetext`).
- [ ] Marquage manuel *lu / non lu* et « tout marquer comme lu ».
- [ ] Stockage **local par défaut** ; synchronisation multi-appareils chiffrée en **opt-in**. Seuls les abonnements aux notifications sont côté serveur.

**Notifications de mise à jour**
- [ ] Abonnement par histoire, par auteur et par étagère.
- [ ] Canaux : centre de notifications, Web Push, e-mail (résumé quotidien ou hebdomadaire) ; préférences par canal, fréquence et heures silencieuses.
- [ ] Message clair avec lien direct vers le chapitre ; regroupement des mises à jour multiples ; notification optionnelle de fin d'histoire.
- [ ] Désabonnement en un clic ; respect du Hard Block.

**Formats accessibles : EPUB, DAISY, braille**
- [ ] Export en **EPUB 3 accessible** (balisage sémantique, table des matières, langue, métadonnées d'accessibilité), format pivot.
- [ ] Export **DAISY** (DAISY 3, ANSI/NISO Z39.86) par conversion avec **DAISY Pipeline 2** ; DAISY 2.02 en option.
- [ ] Export **braille** : **BRF** et braille Unicode via **liblouis**, tables françaises (intégral ou abrégé), largeur de ligne et lignes par page réglables.
- [ ] Textes complémentaires : texte brut et HTML simplifié.
- [ ] **Export par arc narratif** (compilation de chapitres choisis) en plus de l'œuvre complète, pour chaque format.
- [ ] Contrôle qualité : EPUBCheck et Ace by DAISY en CI.
- [ ] Génération asynchrone, cache, limitation de débit ; **brouillons de bêta-lecture jamais exportables**.

**Recommandations**
- [ ] Suggestions personnalisées complétant la Bibliothèque.
- [ ] Calcul **local par défaut** (historique dans le navigateur) ; mode serveur uniquement sur opt-in explicite, supprimable à tout moment.
- [ ] Signaux : fandoms, personnages, tags, longueur, auteurs suivis, lectures terminées.

**Abonnement cosmétique optionnel (type Discord Nitro)**
- [ ] Abonnement facultatif (nom provisoire : « Yggdrasil Plus »), mensuel ou annuel, via Stripe, **strictement cosmétique** : thèmes d'interface, cadres d'avatar, bannières de profil, badges, couleurs et icônes d'étagères, réactions personnalisées.
- [ ] **Aucune fonctionnalité essentielle n'est payante** : lecture, publication, bêta-lecture, statistiques, exports, sécurité, modération et **toute l'accessibilité** restent gratuits.
- [ ] **Pas de « pay-to-win »** : aucune influence sur classement, recommandations, visibilité ou priorité de modération.
- [ ] **Pas de CSS personnalisé** : presets créés par l'équipe, conformes aux contrastes WCAG ; aucun cosmétique ne modifie le texte des chapitres.
- [ ] Chaque utilisateur peut **masquer les cosmétiques des autres** (activé d'office en Affichage simplifié).
- [ ] **Confidentialité** : facturation dans la base « identité », aucune donnée de carte stockée, aucun lien public entre pseudonyme et paiement ; don anonyme possible.
- [ ] Annulation en un clic, remboursement selon la loi applicable, factures téléchargeables.
- [ ] Achat réservé aux majeurs, ou via les mécanismes de contrôle parental des stores.
- [ ] Cadeaux d'abonnement (optionnel) ; une partie des cosmétiques reste **gagnable gratuitement**.

**Conformité**
- [ ] RGPD : consentement cookies, droits d'accès, d'export et de suppression, registre des traitements.
- [ ] Déclaration d'âge à l'inscription (section 6.1) ; aucune pièce d'identité stockée.

### Phase 5 : Durcissement, résilience, sauvegardes

- [ ] **Cloudflare** : règles WAF, limitation de débit adaptative, Turnstile généralisé, analyse comportementale de base, procédure « Under Attack ».
- [ ] **Blocage des robots IA** : `robots.txt` (GPTBot, ClaudeBot, CCBot, Google-Extended, etc.) **et** règles pare-feu. **Aucun bruit injecté dans le texte.**
- [ ] **Vérification des robots légitimes** : validation cryptographique par **rDNS** (avec résolution directe de confirmation) et **ASN** (par exemple AS15169 pour Googlebot), pour laisser passer sans friction les moteurs de recherche légitimes et **bloquer (HTTP 403)** les usurpateurs de User-Agent.
- [ ] **Limitation de débit asymétrique** sur les chapitres (par exemple 15 chapitres maximum par 10 minutes et par IP non vérifiée) ; les robots vérifiés sont exemptés.
- [ ] **Pièges honeypot** invisibles, exclus via `robots.txt`.
- [ ] **Protection des exports** EPUB, DAISY et braille : `rel="nofollow"`, en-tête `X-Robots-Tag: noindex`, jeton Turnstile et quotas journaliers.
- [ ] **Sauvegarde « Cold Storage »** optionnelle pour les auteurs : Google Drive, Dropbox ou IPFS, avec chiffrement côté client avant envoi.
- [ ] **Mode lecture seule résilient** : instantanés statiques servis par un CDN mondial en cas de panne ; page d'état.
- [ ] Tests d'intrusion, audit de dépendances, plan de réponse aux incidents.
- [ ] Sauvegardes chiffrées de la base et tests de restauration.

---

## 8. Journal des décisions techniques

Certaines exigences initiales sont impossibles ou risquées telles quelles. Les alternatives suivantes **doivent** être implémentées à leur place.

| Exigence initiale | Implémentation retenue | Justification |
|---|---|---|
| Bloquer le copier-coller du bêta et filigraner le presse-papier | Marquage unique par bêta par micro-variations typographiques standard (**sans Unicode invisible**), journaux d'accès et limitation du copier-coller dans l'interface | Aucun navigateur ne garantit le blocage ; le marquage permet de **tracer**, pas d'empêcher ; les caractères invisibles cassent lecteurs d'écran, braille et Ctrl+F |
| Bannissement automatique et instantané en cas de fuite | Alerte et décision d'un modérateur | Éviter les faux positifs |
| Chiffrement de bout en bout des messages privés | Chiffrement en transit (TLS) et au repos ; accès de la modération limité aux messages signalés et journalisé | Le chiffrement de bout en bout empêcherait de traiter les signalements graves (menaces, doxxing) |
| Bruit numérique anti-IA dans le texte | `robots.txt`, vérification rDNS et ASN des robots légitimes (403 pour les usurpateurs), WAF, limitation de débit asymétrique, honeypots, protection des exports | Le bruit dégrade l'accessibilité et le Mode Lecture ; la vérification des robots préserve le SEO ; aucune méthode n'est étanche |
| Hard Block total | Blocage de toutes les interactions ; lecture bloquée si connecté ; option « lecture réservée aux membres » | Une œuvre publique reste lisible en navigation privée |
| Kill Switch masquant l'œuvre | Gel temporaire des commentaires, retrait des tendances, alerte humaine | Un pic peut être positif ou provenir d'une attaque coordonnée |
| Estimation d'âge cryptographique décentralisée | Déclaration d'âge à l'inscription | Pas de solution mature sans pièce d'identité ; aucun contenu sexuel à protéger |
| Cloudflare Enterprise | Cloudflare Free ou Pro, Turnstile, WAF | Suffisant au lancement |
| Zéro historique serveur et recommandations | Historique et recommandations locaux, serveur en opt-in | Concilier vie privée et personnalisation |
| Progression disponible partout et zéro connaissance | Progression locale, synchronisation chiffrée en opt-in ; seuls les abonnements aux notifications sont côté serveur | Les notifications exigent de connaître les histoires suivies, pas ce qui est lu |
| Blocage automatique des grappes de comptes multiples | Détection automatique, validation humaine | Éviter les blocages injustes |
| Pop-ups pénibles et accès bloqué sans commentaire de 150 signes | Rappels non bloquants et Pacte du lecteur en opt-in ; 150 signes pour valider le Pacte uniquement | Un commentaire forcé produit du remplissage ; un blocage d'accès contredit WCAG 2.2 et exclut les lecteurs bloqués ou devant des commentaires fermés |
| Exports DAISY et braille « parfaits » | Conversion automatique (EPUB 3, DAISY Pipeline, liblouis), à valider avec des utilisateurs braillistes | Une conversion automatique ne remplace pas une transcription professionnelle |
| Recherche par sous-fandom après regroupement | Sélections d'origine conservées (`declared`) mais non affichées | Éviter la perte de résultats sans réintroduire de sur-tagging |
| Classification de contenu | Trois niveaux : Tous publics, 13+ et 16+ (violence et thèmes sombres, sans contenu sexuel) | Le site exclut tout contenu sexuel mais accepte la violence et les thèmes sombres |
| Interdiction de toute romance | Romance autorisée en sous-intrigue ; fics centrées sur la romance interdites ; avertissement filtrable, pas de tags de couple *(hypothèse à valider)* | Préserver l'identité du site (scénario, worldbuilding) sans censurer les relations ; limiter les guerres de ships |
| Blocage automatique des fics à romance dominante | Blocage automatique limité au NSFW et aux mentions explicites de couple ; test de suppression confié à la modération humaine sur signalement | Éviter les faux positifs sur les récits d'amitié forte ou de famille choisie |
| Moteur de recherche dédié (Meilisearch ou Typesense) | PostgreSQL Full-Text Search natif (`tsvector`, `pg_trgm`) | Aucun serveur supplémentaire à maintenir ; suffisant pour le MVP et les premières centaines de milliers d'œuvres ; migration possible ensuite |

---

## 9. Critères d'acceptation globaux

- Toutes les cases de la phase sont cochées et les tests automatisés passent.
- Les **cas de test de normalisation des fandoms** (section 3.2) passent côté API, base de données et interface.
- Audit d'accessibilité (axe, Lighthouse) sans erreur critique ; parcours principaux (lecture, bibliothèque, publication) validés avec au moins un lecteur d'écran (NVDA ou VoiceOver).
- Exports EPUB, DAISY et braille validés par EPUBCheck et Ace by DAISY, et testés sur au moins un lecteur ou afficheur réel.
- Aucune donnée personnelle (e-mail, IP) exposée par l'API publique ni par les journaux applicatifs.
- Aucun contenu, tag ou genre contraire à la politique de contenu (section 2) n'est créable par l'interface ni par l'API.
- Les routes `/crossovers/[slugA]-x-[slugB]` respectent l'ordre alphabétique (redirection 301 testée) et les sitemaps excluent les paires vides.
- Les robots légitimes vérifiés par rDNS et ASN ne sont jamais limités ; les usurpateurs de User-Agent reçoivent un 403.
- Documentation à jour : `README.md`, `docs/adr/`, schéma de base de données, guide de modération.

---

## 10. Annexe : glossaire

| Terme | Définition |
|---|---|
| **Fandom** | Œuvre ou univers de référence d'une fanfiction. |
| **Fandom racine / mère** | Fandom représentant un univers ; parent de ses sous-fandoms. |
| **Sous-fandom / enfant** | Itération, licence, jeu ou adaptation rattaché à un fandom racine. |
| **Crossover** | Fanfiction de 2 fandoms racines ou plus (section 3.2). |
| **Genfic** (au sens du site) | Récit dont le cœur de l'intrigue n'est pas la romance ; une sous-intrigue romantique est possible. |
| **AU** | *Alternate Universe* : univers alternatif au canon. |
| **Fusion fic** | Récit fusionnant des éléments de plusieurs univers en un seul monde. |
| **What if** | Récit explorant une divergence du canon. |
| **Boîte** | Dossier de classification regroupant des briques et leurs règles. |
| **Brique** | Élément de classification : fandom, personnage ou tag. |
| **Ship** | Couple ou relation amoureuse défendue par des fans. Les fics centrées sur la romance et les guerres de ships sont interdites. |
| **Bêta-lecteur** | Relecteur bénévole d'un brouillon. |
| **Commentaire construit** | Commentaire d'au moins 150 signes qui n'est pas du remplissage (voir « Pacte du lecteur », Phase 2). |
| **Quest** | Récit interactif dont l'intrigue dépend de votes ou d'enchères des lecteurs (interdit sur le site). |
| **Filing off the serial numbers** | Retrait d'une fanfiction de son univers d'origine pour la republier commercialement (interdit sur le site). |
