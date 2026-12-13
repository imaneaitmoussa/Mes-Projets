
# 📊 Mise en place d'une solution de supervision avec Zabbix et Grafana

## 📌 1. Présentation du projet

Ce projet consiste à mettre en place une solution centralisée de supervision des systèmes et des réseaux à l'aide de **Zabbix** et **Grafana**.

Zabbix assure la collecte et la surveillance des indicateurs de performance de l'infrastructure informatique, tandis que Grafana permet de visualiser ces données à travers des tableaux de bord interactifs.

Cette solution permet de suivre l'état des ressources système, de surveiller l'activité réseau et d'identifier d'éventuels problèmes de performance.

## 🎯 2. Objectifs du projet

- Mettre en place une solution de supervision centralisée.
- Collecter les métriques système et réseau avec Zabbix.
- Intégrer Zabbix avec Grafana.
- Concevoir des tableaux de bord interactifs.
- Surveiller l'utilisation du processeur (CPU).
- Suivre la consommation de la mémoire vive (RAM).
- Surveiller l'utilisation du disque.
- Visualiser les statistiques du trafic réseau.

## 🛠️ 3. Environnement technique

| Technologies | Utilisation |
|---|---|
| Ubuntu 22.04 | Système d'exploitation |
| Zabbix 7.2 | Supervision de l'infrastructure |
| Grafana | Visualisation des données |
| MariaDB | Gestion de la base de données |
| Zabbix Agent | Collecte des métriques |
| VMware | Virtualisation |
| Terminal Linux | Administration système |

## 🏗️ 4. Architecture de la solution

La solution repose sur le fonctionnement suivant :

1. Zabbix Agent collecte les métriques de la machine supervisée.
2. Zabbix Server traite les informations collectées.
3. MariaDB assure le stockage des données de configuration et de supervision.
4. Grafana se connecte à Zabbix à travers son plugin dédié.
5. Les données sont affichées sous forme de graphiques et de tableaux de bord.

## ⚙️ 5. Étapes de réalisation

### Étape 1 : Préparation de l'environnement
- Installation d'Ubuntu 22.04.
- Configuration de la machine virtuelle.
- Préparation de l'environnement de travail.

### Étape 2 : Installation et configuration de MariaDB
- Installation du serveur MariaDB.
- Création de la base de données Zabbix.
- Création de l'utilisateur dédié.

### Étape 3 : Installation de Zabbix Server
- Installation de Zabbix Server.
- Installation de l'interface Web.
- Configuration de la connexion à la base de données.
- Vérification de l'accès à l'interface Web.

### Étape 4 : Configuration de Zabbix Agent
- Installation de Zabbix Agent.
- Configuration de l'agent.
- Ajout de l'hôte à superviser.
- Vérification de la disponibilité de l'agent.

### Étape 5 : Installation de Grafana
- Installation du serveur Grafana.
- Démarrage et activation du service.
- Accès à l'interface Web.

### Étape 6 : Intégration de Zabbix dans Grafana
- Installation du plugin Zabbix.
- Configuration de Zabbix comme source de données.
- Vérification de la connexion entre les deux plateformes.

### Étape 7 : Création du tableau de bord
Création de plusieurs panneaux de supervision :

- Surveillance du trafic réseau.
- Utilisation du processeur (CPU).
- Consommation de la mémoire vive (RAM).
- Utilisation de l'espace disque.

## 📸 6. Captures d'écran du projet

### 6.1 Interface de supervision Zabbix

![Interface Zabbix](captures/interface-zabbix.png)

### 6.2 Tableau de bord Grafana

![Tableau de bord Grafana](captures/tableau-de-bord-grafana.png)

### 6.3 Supervision du trafic réseau

![Supervision réseau](captures/supervision-reseau.png)

### 6.4 Utilisation du processeur (CPU)

![Utilisation CPU](captures/utilisation-cpu.png)

### 6.5 Consommation de la mémoire (RAM)

![Utilisation mémoire](captures/utilisation-memoire.png)

### 6.6 Utilisation du disque

![Utilisation disque](captures/utilisation-disque.png)

## 📚 7. Compétences acquises

- Administration des systèmes Linux.
- Installation et configuration de serveurs.
- Supervision des systèmes et des réseaux.
- Gestion des bases de données.
- Intégration d'outils de supervision.
- Visualisation et analyse des performances.
- Diagnostic et résolution des problèmes techniques.

---

⭐ Ce projet m'a permis de renforcer mes compétences pratiques en administration Linux, supervision des infrastructures et gestion des réseaux informatiques.
