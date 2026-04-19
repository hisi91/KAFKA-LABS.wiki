# Lab 04 : Consumer avec Docker - 45min

## Single node with KRAFT

### 🎯 Objectifs
- Configurer le consommateur Kafka
- Traiter les données entrantes
- Ajuster les paramètres de performance
- lancer un groupe de consommation
- Implémenter le commit manuel

### 📋 Prérequis
- Producer du Lab 03 fonctionnel
- docker compose fonctionne
- Compréhension des consumer groups


### 🛠️ Instructions

#### 1. Clone le projet:

clone le repo si c'est pas encore fait:

```bash
git clone https://github.com/hisi91/KAFKA-LABS.git
```

#### 2. Démarrer le cluster Kafka

```bash
cd KAFKA-LABS/kafka-cluster-all-in-one
docker compose up -d broker control-center
```

#### 3. Aller dans le module producteur

```bash
cd ../consumer
```

#### 4. Vérifier le code

Vérifier le code pour `ConsumerConfig` et `KafkaConsumer`.

#### 5. Construire et exécuter le consommateur

Construire et exécuter le producteur selon vos préférences (IDE ou ligne de commande):

```bash
vi src/main/resources/consumer.properties

docker build -t kafka-consumer .

# -d pour le lancer en arrière plan
docker run --net=host --rm -d --name consumer-1 kafka-consumer
```

#### 6. Alimenter le topic

Relancez le producer du Lab 03.

#### 7. Tester les configurations

Testez avec `fetch.min.bytes (5000000)` et `fetch.max.wait.ms (5000)`.

```bash
vi src/main/resources/consumer.properties

docker build -t kafka-consumer .
```

#### 8. Modifier le topic :

Modifier le topic (3 partitions au lieu de 1):

```bash
docker run --net=host --rm confluentinc/cp-kafka:7.6.1 \
  kafka-topics --alter --topic vehicle-count \
  --partitions 3 \
  --bootstrap-server localhost:9092
```

#### 9. Lancer 3 consumateurs

```bash
docker run --net=host --rm -d --name consumer-2 kafka-consumer
docker run --net=host --rm -d --name consumer-3 kafka-consumer
```

### ✅ Validation
- [ ] Consumer reçoit et traite les messages
- [ ] Configurations de performance testées
- [ ] groupe de consumation implémenté
- [ ] Robustesse testée
- [ ] Métriques visibles dans Control Center

### 🔧 En cas de problème

**Vérifier les consumer groups**

```bash
docker run --net=host --rm confluentinc/cp-kafka:7.6.1 \
  kafka-consumer-groups --bootstrap-server localhost:9092 \
  --list
```

**Voir les détails du groupe**

```bash
docker run --net=host --rm confluentinc/cp-kafka:7.6.1 \
  kafka-consumer-groups --bootstrap-server localhost:9092 \
  --group [group-name] --describe
```

**Reset des offsets**

```bash
docker run --net=host --rm confluentinc/cp-kafka:7.6.1 \
  kafka-consumer-groups --bootstrap-server localhost:9092 \
  --group [group-name] --reset-offsets --to-earliest \
  --topic [topic-name] --execute
```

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
docker compose down -v
docker compose up -d broker control-center
```

#### 8. Arrêter le cluster

```bash
docker stop producer
docker stop consumer-1
docker stop consumer-2
docker stop consumer-3
docker compose down -v
```
