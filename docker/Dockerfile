# Dockerfile pour le service client avec Consul
# 
# Ce Dockerfile construit une image Docker optimisée pour le déploiement
# du microservice client dans un environnement conteneurisé.
# 
# Caractéristiques:
# - Basé sur OpenJDK 17 (version slim pour réduire la taille de l'image)
# - Intégration avec Consul pour la découverte de services
# - Health check automatique pour assurer la disponibilité du service
# - Variables d'environnement configurables pour la flexibilité
#
# @author Goaichi Mouad
# @github https://github.com/Mouad2027

FROM openjdk:17-jdk-slim

LABEL maintainer="Goaichi Mouad"
LABEL description="Service Client - Consul Discovery"
LABEL version="1.0"

WORKDIR /app

# Copier le JAR
COPY target/*.jar app.jar

# Exposer le port
EXPOSE 8088

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
    CMD curl -f http://localhost:8088/actuator/health || exit 1

# Variables d'environnement par défaut
ENV SPRING_CLOUD_CONSUL_HOST=consul \
    SPRING_CLOUD_CONSUL_PORT=8500

# Démarrer l'application
ENTRYPOINT ["java", "-jar", "app.jar"]
