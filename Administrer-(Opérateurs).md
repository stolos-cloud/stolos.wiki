
- [Provisionnement d'Infrastructure On-Premise](#provisionnement-dinfrastructure-on-premise)
- [Provisionnement Cloud (GCP)](#provisionnement-cloud-gcp)
- [Templates](#templates)

## Provisionnement d'Infrastructure On-Premise

Le provisionnement on-premise repose sur un mécanisme de découverte automatique
via Event Sink et l'application de configurations Talos aux noeuds découverts.

Dans un déploiement normal via bootstrap, les secrets Kubernetes
`stolos-talos-config` et `stolos-system-config` sont créés (voir Architecture &
systèmes pour le détail). Le pod backend monte automatiquement
`stolos-talos-config` dans `/app/talos-configs` et configure `TALOS_FOLDER` pour
pointer vers ce dossier. Au démarrage, le backend lit `machines.json` via
`GetBootstrapCachedNodes()` pour importer les noeuds existants, crée le cluster
dans PostgreSQL (ou SQLite si `DB_HOST` absent), et démarre l'Event Sink sur le
hostname configuré pour découvrir de nouveaux noeuds.

### Découverte Automatique des noeuds

#### Event Sink gRPC

L'Event Sink (`backend/internal/services/talos/eventsink.go`) est un serveur
gRPC qui démarre automatiquement avec le backend si `TALOS_EVENT_SINK_HOSTNAME`
est configuré. Les noeuds Talos qui démarrent avec une image ISO personnalisée
contactent ce serveur via l'adresse intégrée dans les arguments kernel.

Lors de la réception d'un événement, le système extrait l'IP depuis `event.Node`
(format `ip:port`), vérifie que le noeud n'existe pas déjà dans la base, puis
établit une connexion Talos insécure pour récupérer le status machine et
l'adresse MAC. Le noeud est créé en base avec status `pending` et un événement
WebSocket `NewPendingNodeDetected` est broadcasté à toutes les sessions de type
`Event`.

Le frontend écoute ces événements via `wsEvent.service.js` qui maintient une
connexion WebSocket persistante sur `/api/events/stream`. Lorsque
`PremisesProvisioningPage.vue` est monté, il s'abonne à `NewPendingNodeDetected`
et rafraîchit automatiquement la liste des noeuds. Le service WebSocket parse
les messages JSON entrants (structure `{type, payload}`) et notifie tous les
handlers enregistrés pour ce type d'événement. Cette architecture permet une
mise à jour instantanée du dashboard sans polling, avec reconnexion automatique
en cas de perte de connexion.

Le système maintient un cache mémoire des noeuds ignorés pour éviter les
tentatives répétées sur des noeuds inaccessibles.

#### Sélection de l'Interface Réseau

L'extraction de l'adresse MAC (`backend/internal/services/talos/node.go`) doit
identifier l'interface physique réelle du serveur pour l'inventaire. Le système
utilise un scoring pour sélectionner la bonne interface :

```go
// Score basé sur l'état de l'interface
if spec.LinkState {
    score += 10  // Interface UP
}
if spec.OperationalState == "up" {
    score += 5   // État opérationnel actif
}
if strings.HasPrefix(iface, "en") {
    score += 2   // Préférence pour interfaces ethernet
}
```

Les interfaces virtuelles sont exclues via `isVirtualIface()` pour éviter
d'obtenir des MACs éphémères ou invalides.

### Génération d'Images ISO

L'API `/api/v1/iso/generate` (`backend/internal/services/talos/service.go`)
génère des images ISO via Talos Factory :

```go
sinkConf := fmt.Sprintf("talos.events.sink=%s:%s",
    s.cfg.Talos.EventSinkHostname,
    s.cfg.Talos.EventSinkPort)
```

Le schematic est créé avec les arguments kernel et envoyé à factory.talos.dev. L'URL de téléchargement suit le format :

```text
https://factory.talos.dev/image/{schematicID}/{version}/metal-{arch}.iso
```

Pour les Single Board Computers (Raspberry Pi, Rock Pi, etc.), le système supporte les overlays via `OverlayImage` et `OverlayName` dans le schematic. Les overlays ajoutent les modules kernel et firmware spécifiques au matériel (ex: `rpi_generic` pour Raspberry Pi). Sans overlay, l'ISO standard ne détectera pas le hardware SBC correctement.

### Workflow Utilisateur

Le workflow complet pour intégrer un serveur physique au cluster :

1. **Génération de l'ISO** : L'utilisateur accède à la page de provisionnement on-premise et clique sur "Generate ISO". Le frontend appelle `/api/v1/iso/generate` qui crée un schematic avec l'adresse de l'Event Sink intégrée dans les arguments kernel et retourne l'URL de téléchargement depuis Talos Factory.

2. **Installation physique** : L'utilisateur télécharge l'ISO, le grave sur USB ou l'intègre dans l'outil de provisionnement de son datacenter (PXE, IPMI, etc.), puis boot le serveur avec cet ISO.

3. **Découverte automatique** : Au démarrage, le noeud Talos contacte l'Event Sink configuré. Le backend extrait l'IP, se connecte au noeud en mode insécure pour récupérer le status et l'adresse MAC, puis crée l'enregistrement en base avec status `pending`. Un événement WebSocket `NewPendingNodeDetected` est broadcasté.

4. **Affichage dans le dashboard** : Le frontend écoute les événements WebSocket et rafraîchit automatiquement la liste. Le nouveau noeud apparaît dans la table avec son IP et MAC. Pour chaque noeud découvert, le frontend appelle `GET /api/nodes/:id/disks` qui interroge le noeud via l'API Talos pour récupérer la liste des disques disponibles (`/dev/sda`, `/dev/nvme0n1`, etc.).
    
    <img width="1894" height="325" alt="image" src="https://github.com/user-attachments/assets/cfcc9218-84f0-44f8-9274-a75c3285150f" />

5. **Sélection des paramètres** : L'utilisateur configure chaque noeud dans la table :
   - **Role** : `control-plane` ou `worker` via dropdown
   - **Install Disk** : Sélection du disque d'installation parmi ceux détectés
   - **Labels** : Tags optionnels pour le scheduling Kubernetes (ex: `gpu=nvidia`, `zone=rack-a`)

6. **Provisionnement** : L'utilisateur clique "Provision". Le frontend envoie une requête POST avec un array de configurations (`node_id`, `role`, `labels`, `install_disk`). Le backend applique le bundle de configuration Talos approprié (control-plane ou worker), patch les paramètres spécifiques (hostname, disk, réseau), et lance l'installation via l'API Talos. Le status passe de `pending` à `provisioning` puis `active` une fois le noeud opérationnel dans le cluster.

### Processus de Provisionnement

Le provisionnement (`backend/internal/services/node/node.go:ProvisionNodes`)
traite une liste de configurations :

```go
type OnPremNodeProvisionConfig struct {
    NodeID      uuid.UUID
    Role        string    // "worker" ou "control-plane"
    Labels      []string
    InstallDisk string    // ex: /dev/sda
}
```

Pour chaque noeud :

1. **Récupération du bundle de configuration** depuis la DB ou `TALOS_FOLDER`
2. **Génération du nom** : compteur basé sur le rôle (control-plane-1, worker-0)
3. **Sélection de la configuration de base** : `configBundle.ControlPlane()` ou
   `configBundle.Worker()`
4. **Application des patches** via `CreateMachineConfigPatch()` :
   - Hostname personnalisé
   - Disk selector pour l'installation
   - Configuration réseau
5. **Strategic merge** pour fusionner les patches avec la config de base
6. **Suppression du diskSelector** hardware-spécifique via
   `RemoveDiskSelector()`
7. **Application via Talos API** : `ApplyConfiguration` avec mode `AUTO`
8. **Mise à jour du status** : `pending` → `provisioning`

Le système continue le traitement même si certains noeuds échouent, retournant
un rapport détaillé par noeud.

### Configuration Talos

Le bundle de configuration est récupéré dans cet ordre :

1. Base de données (table `talos_configs`)
2. Fichiers locaux via `TALOS_FOLDER`

Les configurations sont appliquées via strategic merge patches, permettant de
préserver la configuration globale tout en personnalisant chaque noeud.

### KubeSpan et Configuration Réseau

KubeSpan crée automatiquement des tunnels WireGuard (port UDP 51820) entre tous
les noeuds, permettant l'intégration transparente de noeuds cloud sans
exposition d'APIs publiques ni configuration VPN manuelle.

#### Sélection d'IP des noeuds

La configuration dans `CreateMachineConfigPatch()`
(`backend/internal/services/talos/service.go:474`) définit les sous-réseaux
valides pour kubelet :

```go
KubeletNodeIPValidSubnets: []string{
    "10.0.0.0/8",     // Couvre 10.0.0.0 - 10.255.255.255
    "172.16.0.0/12",  // Couvre 172.16.0.0 - 172.31.255.255
    "192.168.0.0/16", // Couvre 192.168.0.0 - 192.168.255.255
}
```

Ces ranges couvrent tous les réseaux privés RFC 1918. Par exemple :

- Réseau domestique `192.168.1.0/24` : couvert par `192.168.0.0/16` ✓
- Réseau d'entreprise `10.50.0.0/16` : couvert par `10.0.0.0/8` ✓
- VMs GCP dans `172.16.0.0/20` : couvert par `172.16.0.0/12` ✓

**Important** : Si votre réseau utilise des ranges non-standard (ex:
`100.64.0.0/10` pour CGN), vous devez modifier `KubeletNodeIPValidSubnets` dans
`CreateMachineConfigPatch()` avant le provisionnement.

#### Réseaux du Cluster et Infrastructure Cloud

Configuration des réseaux dans `terraform-templates/gcp/infrastructure.tf.tmpl`
:

```hcl
resource "google_compute_subnetwork" "main_subnet" {
  ip_cidr_range = "172.16.0.0/20"  # Range pour VMs GCP
}

resource "google_compute_firewall" "kubespan" {
  allow {
    protocol = "udp"
    ports    = ["51820"]  # Port WireGuard pour KubeSpan
  }
}
```

Cette configuration correspond aux ranges définis dans le patch Talos :

- Pods : `10.244.0.0/16` (Flannel CNI)
- Services : `10.96.0.0/12` (Kubernetes)
- noeuds GCP : `172.16.0.0/20` (subnet Terraform)
- Overlay KubeSpan : Tunnels WireGuard sur port 51820

Pour étendre à d'autres clouds, créer un nouveau template dans
`/terraform-templates/{provider}/` avec des ranges compatibles et ouvrir le port
51820 pour KubeSpan.

### États et Transitions

Les noeuds suivent ces transitions d'état :

- `pending` : Découvert mais non provisionné
- `provisioning` : Configuration appliquée, installation en cours
- `active` : noeud opérationnel dans le cluster
- `failed` : Échec de provisionnement

La base de données PostgreSQL maintient l'état de tous les noeuds avec leurs
métadonnées (IP, MAC, rôle, labels).

### WebSocket et Mises à Jour Temps Réel

Le backend utilise trois types de sessions WebSocket
(`backend/internal/services/websocket/`) pour différents workflows :

`BaseSession` fournit les fonctionnalités de base pour streaming
unidirectionnel. Elle envoie des logs (`SendLog()`), des statuts
(`SendStatus()`) et des messages d'erreur au client. Utilisée pour les
opérations simples où le backend informe le frontend sans attendre de réponse.

`ApprovalSession` étend BaseSession avec un workflow bidirectionnel. Elle
maintient un channel Go (`approvalChan`) pour recevoir les actions utilisateur.
Lorsque le frontend envoie `{action: "approve"}` ou `{action: "reject"}`,
`HandleMessage()` place la réponse dans le channel. La méthode
`WaitForApprovalCtx()` bloque côté backend jusqu'à réception de la décision ou
timeout (30 minutes par défaut). Cette session supporte aussi `SendPlan()` pour
envoyer les plans Terraform et `SendResourceUpdate()` pour le suivi en temps
réel.

`EventSession` broadcast des événements système à tous les clients connectés.
Contrairement aux autres sessions liées à une requête spécifique, elle utilise
`BroadcastToSessionType()` pour notifier tous les clients du même type. Utilisée
notamment pour `NewPendingNodeDetected` lors de la découverte de noeuds.

## Provisionnement Cloud (GCP)

Le provisionnement GCP suit un workflow complet plan-approve-apply avec suivi
temps réel via WebSocket.

### Disponibilité des Types de Machines

Au démarrage du backend ou via l'endpoint `/api/gcp/resources/fetch`, le système
interroge l'API GCP pour récupérer tous les types de machines disponibles dans
chaque zone. Le script `cmd/gcp-resources/main.go` parcourt toutes les zones via
`ListAllMachineTypesByZone()` et stocke les résultats dans la table
`gcp_resources` au format JSON. Cette cache inclut pour chaque machine : nom,
description, nombre de CPUs et mémoire en MB.

Le frontend récupère cette liste via `/api/gcp/resources` pour populer les
sélecteurs de la page de provisionnement. Cela évite les appels répétés à l'API
GCP et assure une expérience utilisateur rapide avec tous les types de machines
disponibles (e2-micro, n1-standard, c2-standard, etc.).

### Workflow de Provisionnement

Lorsque l'utilisateur soumet une requête de provisionnement, une
`ApprovalSession` WebSocket est créée pour gérer le workflow asynchrone
(`backend/internal/services/gcp/provisioning.go`).

**Phase 1 - Génération des configurations** : Pour chaque noeud demandé, le
système génère une configuration Talos complète et l'upload vers un bucket GCS
dans `talos-configs/{name}.yaml`. Parallèlement, un fichier Terraform est créé
depuis le template `/terraform-templates/gcp/node.tf.tmpl` qui référence cette
configuration via `google_storage_bucket_object_content`.

**Phase 2 - Plan Terraform** : L'exécution de `terraform plan` génère un JSON
détaillant les ressources à créer. Le `PlanParser` extrait ces informations et
les envoie au frontend via `SendPlan()`. Le statut passe à `awaiting_approval`
et `SendApprovalRequest()` affiche la demande d'approbation dans l'interface.

**Phase 3 - Approbation utilisateur** : Le frontend affiche le plan et attend
l'action de l'utilisateur. Lorsqu'il clique "Approve", un message `{action:
"approve"}` est envoyé via WebSocket. Côté backend, `WaitForApprovalCtx()`
bloque jusqu'à réception de cette décision (timeout 30 minutes). Si rejeté, le
provisionnement s'arrête avec statut `failed`.

**Phase 4 - Commit GitOps** : Une fois approuvé, les fichiers Terraform sont
commités dans le repository GitHub via l'API. Cela assure la traçabilité et
permet le rollback si nécessaire. Le commit utilise les credentials du GitHub
App créé lors du bootstrap.

**Phase 5 - Apply avec streaming** : L'exécution de `terraform apply -json`
produit un flux JSON ligne par ligne que le ResourceTracker
(`backend/internal/services/terraform/resource_tracker.go`) parse en temps réel.
Pour chaque message JSON, il identifie le type d'événement : `apply_start`
indique le début du traitement d'une ressource, `apply_complete` sa réussite,
`apply_errored` son échec. Le tracker filtre les data sources (préfixés par
`data.`) pour ne suivre que les vraies ressources. Chaque ressource passe par
les statuts `creating`, `modifying` ou `deleting` selon l'action, puis
`complete` ou `failed`. Les timestamps et durées sont calculés pour chaque
opération. Le ResourceTracker maintient une map des ressources et envoie des
mises à jour via `SendResourceUpdate()` à chaque changement d'état, permettant
au frontend d'afficher une progression détaillée en temps réel.

**Phase 6 - Finalisation** : Les outputs Terraform, capturés via le message de
type `outputs`, contiennent les instance IDs et IPs nécessaires à la création
des enregistrements Node dans la base de données. Les noeuds apparaissent
immédiatement dans le dashboard avec statut `active`.

### Gestion des États

La table `provision_requests` suit chaque requête avec les statuts : `pending`,
`planning`, `awaiting_approval`, `applying`, `completed` ou `failed`. Le plan
Terraform et les logs d'application sont sauvegardés sur disque pour audit. Les
sessions WebSocket peuvent être reprises en cas de déconnexion grâce au request
ID unique.

### Extension à d'Autres Clouds

Pour ajouter un nouveau provider cloud, plusieurs composants doivent être
implémentés. D'abord créer un nouveau service dans
`/internal/services/{provider}/` similaire à `gcp/provisioning.go` qui gère la
génération des configurations Talos et l'orchestration Terraform. Le service
doit implémenter le même workflow avec ApprovalSession pour maintenir la
cohérence de l'expérience utilisateur.

Les templates Terraform doivent être créés dans
`/terraform-templates/{provider}/` avec au minimum :

- Un template d'infrastructure pour le réseau et les règles firewall (ouvrir le
  port 51820 pour KubeSpan)
- Un template de noeud qui référence les configurations Talos stockées (dans le
  stockage objet du provider)
- Les modules nécessaires pour la réutilisabilité

Le ResourceTracker est agnostique au provider car il parse le JSON standard de
Terraform. La fonction `extractProviderFromType()` déduit le provider depuis le
type de ressource (ex: `google_compute_instance` → `google`). Pour un nouveau
provider, les types de ressources seront automatiquement reconnus tant qu'ils
suivent la convention `{provider}_*`.

La configuration du provider doit être ajoutée dans `internal/config/config.go`
avec ses credentials spécifiques. Un script similaire à
`cmd/gcp-resources/main.go` devrait être créé pour récupérer et cacher les types
de machines disponibles du nouveau provider.

L'intégration GitOps fonctionnera automatiquement si les fichiers Terraform
suivent la structure de répertoires existante. Le système commitera les nouveaux
fichiers dans `terraform/{provider}/`.

### Intégration GitOps

L'orchestrateur Terraform (`backend/pkg/terraform/orchestrator.go`) exécute
`CommitToGitOps()` après l'approbation du plan. Cette méthode parcourt
récursivement le répertoire de travail pour trouver tous les fichiers `.tf`.
Pour chaque fichier, elle lit le contenu, crée un blob Git via l'API GitHub
(`CreateBlob()`), puis ajoute une entrée d'arbre avec le chemin relatif préfixé
par `config.BasePath` (e.g., `terraform/gcp/`).

Une fois tous les blobs créés, `CreateTree()` construit un nouvel arbre Git avec
`baseTreeSHA` comme parent. Si l'arbre résultant est identique au parent (même
SHA), la méthode retourne `false` pour indiquer aucun changement. Sinon, elle
rafraîchit la référence du branch pour gérer les commits concurrents : si le
branch a bougé pendant l'opération, le dernier commit devient le parent au lieu
du commit initial.

Le commit est créé avec `CreateCommit()` incluant message, arbre, parent et
métadonnées auteur/committer. Finalement, `UpdateRef()` met à jour la référence
du branch pour pointer vers le nouveau commit. Cette approche évite de cloner le
répertoire et permet des commits atomiques même avec des opérations
concurrentes.

Le service GitOps (`backend/internal/services/gitops/config.go`) fournit la
configuration (owner, repo, branch, credentials) récupérée depuis la base de
données ou les variables d'environnement. Les credentials du GitHub App créé
lors du bootstrap permettent l'authentification. Les fichiers sont organisés
dans `terraform/{provider}/` avec un fichier par noeud plus l'infrastructure
réseau partagée.

## Templates

[todo]
