# Lab 08 : Deployer un kafka SSL - 60min

### 🎯 Objectifs
- Déployer et configurer Kafka Connect
- Installer des connecteurs JDBC et MongoDB
- Créer un pipeline PostgreSQL → Kafka → MongoDB
- Comprendre les connecteurs Source et Sink

### 📋 Prérequis
- Docker Compose avec suffisamment de ressources
- Compréhension des concepts ETL
- Java 17 installé

### 🛠️ Instructions

#### 1. Démarrer l'environnement complet

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
```

#### 2. Installer le connecteur JDBC

```bash
cd KAFKA-LABS/kafka-cluster-ssl/secrets
./create-certs.sh
```
Ce que fait le script:

Créer une autorité de certification (CA)
Créer un certificat (utilisé par tous les brokers)
Créer un certificat pour tout les services
Créer le truststore
Génére des credentiel

```
le script génére 9 fichiers principaux:
  ├── ca.key
  ├── ca.crt
  ├── kafka.crt
  ├── kafka.csr
  ├── ca.srl
  ├── kafka_keystore_creds
  ├── kafka_truststore_creds
  ├── kafka.truststore.jks → confiance (contient la CA)
  └── kafka.keystore.jks → identité (clé + cert signé + CA)
```

```
Fichiers vraiment utiles:
  ├── ca.crt
  ├── kafka_keystore_creds
  ├── kafka_truststore_creds
  ├── kafka.truststore.jks
  └── kafka.keystore.jks
```

Le reste peut être supprimé si tu veux cleaner.


#### 3. lancer le 

```bash
docker compose up -d
```

#### 4. produire des messages via SSL

```bash
docker exec -it broker-1 kafka-console-producer   --bootstrap-server broker-1:9092,broker-2:9092,broker-3:9092  --topic test-topic   --command-config /etc/kafka/secrets/host.producer.ssl.config
```

#### 5. consummer des messages via SSL

```bash
docker exec -it broker-1 kafka-console-consumer --bootstrap-server broker-1:9092,broker-2:9092,broker-3:9092   --topic test-topic   --command-config /etc/kafka/secrets/host.consumer.ssl.config --from-beginning
```

#### 6. créer une topic:

```bash
docker exec -it broker-1 kafka-topics \
  --bootstrap-server broker-1:9092,broker-2:9092,broker-3:9092 \
  --create \
  --topic user-events \
  --partitions 3 \
  --replication-factor 3 --command-config /etc/kafka/secrets/host.producer.ssl.config
```

#### 7. produire les messages avec Schema 

```bash
cat message.json | \
docker exec -i schema-registry kafka-avro-console-producer \
  --bootstrap-server broker-1:9092,broker-2:9092,broker-3:9092 \
  --topic user-events \
  --command-config /etc/kafka/secrets/host.producer.ssl.config \
  --reader-property schema.registry.url=http://schema-registry:8081 \
  --reader-property value.schema='{
    "type":"record",
    "name":"User",
    "fields":[                      
      {"name":"id","type":"string"},
      {"name":"name","type":"string"},
      {"name":"age","type":"int"}
    ]
  }'
```
**Vérifier le schema :**

```bash
curl http://localhost:8081/subjects
```

#### 9. Consumme les messages avec Schema 

```bash
docker exec -it schema-registry kafka-avro-console-consumer \
  --bootstrap-server broker-1:9092,broker-2:9092,broker-3:9092 \
  --topic user-events \
  --command-config /etc/kafka/secrets/host.producer.ssl.config \
  --from-beginning \
  --property schema.registry.url=http://schema-registry:8081
```

### ✅ Validation
- [ ] Tous les conteneurs démarrés
- [ ] les certificats sont crées
- [ ] la production et la consummation fonctionne 
- [ ] topics/schemas visibles dans Control Center

### 🔧 En cas de problème

**Vérifier les connecteurs**

```bash
curl http://localhost:8081/subjects
```

**Voir les logs**

```bash
docker compose logs schema-registry

docker compose logs broker-1
```

#### 14. Arrêter le cluster

```bash
docker compose down -v
```
