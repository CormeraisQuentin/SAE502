# Exigences et contraintes – KerLogis

## 1. Exigences fonctionnelles

Les exigences fonctionnelles décrivent les besoins auxquels l'infrastructure informatique de KerLogis doit répondre. Les priorités proposées ci-dessous sont établies à partir des besoins exprimés par le Product Owner et pourront être confirmées avec lui.

| Exigence | Priorité proposée |
|---|---|
| Assurer la disponibilité de l'ERP Odoo afin de limiter les interruptions d'activité. | Critique |
| Garantir le fonctionnement des scanners et du Wi-Fi de l'entrepôt, indispensables aux opérations de préparation des commandes. | Critique |
| Maintenir les échanges de fichiers avec les transporteurs. | Haute |
| Protéger les données contre les pertes liées à une panne ou à un incident. | Critique |
| Permettre la restauration des données et la reprise des services après un incident. | Critique |
| Faciliter la surveillance de l'état des équipements et des services informatiques. | Haute |
| Faciliter la détection et l'analyse des incidents informatiques et de sécurité. | Haute |
| Prévoir une infrastructure pouvant évoluer pour intégrer le futur site de Rennes, sans financer immédiatement son déploiement. | Haute |
| Disposer d'éléments permettant de répondre au questionnaire de sécurité du client grand compte. | Haute |
| Maintenir le portail client disponible dans la mesure du possible, tout en donnant la priorité aux services indispensables à l'activité de l'entrepôt. | Moyenne |

## 2. Exigences techniques et d'architecture

L'infrastructure cible devra tenir compte des besoins suivants, sans imposer à ce stade une solution technique particulière.

- **Continuité des scanners :** éviter que leur fonctionnement dépende entièrement de la connexion Internet.
- **Fiabilité du réseau :** prendre en compte la fiabilité plus limitée de la liaison Internet du site de Lorient par rapport à celle de Brest.
- **Evolutivité :** anticiper l'ouverture du site de Rennes et une croissance estimée de l'activité de 20 à 30 % sur deux ans.
- **Résilience :** limiter les risques liés à la défaillance d'un équipement, d'un service ou d'un fournisseur unique.
- **Protection des données :** protéger les données des clients et les données de géolocalisation des chauffeurs.
- **Simplicité d'exploitation :** privilégier une infrastructure adaptée aux capacités de maintenance d'une équipe disposant d'un seul administrateur système.
- **Hébergement :** étudier la possibilité d'un hébergement externe ou dans le cloud si la solution est justifiée en matière de sécurité, de maîtrise des coûts et de disponibilité.
- **Supervision et sécurité :** étudier les moyens de surveiller l'infrastructure et de faciliter l'analyse des incidents.


## 3. Contraintes métier et opérationnelles

| Contrainte | Conséquence pour le projet |
|---|---|
| Aucune interruption planifiée en semaine pendant les heures d'activité. | Prévoir les interventions sensibles de préférence la nuit ou le week-end. |
| Un seul administrateur système, qui est déjà très sollicité. | Limiter la complexité de l'infrastructure et faciliter son administration. |
| Mode dégradé sur papier toléré pendant une demi-journée au maximum. | Donner la priorité au rétablissement des services indispensables à l'activité logistique. |
| Une panne de plusieurs heures peut retarder les départs des camions à partir de la deuxième heure. | Réduire autant que possible la durée d'indisponibilité des services critiques. |
| Une interruption d'une journée peut entraîner des retards de livraison, des pénalités contractuelles et une perte de confiance du client. | Prendre en compte les conséquences financières et commerciales dans l'analyse des risques. |
| Ouverture du site de Rennes prévue dans environ six mois. | Anticiper son intégration sans inclure son financement immédiat dans le projet. |
| Croissance de l'activité estimée entre 20 et 30 % sur deux ans. | Prévoir une capacité d'évolution suffisante. |
| Budget d'investissement limité et non encore fixé définitivement. | Comparer plusieurs scénarios budgétaires avant de recommander une solution. |
| Calendrier du client grand compte susceptible d'évoluer. | Prévoir une organisation de projet suffisamment flexible. |

## 4. Enveloppes budgétaires à étudier

Le PO souhaite comparer trois scénarios d'investissement. Le montant indicatif de référence est d'environ 40 000 €, hors temps de travail du personnel interne.

| Scénario | Budget d'investissement indicatif | Objectif |
|---|---:|---|
| Minimal | 20 000 € | Traiter les risques les plus urgents et répondre aux besoins prioritaires. |
| Cible | 40 000 € | Rechercher un compromis entre continuité de service, sécurité et évolutivité. |
| Renforcé | 60 000 € | Étudier des améliorations supplémentaires de résilience et de sécurité. |

Ces montants sont des enveloppes de comparaison et non des budgets définitivement validés. Chaque scénario devra être accompagné d'une estimation des coûts, des bénéfices attendus, des risques résiduels et des limites.

## 5. Exigences de continuité d'activité

Les services ne présentent pas tous le même niveau de criticité.

- **Services prioritaires :** ERP Odoo, scanners, Wi-Fi de l'entrepôt et échanges de fichiers avec les transporteurs.
- **Service important :** portail client, dont une courte interruption reste tolérable.
- **Mode dégradé :** les opérations manuelles sur papier peuvent être utilisées temporairement, dans la limite d'une demi-journée.

La période de novembre à janvier est particulièrement critique pour l'activité. Les solutions proposées devront donc tenir compte de cette période et limiter les interruptions susceptibles de perturber les opérations logistiques.

Les objectifs précis de temps de reprise et de perte de données acceptable restent à définir avec le PO.

## 6. Protection des données et sécurité

Le projet devra tenir compte de la sensibilité des données traitées par KerLogis, notamment les données des clients et les données de géolocalisation des chauffeurs.

Les exigences identifiées sont les suivantes :

- Protéger les données contre la perte, l'accès non autorisé et les incidents informatiques.
- Étudier les conditions de sécurité applicables à un éventuel hébergement externe.
- Clarifier les exigences relatives à la localisation et à la confidentialité des données.
- Préparer des éléments concrets pour répondre au questionnaire de sécurité du client grand compte.
- Identifier les risques résiduels et les mesures de protection à mettre en œuvre.

Les mécanismes précis de sécurité et les éventuelles contraintes de localisation des données restent à confirmer. Ils ne sont donc pas imposés dans cette première version.

## 7. Livrables attendus en fin de semestre

À la fin du semestre, le projet devra fournir :

- Une analyse des risques de l'infrastructure informatique de KerLogis.
- Un plan d'action priorisé et chiffré.
- Une comparaison des scénarios d'investissement de 20 000 €, 40 000 € et 60 000 €.
- Une recommandation argumentée tenant compte des besoins métier, des contraintes et des risques.
- Une démonstration concrète des premières améliorations réalisées.
- Des éléments permettant de répondre au questionnaire de sécurité du client grand compte.

## 8. Informations restant à obtenir ou à confirmer

Les points suivants devront être précisés avec le PO ou les interlocuteurs concernés :

| Information à confirmer | Utilité pour le projet |
|---|---|
| Durée maximale d'indisponibilité acceptable pour Odoo et les scanners. | Définir les objectifs de temps de reprise (RTO). |
| Quantité maximale de données que KerLogis accepte de perdre en cas d'incident. | Définir les objectifs de perte de données (RPO). |
| Montant des pénalités contractuelles et conséquences financières d'une interruption prolongée. | Affiner l'évaluation des risques métier. |
| Contenu détaillé et échéance du questionnaire de sécurité du client. | Identifier les exigences de sécurité à démontrer. |
| Exigences précises relatives à la localisation et à l'hébergement des données. | Comparer les solutions d'hébergement possibles. |
| Date exacte d'ouverture du site de Rennes et besoins techniques associés. | Affiner les besoins d'évolution de l'infrastructure. |
| Exigences de disponibilité applicables aux échanges de fichiers avec les transporteurs. | Préciser les besoins de continuité de ce service. |

## Conclusion

Ce document constitue une première formalisation des exigences et contraintes du projet KerLogis. Il s'appuie sur les informations recueillies auprès du PO, tout en identifiant les éléments qui restent à préciser.

Il servira de base à l'analyse des risques, à la définition des priorités et à la comparaison des solutions techniques. Les choix d'architecture et les objectifs chiffrés de continuité seront affinés à mesure que les informations complémentaires seront obtenues.
