# Lab 06 : Schema Registry - 60min

### 🎯 Objectifs
- Comprendre la gestion des schémas
- Utiliser Apache Avro pour la sérialisation
- Transformer les producers/consumers
- Générer des classes Java depuis schémas Avro

### 📋 Prérequis
- Docker compose installé
- Producer et Consumer des labs précédents
- Connaissance de la sérialisation

### 🛠️ Instructions

#### 1. Démarrer l'environnement avec Schema Registry

```bash
cd KAFKA-LABS/kafka-cluster-all-in-one
docker compose up -d broker control-center schema-registry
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
    <version>1.11.3</version>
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
  "namespace": "org.example.avro",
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
          <version>1.11.3</version>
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

#### 5. Générer l'image Producer

```bash
docker build -t kafka-producer .

docker run --net=host --rm --name producer kafka-producer
```

#### 6. Générer l'image Consumer

```bash
docker build -t kafka-consumer .

docker run --net=host --rm --name consumer kafka-consumer
```

### ✅ Validation
- [ ] Schema Registry accessible sur le port 8081
- [ ] Schéma User enregistré
- [ ] Classes Java générées
- [ ] Producer envoie des messages Avro
- [ ] Consumer désérialise correctement

#### 7. BONUS: modifier le schema:

Modifier le fichier `producer_schema/src/main/avro/user.avsc` :

```json
{
  "type": "record",
  "name": "User",
  "namespace": "org.example",
  "fields": [
    {"name": "name", "type": "string"},
    {"name": "date", "type": ["null", "string"], "default": null},
    {"name": "age", "type": "int"}
  ]
}
```

Modifier le fichier `producer_schema/src/main/java/org/exemple/ProducerApp.java` :

```java

User user = new User("John Doe", "2026-04-13" , 30);

```

Reconstruir l'image de producer:

```bash
docker build -t kafka-producer .

docker run --net=host --rm --name producer kafka-producer
```

```bash
docker run --net=host --rm --name consumer kafka-consumer
```

### 🔧 En cas de problème

**Vérifier Schema Registry**

```bash
curl http://localhost:8081/subjects
```

**Voir les logs**

```bash
docker compose logs schema-registry
```

**Vérifier la génération**

```bash
ls -la src/main/java/com/example/avro/
```

#### 8. Arrêter le cluster

```bash
docker compose down -v
```
