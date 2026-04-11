# Lab 03 : Producer avec Docker - 45min

## Single node with KRAFT

0. Install compose v2

		wget 
		cd KAFKA-LABS/kafka-single-node-kraft

### 🎯 Objectifs
- Simuler des producteurs Kafka intégrés dans des appareils IoT
- Configurer le producteur pour publier les données des capteurs
- Configurer le batching et la compression

### 📋 Prérequis
- Java et Maven installés
- Cluster Kafka fonctionnel (Lab 02)
- Notions de programmation Java

### 🛠️ Instructions

#### 1. Cloner le projet

```bash
git clone 
```

#### 2. Aller dans le module producteur

```bash
cd labs_kafka/producer
```

#### 3. Compléter le code

Completez le code pour `ProducerConfig`, `ProducerRecord`, et `KafkaProducer`.

#### 4. Démarrer le cluster Kafka

```bash
docker-compose up -d broker control-center
```

#### 5. Construire et exécuter le producteur

Construire et exécuter le producteur selon vos préférences (IDE ou ligne de commande).

#### 6. Tester les configurations de performance

Exécutez le producteur avec différentes configurations pour `linger.ms` et `batch.size`.

#### 7. Configurer la compression

Configurez le type de compression (`snappy`, `gzip`, ou `lz4`).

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
