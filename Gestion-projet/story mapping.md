# Story Mapping - KerSecure / KerLogis

## 1. Objectif du projet

Analyser les risques de l’infrastructure informatique de KerLogis et concevoir une solution d’infrastructure modernisée, fiable et sécurisée. Elle sera validée par une maquette, afin de répondre aux besoins métier actuels et d’anticiper l’évolution de l’entreprise.

Notre entreprise intervient en tant que prestataire pour étudier l’infrastructure existante, identifier les risques, proposer des améliorations et démontrer la faisabilité de certaines solutions techniques à travers une maquette.

### 1.1. Priorités métier communiquées par le Product Owner

- Maintenir le fonctionnement des services essentiels à l’activité logistique : ERP, scanners et Wi-Fi
- Éviter la perte de données et pouvoir restaurer les services
- Apporter des garanties de sécurité au client grand compte et à l’assureur
- Préparer l’ouverture du site de Rennes et la croissance de l’entreprise

### 1.2. Résultats attendus

- Comprendre les besoins et les contraintes de KerLogis
- Analyser les risques de l’infrastructure existante avec la méthode EBIOS RM
- Proposer une architecture modernisée adaptée aux besoins métier, au budget et aux contraintes de sécurité
- Réaliser une maquette permettant de valider certains choix techniques
- Tester les mécanismes de sauvegarde et de restauration
- Présenter les résultats, les limites de la maquette et un plan d’amélioration priorisé

---

## 2. Parcours principal retenu

**Parcours : analyser l’existant, évaluer les risques, concevoir une solution, réaliser et tester une maquette, puis restituer les recommandations au client**

Ce parcours est composé de six activités principales :

1. Comprendre les besoins et l’infrastructure existante
2. Analyser et prioriser les risques
3. Concevoir l’architecture cible
4. Réaliser la maquette d’infrastructure
5. Tester la fiabilité, la sécurité et la restauration
6. Restituer les résultats et préparer les évolutions futures

---

## 3. Activités principales et User Stories

### Activité 1 – Comprendre les besoins et l’infrastructure existante

Objectif : comprendre le fonctionnement de KerLogis, ses contraintes métier et les problèmes rencontrés avant de proposer une solution

- Recueillir les besoins du client : en tant que prestataire, je veux recueillir et reformuler les besoins de KerLogis afin de définir une solution adaptée à ses priorités métier
- Cartographier les parties prenantes : en tant que prestataire, je veux identifier les acteurs concernés, leurs responsabilités et leurs attentes pour comprendre les interactions entre KerLogis et son environnement
- Documenter l’architecture : en tant que prestataire, je veux documenter l’architecture existante et les dépendances entre les services pour comprendre les contraintes techniques et préparer son évolution

### Activité 2 – Analyser et prioriser les risques

Objectif : identifier les menaces de l’activité de KerLogis et déterminer les risques à traiter en priorité

- Réaliser l’analyse de risques EBIOS RM : en tant que prestataire, je veux analyser les actifs, les sources de risque et les scénarios d’attaque afin d’évaluer les risques de l’infrastructure
- Prioriser les mesures correctives : en tant que prestataire, je veux hiérarchiser les mesures de sécurité selon les risques, les impacts métier et les contraintes budgétaires pour proposer un plan d’action réaliste
- Réviser l’analyse des risques : en tant que prestataire, je veux réévaluer les risques si une migration vers le cloud est envisagée afin d’identifier les nouveaux risques associés à cette migration

### Activité 3 – Concevoir l’architecture cible

Objectif : proposer une architecture plus fiable, sécurisée et évolutive.

- Concevoir l’architecture cible : en tant que prestataire, je veux proposer une architecture adaptée aux besoins de KerLogis pour réduire les risques identifiés et préparer l’évolution de l’entreprise
- Mettre en place une plateforme de virtualisation : en tant que prestataire, je veux disposer d’une plateforme de virtualisation opérationnelle pour héberger les services de démonstration de la maquette
- Comparer les solutions cloud : en tant que prestataire, je veux comparer les différents scénarios de migration vers AWS, Azure ou GCP afin d’éclairer les choix futurs de KerLogis
- Comparer les coûts et les contraintes : en tant que prestataire, je veux comparer les coûts, la latence, la souveraineté et les risques des solutions envisagées pour formuler une recommandation argumentée

### Activité 4 - Réaliser la maquette d’infrastructure

Objectif : mettre en oeuvre une partie représentative de l’architecture proposée pour valider sa faisabilité

- Déployer un service pilote : en tant que prestataire, je veux déployer un service non critique sur la maquette pour valider son fonctionnement sans intervenir directement sur les services de production
- Automatiser la configuration d’un service : en tant que prestataire, je veux automatiser la configuration d’un service afin de limiter les erreurs et de rendre le déploiement reproductible
- Décrire l’infrastructure avec Terraform : en tant que prestataire, je veux décrire les ressources de la maquette sous forme de code afin de faciliter leur reproduction
- Configurer les systèmes avec Ansible : en tant que prestataire, je veux automatiser la configuration des systèmes afin de rendre les déploiements plus fiables
- Mettre en place une chaîne CI/CD : en tant que prestataire, je veux automatiser et contrôler les déploiements afin de démontrer un processus de livraison contrôlé et reproductible

### Activité 5 – Tester la fiabilité, la sécurité et la restauration

Objectif : vérifier le comportement de la maquette, démontrer les mécanismes de récupération et identifier les limites de la solution

- Automatiser les sauvegardes  en tant que prestataire, je veux automatiser les sauvegardes des données et des services de la maquette afin de limiter les risques de perte de données
- Tester la restauration : en tant que prestataire, je veux restaurer une sauvegarde et vérifier le fonctionnement du service afin de démontrer que les données peuvent être récupérées
- Superviser les services et les ressources : en tant que prestataire, je veux superviser les services et les ressources de la maquette afin de détecter les anomalies et anticiper les incidents
- Recevoir des alertes : en tant que prestataire, je veux recevoir des alertes en cas d’anomalie afin de démontrer comment un incident pourrait être détecté
- Centraliser les journaux : en tant que prestataire, je veux centraliser les journaux afin de faciliter l’analyse des événements et la compréhension des incidents

### Activité 6 – Restituer les résultats et préparer les évolutions futures

Objectif : fournir à KerLogis une vision claire de la solution proposée, des risques résiduels et des prochaines étapes possibles.

- Présenter le plan de traitement des risques : en tant que prestataire, je veux présenter les mesures correctives priorisées afin d’aider KerLogis à décider des actions à mettre en œuvre
- Présenter la comparaison des solutions : en tant que prestataire, je veux restituer les coûts, les avantages et les contraintes des scénarios étudiés afin d’éclairer les décisions de la direction
- Documenter l’architecture proposée : en tant que prestataire, je veux fournir les schémas et la documentation technique afin que KerLogis puisse comprendre la solution et envisager sa mise en œuvre
- Présenter les limites et les évolutions possibles : en tant que prestataire, je veux présenter les limites de la maquette, les risques résiduels et les évolutions recommandées afin de préparer les décisions futures du client

---

## 4. Releases et priorisation

Les releases sont organisées de manière incrémentale. Chaque release doit produire un résultat démontrable et exploitable dans le cadre du projet.

### R0 – Cadrage (S1–S2)

Objectif : comprendre et cadrer la demande avant toute conception

Travaux prévus :
- Recueil et reformulation des besoins du client
- Identification des hypothèses et des questions ouvertes
- Définition du périmètre et du hors-périmètre
- Cartographie des parties prenantes
- Description de parcours utilisateurs
- Elaboration du Story Mapping et du Product Backlog
- Définition de la Definition of Done et des règles du tableau Kanban

Livrables : analyse de la demande, cartographie des parties prenantes, parcours utilisateurs, Story Mapping, Product Backlog initial et règles de fonctionnement de l’équipe

### R1 – Socle et MVP (S3–S4)

Objectif : disposer d’une première maquette fonctionnelle permettant de démontrer un parcours technique complet

User Stories prioritaires :
- Plateforme de virtualisation opérationnelle
- Documentation minimale de l’architecture
- Déploiement d’un service pilote non critique
- Sauvegarde automatisée du service pilote
- Restauration de la sauvegarde et vérification du fonctionnement

Résultat attendu : Un service de démonstration est déployé sur la maquette, sauvegardé, restauré et vérifié. Ce résultat valide un premier scénario de bout en bout sans intervenir directement sur l’ERP de production.

### R2 – Risques et sécurité (S5–S6)

Objectif : analyser les risques et définir les mesures de sécurité prioritaires

Travaux prévus :
- Réalisation des ateliers 1 à 4 de la méthode EBIOS RM
- Identification des actifs, des sources de risque et des scénarios stratégiques et opérationnels
- Priorisation des risques et préparation des mesures correctives
- Prise en compte des accès, de la segmentation réseau et des services exposés dans l’architecture proposée
- Documentation des écarts et des limites de la maquette

Résultat attendu : une analyse de risques documentée et des recommandations de sécurité justifiées par les besoins de KerLogis

### R3 – Résilience et visibilité (S7–S8)

Objectif : démontrer les capacités de détection et de récupération de la maquette

User Stories prioritaires :
- Supervision des services et des ressources
- Alertes en cas d’anomalie
- Centralisation des journaux
- Approfondissement des tests de restauration

Travaux complémentaires :
- Atelier 5 EBIOS RM : traitement des risques et identification des risques résiduels
- Définition des objectifs de reprise RTO et RPO, à confirmer avec le PO
- Tests de récupération et documentation des résultats
- Préparation de cas de détection liés aux scénarios de risque identifiés

Résultat attendu : une maquette dont les mécanismes de supervision, de journalisation et de restauration peuvent être démontrés, avec leurs limites clairement documentées

### R4 – Automatisation, étude complémentaire et finalisation (S9–S10)

Objectif : compléter la maquette, étudier les possibilités d’évolution et préparer la restitution finale

User Stories et travaux envisagés :
- Automatisation de la configuration d’un service
- Infrastructure as Code avec Terraform
- Configuration automatisée avec Ansible
- Chaîne CI/CD
- Comparaison de scénarios de migration vers le cloud
- Comparaison des coûts, de la latence, de la souveraineté et des risques
- Révision de l’analyse de risques en cas de migration envisagée
- Finalisation de la documentation technique
- Préparation du plan d’amélioration priorisé et de la restitution finale

Résultat attendu : une maquette documentée, une étude complémentaire adaptée au parcours choisi et des recommandations destinées à KerLogis

---

## 5. Définition du MVP

Le MVP correspond au plus petit parcours technique complet qui permet de démontrer une valeur concrète à KerLogis.

MVP retenu :
1. Disposer d’une plateforme de virtualisation opérationnelle
2. Documenter l’architecture minimale nécessaire à la démonstration
3. Déployer un service pilote non critique
4. Automatiser sa sauvegarde
5. Restaurer la sauvegarde et vérifier le fonctionnement du service

### Pourquoi ce MVP ?

- Il valide un parcours technique complet de bout en bout
- Il répond à la préoccupation métier liée à la perte de données
- Il limite les risques en évitant toute intervention directe sur l’ERP de production
- Il fournit une base pour les évolutions ultérieures : sécurité, supervision, journalisation et automatisation
- Il permet de démontrer la faisabilité d’une solution avant d’envisager son déploiement sur la plateforme de production

Le MVP constitue une preuve de faisabilité dans le cadre du projet. Il ne signifie pas que l’infrastructure de production est réparée, ni que notre entreprise s’engage à la maintenir.

---

## 6. Périmètre et hors-périmètre

### Dans le périmètre actuel

- Analyse de la demande et des besoins métier
- Analyse des risques avec EBIOS RM
- Conception d’une architecture cible
- Réalisation et tests d’une maquette
- Démonstration des sauvegardes et de la restauration
- Étude de la supervision, de la journalisation et de l’automatisation selon le parcours retenu
- Documentation et recommandations
- Étude comparative de solutions d’évolution lorsque cela est pertinent

### Hors-périmètre par défaut, à confirmer

- Garantie d’absence de panne de l’infrastructure de production
- Migration complète de l’ERP et des données de production
- Engagement de disponibilité ou de temps de rétablissement en production
- Surveillance continue de l’infrastructure après la fin du projet
- Gestion quotidienne des incidents et des mises à jour
- Maintien en condition opérationnelle à long terme
- Toute prestation de maintenance non définie dans un contrat distinct
