# 🚀 Migration Microservices: Eureka vers Consul

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7+-brightgreen)
![Consul](https://img.shields.io/badge/Consul-Latest-red)
![Docker](https://img.shields.io/badge/Docker-Ready-blue)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue)

## 📋 Description

Ce projet démontre la migration d'une architecture microservices utilisant **Netflix Eureka** vers **HashiCorp Consul** pour la découverte de services (Service Discovery). Cette migration offre des avantages significatifs en termes de performance, de fiabilité et de fonctionnalités avancées.

### 🎯 Objectifs du Projet

- ✅ Remplacer Eureka par Consul pour la découverte de services
- ✅ Mettre en place une architecture microservices moderne et scalable
- ✅ Conteneuriser l'ensemble des services avec Docker
- ✅ Implémenter un API Gateway pour centraliser les requêtes
- ✅ Configurer des health checks automatiques
- ✅ Utiliser une base de données MySQL pour la persistance

## 🏗️ Architecture

```
┌─────────────┐
│   Client    │
│  (Browser)  │
└──────┬──────┘
       │
       ▼
┌─────────────────┐
│   API Gateway   │  Port: 8888
│  (Spring Cloud  │
│    Gateway)     │
└────────┬────────┘
         │
         ├──────────────┬──────────────┐
         ▼              ▼              ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│   Service    │ │   Service    │ │    Consul    │
│    Client    │ │   Voiture    │ │   (Service   │
│              │ │              │ │   Discovery) │
│  Port: 8088  │ │  Port: 8082  │ │  Port: 8500  │
└──────┬───────┘ └──────┬───────┘ └──────────────┘
       │                │
       └────────┬───────┘
                ▼
         ┌─────────────┐
         │    MySQL    │
         │  Database   │
         │ Port: 3309  │
         └─────────────┘
```

## 🛠️ Technologies Utilisées

### Backend
- **Java 17** - Langage de programmation
- **Spring Boot 2.7+** - Framework principal
- **Spring Cloud Gateway** - API Gateway
- **Spring Cloud Consul** - Intégration Consul
- **Spring Data JPA** - Couche d'accès aux données
- **Hibernate** - ORM (Object-Relational Mapping)

### Infrastructure
- **HashiCorp Consul** - Service Discovery & Configuration
- **Docker & Docker Compose** - Conteneurisation
- **MySQL 8.0** - Base de données relationnelle
- **Maven** - Gestion des dépendances

## 📦 Services

### 1. Service Client (Port: 8088)
Microservice de gestion des clients avec opérations CRUD complètes.

**Fonctionnalités:**
- Création, lecture, mise à jour et suppression de clients
- Persistance dans MySQL
- Enregistrement automatique dans Consul
- Health checks configurés

### 2. Service Voiture (Port: 8082)
Microservice de gestion des véhicules.

**Fonctionnalités:**
- Gestion complète des véhicules
- Liaison avec les clients
- Base de données dédiée
- Découverte via Consul

### 3. API Gateway (Port: 8888)
Point d'entrée unique pour tous les microservices.

**Fonctionnalités:**
- Routage dynamique des requêtes
- Load balancing automatique
- Discovery via Consul
- Filtres et prédicats configurables

### 4. Consul (Port: 8500)
Service de découverte et configuration centralisée.

**Fonctionnalités:**
- Enregistrement automatique des services
- Health checking distribué
- Configuration dynamique
- Interface web de monitoring

### 5. MySQL (Port: 3309)
Base de données relationnelle pour la persistance.

**Bases de données:**
- `Micro_ClientDB` - Données des clients
- `Micro_VoitureDB` - Données des véhicules

## 🚀 Installation et Démarrage

### Prérequis

- Java 17 ou supérieur
- Maven 3.6+
- Docker et Docker Compose
- Git (optionnel)

### Option 1: Démarrage avec Docker (Recommandé)

```bash
# 1. Cloner le repository
git clone https://github.com/Mouad2027/TP-23-Migration-de-Eureka-vers-Consul.git
cd TP-23-Migration-de-Eureka-vers-Consul

# 2. Build et démarrage de tous les services
docker-compose up -d

# 3. Vérifier les logs
docker-compose logs -f

# 4. Arrêter les services
docker-compose down
```

### Option 2: Démarrage Manuel

```bash
# 1. Démarrer Consul
consul agent -dev

# 2. Démarrer MySQL (via Docker)
docker run -d \
  --name mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=Micro_ClientDB \
  -p 3309:3306 \
  mysql:8.0

# 3. Build et démarrer chaque service
cd Service-Client
mvn clean package -DskipTests
mvn spring-boot:run

# Répéter pour Gateway et Service-Voiture
```

## 🔍 Accès aux Services

| Service | URL | Description |
|---------|-----|-------------|
| **Consul UI** | http://localhost:8500 | Interface de monitoring Consul |
| **API Gateway** | http://localhost:8888 | Point d'entrée API |
| **Service Client** | http://localhost:8888/clients | API Clients via Gateway |
| **Service Voiture** | http://localhost:8888/voitures | API Voitures via Gateway |
| **Service Client Direct** | http://localhost:8088 | Accès direct au service client |
| **Service Voiture Direct** | http://localhost:8082 | Accès direct au service voiture |

## 📝 Exemples d'Utilisation

### Créer un Client

```bash
curl -X POST http://localhost:8888/clients \
  -H "Content-Type: application/json" \
  -d '{
    "nom": "Goaichi",
    "prenom": "Mouad",
    "email": "mouad@example.com"
  }'
```

### Récupérer tous les Clients

```bash
curl http://localhost:8888/clients
```

### Créer une Voiture

```bash
curl -X POST http://localhost:8888/voitures \
  -H "Content-Type: application/json" \
  -d '{
    "marque": "Toyota",
    "modele": "Corolla",
    "matricule": "ABC-123",
    "clientId": 1
  }'
```

## 📊 Monitoring et Health Checks

### Vérifier l'état des services dans Consul

1. Accéder à http://localhost:8500
2. Naviguer vers "Services"
3. Vérifier que tous les services sont "Passing" (vert)

### Endpoints Actuator

Chaque service expose des endpoints de monitoring:

```bash
# Health check du service client
curl http://localhost:8088/actuator/health

# Health check du gateway
curl http://localhost:8888/actuator/health

# Informations sur les routes du gateway
curl http://localhost:8888/actuator/gateway/routes
```

## 🔧 Configuration

### Variables d'Environnement

Les services peuvent être configurés via des variables d'environnement:

```bash
# Consul
SPRING_CLOUD_CONSUL_HOST=consul
SPRING_CLOUD_CONSUL_PORT=8500

# Database
SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/Micro_ClientDB
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=root
```

### Fichiers de Configuration

Les configurations principales se trouvent dans:
- `configs/gateway-application.yml` - Configuration du Gateway
- `configs/service-client-application.yml` - Configuration Service Client
- `docker-compose.yml` - Orchestration Docker

## 🐛 Dépannage

### Les services ne s'enregistrent pas dans Consul

**Solution:**
1. Vérifier que Consul est démarré: `docker ps | grep consul`
2. Vérifier les logs: `docker-compose logs consul`
3. Vérifier la connectivité réseau entre les conteneurs

### Health Check échoue

**Solution:**
1. Vérifier les endpoints actuator sont exposés
2. Augmenter le délai du health check
3. Consulter les logs du service: `docker-compose logs service-client`

### Erreur de connexion à la base de données

**Solution:**
1. Vérifier que MySQL est démarré: `docker ps | grep mysql`
2. Vérifier les credentials dans docker-compose.yml
3. Attendre que MySQL soit complètement initialisé

## 📚 Documentation

- [Guide de Migration Complet](MIGRATION-GUIDE.md) - Guide détaillé de la migration
- [Documentation Consul](https://www.consul.io/docs)
- [Spring Cloud Consul](https://spring.io/projects/spring-cloud-consul)
- [Spring Cloud Gateway](https://spring.io/projects/spring-cloud-gateway)

## 🎓 Avantages de Consul vs Eureka

| Caractéristique | Eureka | Consul |
|-----------------|--------|--------|
| **Performance** | Bonne | Excellente |
| **Health Checks** | HTTP uniquement | HTTP, TCP, Script, TTL |
| **Multi-Datacenter** | Non | Oui |
| **Configuration KV** | Non | Oui |
| **DNS Support** | Non | Oui |
| **Maintenance** | Netflix (limited) | HashiCorp (active) |
| **UI** | Basique | Avancée |

## 🤝 Contribution

Les contributions sont les bienvenues! N'hésitez pas à:
1. Fork le projet
2. Créer une branche pour votre fonctionnalité
3. Commiter vos changements
4. Pousser vers la branche
5. Ouvrir une Pull Request

## 👤 Auteur

**Goaichi Mouad**
- GitHub: [@Mouad2027](https://github.com/Mouad2027)
- Projet: Migration Eureka vers Consul

## 📄 Licence

Ce projet est destiné à des fins éducatives et de démonstration.

## 🌟 Remerciements

- Spring Boot Team pour l'excellent framework
- HashiCorp pour Consul
- La communauté Spring Cloud

---

⭐ Si ce projet vous a été utile, n'hésitez pas à lui donner une étoile sur GitHub!

**Made with ❤️ by [Goaichi Mouad](https://github.com/Mouad2027)**
