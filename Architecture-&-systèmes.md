# Architecture & systèmes

## Bootstrap CLI

Le Bootstrap CLI est un outil qui permet de déployer notre architecture de base. Cela permet à quelq'un de déployer un nouveau cluster Kubernetes et de configurer tous les items nécessaires à notre plateforme.

Pour ce faire, cet outil utilise une technique similaire à ce que la plateforme fait pour ajouter des noeuds. C'est-à-dire qu'on les découvre à partir d'une image Talos OS personnalisé qui appelle un serveur web démarré par le CLI, et on configure ces noeuds une fois qu'ils sont découverts. Le processus détaillé est décrit ci-dessous:

<img width="732" height="999" alt="diagrammes-c4-C4-Bootstrap CLI drawio" src="https://github.com/user-attachments/assets/fdd986c6-493b-49ce-acd5-11ada2229d13" />


1. Étape Github
   * 1.1 Un formulaire est affiché qui permet à l'utilisateur d'entrer les informations nécessaires pour cette étape
   * 1.2 Avec la manifest flow, l'utilisateur est invité à créer un Github App
   * 1.3 Les clées du Github App sont retournées au CLI
   * 1.4 Le CLI créé un répertoire git basé sur un template standard
   * 1.5 Le CLI créer un fichier common.yml sur le répertoire git qui servira à ArgoCD pour configurer les déploiements
2. Étape GCP
   * 2.1 Un formulaire est affiché qui permet à l'utilisateur d'entrer les informations nécessaires pour cette étape
   * 2.2 L'utilisateur se connecte à GCP
   * 2.3 Le CLI crée un compte de service qui sera utilisé pour les déploiements
3. Étape Kubernetes
   * 3.1 Un formulaire est affiché qui permet à l'utilisateur d'entrer les informations nécessaires pour cette étape
   * 3.2 Le CLI génère un ISO personalisé basé sur une image Talos OS
   * 3.3 Le CLI démarre un serveur d'événements qui permet de découvrir les noeuds Kubernetes
   * 3.4 L'utilisateur utilise l'ISO pour démarrer les serveurs qu'il souhaite déployer
   * 3.4 Le CLI recçoit des événements des noeuds Kubernetes et les découvre
   * 3.5 L'utilisateur confirme que tous les noeuds sont découverts
   * 3.6 Pour chaque noeud, l'utilisateur assigne un role et le disque d'installation pour Talos
   * 3.7 Pour chaque noeud, le CLI le configure basé sur les informations fournies (disque d'installation, role, etc.)
   * 3.8 Le CLI démarre un "bootstrap" sur chaque noeud, qui permet d'installer Talos et de démarrer un cluster Kubernetes
   * 3.9 Le CLI reçoit des informations de santé du cluster et attends que celui-ci soit prêt
   * 3.10 Le CLI récupère le fichier "kubeconfig" qui lui permettra de se connecter à Kubernetes
4. Étape applications
   * 4.1 Le CLI déploit ArgoCD sur le cluster Kubernetes avec un helm chart
   * 4.2 Le CLI enregistre le compte de service GCP précédemment créé dans un secret Kubernetes
   * 4.3 Le CLI enregistre le Github App précédemment créé dans un secret Kubernetes
   * 4.4 Le CLI créé une application ArgoCD qui configure le répertoire précédemment créé comme source de vérité
   * 4.5 ArgoCD déploie les applications Kubernetes suivant les déploiements configurés dans le répertoire git (incluant la plateforme Stolos)

**Le diagramme suivant montre l'organisation en packages du système:**

<img width="842" height="971" alt="image" src="https://github.com/user-attachments/assets/349eabbc-99e0-4b47-9517-35b5497bb782" />

---

### Détail des principales sous-séquences du bootstrap

Le diagramme principal illustre l’ensemble du processus d’initialisation du système à travers le bootstrap CLI, depuis la configuration initiale par l’utilisateur jusqu’au déploiement du backend.
Afin de mieux comprendre les différentes étapes de cette orchestration, les sections suivantes détaillent chacune des sous-séquences clés impliquées dans le flux global :
 
* [Création et installation de l’application GitHub](#création-et-installation-de-lapplication-github) : moment où l’utilisateur autorise le bootstrap à interagir avec GitHub afin de générer une application dédiée à l’automatisation GitOps.
* [Création du dépôt GitOps et publication de la configuration commune](#création-du-dépôt-gitops-et-publication-de-la-configuration-commune) : où les paramètres collectés sont versionnés dans un dépôt central (`common.yml`), base de la configuration ArgoCD et Terraform.
* [Création du compte de service GCP via OAuth](#création-du-compte-de-service-gcp-via-oauth) : étape optionnelle servant à créer un compte de service qui serait utilisé par le backend pour l'approvisionnement sur GCP.
* [Création et consommation des secrets Kubernetes](#création-et-consommation-des-secrets-kubernetes) : où toutes les informations d’identification et configurations sont injectées dans le cluster pour permettre au backend de démarrer et de synchroniser avec le cluster et ses noeuds existant, la configuration GitOps et la configuration GCP.

---

#### Création et installation de l’application GitHub

L’objectif de cette première séquence est de permettre à l’utilisateur de créer une application GitHub dédiée à la plateforme, d’en télécharger la clé privée, puis d’accepter son installation dans l’organisation cible.
C’est à cette étape que le bootstrap obtient les trois éléments essentiels pour la communication GitOps :

* l’**App ID**,
* l’**Installation ID**,
* et la **clé privée (PEM)**.

Ces identifiants serviront plus tard à générer des tokens d’installation pour le backend, permettant à ce dernier de faire des commits dans le dépôt GitOps et de piloter la configuration ArgoCD en toute autonomie.

**Diagramme de séquence – Création et installation de l’application GitHub :**
![diagrammes-c4-Bootstrap-GitHubAppCreation](https://github.com/user-attachments/assets/4ddc3b3a-3129-40c6-8bc2-cb2c6411f60f)

---

#### Création du dépôt GitOps et publication de la configuration commune

Une fois l’application GitHub créée et installée, le bootstrap passe à la configuration du dépôt GitOps.
Cette étape consiste à créer automatiquement un dépôt au sein de l’organisation GitHub de l'utilisateur (seulement une organisation est supportée à ce moment-ci.), puis à y publier les fichiers de configuration nécessaires à la synchronisation ArgoCD et Terraform.

Le fichier `common.yml` généré contient les paramètres saisis par l’utilisateur, notamment le **nom de domaine** et l’adresse IP du LoadBalancer utilisé par le cluster.
Ces valeurs seront ensuite utilisées pour alimenter les déploiements d’applications et la configuration réseau du cluster.

**Diagramme de séquence – Création du dépôt GitOps et publication de la configuration commune :** 
![diagrammes-c4-C4-Bootstrap-GItHubRepoCreation](https://github.com/user-attachments/assets/b3b50909-4d8f-49eb-9f5a-4886d0604c45)

---

#### Création du compte de service GCP via OAuth

Cette section décrit le processus de création automatisée d'un compte de service GCP pendant le bootstrap. Cette étape est **optionnelle** et n'intervient que si l'utilisateur souhaite activer le provisionnement d'infrastructure sur Google Cloud Platform.

##### Prérequis (configuration unique)

Avant que les utilisateurs puissent utiliser le bootstrap CLI pour créer des comptes de service GCP, une **configuration unique** doit être effectuée par les développeurs de la plateforme Stolos. Cette configuration implique la création d'une application OAuth 2.0 dans la console GCP.

> **Note importante** : Cette section s'adresse aux développeurs qui compilent le bootstrap CLI. Les utilisateurs finaux du CLI n'ont **pas besoin** de suivre ces étapes, car les identifiants OAuth sont intégrés directement dans le binaire lors de la compilation.

###### Étape 1 : Créer un projet GCP (si nécessaire)

1. Accéder à la [Console Google Cloud](https://console.cloud.google.com/)
2. Créer un nouveau projet ou sélectionner un projet existant
3. Noter le **Project ID** du projet

###### Étape 2 : Activer les APIs requises

Activer les APIs suivantes dans le projet GCP :

```bash
gcloud services enable compute.googleapis.com
gcloud services enable storage.googleapis.com
gcloud services enable iam.googleapis.com
gcloud services enable cloudresourcemanager.googleapis.com
```

Ou via la console :

- Aller dans **API et services** > **Bibliothèque**
- Rechercher et activer :
  - Compute Engine API
  - Cloud Storage API
  - Identity and Access Management (IAM) API
  - Cloud Resource Manager API

###### Étape 3 : Créer l'écran de consentement OAuth 2.0

1. Aller dans **API et services** > **Écran de consentement OAuth**
2. Créer un profil de marque (External)
   - Nom de l'application : <nom-de-votre-application> (e.g., Stolos Platform)
   - Adresse e-mail pour l'assistance : votre e-mail
   - Adresse e-mail du développeur : votre e-mail

###### Étape 4 : Créer les identifiants OAuth 2.0

1. Aller dans **API et services** > **Identifiants**
2. Cliquer sur **Créer des identifiants** > **ID client OAuth**
3. Sélectionner **Application Web**
4. Définir le nom : `Stolos Bootstrap CLI`
5. Ajouter les URI de redirection autorisés :
   - `http://localhost:9999/oauth/gcp/callback`
6. Cliquer sur **Créer**
7. Noter le **Client ID** et le **Client Secret**

###### Étape 5 : Ajouter des utilisateurs tests

1. Aller dans **API et services** > **Identifiants**
2. Sélectionner votre nouveau identifiant créer à l'étape 4.
3. Aller à 'Audience'.
4. Ajouter vos utilisateurs sous 'Utilisateurs tests'.

###### Étape 6 : Intégrer les identifiants dans le binaire

Les identifiants OAuth doivent être intégrés au moment de la compilation via les flags `ldflags` de Go. Le fichier `.goreleaser.yml` contient déjà cette configuration :

```yaml
ldflags:
  - '-X github.com/stolos-cloud/stolos-bootstrap/pkg/gcp.GCPClientId={{ .Env.GCP_CLIENT_ID }}'
  - '-X github.com/stolos-cloud/stolos-bootstrap/pkg/gcp.GCPClientSecret={{ .Env.GCP_CLIENT_SECRET }}'
```

Pour compiler le bootstrap CLI avec les identifiants :

```bash
CGO_ENABLED=0 go build -ldflags='-extldflags="-static" -X github.com/stolos-cloud/stolos/bootstrap/pkg/gcp.GCPClientId=<votre-client-id> -X github.com/stolos-cloud/stolos/bootstrap/pkg/gcp.GCPClientSecret=<votre-client-secret>' -o out/bootstrap ./cmd/bootstrap
```
**Diagramme de séquence – Création du compte de service GCP :**
![diagrammes-c4-C4-Bootstrap-GCPServiceAccountCreation drawio](https://github.com/user-attachments/assets/b76d5e8e-ce78-44fe-b7e6-121f3fbc1c85)


---

#### Création et consommation des secrets Kubernetes

La dernière sous-séquence du bootstrap consiste à injecter dans le cluster Kubernetes toutes les informations et secrets collectés au cours des étapes précédentes.
Le bootstrap crée d’abord le namespace `stolos-system`, puis y déploie plusieurs objets :

* `secret/stolos-system-config` : 
  * GitHub : l’App ID, l’Installation ID et la clé privée PEM de l'application Github et le propriétaire ainsi que le nom du répertoire créé.
  * Platform : Le nom du cluster, le hostname (défini par une entrée de l'utilisateur dans nos formulaires) et port pour la configuration du serveur grpc dans le backend pour le event sink qui permet la découverte de noeud on prem.
  * GCP : le project ID, la région, le courriel du compte de service ainsi que ces informations d'authentification au format JSON.
* `secret/stolos-talos-config` : Ce secret regroupe l’ensemble des fichiers de configuration nécessaires à la gestion et à la réconciliation des noeuds Talos dans le cluster. Il est ensuite monté dans le volume du backend pour permettre la configuration de nouveau noeud.
  * controlplane.yaml : la configuration d'un noeud de contrôle principal.
  * init.yaml : le manifeste d’initialisation utilisé pour le premier noeud de contrôle afin de lancer le cluster Talos.
  * worker.yaml : la configuration des noeuds workers.
  * machines.json : un inventaire JSON listant tous les noeuds connus et leurs configurations.
  * kubeconfig : le fichier d’accès Kubernetes généré par Talos, utilisé pour communiquer avec le cluster.
  * talosconfig : le fichier de configuration client permettant au CLI Talos (talosctl) d’interagir avec les nœuds et le control plane.

Ces secrets et configurations sont ensuite consommés par le **backend**, déployé dans le même namespace.
Au démarrage, celui-ci charge ces informations d'environnement et initialise les différents services nécessaires à la plateforme. L'initialisation complète du backend est documentée dans la section [Initialisation du backend (Portail opérateur)](#portail-opérateur).


## Gestion de l’infrastructure


## Gestion de Kubernetes (GitOps)


## Gestion des déploiements


## Portail opérateur

### Initialisation du backend

Le backend est déployé dans le namespace `stolos-system` et s'initialise en chargeant les secrets créés par le bootstrap. Le deployment k8s-manifests/stolos/resources/backend/deployment.yml injecte les variables d'environnement depuis `stolos-system-config` via `envFrom`. Les fichiers de configuration Talos sont montés comme volume dans le pod.

Le processus d'initialisation suit ces étapes :

1. Chargement de la configuration depuis les variables d'environnement (cluster name, GitHub App credentials, GitOps repo, GCP credentials, Talos event sink config)
2. Initialisation de la connexion PostgreSQL et exécution des migrations
3. Découverte du cluster : vérification ou création de l'enregistrement cluster dans la base de données
4. Initialisation des providers via le ProviderManager
5. Démarrage du Talos Event Sink pour l'auto-enregistrement des noeuds on-prem
6. Démarrage du serveur HTTP avec les routes API

#### Initialisation des providers

Le ProviderManager initialise d'abord GitOps, puis les providers cloud configurés.

Pour GitOps, le service charge la configuration du répertoire (owner, name, branch, working directory) et la persiste dans la base de données. Les valeurs par défaut sont branch `main`, working directory `terraform`, et username `Stolos Bot`.

Pour GCP, si les credentials sont présents, le service valide le service account JSON et crée un client GCP. Il crée ensuite un bucket GCS pour stocker l'état Terraform partagé et charge les ressources disponibles (zones et types de machines) via l'API Compute. La configuration est persistée dans la base de données.

L'initialisation de l'infrastructure GCP se fait de manière asynchrone dans une goroutine séparée. Le processus télécharge les images Talos (amd64 et arm64) depuis factory.talos.dev, les upload vers GCS, et les enregistre comme images VM GCP. Ensuite, le service génère les fichiers Terraform pour créer un VPC et un subnet, initialise Terraform avec le backend GCS, et applique la configuration. Les fichiers Terraform sont committés vers le dépôt GitOps. Le service publie également un module Terraform `node` qui sera utilisé pour provisionner les VMs. Le statut `infrastructure_status` dans la base de données est mis à jour (`initializing`, `ready`, ou `failed`).

#### Talos Event Sink

Le Talos Event Sink démarre un serveur gRPC qui écoute sur le hostname et port configurés. Lorsqu'un noeud on-prem démarre avec l'ISO personnalisé contenant la configuration du event sink, il envoie automatiquement ses informations au backend. Le service vérifie si le noeud existe déjà dans la base de données. Si ce n'est pas le cas, il crée un enregistrement avec le statut `pending` et le provider `onprem`.

#### Diagramme de séquence

```mermaid
sequenceDiagram
    participant K8s as Kubernetes
    participant Backend as Backend
    participant Config as Config
    participant DB as PostgreSQL
    participant Discovery as Discovery Service
    participant PM as Provider Manager
    participant GitOps as GitOps Service
    participant GCP as GCP Service
    participant Talos as Talos Service
    participant GCPCloud as GCP API
    participant GitHub as GitHub API
    participant TF as Terraform
    participant EventSink as Event Sink

    K8s->>Backend: Démarrage pod + injection env vars<br/>(stolos-system-config)
    K8s->>Backend: Montage volume config Talos

    Backend->>Config: config.Load()
    Config-->>Backend: Configuration chargée

    Backend->>DB: database.Initialize()
    DB-->>Backend: Connexion établie

    Backend->>Discovery: InitializeCluster()

    alt Cluster existe
        Discovery->>DB: Query models.Cluster
        DB-->>Discovery: Trouvé
    else Nouveau cluster
        Discovery->>DB: Create models.Cluster
        DB-->>Discovery: Créé
    end

    Discovery-->>Backend: Cluster initialisé

    Backend->>PM: InitializeProviders()

    PM->>GitOps: InitializeGitOps()

    alt GitOps en DB
        GitOps->>DB: Query models.GitOpsConfig
        DB-->>GitOps: Trouvé
    else GitOps depuis env
        GitOps->>DB: Create/Save models.GitOpsConfig<br/>(repo owner/name, branch, workdir)
        DB-->>GitOps: Sauvegardé
    end

    GitOps-->>PM: GitOps prêt

    PM->>GCP: InitializeGCP()

    alt GCP en DB
        GCP->>DB: Query models.GCPConfig
        DB-->>GCP: Trouvé
    else GCP depuis env
        GCP->>GCPCloud: Validation credentials
        GCPCloud-->>GCP: Valide

        GCP->>GCPCloud: CreateTerraformBucket()
        GCPCloud-->>GCP: Bucket créé

        GCP->>DB: Create/Save models.GCPConfig<br/>(project, region, bucket, SA JSON)
        DB-->>GCP: Sauvegardé
    end

    GCP->>GCPCloud: List zones
    GCPCloud-->>GCP: Zones

    GCP->>GCPCloud: List machine types
    GCPCloud-->>GCP: Types de machines

    GCP->>Config: Cache GCPResources

    GCP-->>PM: GCP prêt

    PM->>DB: Update models.GCPConfig<br/>infrastructure_status=initializing

    par Initialisation infrastructure (async)
        PM->>Talos: EnsureTalosGCPImages()

        loop Pour chaque arch (amd64, arm64)
            Talos->>Talos: Téléchargement factory.talos.dev
            Talos->>GCPCloud: Upload vers GCS
            GCPCloud-->>Talos: Uploadé
            Talos->>GCPCloud: Enregistrement VM image
            GCPCloud-->>Talos: Enregistré
        end

        Talos->>DB: Update models.GCPConfig<br/>(talos_image_amd64/arm64)
        Talos-->>PM: Images prêtes

        PM->>PM: Render infrastructure.tf.tmpl
        PM->>TF: terraform init (backend=gcs)
        TF-->>PM: Initialisé

        PM->>TF: terraform plan
        TF-->>PM: Changements détectés

        PM->>TF: terraform apply
        TF->>GCPCloud: Create VPC
        GCPCloud-->>TF: Créé
        TF->>GCPCloud: Create Subnet
        GCPCloud-->>TF: Créé
        TF-->>PM: Apply complété

        PM->>GitHub: Commit fichiers TF infrastructure
        GitHub-->>PM: Committé

        PM->>PM: Render templates module node
        PM->>GitHub: Commit module node
        GitHub-->>PM: Committé

        PM->>DB: Update models.GCPConfig<br/>infrastructure_status=ready
    end

    PM-->>Backend: Providers initialisés

    Backend->>Talos: StartEventSink()

    opt Event sink configuré
        Talos->>EventSink: Démarrage serveur gRPC

        Note over EventSink: Noeuds on-prem boot avec ISO personnalisé

        EventSink->>EventSink: Réception événement noeud (IP)
        EventSink->>DB: Vérification models.Node existe

        alt Noeud non enregistré
            EventSink->>DB: Create models.Node<br/>(status=pending, provider=onprem)
            DB-->>EventSink: Enregistré
        else Noeud existe
            EventSink->>EventSink: Skip
        end
    end

    Talos-->>Backend: Event sink démarré

    Backend->>Backend: Initialisation handlers + routes
    Backend->>Backend: Démarrage serveur HTTP (:8080)

    Note over Backend: Backend opérationnel
```

## Portail développeur
