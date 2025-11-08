# ADR — Registre des décisions d’architecture

Tracer les décisions qui engagent la plateforme.

---

## ADR-001: Intégration OAuth pour la CLI de bootstrap

**Contexte**: Il fallait un mécanisme d’authentification avec GitHub et GCP (e.g., pour créer des dépôts, effectuer des commits, créer des VM, etc.). L’objectif était que ce processus soit transparent pour l’utilisateur, sécurisé et sans actions externes manuelles.

**Options envisagées**:

- Utiliser un PAT GitHub
- Créer un compte de service GCP avec clé
- Configurer authentification OAuth avec le portail
- Configurer authentification OAuth avec la CLI bootstrap

**Décision**: Adopter OAuth avec callback localhost intégré à la CLI bootstrap. Cette approche évite la gestion de jetons ou de clés statiques, mais surtout contourne la contrainte de devoir connaître à l’avance les domaines clients pour autoriser OAuth côté portail. La décision inclut la création d’applications OAuth dédiées à notre plateforme que les utilisateurs pourront directement réutiliser lors du bootstrap.

---

## ADR-002: Utilisation d'ArgoCD pour la gestion des déploiements

**Contexte**: La plateforme Stolos va gérer beaucoup du cycle de vie des applications, et la gestion des déploiements doit être automatisée. L’objectif était de pouvoir déployer des applications avec des déploiements Git, et de gérer les déploiements avec un outil de gestion de déploiement.

**Options envisagées**: ArgoCD, FluxCD, appels API directs

**Décision**: L’approche GitOps permet de déployer des applications avec des déploiements Git, et de gérer les déploiements avec un outil de gestion de déploiement. Même si la plateforme Stolos va gérer beaucoup du cycle de vie des applications, une approche GitOps permet de gérer les déploiements de manière centralisée et automatisée. Nous avons donc choisi ArgoCD pour la gestion des déploiements, puisque c'est un outil que nous connaissons bien et qui permet de gérer des déploiements Git. C'est aussi l'outil GitOps le plus connu et le plus utilisé aujourd'hui.

---

## ADR-003: Utiliser Talos OS comme OS pour les noeuds Kubernetes

**Contexte**: La plateforme Stolos va déployer des clusters Kubernetes, et nous avons besoin d'un OS pour les noeuds Kubernetes. L’objectif était de pouvoir déployer des clusters Kubernetes et de pouvoir gérer les noeuds via notre plateforme. De plus, nous voulons pouvoir automatiser le déploiement des noeuds.

**Options envisagées**:

- RancherOS
- CoreOS
- Talos OS

**Décision**: Nous avons choisi Talos OS car il c'est un OS qui est prequ'entièrement configurable via API. De plus, c'est un OS qui a été contruit de Linux *from scratch* pour Kubernetes, et donc il est très performant et sécurisé. Il s'agit donc d'un choix idéal pour notre OS, puisque nois pourons controler ceux-ci via l'API et automatiser leur déploiement d'un cluster Kubernetes.

---

## ADR-004: Gestion du templating

**Contexte**: Lorsque nous déployons la base de la plateforme, nous avons besoin d'effectuer des opérations de templating pour configurer certaines choses comme les addresses IP, le répertoire utilisé, le nom de domaine etc.

En cherchant une solution à ce problème, nous avons décidé que le mieux serait de trouver une solution qui serait aussi utile pour le templating des applications pour les déploiement des développeurs, comme c'est une fonctionnalité importante prévue pour la plateforme.

On peut catégoriser les engins de templating dans les catégories suivantes:

1. Structure clé/valeur en overlays: Facile à écrire, mais apporte beaucoup de redondance. De plus, il est difficile de faire du templating avancé avec ces outils. Exemple d'outil: Kustomize
2. Templates de clés/valeurs: Facile à écrire, on fait simplement reprendre les manifestes statiques et y intégrer des valeures définies en entrée. Mais il est difficile de faire du templating avancé avec ces outils, et les templates explosent en complexité. Exemple d'outil: Helm
3. Clés/valeurs programmables: Utilisation d'un langage de programmation as code pour définir les clés/valeurs. On peut modulariser, faire des tests unitaires et avoir des logiques plus avancés. Mais la structure peut être plus complexe qu'un simple template. Exemple d'outil: HCL/Terraform
4. Clés/valeurs programmables typés: Basé sur les clés/valeurs programmables, mais avec des types et des fonctions supplémentaires. Les contraintes sont généralement assez avancés. Exemple d'outil: CUE
5. Clés/valeurs par modèle: Permet de définir des objets clés/valeurs avec des contraintes détaillés, des contraintes de types et d'utilier des fonctions. Permet de faire des fonctions très avancés, mais grande courbe d'apprentissage. Exemple d'outil: KCL

**Options envisagées**:

Categorie 1:

- <u>Kustomize</u>: Kustomize est un outil natif de Kubernetes (intégré à kubectl) qui permet de personnaliser des manifestes YAML sans les modifier directement. C’est une approche déclarative, sans templating, conçue pour gérer différentes variantes d’une même application (ex. dev, staging, prod) de manière propre et maintenable.

Categorie 2:

- <u>Go templating</u>: Le Go templating (ou Go templates) est le moteur de templates intégré au langage Go (Golang). Il permet de générer dynamiquement du texte — souvent du YAML, du HTML, du JSON, ou tout autre format — à partir de modèles et de données.
- <u>Helm</u>: Helm est un moteur de templating YAML pour Kubernetes, basé sur le Go templating, qui te permet de générer dynamiquement des manifestes Kubernetes (Deployment, Service, etc.) à partir de fichiers modèles (templates/) et de valeurs (values.yaml).

Categorie 3:

- <u>Jsonnet</u>: Jsonnet est un langage de description de données développé par Google, conçu pour générer, structurer et paramétrer des fichiers JSON de manière plus puissante et maintenable. Il permet d’écrire du JSON plus facilement, avec des variables, des fonctions, des conditions, des boucles, etc. Puis on le compile (ou “render”) pour obtenir du JSON standard.
- <u>Terraform</u>: Terraform est un outil d’Infrastructure as Code (IaC) créé par HashiCorp. Il permet de décrire, provisionner et gérer des ressources  à l’aide d’un langage déclaratif appelé HCL. On peut l'utiliser pour générer des objets Kubernetes dynamiquement.
- <u>Yoke (Go)</u>: C'est un outil de gestion de paquets pour Kubernetes (« Kubernetes Package Management as Code ») qui adopte une approche “code-first” plutôt que “YAML + templating”. Plutôt que de décrire les ressources Kubernetes via des fichiers YAML avec des variables ou du templating (comme avec Helm), tu écris du code (dans un langage compilable en WebAssembly, comme Go) qui génère les objets Kubernetes (JSON / YAML) à la volée.

Categorie 4:

- <u>CUE</u>: CUE est un langage déclaratif pour décrire, valider et générer des configurations (JSON, YAML, Kubernetes) de manière sûre et réutilisable. Il permet de fusionner des données, imposer des contraintes et produire des manifests configurables sans duplication ni erreur de type.
- <u>Kubevela</u>: KubeVela est une plateforme d’application delivery pour Kubernetes qui permet de décrire des applications cloud complexes via des abstractions déclaratives simples (sans écrire directement du YAML Kubernetes). Elle se base sur le Concept of Application et des capabilités réutilisables, pour gérer le déploiement, la configuration et l’intégration avec des outils comme ArgoCD ou Helm. On peut définir des configurations avancés avec CUE.

Categorie 5:

- <u>KCL</u>: KCL (Kubernetes Configuration Language) est un langage déclaratif conçu pour générer et gérer des manifests Kubernetes à partir de configurations modulaires et réutilisables. Il permet de composer des objets Kubernetes avec des valeurs paramétrables, des imports et des fonctions, pour produire du YAML final prêt à appliquer.

**Décision**:

Après avoir analysé les différentes options, nous avons choisi d’adopter Yoke comme solution de templating pour la plateforme. Le processus de sélection s’est fait par élimination progressive :

1. Catégories 1 et 2 éliminées :

   - Kustomize (catégorie 1) a été écarté car bien qu’il soit simple et natif à Kubernetes, il ne permet pas de templating avancé et entraîne de la redondance lorsqu’il faut gérer plusieurs variantes d’un même objet.
   - Go templating et Helm (catégorie 2) ont été éliminés car, malgré leur flexibilité, ils deviennent rapidement difficiles à maintenir pour des templates complexes, et la logique métier y est difficile à modulariser et à tester.

2. Analyse des options plus avancées :

   - Dans la catégorie 3, Jsonnet et Terraform offrent des fonctionnalités programmables intéressantes. Jsonnet est limité à JSON et peut devenir verbeux pour de grandes configurations Kubernetes. Terraform est puissant mais orienté Infrastructure as Code généraliste, ce qui le rend moins naturel pour le templating applicatif Kubernetes pur. Yoke, en revanche, permet d’écrire du code génératif pour Kubernetes directement, avec modularité, testabilité et compatibilité avec des pipelines CI/CD modernes.
   - Dans la catégorie 4, CUE et KubeVela offrent de fortes garanties typées et la validation de configuration. KubeVela ajoute une abstraction supplémentaire et est plus orienté delivery d’applications qu’au simple templating de base, ce qui peut introduire de la complexité inutile.
   - Dans la catégorie 5, KCL est très puissant pour des contraintes typées et des compositions modulaires, mais sa courbe d’apprentissage est relativement élevée et la communauté et l’écosystème sont plus restreints que Yoke.
   - On se retrouve donc avec les outils CUE, KCL et Yoke comme nos choix potentiels pour le templating de la plateforme.

3. Choix final parmi CUE, KCL et Yoke :

    En comparant CUE, KCL et Yoke, nous avons retenu Yoke comme solution principale. Yoke offre une approche “code-first” qui permet de générer dynamiquement des objets Kubernetes directement depuis du code Go ou WebAssembly, ce qui facilite la modularité, les tests unitaires et l’intégration continue. Cette approche permet également de réutiliser des fonctions et des librairies existantes, de gérer facilement des variantes complexes d’objets Kubernetes et d’automatiser des déploiements de manière fiable. Pour notre contexte, où il est important de pouvoir générer à la fois la configuration de la plateforme et des applications développeurs, Yoke apporte une grande flexibilité tout en restant cohérent avec nos pipelines existants.

    CUE, bien que puissant pour la validation typée et l’imposition de contraintes, présente certaines limitations. Son modèle déclaratif exige souvent de réécrire des patterns pour chaque nouvelle configuration complexe, et la courbe d’apprentissage peut ralentir la mise en œuvre initiale. KCL, de son côté, est très structuré et offre une composition modulable très fine, mais son adoption est freinée par un développement au ralenti et une complexité supplémentaire pour des utilisateurs non familiers avec le langage. De plus, son intégration dans des pipelines de génération dynamiques peut nécessiter des efforts supplémentaires.

    En résumé, Yoke combine la puissance de génération dynamique et la modularité d’un langage de programmation avec une courbe d’apprentissage plus accessible et une intégration plus naturelle dans nos pipelines, ce qui en fait la meilleure option pour notre cas d’usage. CUE et KCL restent des alternatives pertinentes pour des besoins très spécifiques de typage ou de composition, mais Yoke apparaît comme le compromis optimal entre flexibilité, maintenabilité et simplicité d’adoption.

**Références**:

- <https://blog.devgenius.io/the-landscape-of-declarative-configuration-55bb85d6997b>
- <https://yokecd.github.io/docs/>
- <https://www.kcl-lang.io/blog/2022-declarative-config-overview>
- <https://towardsdev.com/rethinking-configuration-beyond-declarative-dsls-in-kubernetes-012d1739cada>
- <https://medium.com/virtuslab/think-twice-before-using-helm-25fbb18bc822>

---

## ADR-005: Gestion de l'état Terraform

**Contexte**: La plateforme utilise Terraform pour provisionner l'infrastructure cloud et doit persister l'état (`.tfstate`) pour permettre les updates et destroy. Le backend GCS actuel introduit une dépendance cloud même pour gérer d'autres providers et nécessite une configuration spécifique par cloud (S3 pour AWS, Blob pour Azure). L'objectif est de centraliser la gestion d'état et limiter les dépendances cloud.

**Options envisagées**:

- Backend GCS (actuel)
- Backend PostgreSQL
- Backends spécifiques par provider (S3, Azure Blob, etc.)
- Backend local avec volume persistant
- Backend Consul ou etcd

**Décision**: Maintenir le backend GCS pour le déploiement initial GCP, mais migrer vers PostgreSQL long terme. Le backend `pg` de Terraform permet de stocker l'état dans la base PostgreSQL existante de Stolos, éliminant la dépendance cloud pour la gestion d'état. Cette approche fonctionne uniformément pour tous les providers (GCP, Azure, AWS), réutilise l'infrastructure existante, offre un verrouillage transactionnel natif via `pg_advisory_lock`, et bénéficie automatiquement des backups PostgreSQL. Une issue sera créée pour implémenter la migration.

**Références**:

- <https://developer.hashicorp.com/terraform/language/backend/pg>
- <https://github.com/stolos-cloud/stolos/issues/153>

---

## ADR-00X: Nouvelle décision

**Contexte**:

**Options envisagées**:

**Décision**:

---
