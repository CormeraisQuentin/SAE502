# Exigences et contraintes — KerLogis

**Projet :** Analyse de risques, architecture cible et maquette d'infrastructure  
**Client :** KerLogis (Sites de Brest, Lorient et futur site de Rennes)  
**Prestataire :** Équipe KerSecure  
**Version :** 1.0 — Référentiel consolidé pour R0  
**Date :** 3 décembre 2026  

---

## 1. Exigences fonctionnelles

Les exigences fonctionnelles décrivent les besoins métier auxquels l'infrastructure informatique de KerLogis doit répondre. Les priorités ci-dessous sont alignées avec les retours du Product Owner (M. Menguy) et de la Direction générale (Mme Le Goff).

| Réf. | Exigence fonctionnelle | Priorité |
| :--- | :--- | :--- |
| **EF-01** | Assurer la disponibilité de l'ERP Odoo afin de maintenir la préparation et le suivi des commandes (RTO $\le$ 2h en haute saison). | Critique (P0) |
| **EF-02** | Garantir le fonctionnement des scanners et du Wi-Fi de l'entrepôt, y compris via des procédures de secours en cas de coupure Internet. | Critique (P0) |
| **EF-03** | Maintenir les échanges de fichiers informatisés avec les transporteurs et la disponibilité de l'application de tournées. | Critique (P0) |
| **EF-04** | Protéger les données critiques contre toute perte liée à une panne ou une cyberattaque via des sauvegardes automatisées et isolées (RPO $\le$ 1h Odoo / $\le$ 24h fichiers). | Critique (P0) |
| **EF-05** | Permettre la restauration rapide et vérifiée des services et des données après un incident (tests de restauration documentés). | Critique (P0) |
| **EF-06** | Assurer une supervision en temps réel des équipements et services critiques avec déclenchement d'alertes en moins de 5 minutes. | Critique (P0) |
| **EF-07** | Centraliser les journaux (logs) des systèmes critiques pour faciliter le diagnostic d'incidents et répondre aux exigences d'audit (rétention cible de 12 mois). | Haute (P1) |
| **EF-08** | Prévoir une architecture standardisée et reproductible permettant d'intégrer le futur site de Rennes (ouverture prévue sous 6 mois) sans refonte de l'existant. | Critique (P0) |
| **EF-09** | Produire les preuves techniques, l'analyse de risques et le plan d'action nécessaires pour répondre à **Mutuelle Océane Assurances** (avant le 1er mars 2027) et au questionnaire NIS2 de **Distri Ouest SA** (avant le 30 avril 2027). | Critique (P0) |
| **EF-10** | Automatiser les opérations répétitives de déploiement et de configuration pour faciliter le maintien en condition opérationnelle par un administrateur seul. | Haute (P1) |
| **EF-11** | Maintenir le portail client disponible dans la mesure du possible, tout en donnant la priorité absolue aux services de l'entrepôt. | Moyenne (P2) |

---

## 2. Exigences techniques et d'architecture

L'architecture cible et la maquette doivent répondre aux exigences techniques suivantes :

* **Virtualisation et réversibilité :** Consolider les services sur une plateforme de virtualisation ouverte et maîtrisable (**Proxmox**), permettant de tester les changements sur des clones isolés et d'effectuer un retour arrière (snapshot) en **moins de 15 minutes**.
* **Segmentation réseau et pare-feu :** Isoler les flux par zones fonctionnelles (Administration, Serveurs critiques, Scanners/Wi-Fi métier, Wi-Fi invités, Inter-sites) avec filtrage strict par pare-feu.
* **Fiabilité et chiffrement inter-sites :** Prendre en compte la fragilité de la liaison Internet de Lorient par rapport à Brest et assurer le **chiffrement** des communications inter-sites et des accès distants (exigence E3 Distri Ouest).
* **Continuité des scanners :** Éviter que le fonctionnement des préparateurs ne soit totalement bloqué en cas de coupure Internet (procédures de fonctionnement dégradé et étude du renouvellement vers des scanners avec mode hors-ligne).
* **Évolutivité :** Dimensionner l'architecture pour absorber une croissance d'activité estimée de **20 à 30 % sur deux ans** et intégrer le site de Rennes.
* **Simplicité d'exploitation :** Privilégier des solutions standards, documentées pas-à-pas et adaptées à un **administrateur système unique**.
* **Hébergement et localisation des données :** Étudier comparativement l'opportunité d'un hébergement externe / Cloud public (coûts, latence scanners, dépendance WAN, hébergement obligatoire dans l'**Union européenne** pour Distri Ouest).

---

## 3. Contraintes métier et opérationnelles

| Contrainte validée | Conséquence directe pour le projet et la maquette |
| :--- | :--- |
| **Fenêtre de maintenance stricte :** Aucune interruption en semaine ni en haute saison ; interventions autorisées uniquement le **dimanche soir entre 20h00 et 04h00** (hors haute saison). | Les procédures et pipelines d'automatisation doivent intégrer le contrôle de ce créneau horaire et limiter les opérations à moins de 8h (rollback < 15 min avant ouverture à 4h). |
| **Haute saison critique (novembre à janvier) :** Retard des camions dès la 2e heure d'arrêt ; pénalités contractuelles et perte de confiance client en cas d'interruption prolongée. | Dimensionnement du Plan de Reprise d'Activité (PRA) pour garantir un rétablissement en **2 heures maximum** sur les services critiques. |
| **Mode dégradé papier limité :** Toléré pendant **une demi-journée (4 heures) maximum** uniquement hors haute saison. | Formalisation de procédures de secours papier et de resynchronisation sans doublon au retour du réseau. |
| **Administrateur système unique :** Déjà fortement sollicité au quotidien ; pas de maintenance assurée par KerSecure après la mission. | Solutions simples, automatisées, manuel d'exploitation clair et définition d'une **matrice de responsabilités (RACI)** entre l'admin interne et le prestataire actuel. |
| **Ouverture du site de Rennes sous 6 mois :** Financement matériel du site exclu de l'enveloppe actuelle. | Conception d'un modèle réseau et serveur réplicable dès la R1 sans impacter le budget de modernisation de Brest/Lorient. |
| **Périmètre maquette vs production :** Aucun test sur données réelles ni bascule de production durant la mission. | Tous les tests de la maquette (serveur de fichiers puis Odoo) sont réalisés en environnement isolé sur **jeux de données fictifs**. |

---

## 4. Enveloppes budgétaires et modèle économique

KerLogis a fixé un cadre budgétaire de référence précis pour moderniser et sécuriser son infrastructure existante (hors temps de travail interne et hors financement du futur site de Rennes) :

* **Investissement cible (CAPEX) :** **40 000 €**
* **Fonctionnement annuel cible (OPEX) :** **8 000 € / an**

| Scénario d'étude | Enveloppe CAPEX | Objectif de l'analyse comparative |
| :--- | ---: | :--- |
| **Scénario minimal** | 20 000 € | Identifier le socle strictement indispensable pour couvrir les risques critiques immédiats et mesurer les risques résiduels. |
| **Scénario de référence (Cible)** | **40 000 €** *(+ 8 000 €/an OPEX)* | Atteindre le meilleur compromis entre continuité d'activité (RTO/RPO), conformité assureur/client et simplicité d'exploitation. |
| **Scénario renforcé** | 60 000 € | Évaluer les gains de résilience supplémentaires (ex: redondance avancée, renouvellement étendu du parc scanners). |

Chaque choix technique sera justifié par le **risque EBIOS RM couvert**, son impact sur la conformité et son coût CAPEX/OPEX.

---

## 5. Exigences de continuité d'activité (RTO / RPO)

Les objectifs de reprise et de fraîcheur des données sont désormais arrêtés avec le Product Owner :

* **Services critiques (ERP Odoo, scanners et Wi-Fi, échanges transporteurs, application de tournées) :**
  * **RTO Haute saison (novembre à janvier) :** **$\le$ 2 heures**.
  * **RTO Hors haute saison :** **$\le$ 4 heures** (aligné avec l'exigence contractuelle de **4 heures ouvrées** de Distri Ouest SA).
  * **RPO Odoo :** **$\le$ 1 heure** (perte maximale d'une heure d'activité ressaisissable).
* **Serveur de fichiers bureautiques :**
  * **RPO :** **$\le$ 24 heures** (récupération des fichiers de la veille suffisante).
  * **RTO :** **$\le$ 2 heures** en haute saison / **$\le$ 4 heures** hors haute saison.
* **Portail clients :** Service important tolérant une courte indisponibilité, traité en priorité secondaire après les outils de l'entrepôt.

---

## 6. Exigences de sécurité et de conformité externe

Le projet doit protéger les données sensibles de KerLogis (données clients, commandes Distri Ouest, géolocalisation des chauffeurs) et répondre aux deux échéances externes :

### 6.1. Exigences de l'assureur — Mutuelle Océane Assurances (Échéance : 1er mars 2027)
* **Enjeu :** Maintien du plafond de garantie à 500 000 € et de la prime à 6 800 € HT/an (évitement d'une surprime de +35 %, d'une franchise à 25 000 € et de l'exclusion de la garantie rançongiciel).
* **Mesures exigées :**
  1. Authentification multifacteur (**MFA**) sur les accès distants, la messagerie et tous les comptes d'administration *(plan d'action chiffré)*.
  2. Sauvegardes automatiques des données et systèmes critiques avec **au moins une copie isolée du réseau** (hors ligne ou immuable) *(démontré sur maquette + cible)*.
  3. **Test de restauration réalisé et documenté** au cours des 12 derniers mois *(démontré et chronométré sur maquette)*.
  4. Application des **correctifs de sécurité critiques sous 30 jours** et suppression des OS/applications exposés hors support éditeur *(plan d'action)*.
  5. Protection des postes et serveurs par un **antivirus ou EDR** *(plan d'action chiffré)*.
  6. Suppression des **comptes administrateur partagés** au profit de comptes nominatifs *(appliqué sur maquette + plan d'action)*.
* **Notification d'incident :** Déclaration à l'assureur sous **48 heures**.

### 6.2. Exigences du client grand compte — Distri Ouest SA / NIS2 (Échéance : 30 avril 2027)
* **Enjeu :** Atteindre **$\ge$ 80 % des exigences obligatoires** pour conserver le référencement fournisseur (audit sur site possible dès mai 2027 avec préavis de 15 jours).
* **Exigences complémentaires clés :**
  * Segmentation réseau (production, postes/scanners, services exposés, Wi-Fi invités) et pare-feu filtrant.
  * **Chiffrement** des liaisons inter-sites (Brest–Lorient) et des accès distants.
  * Conservation des **journaux (logs) des systèmes critiques pendant 12 mois minimum**.
  * Hébergement des données dans l'**Union européenne**, tenue d'un registre des traitements (RGPD) et désignation d'un référent sécurité / RGPD.
  * Encadrement et traçabilité des accès des prestataires externes ; révocation des comptes sous **48 heures** en cas de départ.
  * **Notification de tout incident de sécurité sous 24 heures** à Distri Ouest SA.

---

## 7. Livrables attendus en fin de mission

À l'issue du projet (R4), KerSecure livrera à KerLogis :

1. **L'analyse des risques EBIOS RM** complète et le plan de traitement des risques priorisé (incluant les risques résiduels).
2. **Le dossier d'architecture cible** (intégration de Brest, liaison chiffrée Lorient, modèle reproductible pour Rennes) et les limites de la maquette.
3. **Une maquette technique fonctionnelle** (sous Proxmox, sur données fictives) démontrant la virtualisation, la segmentation réseau/pare-feu, la sauvegarde isolée et la restauration chronométrée (serveur de fichiers puis Odoo), la supervision avec alertes (< 5 min) et l'automatisation des déploiements.
4. **Le plan d'action chiffré** respectant l'enveloppe de **40 000 € CAPEX / 8 000 € OPEX** (avec comparaison des scénarios 20k€ / 40k€ / 60k€) et la **matrice de responsabilités (RACI)** post-mission.
5. **Le manuel d'exploitation** destiné à l'administrateur unique et les fiches réflexes de continuité / réponse à incident.
6. **Les dossiers de conformité pré-remplis** : attestation et preuves pour **Mutuelle Océane Assurances** (1er mars 2027) et grille de réponse NIS2 pour **Distri Ouest SA** (30 avril 2027).

---

## 8. Informations restant à obtenir auprès de KerLogis (Suivi R0)

Les données suivantes ont été demandées au Product Owner afin de finaliser l'état des lieux de l'existant dès le démarrage de la R1 :

| Information attendue de KerLogis | Utilité pour la suite du projet | Statut |
| :--- | :--- | :--- |
| **Schéma réseau partiel existant** (Brest, Lorient, pare-feu, Wi-Fi) | Affiner l'atelier 1 d'EBIOS RM et concevoir le plan d'adressage VLAN cible. | *En attente transmission admin KerLogis* |
| **Inventaire du parc matériel et logiciel** (versions OS, serveur physique, modèles de scanners) | Identifier les systèmes hors support (exigence assureur #4 / Distri Ouest D2) et vérifier la capacité hors-ligne des scanners. | *En attente transmission admin KerLogis* |
| **Liste des prestataires ayant un accès distant** et périmètre du contrat de support actuel | Compléter le dossier assureur (§3), l'exigence H1/H2 Distri Ouest et construire la matrice RACI post-projet. | *À confirmer en R0 / R1* |
| **Précisions sur l'application de tournées et les flux EDI transporteurs** (protocoles, hébergement) | Intégrer leurs dépendances exactes dans le plan de reprise d'activité (RTO $\le$ 2h). | *À confirmer en R1* |
