# Nurse Internationale e.V.

Site internet de l'association humanitaire **Nurse Internationale e.V.**, basée à Düren (Allemagne). L'association agit pour l'accès aux soins, l'aide humanitaire, la formation et le développement communautaire, surtout en Afrique.

Ce dépôt présente le projet. Le code source est privé ; je peux le montrer lors d'un entretien.

**Site en ligne :** https://nurseinternationale.de

![Page d'accueil du site](captures/accueil.jpg)

## Le besoin

L'association avait besoin d'un site en trois langues (français, allemand, anglais) qui explique ses actions, recueille des dons et des adhésions, et que des bénévoles sans connaissances techniques peuvent mettre à jour seuls. Comme l'association est enregistrée en Allemagne, le site doit aussi respecter le DSGVO (RGPD) et les obligations légales allemandes (Impressum, Datenschutzerklärung).

## Ce que j'ai réalisé

- **Maquettes et charte graphique** : couleurs, typographies, composants, puis une maquette par page en version ordinateur et mobile, inspirée de sites d'associations de référence
- **Thème WordPress « tout en blocs »** (Full Site Editing) : `theme.json` pour la charte, 18 modèles, plus de 120 compositions de pages en trois langues
- **Extension sur mesure** : 9 types de contenus (domaines d'action, projets, événements, offres d'emploi, formations, albums, équipe, partenaires…), leurs champs de saisie, et 13 blocs (méga-menu, carrousel, module de don, sélecteur de langue, FAQ, partage…)
- **Multilingue** avec Polylang : chaque page, menu, en-tête et pied de page existe en FR, DE et EN
- **Conformité DSGVO** : polices hébergées sur le site, vidéos YouTube bloquées jusqu'au consentement, bandeau de cookies, formulaires sans données superflues, durées de conservation documentées
- **Sécurité** : limitation des tentatives de connexion, double authentification, messages d'erreur neutres, commentaires fermés, édition de fichiers désactivée
- **Accessibilité** (objectif WCAG 2.2 AA) : contrastes, navigation au clavier, textes alternatifs, tests automatiques avec axe
- **Mise en ligne** : hébergement cPanel, bascule de domaine scriptée, cache d'objets Redis
- **Guides pas à pas** pour l'association : ajouter une actualité, gérer les langues, ouvrir le compte de dons, remplir le générateur de protection des données…

## Aperçu

| Faire un don | Qui sommes-nous ? |
|---|---|
| ![Page Faire un don](captures/faire-un-don.jpg) | ![Page Qui sommes-nous](captures/qui-sommes-nous.jpg) |

**Version allemande**

![Page d'accueil en allemand](captures/accueil-de.jpg)

**Sur téléphone**

<p>
  <img src="captures/mobile-accueil.jpg" alt="Accueil sur téléphone" width="280">
  <img src="captures/mobile-don.jpg" alt="Page de don sur téléphone" width="280">
</p>

## Architecture

```mermaid
flowchart LR
    T[Thème nhm-theme<br/>charte, modèles, compositions] --> WP[WordPress 7]
    C[Extension nhm-core<br/>contenus, champs, blocs] --> WP
    P[Polylang<br/>FR · DE · EN] --> WP
    R[Real Cookie Banner<br/>consentement] --> WP
    F[Forminator<br/>contact, adhésion, candidatures] --> WP
    WP --> S[nurseinternationale.de]
```

Le thème ne s'occupe que de l'apparence. Les contenus et les blocs sont dans l'extension, pour qu'ils restent en place si le thème change un jour.

## Technologies

| Domaine | Outils |
|---|---|
| CMS | WordPress 7, thème bloc (FSE), PHP |
| Front | HTML, CSS, JavaScript, `theme.json` |
| Langues | Polylang, fichiers `.pot` / `.po` |
| Formulaires | Forminator |
| Consentement | Real Cookie Banner |
| Référencement | The SEO Framework |
| Automatisation | WP-CLI, scripts PowerShell et PHP |
| Tests | Chrome sans interface (Puppeteer), axe-core, validation HTML |
| Hébergement | cPanel, Redis |

## Auteur

**Flanc Bel** ([@BelCodeur2005](https://github.com/BelCodeur2005)) : maquettes, développement, mise en ligne.

Textes, photos et logo : © Nurse Internationale e.V.
