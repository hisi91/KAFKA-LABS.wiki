# Lab 03 : Producer avec Docker - 45min

## Single node with KRAFT

### 🎯 Objectifs
- Simuler des producteurs Kafka intégrés dans des appareils IoT
- Configurer le producteur pour publier les données des capteurs
- Configurer le batching et la compression

### 📋 Prérequis
- Docker compose installé
- Cluster Kafka fonctionnel (Lab 02)
- Notions de programmation Java

### 🛠️ Instructions

#### 1. Clone le projet:

clone le repo si c'est pas encore fait:

```bash
git clone https://github.com/hisi91/KAFKA-LABS.git
```

#### 2. Démarrer le cluster Kafka

```bash
cd KAFKA-LABS/kafk-cluster-all-in-one
docker-compose up -d broker control-center
```

#### 3. Aller dans le module producteur

```bash
cd ../producer
```

#### 4. Vérifier le code

Completez le code pour `ProducerConfig`, `ProducerRecord`, et `KafkaProducer`.


#### 5. Construire et exécuter le producteur

Construire et exécuter le producteur selon vos préférences (IDE ou ligne de commande):

```bash
vi src/main/resources/producer.properties

docker build -t kafka-producer .

docker run --net=host --rm --name producer kafka-producer
```

#### 6. Tester les configurations de performance

Exécutez le producteur avec différentes configurations pour `linger.ms` et `batch.size`.

```bash
vi src/main/resources/producer.properties

docker build -t kafka-producer .

docker run --net=host --rm --name producer kafka-producer
```


#### 7. Configurer la compression

Configurez le type de compression (`snappy`, `gzip`, ou `lz4`).

```bash
vi src/main/resources/producer.properties

docker build -t kafka-producer .

docker run --net=host --rm --name producer kafka-producer
```

### ✅ Validation
- [ ] Code compile et s'exécute sans erreur
- [ ] Messages des capteurs visibles dans Control Center
- [ ] Différences de performance observées
- [ ] Impact de la compression analysé

### 🔧 En cas de problème

**Vérifier les conteneurs**

```bash
docker-compose ps
```

**Voir les logs**

```bash
docker-compose logs broker
```

**Redémarrer**

```bash
docker-compose down -v
docker-compose up -d broker control-center
```

#### 8. Arrêter le cluster

```bash
docker-compose down -v
```
