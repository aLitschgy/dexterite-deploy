# Dextérité — Cadrage du projet

Dec 2, 2026 · @Antonin

## Vision et périmètre

Dextérité est une application publique et auto-hébergeable pour collectionner les animaux observés dans la nature. Elle se compose d'une webapp et d'une app Android en Flutter, construites uniquement avec des briques open source et des données sous licence libre.

**Fonctionnalités MVP (webapp)**

- Consulter son « dex » : la liste des espèces vues, illustrée par ses propres photos et leurs lieux d'observation, avec des filtres par groupe (oiseaux, mammifères, insectes…), par date et par lieu.
- Cocher une espèce à la main, sans photo, à partir d'une recherche par nom commun ou par nom scientifique.
- Envoyer une photo pour analyse : le moteur propose des espèces avec un score et plusieurs photos de référence par espèce pour comparer. L'utilisateur valide, corrige ou rejette.
- Interface et noms d'espèces disponibles en plusieurs langues (français et anglais au départ).

**App Android (phase 3)**

- Mêmes fonctionnalités que la webapp, sur la même API.
- Prise de photo et identification « en direct » depuis l'appareil photo, puis validation par l'utilisateur.
- Fonctionnement hors ligne à terme : synchronisation différée des photos.

**Contraintes non négociables**

- Code, modèles et données sous licence permettant une diffusion publique, y compris commerciale. On exclut toute clause NC (non commerciale) et tout « usage recherche uniquement ».
- Chaque image d'espèce affichée porte son auteur, sa licence et sa source.
- Toute identification par IA passe par une validation de l'utilisateur. Le modèle est livré déjà entraîné : aucune photo d'utilisateur ne sert à l'entraîner, à l'affiner ou à l'évaluer.

## Modèles d'identification

Le moteur est [BioCLIP 2](https://huggingface.co/imageomics/bioclip-2), sous licence MIT, utilisé côté serveur avec ses poids publiés, dans une version figée et sans réentraînement.

| Caractéristique | BioCLIP 2                                                          |
| --------------- | ------------------------------------------------------------------ |
| Licence         | MIT                                                                |
| Entraînement    | TreeOfLife-200M : environ 214 M d'images, 952 K taxons             |
| Fonctionnement  | Zero-shot : l'image est comparée aux noms d'espèces du référentiel |
| Architecture    | ViT-L/14                                                           |

**Points de vigilance sur BioCLIP 2**

- TreeOfLife-200M est publié en CC0, mais certaines images sources sont probablement en NC. La licence MIT est accordée par les auteurs du modèle. Le risque juridique est faible pour un projet open source, mais je ne suis pas juriste : à faire valider avant toute exploitation commerciale.
- Les données d'entraînement sont déséquilibrées : les prédictions peuvent pencher vers les espèces bien représentées. Le modèle n'utilise pas non plus la localisation. D'où le filtre géographique décrit dans la section suivante.
- Il faut citer les articles BioCLIP 2, BioCLIP et OpenCLIP dans l'app (page « À propos »).

## Pipeline d'identification et validation

Une photo envoyée produit une liste de 5 espèces candidates, chacune avec un score. L'interface affiche alors 1, 3 ou aucune proposition selon le niveau de confiance, et rien n'est enregistré sans un choix de l'utilisateur.

1. **Prétraitement.** Le serveur lit les EXIF (date, GPS) et les enregistre en base sur l'observation. Il garde l'original avec ses EXIF, visible par son seul propriétaire, et produit une copie sans EXIF pour tout affichage partagé. L'image est redimensionnée au format attendu par le modèle.
2. **Embedding image.** BioCLIP 2 calcule le vecteur de l'image.
3. **Comparaison aux espèces.** Les embeddings texte de toutes les espèces animales du référentiel sont calculés une fois à l'avance et stockés dans pgvector. On calcule la similarité cosinus, puis un softmax, et on garde le top 5.
4. **Prior géographique.** Une liste d'espèces observées dans la région, construite à partir des occurrences GBIF par pays ou par maille, repondère les scores. Une espèce hors zone n'est pas exclue, seulement pénalisée : elle peut être migratrice, échappée de captivité ou mal cartographiée.
5. **Agrégation taxonomique.** Si aucune espèce ne se détache mais que plusieurs candidates partagent un genre ou une famille, on propose ce rang supérieur (« un pic, _Dendrocopos_ sp. »).
6. **Validation.** Chaque candidate s'affiche avec 3 à 5 photos de référence sous licence libre, pour comparer. L'utilisateur confirme, choisit une autre candidate, cherche lui-même ou rejette. On enregistre la prédiction brute, la version du modèle et le choix final. Ce journal reste sur l'instance. Il sert à l'historique et au débogage, jamais à entraîner le modèle.

**Seuils d'affichage (valeurs de départ, à calibrer)**

| Situation         | Condition                                      | Affichage                                           |
| ----------------- | ---------------------------------------------- | --------------------------------------------------- |
| Confiance élevée  | score du 1er ≥ 0,80 et écart avec le 2e ≥ 0,30 | Une espèce présélectionnée, l'utilisateur confirme  |
| Confiance moyenne | score du 1er entre 0,40 et 0,80                | Les 3 premières, l'utilisateur choisit              |
| Confiance faible  | score du 1er < 0,40                            | Rang supérieur si possible, puis recherche manuelle |
| Pas d'animal      | score très bas pour toutes les candidates      | « Aucun animal reconnu », saisie manuelle proposée  |

Les scores softmax d'un modèle CLIP ne sont pas des probabilités bien calibrées. Avant de fixer ces seuils, il faut un jeu de validation d'environ 1 000 photos CC0 ou CC BY issues de l'open data iNaturalist, sur les espèces de votre zone, avec un _temperature scaling_ et une mesure de la précision à chaque seuil.

Pour prototyper, la bibliothèque Python `pybioclip` d'Imageomics utilise BioCLIP 2 par défaut et gère les prédictions et les embeddings texte.

## Données : taxonomie, noms multilingues, images

Le référentiel s'appuie sur la taxonomie GBIF, sur Wikidata pour les noms et les liens vers les images, et sur Wikimedia Commons et l'open data iNaturalist pour les photos. Seules les licences CC0, CC BY et CC BY-SA sont acceptées. Les données sont importées par des scripts versionnés, jamais par scraping d'API.

| Besoin                                            | Source                                                                                               | Licence                                     | Remarques                                                                                                         |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Taxonomie de référence (identifiants, hiérarchie) | [GBIF Backbone Taxonomy](https://hosted-datasets.gbif.org/datasets/backbone/README.html)             | CC BY 4.0                                   | L'archive Darwin Core contient aussi `VernacularName.tsv`. La clé GBIF sert d'identifiant pivot.                  |
| Noms communs multilingues (source principale)     | [Wikidata](https://www.wikidata.org/wiki/Property:P1843), propriété P1843 et libellés                | CC0                                         | Requêtes SPARQL ou dump, puis correspondance par clé GBIF (P846).                                                 |
| Noms communs (complément)                         | GBIF `VernacularName.tsv`                                                                            | CC BY 4.0 au niveau du backbone             | Chaque nom renvoie à son jeu source : conserver ce champ.                                                         |
| Photos d'illustration des espèces                 | Wikimedia Commons, via Wikidata (P18)                                                                | Variable par fichier (CC0, CC BY, CC BY-SA) | Stocker auteur, licence et URL. La clause SA s'applique à l'image elle-même (recadrage compris).                  |
| Photos d'illustration et jeu de validation        | [iNaturalist Licensed Observation Images (AWS)](https://registry.opendata.aws/inaturalist-open-data) | Variable par photo, **dont du CC BY-NC**    | Ne garder que CC0 et CC BY. La licence par défaut sur iNaturalist est CC BY-NC, donc le filtre est indispensable. |
| Prior géographique (espèces par région)           | Occurrences GBIF                                                                                     | CC0, CC BY ou CC BY-NC selon le jeu         | Filtrer les téléchargements sur CC0 et CC BY, et citer le DOI du téléchargement GBIF.                             |

**Règles d'import**

- Accès à iNaturalist uniquement par le bucket AWS open data et l'archive de taxonomie, pas par l'API du site.
- Attribution au format iNaturalist : « © Nom, some rights reserved (CC-BY) ». Elle est affichée sous chaque photo et listée sur une page « Crédits ». Le pipeline retient 3 à 5 photos de référence par espèce et n'importe que leurs URL et leur attribution. Le conteneur app télécharge les vignettes à la demande et les garde en cache.
- Exclure tout jeu en NC, y compris quand un agrégateur le redistribue.
- Les noms d'espèces s'affichent dans la langue de l'interface. Un nom manquant dans cette langue est remplacé directement par le nom scientifique, jamais par un nom d'une autre langue. Les langues disponibles sont choisies par l'hébergeur (`DEXTERITE_LANGUAGES` à l'installation, puis depuis l'interface d'administration) ; l'anglais est toujours inclus.
- Les traductions d'interface sont gérées avec i18next (web) et les fichiers ARB de Flutter (`intl`), avec une plateforme de traduction libre comme Weblate si la communauté contribue.

## Architecture technique et modèle de données

L'architecture repose sur une API TypeScript unique pour le web et le mobile, servie dans le même conteneur que le front. Le service d'inférence Python tourne dans un conteneur à part, et PostgreSQL est au centre. Le tout se déploie en docker compose derrière Traefik, sur votre NAS au départ.

&#91;embedded content: architecture · 2 clients, 1 API, 4 services\]

Le pipeline d'import construit le référentiel : taxonomie GBIF, noms Wikidata, photos de référence, listes d'espèces par région et embeddings texte calculés avec BioCLIP 2. Il ne fait aucun entraînement. Il tourne à l'installation, puis à chaque mise à jour des données ou du modèle.

| Brique      | Choix                                                                                                  | Raison                                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| Webapp      | React + Vite + TypeScript, i18next, PWA                                                                | Une stack que vous connaissez déjà. Installable sur mobile en attendant l'app.                            |
| API         | Node 24 + Fastify + TypeScript, schéma OpenAPI. Le même conteneur sert le build statique de la webapp. | Workspace pnpm dans dexterite-server, images `node:24-alpine` comme vos autres projets                    |
| Inférence   | Python + FastAPI + ONNX Runtime, dans un conteneur séparé                                              | L'encodeur d'image de BioCLIP 2 est exporté une fois en ONNX : l'image Docker reste légère, sans PyTorch. |
| Base        | PostgreSQL + pgvector + PostGIS                                                                        | Recherche par similarité et requêtes géographiques dans la même base                                      |
| Photos      | Volume local, puis stockage S3 auto-hébergé (Garage)                                                   | Migration simple quand l'app s'ouvre au public                                                            |
| Auth        | Comptes locaux (argon2) + OIDC optionnel                                                               | Un hébergeur tiers peut brancher son Authentik ou son Keycloak                                            |
| Dépôt et CI | GitHub + GitHub Actions, images sur GHCR                                                               | Publication publique du projet open source                                                                |

**Modèle de données (tables principales)**

| Table            | Champs clés                                                                                                                                         |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `taxon`          | `id`, `gbif_key`, `wikidata_qid`, `scientific_name`, `rank`, `parent_id`, `iucn_status`, `text_embedding` (vecteur)                                 |
| `taxon_name`     | `taxon_id`, `lang`, `name`, `is_preferred`, `source`, `license`                                                                                     |
| `taxon_media`    | `taxon_id`, `url`, `author`, `license`, `source`, `source_url`, position (ordre d'affichage), thumbnail_key (vignette en cache)                     |
| `user`           | `id`, `email`, `locale`, `default_photo_license`                                                                                                    |
| `observation`    | `id`, `user_id`, `taxon_id`, `observed_at`, `location` (PostGIS), `location_precision`, `method` (manuelle ou photo)                                |
| `photo`          | `id`, `observation_id`, `original_key (avec EXIF, privé), display_key (sans EXIF), license, is_cover`                                               |
| `identification` | `id`, `photo_id`, `model_name`, `model_version`, `candidates` (JSON : top 5 et scores), `chosen_taxon_id`, `outcome` (confirmée, corrigée, rejetée) |
| `region_species` | `region_id`, `taxon_id`, `occurrence_count` (prior géographique)                                                                                    |

Le « dex » d'un utilisateur est une vue : les taxons distincts de ses observations, avec la première date et le nombre d'observations. Chaque espèce s'y affiche avec la photo de couverture de l'utilisateur (is_cover) et la carte de ses observations.

**Déploiement Docker**

Trois conteneurs suffisent : `app` (API + front), `inference` et `db`. La séparation des responsabilités se fait dans le code, pas par conteneur.

| Conteneur   | Contenu                                                                                 | Taille de l'image (estimation)    |
| ----------- | --------------------------------------------------------------------------------------- | --------------------------------- |
| `app`       | Fastify sert l'API sous `/api` et le build Vite de la webapp sous `/` (@fastify/static) | Environ 200 Mo (`node:24-alpine`) |
| `inference` | FastAPI + ONNX Runtime + prétraitement, sans PyTorch                                    | Environ 300 Mo, sans le modèle    |
| `db`        | PostgreSQL + pgvector + PostGIS                                                         | Image officielle                  |

- Dans `app`, le Dockerfile multi-stage construit `apps/web` et `apps/api` séparément, puis copie les deux résultats dans l'étape finale. Les couches restent séparées dans dexterite-server : routes, services et accès aux données dans l'API, et un paquet `packages/domain` partagé (types, règles de validation).
- L'inférence reste à part : autre langage, 1,5 à 2 Go de RAM, redémarrage et mise à jour du modèle indépendants, déplacement possible sur une machine avec GPU.
- Le modèle n'est pas inclus dans l'image. Il est téléchargé au premier démarrage dans un volume `models`, avec une version figée et une vérification SHA-256. Un hébergeur sans accès Internet peut déposer le fichier dans ce volume.

**Poids du modèle côté serveur**

| Variante                                            | Taille                                      | Remarque                                                                       |
| --------------------------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------ |
| BioCLIP 2 complet (fp32, image + texte)             | 1,71 Go (fichier publié)                    | C'est ce qu'on télécharge depuis Hugging Face. Le texte ne sert qu'à l'import. |
| Encodeur d'image seul, fp16                         | Environ 600 Mo (estimation)                 | **Chargé pa**r le conteneur `inference`                                        |
| Embeddings texte des espèces (768 dimensions, fp16) | Environ 1,5 Mo par tranche de 1 000 espèces | 30 000 espèces font environ 46 Mo, stockés dans pgvector                       |

Sur CPU, comptez environ 1,5 à 2 Go de RAM pour l'inférence en fp16 et un temps de l'ordre de la seconde par photo. Ces ordres de grandeur sont à mesurer sur votre NAS en phase 0.

## App Flutter

L'app Android n'embarque aucun modèle : toute l'identification se fait sur le serveur avec BioCLIP 2, en quelques secondes. Hors ligne, l'app garde les photos et les envoie au retour du réseau.

- Prise de vue avec le package `camera`, recadrage simple, envoi à l'API, puis le même écran de validation que sur le web.
- Base locale SQLite (drift) et file de synchronisation : une photo prise hors ligne reste sur le téléphone. Au retour du réseau, elle est envoyée et identifiée, et une notification invite à valider le résultat. Quelques Mo par photo, rien d'autre à stocker.
- Client API généré depuis le schéma OpenAPI du backend, pour que le web et le mobile suivent le même contrat.

**Distribution**

- Viser F-Droid en plus du Play Store, ce qui est cohérent avec l'exigence open source. Il faut alors éviter les dépendances propriétaires (Firebase, Google Play Services).
- Notifications push éventuelles via UnifiedPush plutôt que FCM.

## Juridique, vie privée, points de vigilance

Avant l'ouverture publique, il reste à vérifier la disponibilité du nom et à faire relire les points de licence et de RGPD : je ne suis pas juriste.

- **Nom de l'app.** Le projet s'appelle Dextérité. Vérifier qu'il est disponible comme marque (INPI, EUIPO, classes 9 et 42) et comme nom de domaine avant de créer les dépôts GitHub.
- **Licence du code.** AGPL-3.0 pour le serveur et les apps : un fork hébergé doit republier son code. Les dépendances MIT et Apache 2.0 restent compatibles. Mettre le fichier LICENSE et les en-têtes SPDX dès le premier commit.
- **Photos des utilisateurs.** Chaque utilisateur choisit la licence de ses photos (CC0, CC BY, CC BY-SA ou tous droits réservés). Cette licence ne règle que l'affichage et le partage. Aucune photo d'utilisateur ne sert à entraîner ou à évaluer le modèle, qui est livré déjà entraîné.
- **RGPD.** Une photo peut contenir des visages et une position. Il faut garder l'original avec ses EXIF privé, retirer les EXIF des copies partagées, laisser la position facultative, permettre l'export et la suppression du compte, et rédiger une politique de confidentialité. L'hébergement se fait dans l'UE (votre NAS au départ).
- **Espèces sensibles.** La fiche du modèle BioCLIP 2 mentionne le risque d'usage pour le braconnage ou le trafic. Il faut donc flouter publiquement la position (maille d'environ 10 km) des espèces menacées, en se fondant sur le statut UICN, et ne jamais exposer de coordonnées précises par l'API publique.
- **Crédits.** Une page « À propos et crédits » liste les modèles (avec leurs citations), les jeux de données (GBIF, Wikidata, iNaturalist) et les auteurs des photos.

## Roadmap et consignes pour Claude Code

On commence par les données et la mesure du moteur, puis on livre un dex utilisable à la main avant de brancher l'IA. Le mobile vient ensuite. Une phase ne démarre que lorsque la porte précédente est franchie.

![roadmap · 3 phases, 1 prérequis](roadmap.png)

La phase 0 dit si BioCLIP 2 est assez précis sur les espèces de votre zone. Tout le reste en dépend.

**Dépôts GitHub**

| Dépôt                        | Contenu                                                                                                | Publie                                                          |
| ---------------------------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| `dexterite-server`           | API Fastify, webapp React, paquet `domain` partagé, migrations de base, spec OpenAPI (workspace pnpm)  | Image `app` sur GHCR et `openapi.json` attaché à chaque release |
| `dexterite-inference`        | Service FastAPI d'inférence et pipeline d'import, en Python                                            | Image `inference` sur GHCR                                      |
| `dexterite-mobile` (phase 3) | App Flutter, client généré depuis l'`openapi.json` d'une release de `dexterite-server`                 | APK, F-Droid, Play Store                                        |
| `dexterite-deploy`           | `docker-compose.yml`, `.env.example`, labels Traefik, ce cadrage, doc d'installation et de mise à jour | Une release = une combinaison de versions testée ensemble       |

- Chaque dépôt construit sa propre image. Sur un tag `vX.Y.Z`, GitHub Actions lance `docker buildx` (amd64 et arm64) et pousse l'image sur GitHub Container Registry (`ghcr.io`).
- `dexterite-deploy` ne construit rien : il fige les tags des images, et Renovate propose les montées de version.
- Les contrats sont versionnés : l'API interne entre `app` et `inference` est préfixée (`/v1/identify`), et l'OpenAPI publique suit le semver de `dexterite-server`.
- Chaque dépôt a ses versions sémantiques et son changelog.

**Consignes communes à chaque `CLAUDE.md`**

- Exporter ce document en Markdown dans `dexterite-deploy/docs/cadrage.md`. Chaque dépôt a son propre `CLAUDE.md`, qui renvoie à ce fichier pour le périmètre et les licences.
- Utiliser pnpm (pas corepack), Node 24 et des images Docker `node:24-alpine`. TypeScript en mode strict.
- Pour toute nouvelle dépendance, tout modèle et tout jeu de données, ajouter une ligne dans `docs/LICENSES-THIRD-PARTY.md` (nom, version, licence, URL). Refuser ce qui comporte une clause NC ou « recherche uniquement ».
- Ne jamais récupérer de données par l'API du site iNaturalist : passer par le bucket AWS open data et l'archive de taxonomie.
- Toujours stocker l'auteur, la licence et la source avec chaque nom et chaque image importés.
- Aucune observation issue de l'IA ne s'enregistre sans validation de l'utilisateur. Journaliser `model_name` et `model_version`. Ne jamais utiliser les photos des utilisateurs pour entraîner, affiner ou évaluer un modèle.
- Travailler phase par phase. Demander un plan avant d'écrire du code pour chaque phase, puis des tests (Vitest, pytest) avant la fusion.

**Premier prompt suggéré**

> Lis ../dexterite-deploy/docs/cadrage.md. Nous travaillons dans dexterite-inference. Propose un plan pour la phase 0 : un pipeline d'import des taxons animaux GBIF avec les noms FR et EN venant de Wikidata, un service FastAPI qui charge BioCLIP 2 et renvoie le top 5 pour une image, et un script d'évaluation sur des photos iNaturalist CC0 et CC BY. N'écris pas encore de code.

## Sources

Licences vérifiées le 2 décembre 2026. Relisez les fiches avant chaque mise à jour de modèle.

- [Fiche modèle BioCLIP 2](https://huggingface.co/imageomics/bioclip-2) et [dépôt BioCLIP 2](https://github.com/Imageomics/bioclip-2)
- [Jeu de données TreeOfLife-200M](https://huggingface.co/datasets/imageomics/TreeOfLife-200M)
- [Page développeurs iNaturalist](https://chile.inaturalist.org/pages/developers)
- [iNaturalist Licensed Observation Images sur AWS](https://registry.opendata.aws/inaturalist-open-data)
- [Licences sur iNaturalist (licence CC BY-NC par défaut)](https://inaturalist.laji.fi/posts/48165-we-want-you-to-license-your-inaturalist-photos-before-april-15th)
- [Archive GBIF Backbone Taxonomy](https://hosted-datasets.gbif.org/datasets/backbone/README.html) et [discussion sur sa licence CC BY 4.0](https://discourse.gbif.org/t/linking-to-the-gbif-backbone-taxonomy-under-an-incompatible-license/4084)
- [Conditions d'utilisation GBIF](https://www.gbif.org/cs/terms)
- [Wikidata, propriété P1843 (nom vernaculaire)](https://www.wikidata.org/wiki/Property:P1843)
