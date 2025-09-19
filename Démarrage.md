# Démarrage (Opérateur)

Afin de simplifier le processus de création du Cluster Kubernetes (on-premise), on fournit un utilitaire CLI "talos-bootstrap" qui vous guiderais dans ce processus.

### Hors de portée:

Le CLI a comme objectif de faire une initialization «de base» dans un environment standard. Les configurations avancées de réseau (ex.: routage public basé sur l'IP source), de disque (ex.: RAID), de machine (ex.: SecureBoot), du noyeau Linux (ex.: Pilotes) ne sont pas pris en charge et doivent être entrepris par l'utilisateur. De même, il est toujours possible d'installer Talos linux manuellement et déployer le portail par après.

## Prérequis

- 1x Machine «Control Plane» (minimum)
- 3x Machines «Worker» (minimum)
- L'ordinateur qui éxecute **le CLI doit être sur le même réseau que vos machines.**
- Le réseau qui heberge vos machines doit avoir un serveur DHCP de présent.
- Le réseau qui heberge vos machines doit avoir un accès Internet.

## Installation

1. Téléchargez l'utilitaire dans les «Releases» pour votre plateforme: `TBD`
2. Rendre executable et executer le binaire "talos-bootstrap"
3. Entrez les informations de base dans l'étape 1 du Formulaire
4. Le CLI va générer un image .iso (ou .img.xz pour les plateformes ARM)
5. Démarrez le noeud «Control Plane» en premier avec l'image, et ensuite les «Workers»
6. Le CLI vous guiderais dans le reste du processus

## Validation

Pour valider le bon fonctionnement, vous pouvez maintenant accéder à notre portail à l'addresse spécifié par le CLI à la fin.

De plus, le CLI produit le fichiers suivants:
- talosconfig
- kubeconfig
- init.yaml
- controlplane.yaml
- worker.yaml

Ainsi, vous pouvez utiliser le `kubeconfig` pour valider la connexion à Kubernetes:
```
export KUBECONFIG="$(pwd)/kubeconfig"
kubectl get nodes
kubectl get pods -n kube-system
```

Vous pouvez aussi utiliser le `talosconfig` afin d'intéragir directement avec l'API de Talos Linux:
```
export TALOSCONFIG="$(pwd)/talosconfig"
talosctl health --nodes controlplane0
```

Les fichiers init.yaml, controlplane.yaml, worker.yaml sont destinées aux usages avancé, dont l'ajout manuel de noeuds Kubernetes