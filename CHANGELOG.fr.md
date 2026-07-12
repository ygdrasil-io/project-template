# Journal des Modifications

Tous les changements notables de ce projet seront documentés dans ce fichier.

Le format est basé sur [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/),
et ce projet adhère au [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased] - Non publié

### Modifié
- Gradle 9.5.0 → 9.6.1
- Ajout de contrôles bloquants pour les pull requests, alignés sur `CONTRIBUTING.md`.

### Ajouté
- Template de projet KMP (Android, iOS, Desktop)
- Architecture Clean Architecture / DDD
- Publication Maven Central via Vanniktech
- Documentation multilingue (EN/FR) MkDocs + Dokka
- Templates GitHub (issues, PR)
- Code de Conduite, CONTRIBUTING, SECURITY, SUPPORT, CHANGELOG

### Modifié
- Remplacement de la chaîne Dokka GFM et du post-traitement Python par Dokka for Material for MkDocs.

### Corrigé
- Version par défaut de publication snapshot lorsqu’aucune version n’est fournie au workflow.

### Construit avec
- Kotlin 2.4.0, Gradle 9.6.1, AGP 9.0.0
- Koin 4.0.0, Ktor 3.0.3, Compose Multiplatform 1.11.1
