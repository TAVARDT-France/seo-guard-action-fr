# TAVARDT France SEO Guard Action : Prévention des Régressions SEO en CI/CD

[![TAVARDT](https://img.shields.io/badge/TAVARDT-Diagnostic%20Technique-5b3cf5.svg)](https://tools.tavardt.com/fr/meta-tags/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

***

Auditeur HTML statique et prévention automatisée des régressions de référencement dans les pipelines CI/CD développé par **TAVARDT France**, conçu pour protéger les déploiements en production (Next.js SSG, Astro, Hugo, Gatsby, Nuxt, Vite) contre toute perte silencieuse de trafic organique.

Lors des déploiements continus, des balises `noindex` issues de préproduction, des liens canoniques manquants ou des méta-descriptions vides atteignent souvent la production sans alerte. SEO Guard analyse chaque fichier HTML avant la mise en ligne et interrompt le build en cas de régression critique.

***

## Fonctionnalités Clés et Contrôles d'Audit

* **Défense contre le Noindex Accidentel** : Bloque immédiatement le déploiement si `<meta name="robots" content="noindex">` fuite dans le HTML de production.
* **Intégrité de la Balise Canonical** : Vérifie la présence et la validité de l'attribut `href` dans `<link rel="canonical">`.
* **Contrôle des Balises Title et Meta Description** : Applique les seuils recommandés (10 à 70 caractères pour `<title>`, 40 à 165 pour les descriptions) et signale les balises vides.
* **Validation OpenGraph et Réseaux Sociaux** : Audite `og:title` et `og:image` pour garantir un aperçu conforme sur LinkedIn, WhatsApp et X.
* **Accessibilité des Images et Données Structurées** : Signale les balises `<img>` sans attribut `alt` et valide la syntaxe JSON des blocs Schema.org (`application/ld+json`).

***

## Guide d'Implémentation et d'Utilisation CI/CD

### 1. Workflow GitHub Actions (`.github/workflows/deploy.yml`)

```yaml
name: Production Build & SEO Audit

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run TAVARDT SEO Guard
        uses: TAVARDT-France/seo-guard-action-fr@v1
        with:
          html-dir: './out'
          fail-on-error: 'true'
```

### 2. Exécution Locale en CLI

```bash
node guard.js ./out
node --test test.js
```

***

[Maintenu par l'Ingénierie TAVARDT France.](https://ag.tavardt.com/fr/)
