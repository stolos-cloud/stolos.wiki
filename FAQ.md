# FAQ

Questions fréquentes sur l'utilisation et l'architecture de Stolos.

---

## Général

**Q: Quelle est la différence entre un namespace Stolos et un namespace Kubernetes ?**

Un namespace Stolos est un regroupement logique dans le portail qui crée un namespace Kubernetes préfixé `app-{nom}`. Il inclut la gestion des accès utilisateurs et un répertoire dédié dans `deployments/` du dépôt GitOps. Les membres peuvent déployer des applications dans ce namespace via le portail.

---

## Déploiement

**Q: Comment fonctionne le templating des déploiements ?**

Les templates sont définis par les opérateurs en utilisant Yoke (code Go compilé en WebAssembly). Les développeurs fournissent les paramètres via le portail, et le contrôleur génère les manifests Kubernetes finaux dans le dépôt GitOps. ArgoCD détecte les changements et synchronise automatiquement.

---

## Infrastructure

**Q: Puis-je utiliser Stolos sans GCP ?**

Oui. GCP est uniquement pour provisionner des nœuds cloud supplémentaires. Le bootstrap et la plateforme fonctionnent entièrement on-prem. GCP est simplement le seul cloud supporté actuellement pour ajouter des nœuds cloud.

**Q: Comment restaurer un bootstrap interrompu ?**

Le bootstrap sauvegarde son état dans `bootstrap-state.json`. Relancez simplement la commande bootstrap. Elle reprendra automatiquement là où elle s'est arrêtée en détectant l'état sauvegardé.

---

## Sécurité

**Q: Qui peut accéder aux namespaces ?**

Les administrateurs ont accès à tous les namespaces. Les développeurs ne voient que les namespaces auxquels ils ont été explicitement ajoutés. L'ajout/retrait d'utilisateurs se fait via le portail.

---
