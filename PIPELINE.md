              [ Développeur ]
                     |
                     |
          (1. git commit & git push)
                     |
                     ▼
             [ Dépôt GitHub ]
                  (main)
                     |
                     |
       (2. Déclenchement automatique : push)
                     |
                     ▼
       [ GitHub Actions Runner ]
             (ubuntu-latest)
                     |
          ┌──────────┼──────────┐
          |          |          |
          ▼          ▼          ▼
       Step 1     Step 2     Step 3
       Checkout   Setup      Exécution
       du code    Python     des tests
                  3.13       unittest
          |          |          |
          └──────────┼──────────┘
                     |
                     ▼
              [ Résultat ]
                     |
             ┌───────┴───────┐
             |               |
             ▼               ▼
        [ SUCCÈS ]        [ ÉCHEC ]
          (Vert)           (Rouge)
             |               |
             ▼               ▼
       Code validé       Correction
       et prêt pour      des erreurs
       déploiement       et nouveaux tests
========================================================================================
# Analyse Critique d'une Architecture CI/CD (IA)

## 1. Contexte & Prompt

- **Outil d'IA utilisé** : ChatGPT
- **Prompt soumis** : « Propose une architecture CI/CD pour une petite API de tickets. »

## 2. Résumé de la réponse de l'IA

L'IA propose généralement un pipeline CI/CD complet comprenant :

- Un hébergement Kubernetes (EKS/GKE) ou AWS ECS.
- La création d'images Docker.
- L'analyse des vulnérabilités avec Trivy.
- Le déploiement automatisé sur trois environnements : Dev, Staging et Production.
- La supervision avec des outils comme Datadog ou Grafana.

Cette architecture permet d'automatiser plusieurs étapes du développement, des tests jusqu'au déploiement de l'application.

## 3. Analyse critique : 3 hypothèses non justifiées par l'IA

### Hypothèse 1 : Sur-ingénierie de l'infrastructure (Kubernetes / Cloud payant)

- **Limite de l'IA :** L'IA propose une infrastructure cloud complexe et potentiellement coûteuse (cluster Kubernetes, services AWS), alors qu'il s'agit d'une petite API pédagogique réalisée dans un environnement de laboratoire.
- **Ma proposition alternative :** Utiliser un simple conteneur Docker ou un hébergeur PaaS économique, comme Render ou Railway, ou encore un VPS. Ces solutions sont largement suffisantes pour commencer.

### Hypothèse 2 : Absence de prise en compte des contraintes réelles de sécurité

- **Limite de l'IA :** L'IA suggère d'automatiser les déploiements sans suffisamment détailler la gestion sécurisée des secrets et les permissions nécessaires dans GitHub Actions.
- **Ma proposition alternative :** Configurer des permissions limitées dans GitHub Actions, par exemple `permissions: contents: read`, et utiliser GitHub Actions Secrets pour stocker les informations sensibles.

### Hypothèse 3 : Complexité inutile du pipeline dès le premier jour

- **Limite de l'IA :** L'IA propose dès le départ des étapes lourdes comme les analyses de sécurité des images, les tests sur plusieurs systèmes d'exploitation et les déploiements avancés (Canary ou Blue-Green).
- **Ma proposition alternative :** Commencer avec un pipeline CI simple et rapide comprenant la vérification du code et les tests unitaires avec Python 3.13. Ajouter progressivement les étapes de compilation, de sécurité et de déploiement lorsque l'application évoluera.

## 4. Conclusion personnelle

Pour le projet TicketDesk, je pense qu'il est préférable de commencer avec une architecture simple, facile à comprendre et à maintenir.

L'utilisation de GitHub Actions pour exécuter automatiquement les tests unitaires constitue une bonne première étape. Cela permet de détecter rapidement les erreurs avant de valider les modifications.

L'architecture pourra ensuite évoluer en fonction des besoins réels du projet.