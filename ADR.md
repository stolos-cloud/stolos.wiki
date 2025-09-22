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

## ADR-00X: Nouvelle décision

**Contexte**:

**Options envisagées**:

**Décision**:

---