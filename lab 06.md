# Lab 06 : Schema Registry - 60min

### 🎯 Objectifs
- Comprendre la gestion des schémas
- Utiliser Apache Avro pour la sérialisation
- Transformer les producers/consumers
- Générer des classes Java depuis schémas Avro

### 📋 Prérequis
- Java et Maven installés
- Producer et Consumer des labs précédents
- Connaissance de la sérialisation

### 🛠️ Instructions

#### 1. Démarrer l'environnement avec Schema Registry

```bash
docker-compose up -d broker control-center schema-registry
```

#### 2. Enregistrer le schéma

```bash
curl -X POST -H "Content-Type: application/vnd.schemaregistry.v1+json" \
--data '{"schema": "{\"type\":\"record\",\"name\":\"User\",\"fields\":[{\"name\":\"name\",\"type\":\"string\"},{\"name\":\"age\",\"type\":\"int\"},{\"name\":\"email\",\"type\":[\"null\",\"string\"],\"default\":null}]}"}' \
http://localhost:8081/subjects/user-value/versions
```

#### 3. Configuration Maven

**Ajouter le repository Maven**

```xml
<repositories>
  <repository>
    <id>confluent</id>
    <url>https://packages.confluent.io/maven/</url>
  </repository>
</repositories>
```

**Ajouter les dépendances**

```xml
<!-- Avro dependencies -->
<dependency>
    <groupId>org.apache.avro</groupId>
    <artifactId>avro</artifactId>
    <version>1.11.1</version>
</dependency>
<!-- Schema Registry dependencies -->
<dependency>
   <groupId>io.confluent</groupId>
   <artifactId>kafka-avro-serializer</artifactId>
   <version>7.6.0</version>
</dependency>
```

#### 4. Définir le schéma Avro

Créer le répertoire `src/main/avro` et le fichier `user.avsc` :

```json
{
  "type": "record",
  "name": "User",
  "namespace": "com.example.avro",
  "fields": [
    {"name": "name", "type": "string"},
    {"name": "age", "type": "int"}
  ]
}
```

**Ajouter le plugin Maven**

```xml
<build>
  <plugins>
      <plugin>
          <groupId>org.apache.avro</groupId>
          <artifactId>avro-maven-plugin</artifactId>
          <version>1.11.1</version>
          <executions>
              <execution>
                  <phase>generate-sources</phase>
                  <goals>
                      <goal>schema</goal>
                  </goals>
                  <configuration>
                      <sourceDirectory>${project.basedir}/src/main/avro</sourceDirectory>
                      <outputDirectory>${project.basedir}/src/main/java</outputDirectory>
                  </configuration>
              </execution>
          </executions>
      </plugin>
  </plugins>
</build>
```

#### 5. Générer les classes Java

```bash
mvn clean compile
```

#### 6. Configuration Producer avec Avro

```java
Properties props = new Properties();
props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, KafkaAvroSerializer.class.getName());
props.put("schema.registry.url", "http://localhost:8081");

KafkaProducer<String, User> producer = new KafkaProducer<>(props);

User user = new User("John Doe", 30);

ProducerRecord<String, User> record = new ProducerRecord<>("users", user.getName().toString(), user);
```

#### 7. Configuration Consumer avec Avro

```java
Properties props = new Properties();
props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
props.put(ConsumerConfig.GROUP_ID_CONFIG, "user-consumer-group");
props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, KafkaAvroDeserializer.class.getName());
props.put("schema.registry.url", "http://localhost:8081");
props.put(KafkaAvroDeserializerConfig.SPECIFIC_AVRO_READER_CONFIG, true);

KafkaConsumer<String, User> consumer = new KafkaConsumer<>(props);
```

### ✅ Validation
- [ ] Schema Registry accessible sur le port 8081
- [ ] Schéma User enregistré
- [ ] Classes Java générées
- [ ] Producer envoie des messages Avro
- [ ] Consumer désérialise correctement

### 🔧 En cas de problème

**Vérifier Schema Registry**

```bash
curl http://localhost:8081/subjects
```

**Voir les logs**

```bash
docker-compose logs schema-registry
```

**Vérifier la génération**

```bash
ls -la src/main/java/com/example/avro/
```

#### 8. Arrêter le cluster

```bash
docker-compose down -v
```
