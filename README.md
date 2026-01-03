# Impl-mentation-compl-te-du-processus-ETL-avec-SSIS
Suite à ma précédente publication où je présentais la conception et le chargement d’un Data Warehouse et d’un Datamart orientés ventes via SQL, j’ai le plaisir de partager la suite logique du projet : l’industrialisation complète du processus ETL à l’aide de SQL Server Integration Services (SSIS).
L’objectif était de reproduire et améliorer les flux de chargement existants, en se rapprochant des standards BI rencontrés en entreprise.

🔹 Orchestration ETL avec SSIS

Conception d’un package SSIS structuré autour d’un flux de contrôle clair et maîtrisé, intégrant :

la préparation et le formatage des tables de dimensions et de faits

la gestion de l’ordre de chargement selon les dépendances fonctionnelles

la création et la gestion des contraintes d’intégrité

🔹 Chargement des dimensions

Mise en œuvre de Data Flow Tasks dédiés pour chaque dimension :

Dates

Clients

Produits

Catégories et sous-catégories

Territoires

avec utilisation de Lookups, clés de substitution et respect des bonnes pratiques de modélisation dimensionnelle (Kimball).

🔹 Alimentation de la table de faits

Chargement de la table Fact_Orders en s’appuyant sur :

les clés substituts issues des dimensions

le calcul des métriques métier (quantités, montants de vente)

la garantie de la cohérence référentielle entre faits et dimensions

🔹 Qualité, maintenabilité et logique entreprise

Le passage à SSIS permet :

l’automatisation complète des flux de chargement

une meilleure lisibilité et maintenabilité du processus ETL

une séparation claire entre logique de contrôle et logique de transformation

une approche beaucoup plus proche d’un ETL industriel en environnement BI réel

🔹 Technologies & compétences mobilisées

🛠️ SQL Server Integration Services (SSIS)
🛠️ SQL Server / SSMS
🛠️ Data Warehousing & Business Intelligence
🛠️ Modélisation dimensionnelle (Kimball)
🛠️ ETL & orchestration de flux de données

🚀 Continuité du projet

Ce travail s’inscrit dans une démarche progressive :

conception du modèle décisionnel

chargement SQL

industrialisation ETL avec SSIS

👉 Prochaine étape : exploitation analytique et visualisation (reporting / BI).

📂 Le projet est documenté et disponible sur GitHub dans une logique de partage et de montée en compétences.
