# 🔐 Architecture réseau sécurisée avec pfSense et Suricata

## 📌 Présentation du projet

Ce projet porte sur le déploiement et la configuration d'une solution de sécurité réseau basée sur le firewall open source pfSense.

L'objectif est de mettre en place une infrastructure réseau sécurisée intégrant l'authentification Active Directory et un système de détection des intrusions avec Suricata.

## 🎯 Objectifs

- Déployer et configurer un firewall pfSense.
- Mettre en place une architecture réseau WAN/LAN.
- Assurer la gestion et le contrôle du trafic réseau.
- Intégrer l'authentification Active Directory.
- Configurer Suricata pour la détection des intrusions réseau.
- Analyser les alertes de sécurité et identifier les activités suspectes.

## 🏗️ Architecture et environnement technique

| Composant | Technologie |
|---|---|
| Firewall | pfSense |
| IDS/IPS | Suricata |
| Annuaire | Active Directory |
| Serveur | Windows Server 2019 |
| Environnement de virtualisation | VMware |
| Système d'analyse | Python |

## ⚙️ Fonctionnalités mises en place

### 1. Configuration du firewall pfSense
- Configuration des interfaces WAN et LAN.
- Mise en place des règles de filtrage.
- Gestion du trafic réseau.

### 2. Intégration d'Active Directory
- Configuration de l'intégration avec l'annuaire.
- Authentification des utilisateurs du domaine.

### 3. Détection des intrusions avec Suricata
- Installation et configuration de Suricata.
- Surveillance du trafic réseau.
- Détection et génération d'alertes.
- Analyse des événements de sécurité.

### 4. Analyse des alertes
- Exploitation des journaux EVE JSON.
- Analyse des événements avec Python.
- Identification des sources et des signatures d'alertes.

## 🧰 Technologies utilisées

`pfSense` `Suricata` `Active Directory` `Windows Server 2019` `VMware` `Python` `JSON`

## 📸 Captures d'écran

Les captures d'écran et les éléments illustrant l'architecture et les configurations du projet sont disponibles dans le dossier `screenshots/`.

## 📚 Documentation

La documentation technique du projet sera organisée dans le dossier `docs/`.

## 👩‍💻 Réalisation

Projet réalisé dans le cadre de mon parcours en Réseaux, Cybersécurité et Cloud.

**Auteur :** Imane Ait Moussa

**Domaine :** Réseaux et Cybersécurité

---

⭐ Merci de visiter ce repository !
