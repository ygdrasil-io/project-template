# Design — Migration Dokka GFM vers Dokka for Material for MkDocs

## Objectif

Remplacer la génération GFM actuelle de Dokka par le plugin Gradle
`dev.opensavvy.dokka-mkdocs`, afin de produire une référence API directement
adaptée à Material for MkDocs avec Dokka Gradle plugin v2.

La migration est directe dans cette branche : l’ancien chemin GFM et le
post-traitement Python peuvent être supprimés.

## État actuel

- Le module `:shared` applique Dokka via une convention Gradle.
- Le build ajoute `org.jetbrains.dokka:gfm-plugin:2.2.0`.
- La CI exécute `:shared:dokkaGfm`, copie la sortie dans `docs/api/shared/`,
  puis exécute `docs/scripts/postprocess_dokka_gfm.py`.
- MkDocs utilise Material, `awesome-pages` et `i18n`.
- La publication finale est faite par GitHub Pages dans `_site`.

## Architecture cible

Le projet racine applique le plugin OpenSavvy et agrège `:shared` :

```kotlin
plugins {
    id("dev.opensavvy.dokka-mkdocs") version "0.6.3"
}

dependencies {
    dokka(project(":shared"))
}
```

La tâche `embedDokkaIntoMkDocs` génère les pages API dans `docs/api` et
actualise la zone de navigation délimitée dans `mkdocs.yml`. La configuration
Dokka du module `:shared` reste en place pour les source links, mais ne dépend
plus du plugin GFM.

MkDocs conservera le thème Material et le plugin i18n. La navigation sera
déclarée explicitement, car le plugin d’intégration doit écrire les entrées API
dans `nav`. `awesome-pages` sera retiré pour éviter deux mécanismes concurrents
de génération de navigation.

## CI/CD

Le workflow conservera l’installation Python de MkDocs et le déploiement Pages.
Les étapes Dokka GFM, copie manuelle et post-traitement seront remplacées par :

```bash
./gradlew --no-daemon embedDokkaIntoMkDocs
mkdocs build
```

Le workflow reste déclenché par les changements de code documentable, de
documentation, de configuration MkDocs ou du workflow lui-même.

## Documentation développeur

Les commandes d’exemple dans `docs/index.md`, `docs/index.fr.md` et les guides
de contribution seront mises à jour pour utiliser
`embedDokkaIntoMkDocs` au lieu de `:shared:dokkaGfm`.

## Vérification

La validation couvrira :

1. la résolution du plugin Gradle et la tâche d’intégration ;
2. la génération des pages API du module `:shared` ;
3. le build MkDocs complet ;
4. les tests JVM existants ;
5. les liens de navigation, le rendu Material et les pages anglaises/françaises
   dans le navigateur local.

Le plugin étant encore en beta, tout échec de compatibilité avec la navigation
`i18n`, les source links ou le rendu KMP sera documenté avant de conclure.
