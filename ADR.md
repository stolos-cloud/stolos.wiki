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

## ADR-00X: Nouvelle décision

**Contexte**:

**Options envisagées**:

**Décision**:

---