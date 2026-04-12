# Lab 05 : Monitoring - 45min

## Single node with KRAFT

### 🎯 Objectifs
- Configurer le monitoring Kafka
- Lire les metrics JMX
- Ajuster les paramètres de performance
- Decouvrir le monitoring sur Prometheus et GRAFANA

### 📋 Prérequis
- Docker compose fonctionne


### 🛠️ Instructions

#### 1. Clone le projet:

clone le repo si c'est pas encore fait:

```bash
git clone https://github.com/hisi91/KAFKA-LABS.git
```

#### 2. Démarrer le cluster Kafka

```bash
cd KAFKA-LABS/cp-all-in-one-metrics/
docker compose up -d
```

#### 3. verifier l'accès a Prometheus

Sur le navigateur, vérifier l'accès à l'adresse suivante:

```bash
http://@ip-vm:9090/
```

#### 4. verifier l'accès aux JMX EXPORTER

Sur le navigateur, vérifier l'accès à l'adresse suivante:

```bash
http://@ip-vm:7071/
```

#### 5. verifier l'accès a GRAFANA

Sur le navigateur, vérifier l'accès à l'adresse suivante:

```bash
http://@ip-vm:3000/
```
Login par défaut : admin / admin

Changer le mot de passe à "kafkalab" 


#### 6. Configurer Grafana:

Sur la page de Grafana aller sur:

Menu gauche → Connections → Data sources → Add new data source → Cherche Prometheus dans la liste et clique dessus.

Configurer l'URL:

Grafana et Prometheus sont dans le même Docker Compose, utilise le nom du service. Si tu accèdes depuis l'hôte :

```bash
http://prometheus:9090
```

Cliquer sur "Save & test"

#### 7. Import DASHBOARD:

Sur la page de Grafana aller sur:

Menu gauche → Dashboards → Nouveau → Import

Coller le contenu JSON pour le dashboard:

```bash
https://github.com/hisi91/KAFKA-LABS/blob/main/cp-all-in-one-metrics/vol/config/Confluent_Platform_8_2.json
```

### ✅ Validation
- [ ] Vérifier que les accès marchent bien
- [ ] Métriques visibles dans prometheus
- [ ] Métriques visibles dans GRAFANA
- [ ] Métriques visibles dans JMX EXPORTER

### 🔧 En cas de problème

**Vérifier les conteneurs**

```bash
docker compose ps
```

**Voir les logs**

```bash
docker compose logs broker
```

**Redémarrer**

```bash
docker-compose down -v
docker-compose up -d
```

#### 8. Arrêter le cluster

```bash
docker stop producer
docker stop consumer-1
docker stop consumer-2
docker stop consumer-3
docker-compose down -v
```
