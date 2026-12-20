# TP 25 : Conteneurisation des Microservices avec Docker + Découverte via Consul

> **Cours :** Architecture Microservices : Conception, Déploiement et Orchestration  
> **Auteur :** Moad Moussaoui

## Objectifs
- Conteneuriser `service-client` (`8088`), `service-voiture` (`8089`) et `gateway-service` (`8888`) avec des `Dockerfile` multi-stage.
- Orchestrer toute l'architecture avec **HashiCorp Consul** (`8500`) via `docker-compose.yml` en utilisant `SPRING_CLOUD_CONSUL_HOST=consul`.

## Lancement
```powershell
docker compose up -d --build
```
- Consul UI : `http://localhost:8500`
- Gateway : `http://localhost:8888`
