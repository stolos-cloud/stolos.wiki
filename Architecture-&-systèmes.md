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



## Gestion de l’infrastructure


## Gestion de Kubernetes (GitOps)


## Gestion des déploiements


## Portail opérateur


## Portail développeur

