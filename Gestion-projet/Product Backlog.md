# Product Backlog - KerSecure / KerLogis

## 1. Objectif du Product Backlog

Le Product Backlog regroupe les besoins métier, les fonctionnalités démontrées sur la maquette et les livrables de conseil nécessaires à la sécurisation, la mise en conformité et la modernisation de l'infrastructure informatique de KerLogis.

Le projet vise à :
- Analyser et prioriser les risques de l'infrastructure existante à l'aide de la méthode EBIOS Risk Manager.
- Concevoir une architecture cible justifiée par les risques, résiliente, évolutive (intégration future de Rennes) et exploitable par un administrateur informatique seul.
- Réaliser une maquette isolée de la production (sur jeux de données fictifs) démontrant la virtualisation, la sauvegarde isolée/immuable et la restauration, la segmentation réseau et le chiffrement inter-sites, la supervision et l'automatisation.
- Fournir les dossiers de conformité et de preuves pour l'assureur (Mutuelle Océane Assurances) et le client grand compte (Distri Ouest SA), ainsi qu'un plan d'action chiffré respectant l'enveloppe budgétaire (40 000 € d'investissement / 8 000 €/an de fonctionnement) et une matrice de responsabilités post-projet.

**Hors périmètre :** La migration effective de la production, le remplacement physique du matériel/scanners, la migration complète vers le cloud public, l'implémentation technique d'un annuaire centralisé (AD) / MFA / EDR et la maintenance à long terme sont exclus de la maquette (traités sous forme d'études, de plans d'action datés et de recommandations chiffrées).

---

## 2. Règles de priorisation et engagements cibles (SLA & Conformité)

| Priorité | Signification |
| --- | --- |
| **P0 — Indispensable** | Critique pour la continuité d'activité en haute saison, la conformité réglementaire/contractuelle (Assureur / Distri Ouest) ou le socle MVP de la maquette. |
| **P1 — Important** | Apporte une forte valeur opérationnelle pour l'administrateur seul ou les préparateurs ; à réaliser prioritairement après les P0. |
| **P2 — Complémentaire** | Étude prospective ou optimisation secondaire selon la capacité restante. |

**Valeurs de référence validées avec le Product Owner et les parties prenantes :**
- **RTO Haute saison (novembre à janvier) :** <= 2 heures sur les services critiques (Odoo, scanners/Wi-Fi, échanges transporteurs, application de tournées).
- **RTO Hors haute saison :** <= 4 heures (une demi-journée maximum en mode dégradé papier ; conforme à l'engagement de reprise en 4h ouvrées exigé par Distri Ouest).
- **RPO (Perte de données maximale admissible) :** <= 1 heure pour Odoo ; <= 24 heures (fichiers de la veille) pour le serveur de fichiers bureautiques, avec copie isolée / immuable.
- **Fenêtre de maintenance autorisée :** Dimanche soir entre 20h00 et 04h00 le lundi, exclusivement hors haute saison.
- **Délais de notification d'incident :** Sous 24 heures auprès de Distri Ouest SA ; sous 48 heures auprès de Mutuelle Océane Assurances.
- **Rétention des journaux (logs) :** 12 mois minimum sur les systèmes critiques.
- **Échéances externes :** Attestation de conformité assureur avant le 1er mars 2027 (audit possible du 1er au 15 mars) ; questionnaire sécurité NIS2 Distri Ouest avant le 30 avril 2027 (objectif >= 80 % des exigences obligatoires).
- **Enveloppe budgétaire cible :** 40 000 € en CAPEX (investissement) et 8 000 €/an en OPEX (fonctionnement).

---

## 3. Tâches préparatoires de cadrage (R0 — S1–S2)

*Note méthodologique : Les activités ci-dessous constituent le travail interne d'initialisation et de compréhension réalisé en R0. Elles ne constituent pas des fonctionnalités livrées aux utilisateurs mais posent le socle indispensable avant le démarrage de la R1.*

- **CAD-01 - Recueil des parcours et contraintes métier :** Formalisation des 3 parcours utilisateurs (préparateur, administrateur incident, administrateur déploiement) et validation des objectifs de continuité (RTO/RPO, haute saison, exigences assureur et client grand compte).
- **CAD-02 - Cartographie des parties prenantes :** Identification des rôles actuels (administrateur interne unique, prestataire actuel, direction, préparateurs Brest/Lorient, référents sécurité/RGPD).
- **CAD-03 - État des lieux de l'infrastructure existante :** Collecte et analyse de l'inventaire du parc et du schéma réseau partiel fourni par KerLogis ; recensement des prestataires disposant d'un accès distant et formalisation des hypothèses techniques.

---

## 4. User Stories ordonnées par Release (R1 à R4)

### R1 - Analyse des risques (EBIOS RM) & Conception de l'architecture cible (S3–S4)

**Objectif :** Mener l'analyse de risques avant de figer l'architecture afin que chaque choix technique soit dicté par les menaces réelles, les contraintes métier et les exigences de conformité.

#### US-01 - Identifier et évaluer les scénarios de risques (EBIOS RM)
- **User Story :** En tant que responsable de KerLogis, je veux connaître les scénarios de risques majeurs pesant sur mes services critiques (Odoo, scanners, fichiers, sites) afin de prioriser les investissements de sécurité et répondre aux exigences de l'assureur et de Distri Ouest.
- **Priorité :** P0
- **Release :** R1
- **Critères d’acceptation :**
  - Les ateliers EBIOS RM (socle, sources de risques, scénarios stratégiques et opérationnels) sont documentés.
  - Les biens essentiels (préparation de commandes, données Odoo, fichiers, données clients Distri Ouest) et biens supports sont cartographiés.
  - Les scénarios critiques (rançongiciel, panne matérielle, usurpation d'identité, coupure WAN/inter-sites) sont cotés en gravité et vraisemblance.
  - La liste des risques prioritaires est validée avec le Product Owner avant la conception de l'architecture.

#### US-02 - Concevoir une architecture cible résiliente, chiffrée et évolutive (Lorient & Rennes)
- **User Story :** En tant qu’administrateur informatique, je veux disposer d’une architecture cible justifiée par l'analyse EBIOS RM afin de sécuriser l'existant, fiabiliser et chiffrer la liaison Brest–Lorient et préparer l'ouverture du site de Rennes.
- **Priorité :** P0
- **Release :** R1
- **Critères d’acceptation :**
  - Le schéma d'architecture cible (virtualisation, segmentation VLAN incluant Wi-Fi invités, pare-feu, sauvegarde isolée, tunnel chiffré inter-sites) est produit et relié aux risques EBIOS.
  - L'architecture intègre explicitement le chiffrement et la fiabilisation de la liaison Brest–Lorient (exigence E3 Distri Ouest) ainsi que le modèle d'extension pour le futur site de Rennes.
  - Les solutions retenues sont dimensionnées pour être maintenues par un administrateur seul.
  - Une première estimation budgétaire (CAPEX <= 40 000 € / OPEX <= 8 000 €/an) accompagne le dossier d'architecture.

#### US-03 - Définir les procédures de continuité en cas de coupure réseau ou Internet
- **User Story :** En tant que préparateur logistique (à Brest ou Lorient), je veux pouvoir poursuivre la préparation des commandes en cas de coupure Internet ou d'indisponibilité réseau afin d'éviter l'arrêt de l'entrepôt.
- **Priorité :** P0
- **Release :** R1
- **Critères d’acceptation :**
  - Les dépendances des scanners Wi-Fi et d'Odoo vis-à-vis de la connexion Internet et de la liaison Brest–Lorient sont identifiées.
  - Des modes dégradés opérationnels sont formalisés pour respecter le RTO <= 2h en haute saison (novembre–janvier) et <= 4h (mode papier) hors haute saison.
  - Les modalités de resynchronisation sans doublon au retour du réseau sont définies.
  - Les prérequis nécessitant un renouvellement matériel (scanners avec mode hors-ligne) sont isolés dans les recommandations chiffrées.

---

### R2 — Socle technique (MVP), Segmentation et Sauvegarde Fichiers (S5–S6)

**Objectif :** Déployer le socle de virtualisation segmenté et démontrer la sauvegarde isolée et la restauration automatisée sur le premier service pilote (serveur de fichiers).

#### US-04 - Déployer le socle de virtualisation Proxmox
- **User Story :** En tant qu’administrateur informatique, je veux disposer d’un hyperviseur Proxmox opérationnel et documenté afin d’héberger les services de KerLogis de manière isolée et administrable simplement.
- **Priorité :** P0
- **Release :** R2
- **Critères d’acceptation :**
  - L'hyperviseur Proxmox est installé, configuré avec des comptes d'administration nominatifs (suppression des comptes partagés) et accessible via une interface sécurisée.
  - L'allocation des ressources (CPU, RAM, stockage) est dimensionnée et documentée.
  - Une procédure pas-à-pas permet à l'administrateur seul de créer, démarrer et cloner une VM.

#### US-05 - Segmenter le réseau, chiffrer les flux inter-sites et filtrer les accès
- **User Story :** En tant qu’administrateur informatique, je veux isoler les flux serveurs, scanners/Wi-Fi, Wi-Fi invités, administration et inter-sites chiffrés via un pare-feu afin d'empêcher la propagation d'un rançongiciel ou d'une panne réseau.
- **Priorité :** P0
- **Release :** R2
- **Critères d’acceptation :**
  - Au moins 5 zones/VLANs distincts sont définis et isolés sur la maquette (Administration, Serveurs critiques, Scanners/Wi-Fi métier, Wi-Fi invités/exposé, Inter-sites chiffré Brest–Lorient).
  - Les règles de filtrage pare-feu appliquent le principe du moindre privilège entre ces zones.
  - Des tests de connectivité prouvent que les flux légitimes (incluant le tunnel chiffré inter-sites) passent et que les flux non autorisés (ex: Wi-Fi invités ou scanner vers administration) sont bloqués.

#### US-06 - Migrer le serveur de fichiers et valider la restauration isolée (RPO <= 24h)
- **User Story :** En tant qu’administrateur informatique, je veux automatiser la sauvegarde quotidienne du serveur de fichiers vers un stockage isolé et tester sa restauration afin de récupérer les documents bureautiques de la veille en cas d'incident ou de rançongiciel.
- **Priorité :** P0
- **Release :** R2
- **Critères d’acceptation :**
  - Un serveur de fichiers pilote contenant un jeu de données fictives est déployé sur Proxmox.
  - Une sauvegarde automatisée s'exécute avec une fréquence garantissant un RPO <= 24 heures, incluant au moins une copie isolée ou non modifiable (immuable) (exigence #2 Assureur / C2 Distri Ouest).
  - Un test de restauration complète après suppression simulée de fichiers est exécuté en moins de 2 heures (RTO <= 2h) avec vérification de l'intégrité des données et rapport documenté (exigence #3 Assureur / C3 Distri Ouest).

---

### R3 - Résilience d'Odoo, Supervision et Automatisation des déploiements (S7–S8)

**Objectif :** Sécuriser le service le plus critique (Odoo) selon les SLA haute saison, mettre en place la détection d'incidents avec rétention des journaux sur 12 mois et automatiser les tâches d'administration.

#### US-07 - Déployer Odoo (données fictives) et valider le PRA (RPO <= 1h / RTO <= 2h)
- **User Story :** En tant qu’administrateur informatique, je veux sauvegarder fréquemment la base de données et l'application Odoo vers un support isolé et pouvoir les restaurer rapidement afin de limiter la perte de données à 1 heure et l'arrêt à 2 heures en haute saison.
- **Priorité :** P0
- **Release :** R3
- **Critères d’acceptation :**
  - Une instance Odoo fonctionnelle (avec jeu de données fictives de commandes/stocks) est hébergée sur Proxmox.
  - Le mécanisme de sauvegarde/réplication garantit une perte de données maximale (RPO) de 1 heure maximum, avec copie isolée du réseau de production.
  - Lors d'un test de panne simulée, le service Odoo complet est restauré et opérationnel en moins de 2 heures (RTO <= 2h) chrono en main, avec rapport de test archivé.

#### US-08 - Superviser les services critiques, alerter en moins de 5 minutes et journaliser sur 12 mois
- **User Story :** En tant qu’administrateur informatique seul, je veux visualiser l'état de l'infrastructure, recevoir une alerte immédiate en cas de panne et conserver les journaux 12 mois afin d'intervenir rapidement et de répondre aux audits.
- **Priorité :** P0
- **Release :** R3
- **Critères d’acceptation :**
  - Un outil de supervision surveille en continu Proxmox, le serveur de fichiers, Odoo et l'état du lien chiffré Brest–Lorient.
  - Une simulation de coupure d'Odoo ou du lien réseau déclenche une notification d'alerte en moins de 5 minutes.
  - Les journaux système, pare-feu et accès critiques sont centralisés et configurés avec une politique de rétention de 12 mois minimum (exigence F2 Distri Ouest / #8 Assureur).

#### US-09 - Automatiser les déploiements et snapshots dans la fenêtre de maintenance
- **User Story :** En tant qu’administrateur informatique, je veux automatiser la configuration des serveurs et la prise de snapshots avant mise à jour afin de déployer sans erreur humaine uniquement sur le créneau autorisé (dimanche 20h–04h).
- **Priorité :** P1
- **Release :** R3
- **Critères d’acceptation :**
  - Des scripts / playbooks (Ansible / IaC) permettent de déployer ou reconfigurer un service et d'appliquer les correctifs critiques sous 30 jours de manière reproductible.
  - Un pipeline CI/CD intègre un contrôle de fenêtre horaire (simulation du créneau dimanche 20h00–04h00 hors haute saison) et déclenche un snapshot automatique avant modification.
  - Une procédure de retour arrière (rollback) permet de revenir à l'état initial en moins de 15 minutes en cas d'échec.

#### US-10 - Évaluer l'opportunité d'une migration vers le Cloud public
- **User Story :** En tant que responsable de KerLogis, je veux disposer d'une étude comparative objective sur le Cloud public afin de savoir s'il est pertinent pour tout ou partie de notre infrastructure.
- **Priorité :** P2
- **Release :** R3
- **Critères d’acceptation :**
  - Une comparaison synthétique (AWS, Azure, OVHcloud/GCP) évalue les coûts sur 3 ans, la latence pour les scanners, l'hébergement dans l'Union européenne (exigence G2 Distri Ouest) et la dépendance à Internet.
  - L'étude justifie le choix d'architecture recommandé (on-premise vs hybride) au regard des 40 000 € de CAPEX et 8 000 €/an d'OPEX.

---

### R4 - Recette globale, Conformité Assureur/Client et Plan d'action chiffré (S9–S10)

**Objectif :** Valider la maquette de bout en bout, livrer les dossiers de conformité pour Mutuelle Océane Assurances et Distri Ouest SA, et transmettre les clés d'exploitation à KerLogis.

#### US-11 - Fournir les dossiers de conformité pour l'assureur et le client grand compte
- **User Story :** En tant que responsable de KerLogis, je veux disposer de l'attestation de conformité assureur et du questionnaire de sécurité complété pour Distri Ouest afin de maintenir mes garanties cyber sans surprime et conserver mon référencement client.
- **Priorité :** P0
- **Release :** R4 *(alimentée dès R1)*
- **Critères d’acceptation :**
  - **Dossier Mutuelle Océane Assurances (échéance 1er mars 2027) :** comprend le schéma d'architecture, les preuves des mesures réalisées sur maquette (sauvegarde isolée, test de restauration daté), la liste des prestataires ayant accès à distance et le plan d'action pour les mesures hors maquette (MFA, EDR, comptes nominatifs, correctifs < 30j) permettant d'éviter la majoration de 35 % et l'exclusion rançongiciel.
  - **Questionnaire sécurité Distri Ouest SA (échéance 30 avril 2027) :** est pré-rempli avec justification/preuves pour atteindre >= 80 % des exigences obligatoires (incluant un plan d'action daté pour les points résiduels).
  - **Procédure de notification d'incident :** intègre explicitement l'alerte à Distri Ouest sous 24 heures et à Mutuelle Océane Assurances sous 48 heures.

#### US-12 - Livrer le plan d'action chiffré (40k€ / 8k€) et la gouvernance post-projet (RACI)
- **User Story :** En tant que responsable de KerLogis, je veux disposer d'un plan d'investissement priorisé et d'une répartition claire des rôles après votre départ afin de piloter la mise en œuvre sans dépasser mon budget ni perturber la haute saison.
- **Priorité :** P0
- **Release :** R4 *(préparée au fil de l'eau dès R1)*
- **Critères d’acceptation :**
  - Le budget détaillé distingue investissement (CAPEX <= 40 000 €) et fonctionnement annuel (OPEX <= 8 000 €/an), incluant le renouvellement serveur/scanners et les mesures obligatoires hors maquette (MFA sur accès distants/admin/messagerie, EDR postes/serveurs, gestion des comptes nominatifs avec suppression sous 48h, politique de correctifs sous 30 jours).
  - Une matrice RACI définit précisément qui fait quoi après l'intervention entre l'administrateur interne de KerLogis, le prestataire actuel et les référents désignés (référent sécurité A1 / référent RGPD G4).
  - Le calendrier de déploiement tient compte de l'interdiction d'intervention en haute saison (novembre–janvier) et des échéances de mars/avril 2027.

#### US-13 - Réaliser la recette globale, documenter les limites et livrer le manuel d'exploitation
- **User Story :** En tant qu’administrateur informatique seul, je veux disposer d'un manuel d'exploitation clair et connaître les limites exactes de la maquette afin de pouvoir maintenir et faire évoluer l'infrastructure en autonomie.
- **Priorité :** P1
- **Release :** R4 *(documentation continue R1–R4)*
- **Critères d’acceptation :**
  - Une campagne de tests de bout en bout valide l'enchaînement panne -> détection (< 5 min) -> restauration sur copie isolée (RTO <= 2h) -> vérification.
  - Les limites techniques de la maquette et les risques résiduels sont explicitement listés.
  - Le dossier d'architecture, la PSSI synthétique (exigence A2 Distri Ouest) et les procédures d'exploitation sont validés comme compréhensibles et reproductibles par le Product Owner.

---

## 5. Synthèse du lissage par Release

| Release | Période | Thème principal | User Stories | Livrables clés & Avancement fil de l'eau |
| :--- | :--- | :--- | :--- | :--- |
| **R0** | S1–S2 | Cadrage & Alignement | *(CAD-01 à 03)* | Story Mapping, Product Backlog chiffré, récupération schéma/inventaire et liste des prestataires. |
| **R1** | S3–S4 | Risques & Architecture | US-01, US-02, US-03 | EBIOS RM (ateliers 1–4), Architecture cible (chiffrement Lorient/Rennes), Modes dégradés + *Amorçage budget*. |
| **R2** | S5–S6 | Socle MVP & Fichiers | US-04, US-05, US-06 | Proxmox, Segmentation VLAN/Pare-feu/Tunnel chiffré, Backup isolé & Restauration Fichiers (RPO <= 24h) + *Fiches admin*. |
| **R3** | S7–S8 | Odoo, Supervision & CI/CD | US-07, US-08, US-09, US-10 | Backup isolé & Restauration Odoo (RPO <= 1h / RTO <= 2h), Alertes (< 5 min), Logs 12 mois, CI/CD (dim. 20h–04h), Étude Cloud. |
| **R4** | S9–S10 | Recette, Conformité & Budget | US-11, US-12, US-13 | Recette chronométrée, Dossier Assureur (mars 2027) & Questionnaire Distri Ouest (avril 2027, >= 80%), Budget (40k€/8k€), RACI, Limites. |
