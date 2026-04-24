# Lab 08 : Deployer un kafka connect - 60min

### 🎯 Objectifs
- Déployer et configurer Kafka Connect
- Installer des connecteurs JDBC et MongoDB
- Créer un pipeline PostgreSQL → Kafka → MongoDB
- Comprendre les connecteurs Source et Sink

### 📋 Prérequis
- Docker Compose avec suffisamment de ressources
- Compréhension des concepts ETL
- Notions de PostgreSQL et MongoDB

### 🛠️ Instructions

#### 1. Démarrer l'environnement complet

```bash
cd KAFKA-LABS/kafka-cluster-all-in-one
docker compose up -d broker control-center postgres connect mongodb
```

#### 2. Installer le connecteur JDBC

```bash
docker compose exec -u root connect confluent-hub install confluentinc/kafka-connect-jdbc:10.7.6
```

**Output attendu :**
```
The component can be installed in any of the following Confluent Platform installations: 
1. / (installed rpm/deb package)
2. / (where this tool is installed)
   Choose one of these to continue the installation (1-2): 1
   Do you want to install this into /usr/share/confluent-hub-components? (yN) N

Specify installation directory: /usr/share/java/kafka

Component's license:
Confluent Community License
https://www.confluent.io/confluent-community-license
I agree to the software license agreement (yN) y

Downloading component Kafka Connect JDBC 10.7.6, provided by Confluent, Inc. from Confluent Hub and installing into /usr/share/java/kafka
Detected Worker's configs:
1. Standard: /etc/kafka/connect-distributed.properties
2. Standard: /etc/kafka/connect-standalone.properties
3. Standard: /etc/schema-registry/connect-avro-distributed.properties
4. Standard: /etc/schema-registry/connect-avro-standalone.properties
5. Used by Connect process with PID : /etc/kafka-connect/kafka-connect.properties
   Do you want to update all detected configs? (yN) y

Adding installation directory to plugin path in the following files:
/etc/kafka/connect-distributed.properties
/etc/kafka/connect-standalone.properties
/etc/schema-registry/connect-avro-distributed.properties
/etc/schema-registry/connect-avro-standalone.properties
/etc/kafka-connect/kafka-connect.properties

Completed
```

#### 3. Installer le connecteur MongoDB

```bash
docker compose exec -u root connect confluent-hub install mongodb/kafka-connect-mongodb:latest
```

**Output attendu :**
```
The component can be installed in any of the following Confluent Platform installations: 
1. / (installed rpm/deb package)
2. / (where this tool is installed)
   Choose one of these to continue the installation (1-2): 1
   Do you want to install this into /usr/share/confluent-hub-components? (yN) N

Specify installation directory: /usr/share/java/kafka

Component's license:
Confluent Community License
https://www.confluent.io/confluent-community-license
I agree to the software license agreement (yN) y

You are about to install 'kafka-connect-mongodb' from MongoDB, as published on Confluent Hub. 
Do you want to continue? (yN) y

Downloading component Kafka Connect MongoDB, provided by MongoDB, Inc. from Confluent Hub and installing into /usr/share/java/kafka
Detected Worker's configs:
1. Standard: /etc/kafka/connect-distributed.properties
2. Standard: /etc/kafka/connect-standalone.properties
3. Standard: /etc/schema-registry/connect-avro-distributed.properties
4. Standard: /etc/schema-registry/connect-avro-standalone.properties
5. Used by Connect process with PID : /etc/kafka-connect/kafka-connect.properties
   Do you want to update all detected configs? (yN) y

Adding installation directory to plugin path in the following files:
/etc/kafka/connect-distributed.properties
/etc/kafka/connect-standalone.properties
/etc/schema-registry/connect-avro-distributed.properties
/etc/schema-registry/connect-avro-standalone.properties
/etc/kafka-connect/kafka-connect.properties

Completed
```

#### 4. Redémarrer Connect

```bash
docker compose restart connect
```

#### 5. Préparer PostgreSQL

```bash
docker compose exec postgres psql -U postgres -d lab
```

**Créer la table**

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 6. Configuration JDBC Source

Créer `jdbc-source-config.json` :

```json
{
  "name":"jdbc-source-connector",
  "config":{
    "connector.class":"io.confluent.connect.jdbc.JdbcSourceConnector",
    "tasks.max":"1",
    "connection.url":"jdbc:postgresql://postgres:5432/lab",
    "connection.user":"postgres",
    "connection.password":"postgres",
    "table.whitelist":"users",
    "mode":"incrementing",
    "incrementing.column.name":"id",
    "poll.interval.ms":"10000",
    "key.converter": "org.apache.kafka.connect.json.JsonConverter",
    "value.converter": "org.apache.kafka.connect.json.JsonConverter",
    "key.converter.schemas.enable": "false",
    "value.converter.schemas.enable": "false"
  }
}
```

#### 7. Déployer JDBC Source

```bash
curl -X POST -H "Content-Type: application/json" --data @jdbc-source-config.json http://localhost:8083/connectors
```

#### 8. Vérifier JDBC Source

```bash
curl -X GET http://localhost:8083/connectors/jdbc-source-connector/status
```

#### 9. Configuration MongoDB Sink

Créer `mongo-sink-config.json` :

```json
{
  "name": "mongodb-sink-connector",
  "config": {
    "connector.class": "com.mongodb.kafka.connect.MongoSinkConnector",
    "tasks.max": "1",
    "topics": "users",
    "connection.uri": "mongodb://mongodb:mongodb@mongodb:27017",
    "database": "lab",
    "collection": "users",
    "key.converter": "org.apache.kafka.connect.json.JsonConverter",
    "key.converter.schemas.enable": "false",
    "value.converter": "org.apache.kafka.connect.json.JsonConverter",
    "value.converter.schemas.enable": "false"
  }
}
```

#### 10. Déployer MongoDB Sink

```bash
curl -X POST -H "Content-Type: application/json" --data @mongo-sink-config.json http://localhost:8083/connectors
```

#### 11. Vérifier MongoDB Sink

```bash
curl -X GET http://localhost:8083/connectors/mongodb-sink-connector/status
```

#### 12. Insérer des données de test

```bash
docker compose exec postgres psql -U postgres -d lab
```

```sql
INSERT INTO users (name, email) VALUES
('toto', 'toto@example.com'),
('titi', 'titi@example.com'),
('tata', 'tata@example.com');
```

#### 13. Vérifier dans MongoDB

```bash
docker compose exec mongodb /bin/bash
```

```bash
mongosh "mongodb://mongodb:mongodb@mongodb"
```

```javascript
use lab;
db.users.find();
```

### ✅ Validation
- [ ] Tous les conteneurs démarrés
- [ ] Connecteurs installés et configurés
- [ ] Pipeline fonctionnel
- [ ] Données synchronisées
- [ ] Connecteurs visibles dans Control Center

### 🔧 En cas de problème

**Vérifier les connecteurs**

```bash
curl http://localhost:8083/connectors
curl http://localhost:8083/connectors/jdbc-source-connector/status
curl http://localhost:8083/connectors/mongodb-sink-connector/status
```

**Voir les logs**

```bash
docker compose logs connect
```

**Redémarrer Connect**

```bash
docker compose restart connect
```

**Supprimer un connecteur**

```bash
curl -X DELETE http://localhost:8083/connectors/jdbc-source-connector
```

#### 14. Arrêter le cluster

```bash
docker compose down -v
```
