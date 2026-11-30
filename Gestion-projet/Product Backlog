# Product Backlog - KerSecure / KerLogis

## 1. Objectif du Product Backlog

Le Product Backlog regroupe les User Stories issues du Story Mapping de KerSecure. Il présente les fonctionnalités et les livrables attendus, classés par ordre de priorité et répartis dans les différentes releases.

Le projet consiste à analyser l'infrastructure de KerLogis, étudier les risques, concevoir une architecture cible et réaliser une maquette permettant de démontrer la faisabilité de certains choix techniques.

Le Product Backlog ne prévoit pas d'intervention directe sur les services de production ni d'engagement de maintenance à long terme.

## 2. Règles de priorisation

| Priorité | Signification |
|---|---|
| P0 - Indispensable | Nécessaire au MVP ou au bon déroulement du projet |
| P1 - Important | Apporte une valeur importante et doit être réalisé si possible dans le planning |
| P2 - Complémentaire | Amélioration ou étude secondaire, réalisable selon le temps disponible |

Les priorités pourront évoluer après validation du Product Owner.

## 3. User Stories ordonnées

### R0 - Cadrage (S1–S2)

Objectif : comprendre les besoins de KerLogis et documenter l'infrastructure existante avant de concevoir une solution.

#### PB-01 - Recueillir les besoins du client

- User Story : En tant que prestataire, je veux recueillir et reformuler les besoins de KerLogis afin de définir une solution adaptée à ses priorités métier
- Priorité : P0
- Release : R0
- Critères d'acceptation :
  - Les besoins métier de KerLogis sont identifiés et documentés
  - Les priorités communiquées par le Product Owner sont prises en compte
  - Les contraintes techniques, budgétaires et organisationnelles sont recensées
  - Les besoins reformulés sont présentés au Product Owner pour validation

#### PB-02 - Cartographier les parties prenantes

- User Story : En tant que prestataire, je veux identifier les acteurs concernés, leurs responsabilités et leurs attentes pour comprendre les interactions entre KerLogis et son environnement
- Priorité : P1
- Release : R0
- Critères d'acceptation :
  - Les principales parties prenantes internes et externes sont identifiées
  - Le rôle et les responsabilités de chaque acteur sont précisés
  - Les attentes des acteurs sont documentées lorsqu'elles sont connues
  - Une cartographie des parties prenantes est produite

#### PB-03 - Documenter l'architecture existante

- User Story : En tant que prestataire, je veux documenter l'architecture existante et les dépendances entre les services pour comprendre les contraintes techniques et préparer son évolution
- Priorité : P0
- Release : R0
- Critères d'acceptation :
  - Les principaux équipements, serveurs et services connus sont recensés
  - Les dépendances entre les services essentiels sont identifiées
  - Les principaux flux et interconnexions connus sont représentés
  - Les informations manquantes ou les hypothèses sont signalées
  - Une documentation de l'existant est disponible pour l'équipe

### R1 – Socle et MVP (S3–S4)

Objectif : concevoir et réaliser un premier parcours technique démontrable sur la maquette, avec un service pilote sauvegardé et restaurable.

#### PB-04 - Concevoir l'architecture cible

- User Story : En tant que prestataire, je veux proposer une architecture adaptée aux besoins de KerLogis pour réduire les risques identifiés et préparer l'évolution de l'entreprise
- Priorité : P0
- Release : R1
- Critères d'acceptation :
  - Une proposition d'architecture cible est réalisée
  - Les principaux composants et leurs rôles sont identifiés
  - Les besoins de disponibilité, de sécurité et d'évolution sont pris en compte
  - Les choix d'architecture sont justifiés par rapport aux besoins de KerLogis
  - Les limites et les hypothèses de conception sont documentées

#### PB-05 - Mettre en place une plateforme de virtualisation

- User Story : En tant que prestataire, je veux disposer d'une plateforme de virtualisation opérationnelle pour héberger les services de démonstration de la maquette
- Priorité : P0
- Release : R1
- Critères d'acceptation :
  - La plateforme de virtualisation est installée et accessible
  - Les ressources nécessaires à la maquette peuvent être allouées
  - Une machine virtuelle peut être créée et démarrée
  - La connectivité nécessaire au fonctionnement de la maquette est vérifiée
  - La configuration de la plateforme est documentée

#### PB-06 - Déployer un service pilote

- User Story : En tant que prestataire, je veux déployer un service non critique sur la maquette pour valider son fonctionnement sans intervenir directement sur les services de production
- Priorité : P0
- Release : R1
- Critères d'acceptation :
  - Un service pilote non critique est choisi et son choix est justifié
  - Le service est déployé sur la plateforme de virtualisation
  - Le service démarre correctement
  - Son accès et son fonctionnement sont vérifiés
  - Le déploiement ne nécessite aucune intervention sur l'ERP de production
  - Les étapes de déploiement sont documentées

#### PB-07 - Automatiser les sauvegardes

- User Story : En tant que prestataire, je veux automatiser les sauvegardes des données et des services de la maquette afin de limiter les risques de perte de données
- Priorité : P0
- Release : R1
- Critères d'acceptation :
  - Une procédure de sauvegarde du service pilote est configurée
  - La sauvegarde peut être exécutée automatiquement
  - Une sauvegarde est effectivement produite
  - Son emplacement et sa méthode de conservation sont documentés
  - Le résultat d'une exécution peut être vérifié

#### PB-08 - Tester la restauration

- User Story : En tant que prestataire, je veux restaurer une sauvegarde et vérifier le fonctionnement du service afin de démontrer que les données peuvent être récupérées
- Priorité : P0
- Release : R1
- Critères d'acceptation :
  - Une sauvegarde existante est sélectionnée
  - Une restauration est réalisée sur la maquette
  - Le service restauré démarre correctement
  - L'intégrité et l'accessibilité des données sont vérifiées
  - Les étapes, résultats et éventuelles limites du test sont documentés

### R2 – Risques et sécurité (S5–S6)

Objectif : identifier et prioriser les risques de sécurité de KerLogis afin de proposer des mesures correctives adaptées.

#### PB-09 – Réaliser l'analyse de risques EBIOS RM

- User Story : En tant que prestataire, je veux analyser les actifs, les sources de risque et les scénarios d'attaque afin d'évaluer les risques de l'infrastructure
- Priorité : P0
- Release : R2
- Critères d'acceptation :
  - Les biens essentiels et les biens supports sont identifiés
  - Les sources de risque pertinentes sont recensées
  - Les objectifs visés par les sources de risque sont étudiés
  - Les scénarios stratégiques et opérationnels sont élaborés
  - Les risques identifiés sont évalués et documentés
  - Les ateliers EBIOS RM prévus pour cette release sont réalisés

#### PB-10 - Prioriser les mesures correctives

- User Story : En tant que prestataire, je veux hiérarchiser les mesures de sécurité selon les risques, les impacts métier et les contraintes budgétaires pour proposer un plan d'action réaliste
- Priorité : P0
- Release : R2
- Critères d'acceptation :
  - Les risques nécessitant un traitement prioritaire sont identifiés
  - Des mesures correctives adaptées sont proposées
  - Les mesures sont classées selon leur importance
  - Les contraintes budgétaires et métier sont prises en compte
  - Les risques qui ne peuvent pas être traités immédiatement sont signalés

### R3 – Résilience et visibilité (S7–S8)

Objectif : compléter la maquette avec des mécanismes de supervision, de journalisation et de détection, puis démontrer leur fonctionnement.

#### PB-11 - Superviser les services et les ressources

- User Story : En tant que prestataire, je veux superviser les services et les ressources de la maquette afin de détecter les anomalies et anticiper les incidents
- Priorité : P1
- Release : R3
- Critères d'acceptation :
  - Les services et ressources retenus sont intégrés à la supervision
  - Leur état peut être consulté depuis une interface
  - Les principales métriques utiles sont visibles
  - Une anomalie simple peut être détectée lors d'un test
  - La configuration de la supervision est documentée

#### PB-12 - Recevoir des alertes

- User Story : En tant que prestataire, je veux recevoir des alertes en cas d'anomalie afin de démontrer comment un incident pourrait être détecté
- Priorité : P1
- Release : R3
- Critères d'acceptation :
  - Au moins une règle d'alerte est configurée
  - Une anomalie simulée déclenche une alerte
  - L'alerte permet d'identifier le service concerné
  - Le mode de réception de l'alerte est fonctionnel
  - Le résultat du test est documenté

#### PB-13 - Centraliser les journaux

- User Story : En tant que prestataire, je veux centraliser les journaux afin de faciliter l'analyse des événements et la compréhension des incidents
- Priorité : P1
- Release : R3
- Critères d'acceptation :
  - Les journaux d'au moins un service de la maquette sont collectés
  - Les journaux sont consultables depuis un emplacement centralisé
  - Les événements peuvent être recherchés ou filtrés
  - Un événement de test peut être retrouvé dans les journaux
  - Le fonctionnement et les limites de la centralisation sont documentés

### R4 - Automatisation, étude complémentaire et finalisation (S9–S10)

Objectif : approfondir l'automatisation, étudier les possibilités d'évolution et fournir les recommandations finales à KerLogis.

#### PB-14 - Automatiser la configuration d'un service

- User Story : En tant que prestataire, je veux automatiser la configuration d'un service afin de limiter les erreurs et de rendre le déploiement reproductible
- Priorité : P2
- Release : R4
- Critères d'acceptation :
  - La configuration d'un service est décrite sous forme de procédure automatisée
  - Cette procédure peut être exécutée sur la maquette
  - Le service obtenu fonctionne après exécution
  - Une nouvelle exécution permet de reproduire la configuration attendue
  - La procédure est documentée

#### PB-15 - Décrire l'infrastructure avec Terraform

- User Story : En tant que prestataire, je veux décrire les ressources de la maquette sous forme de code afin de faciliter leur reproduction
- Priorité : P2
- Release : R4
- Critères d'acceptation :
  - Les ressources retenues pour la démonstration sont décrites dans des fichiers Terraform
  - La configuration est versionnée
  - Le plan d'exécution Terraform peut être généré
  - Les ressources prévues correspondent à la maquette documentée
  - Les limites liées à l'environnement de démonstration sont précisées

#### PB-16 - Configurer les systèmes avec Ansible

- User Story : En tant que prestataire, je veux automatiser la configuration des systèmes afin de rendre les déploiements plus fiables
- Priorité : P2
- Release : R4
- Critères d'acceptation :
  - Un ou plusieurs playbooks Ansible sont créés pour les systèmes retenus
  - Les playbooks peuvent être exécutés sur la maquette
  - La configuration attendue est appliquée
  - Une nouvelle exécution ne provoque pas de modification inattendue
  - Les fichiers et leur utilisation sont documentés

#### PB-17 - Mettre en place une chaîne CI/CD

- User Story : En tant que prestataire, je veux automatiser et contrôler les déploiements afin de démontrer un processus de livraison contrôlé et reproductible
- Priorité : P2
- Release : R4
- Critères d'acceptation :
  - Une chaîne CI/CD est configurée pour le périmètre retenu
  - Un dépôt de code est associé à la chaîne
  - Une modification déclenche le processus prévu
  - Le résultat de l'exécution est consultable
  - Les étapes de validation et les limites de la chaîne sont documentées

#### PB-18 - Comparer les solutions cloud

- User Story : En tant que prestataire, je veux comparer les différents scénarios de migration vers AWS, Azure ou GCP afin d'éclairer les choix futurs de KerLogis
- Priorité : P2
- Release : R4
- Critères d'acceptation :
  - Les solutions AWS, Azure et GCP sont étudiées
  - Les possibilités d'hébergement des services concernés sont identifiées
  - Les avantages et les limites de chaque solution sont présentés
  - Les contraintes métier et techniques de KerLogis sont prises en compte
  - Une synthèse comparative est produite

#### PB-19 - Comparer les coûts et les contraintes

- User Story : En tant que prestataire, je veux comparer les coûts, la latence, la souveraineté et les risques des solutions envisagées pour formuler une recommandation argumentée
- Priorité : P1
- Release : R4
- Critères d'acceptation :
  - Trois scénarios budgétaires de 20 000 €, 40 000 € et 60 000 € sont étudiés
  - Les coûts estimés des solutions sont présentés
  - Les contraintes de latence et de connectivité sont prises en compte
  - Les enjeux de souveraineté et de confidentialité des données sont étudiés
  - Les principaux risques et compromis de chaque scénario sont présentés
  - Une recommandation argumentée est formulée

#### PB-20 - Réviser l'analyse des risques

- User Story : En tant que prestataire, je veux réévaluer les risques si une migration vers le cloud est envisagée afin d'identifier les nouveaux risques associés à cette migration
- Priorité : P2
- Release : R4
- Critères d'acceptation :
  - Les changements liés au scénario cloud retenu pour l'étude sont identifiés
  - Les nouveaux risques potentiels sont recensés
  - Les risques existants qui évoluent sont réévalués
  - Les conséquences sur les mesures de sécurité sont précisées
  - Les résultats sont intégrés à la documentation de l'analyse de risques

#### PB-21 - Présenter le plan de traitement des risques

- User Story : En tant que prestataire, je veux présenter les mesures correctives priorisées afin d'aider KerLogis à décider des actions à mettre en œuvre.
- Priorité : P1
- Release : R4
- Critères d'acceptation :
  - Les principaux risques identifiés sont rappelés
  - Les mesures correctives proposées sont présentées par ordre de priorité
  - Les bénéfices attendus et les contraintes de mise en œuvre sont expliqués
  - Les risques résiduels sont signalés
  - Le plan de traitement est compréhensible par le Product Owner

#### PB-22 - Présenter la comparaison des solutions

- User Story : En tant que prestataire, je veux restituer les coûts, les avantages et les contraintes des scénarios étudiés afin d'éclairer les décisions de la direction
- Priorité : P1
- Release : R4
- Critères d'acceptation :
  - Les différents scénarios étudiés sont présentés
  - Les coûts, avantages et contraintes sont comparés
  - Les compromis de chaque scénario sont explicités
  - Le scénario recommandé est identifié et justifié
  - Les éléments nécessaires à la prise de décision sont remis à KerLogis

#### PB-23 - Documenter l'architecture proposée

- User Story : En tant que prestataire, je veux fournir les schémas et la documentation technique afin que KerLogis puisse comprendre la solution et envisager sa mise en œuvre
- Priorité : P1
- Release : R4
- Critères d'acceptation :
  - Les schémas de l'architecture proposée sont disponibles
  - Les principaux composants et leurs interactions sont expliqués
  - Les choix techniques sont justifiés
  - Les prérequis et les contraintes de mise en œuvre sont documentés
  - La documentation distingue clairement l'architecture cible et les éléments effectivement réalisés dans la maquette

#### PB-24 - Présenter les limites et les évolutions possibles

- User Story : En tant que prestataire, je veux présenter les limites de la maquette, les risques résiduels et les évolutions recommandées afin de préparer les décisions futures du client
- Priorité : P1
- Release : R4
- Critères d'acceptation :
  - Les fonctionnalités effectivement démontrées sont identifiées
  - Les limites techniques et fonctionnelles de la maquette sont précisées
  - Les risques résiduels sont présentés
  - Les évolutions possibles sont classées par priorité
  - Les éléments nécessitant un projet ou un contrat distinct sont identifiés

## 4. Synthèse des releases

| Release | Période | Contenu principal | Résultat attendu |
|---|---|---|---|
| R0 - Cadrage | S1–S2 | Besoins, parties prenantes, documentation de l'existant | Demande comprise et documentée |
| R1 - Socle et MVP | S3–S4 | Architecture cible, virtualisation, service pilote, sauvegarde et restauration | Premier parcours technique démontrable |
| R2 - Risques et sécurité | S5–S6 | Analyse EBIOS RM et priorisation des mesures | Risques évalués et mesures proposées |
| R3 - Résilience et visibilité | S7–S8 | Supervision, alertes et centralisation des journaux | Détection et visibilité démontrables sur la maquette |
| R4 - Automatisation et finalisation | S9–S10 | Automatisation, étude cloud, documentation et restitution | Maquette complétée et recommandations finales |

## 5. Définition des critères d'acceptation

Une User Story est considérée comme acceptable lorsque :

- Tous ses critères d'acceptation sont vérifiés
- Le résultat attendu est démontrable ou le livrable est consultable
- La documentation nécessaire est disponible
- Les limites et les éventuelles difficultés sont signalées
- Le résultat peut être présenté au Product Owner pour validation

La validation d'une User Story ne signifie pas que les mêmes fonctionnalités sont déployées en production chez KerLogis.

## 6. Périmètre du Product Backlog

Le Product Backlog porte sur :

- L'étude de l'infrastructure existante et des besoins métier
- L'analyse et le traitement des risques
- La conception d'une architecture cible
- La réalisation et les tests d'une maquette
- La démonstration des sauvegardes, restaurations, mécanismes de supervision et d'automatisation
- La documentation et les recommandations destinées à KerLogis

Sont exclus du périmètre :

- La migration complète de l'ERP et des données de production
- La garantie de disponibilité de l'infrastructure de production
- La surveillance continue après le projet
- La gestion quotidienne des incidents et des mises à jour
- Le maintien en condition opérationnelle à long terme

Toute prestation de mise en production ou de maintenance nécessiterait un périmètre et un contrat distincts.
