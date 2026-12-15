<p align="center">
  <a href="https://tools.tavardt.com/fr/analyseur-balises-meta-seo/">
    <img src="https://ag.tavardt.com/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# SEO Guard Action : Prévention des Régressions SEO en CI/CD

[![Technical Audit](https://img.shields.io/badge/TAVARDT-Diagnostic%20Technique-5b3cf5.svg)](https://tools.tavardt.com/fr/analyseur-balises-meta-seo/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

***

Auditeur HTML statique prêt pour la production et garde-fou SEO automatisé en CI/CD développé par **TAVARDT France**, conçu pour protéger vos déploiements web (Next.js SSG, Astro, Hugo, Gatsby, Nuxt, Vite) contre toute perte silencieuse de trafic organique.

Pour éviter une désindexation critique dans les moteurs de recherche, intégrez cette Action dans votre pipeline avant la publication des artefacts. La vérification automatique bloque les fuites `noindex` de préproduction, les balises canoniques cassées et les métadonnées manquantes.

***

## Fonctionnalités Clés et Architecture Défensive

* **Défense contre le Noindex Accidentel** : Interrompt immédiatement le déploiement si `<meta name="robots" content="noindex">` fuite dans le HTML de production.
* **Intégrité de la Balise Canonical** : Vérifie la présence et la validité de l'attribut `href` dans `<link rel="canonical">` sur toutes les pages exportées.
* **Contrôle des Balises Title et Meta Description** : Applique les seuils recommandés (10 à 70 caractères pour `<title>`, 40 à 165 pour les descriptions) et rejette les balises vides.
* **Validation OpenGraph et Réseaux Sociaux** : Audite `og:title` et `og:image` pour garantir des aperçus conformes sur LinkedIn, WhatsApp et X.
* **Accessibilité des Images et Schema.org** : Signale les éléments `<img>` sans attribut `alt` et valide la syntaxe JSON des données structurées (`application/ld+json`).

***

## Vecteurs de Risque et Impact Opérationnel

Publier des builds statiques sans contrôle SEO automatisé expose les organisations à des chutes brutales de référencement et à des aperçus sociaux dégradés. SEO Guard neutralise quatre risques majeurs :

* **Fuite de Noindex depuis la Préproduction** : Des directives de staging publiées en production désindexent silencieusement le site entier sur Google et Bing.
* **Balise Canonical Absente ou Cassée** : Indexation dupliquée et dilution de l'autorité organique entre URLs avec ou sans slash final.
* **Suppression de Métadonnées lors des Refontes** : Mises à jour supprimant `<title>` ou `<meta name="description">`, réduisant fortement le taux de clic.
* **Données Structurées JSON-LD Invalides** : Erreurs de syntaxe dans les blocs Schema.org invalidant les résultats enrichis.

***

## Guide d'Implémentation et d'Intégration

Ajoutez l'étape de vérification dans `.github/workflows/deploy.yml` juste après votre commande de build statique :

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

### Exécution Locale en CLI

```bash
node guard.js ./out
node --test test.js
```

***

## Questions Techniques Fréquentes

### Pourquoi SEO Guard traite-t-il meta robots noindex comme une erreur bloquante ?

Une seule directive noindex issue de la préproduction peut retirer des pages stratégiques ou tout un domaine de l'index Google en quelques jours.

### Cette Action fonctionne-t-elle avec Next.js static export, Astro et Hugo ?

Oui. SEO Guard inspecte tout répertoire HTML exporté (./out, ./dist, ./build) sans plugin spécifique ni appel API externe.

### Comment les pages 404 et redirections sont-elles gérées ?

Les pages 404 standard, modèles _not-found, fichiers de vérification et stubs meta-refresh sont automatiquement exclus pour éviter les faux positifs.

### Puis-je exécuter SEO Guard sans bloquer le pipeline sur les avertissements ?

Oui. Les erreurs critiques (title manquant, noindex accidentel, JSON-LD invalide) bloquent le build lorsque fail-on-error vaut true, tandis que les recommandations restent des avertissements.

### Comment vérifier les métadonnées des URLs en ligne après déploiement ?

Associez ce contrôle CI/CD à l'outil en ligne Analyseur de Balises Meta SEO de TAVARDT France pour inspecter les réponses HTTP réelles.

***

## Liens Utiles

* **Portail Corporate:** https://ag.tavardt.com/fr/
* **Analyseur de Balises Meta SEO:** https://tools.tavardt.com/fr/analyseur-balises-meta-seo/
* **Suite de Diagnostics:** https://tools.tavardt.com/fr/
* **Contact Technique:** https://ag.tavardt.com/fr/contact/

***

### Licence
Publié sous Licence MIT. Consultez [LICENSE](LICENSE) pour plus de détails.

***

© 2026 TAVARDT. Tous droits réservés.
