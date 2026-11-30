# Definition of Done (DoD) — KerSecure

## 1. Objectif

La Definition of Done (DoD) définit les conditions minimales de qualité qu'un travail doit respecter avant d'être considéré comme terminé.

Elle s'applique à l'ensemble des User Stories et des tâches du projet KerSecure : cadrage, documentation, analyse des risques EBIOS RM, conception d'architecture, infrastructure, sauvegarde et restauration, supervision, automatisation et étude cloud.

La DoD est commune à l'équipe. Elle complète les critères d'acceptation propres à chaque User Story du Product Backlog, sans les remplacer.

## 2. Critères communs

Une tâche est considérée comme terminée lorsque les critères applicables suivants sont respectés :

- Le travail réalisé correspond à la demande et au périmètre défini pour la tâche
- Les critères d'acceptation de la User Story associée sont respectés
- Le résultat a été vérifié par son auteur
- Les tests ou vérifications adaptés au type de travail ont été réalisés, lorsque cela est applicable
- Les résultats des tests ou vérifications sont disponibles et documentés
- La documentation concernée a été créée ou mise à jour
- Les fichiers produits sont déposés dans le dépôt GitHub, à l'emplacement prévu
- Les informations sensibles (mots de passe, clés, jetons et autres secrets) ne sont pas exposées dans les fichiers ou dépôts
- Un autre membre de l'équipe a effectué une relecture ou une vérification adaptée au livrable
- Les hypothèses, dépendances, difficultés et limites connues sont indiquées lorsqu'elles sont pertinentes
- Les écarts par rapport au résultat attendu sont signalés et, si nécessaire, font l'objet d'une action corrective
- Le résultat peut être présenté ou transmis au Product Owner lorsque cela est nécessaire

## 3. Critères spécifiques selon le type de travail

### 3.1. Documentation, cadrage et analyse

- Le contenu est compréhensible sans explication orale de son auteur
- Les besoins, hypothèses, contraintes et sources utilisées sont identifiés lorsque cela est pertinent
- Les informations sont cohérentes avec les besoins métier et les décisions validées par le PO
- Les informations manquantes ou non confirmées sont explicitement signalées
- Le document est structuré, lisible et accessible à l'équipe
- Les conclusions et recommandations sont justifiées par les éléments disponibles

### 3.2. Analyse des risques EBIOS RM et mesures correctives

- Les éléments attendus pour l'atelier EBIOS RM concerné sont documentés
- Les actifs, sources de risque, scénarios et évaluations sont renseignés selon le périmètre de l'analyse
- Les risques sont présentés de manière compréhensible et cohérente avec les éléments étudiés
- Les mesures correctives proposées sont justifiées et priorisées en fonction des risques, des impacts métier et des contraintes du projet
- Les risques résiduels, hypothèses et limites de l'analyse sont signalés lorsqu'ils sont identifiés
- Les documents produits sont intégrés au dépôt GitHub et peuvent être consultés par l'équipe

### 3.3. Conception et infrastructure

- La configuration ou l'architecture réalisée correspond au périmètre défini.
- Les composants et leurs rôles sont identifiés.
- Les paramètres réseau, dépendances et prérequis nécessaires sont documentés.
- Le fonctionnement est vérifié dans l'environnement de test ou la maquette lorsque la tâche implique une réalisation technique.
- Les résultats des tests sont consignés.
- Les étapes nécessaires à la reproduction de la configuration sont documentées.
- Les limites de la maquette et les différences éventuelles avec une infrastructure de production sont précisées.

### 3.4. Automatisation, infrastructure as code et CI/CD

- Les fichiers de configuration et d'automatisation sont versionnés dans GitHub
- Les secrets ne sont pas intégrés en clair dans le code ou les fichiers versionnés
- L'exécution de l'automatisation est testée dans l'environnement prévu, lorsque cela est possible
- Le résultat obtenu correspond à la configuration attendue
- Les erreurs ou échecs éventuels peuvent être identifiés
- La reproductibilité du résultat est vérifiée lorsque cela est pertinent
- Les conditions d'exécution, dépendances et limites sont documentées

### 3.5. Sauvegarde et restauration

- Une sauvegarde du service pilote ou des données prévues est réalisée
- Le résultat de la sauvegarde peut être vérifié
- L'emplacement et la méthode de conservation sont documentés
- Une restauration est testée dans un environnement adapté, conformément à la User Story concernée
- Le service restauré démarre correctement lorsque cela est attendu
- L'intégrité et l'accessibilité des données restaurées sont vérifiées
- Les étapes, résultats, éventuels échecs et limites du test sont documentés

### 3.6. Supervision, alertes et journalisation

- Les services, ressources ou journaux concernés sont identifiés
- La collecte des métriques ou des journaux fonctionne dans le périmètre prévu
- Les données collectées sont consultables depuis l'interface ou l'emplacement prévu
- Une anomalie ou un événement de test peut être détecté ou retrouvé, selon la User Story
- Les alertes prévues sont testées lorsque la tâche concerne leur configuration
- Les résultats et les limites de la supervision ou de la journalisation sont documentés

### 3.7. Étude cloud et comparaison des scénarios

- Les solutions ou scénarios prévus dans la User Story sont étudiés
- Les coûts, avantages, contraintes techniques et risques sont présentés selon les critères attendus
- Les hypothèses utilisées pour les estimations sont explicitées
- Les contraintes métier de KerLogis sont prises en compte
- Les compromis et limites de chaque scénario sont identifiés
- Les recommandations sont argumentées et présentées dans un document consultable

## 4. Validation d'une User Story dans le Kanban

Le passage d'une User Story à l'état « Terminé » nécessite :

1. Le respect de ses critères d'acceptation
2. La vérification du résultat par son auteur
3. La réalisation des tests ou vérifications adaptés
4. La relecture ou la vérification par un autre membre de l'équipe
5. La mise à jour de la documentation et le dépôt des livrables dans GitHub
6. La prise en compte des défauts bloquants et la documentation des limites connues
7. La présentation au PO lorsque sa validation est nécessaire

Une User Story présentant un critère d'acceptation non respecté ou un défaut bloquant ne peut pas être considérée comme terminée.

## 5. Responsabilités

- L'auteur de la tâche vérifie son travail, réalise les contrôles nécessaires et met à jour la documentation.
- Le membre chargé de la relecture vérifie la cohérence du résultat et, lorsque cela est pertinent, son fonctionnement.
- Le coordinateur du flux veille au respect de la DoD lors du suivi du Kanban.
- Le référent technique vérifie les livrables techniques relevant de son périmètre.
- Le référent documentation contrôle la cohérence et l'accessibilité des documents.
- Le Product Owner précise les besoins, arbitre les priorités et valide les résultats lorsque cela est prévu.

## 6. Amélioration continue

La Definition of Done peut être adaptée au cours du projet, notamment lors des rétrospectives.

Toute modification doit être discutée par l'équipe, documentée dans le dépôt GitHub et communiquée aux membres concernés.

L'objectif est de conserver des critères de qualité communs, réalistes et adaptés aux livrables du projet KerSecure.
