# Lab 01 : Kafka ZOOKEEPER avec Docker - 45min

## 🎯 Objectifs
- Comprendre l'architecture traditionnelle de Kafka reposant sur Apache Zookeeper.
- Déployer un broker Kafka unique et un cluster à 3 nœuds via Docker.
- Apprendre à gérer les topics et les flux de données (Producer/Consumer) en ligne de commande.
- Maîtriser l'exposition des ports et la connectivité réseau entre conteneurs.

## 📋 Prérequis
- Docker et Docker Compose installés.
- Accès à un terminal (Bash/Zsh recommandé).
- Compréhension de base des concepts de brokers et de gestionnaires de métadonnées.

## 🛠️ Instructions

### Single node avec Zookeeper

#### Utilisation du client Docker

1. **Installer Docker**

2. **Lancer Zookeeper**

   ```bash
   docker run -d \
       --net=host \
       --name=zookeeper \
       -e ZOOKEEPER_CLIENT_PORT=32181 \
       -e ZOOKEEPER_TICK_TIME=2000 \
       confluentinc/cp-zookeeper:3.0.0
   ```
            
   Vérifiez les journaux (logs) pour confirmer que le serveur a démarré avec succès :

   ```bash
   docker logs zookeeper | grep -i binding
   ```

   Vous devriez voir ceci à la fin de la sortie des logs :

   `[2016-07-24 05:15:35,453] INFO binding to port 0.0.0.0/0.0.0.0:32181 (org.apache.zookeeper.server.NIOServerCnxnFactory)`

        
3. **Lancer Kafka**

   ```bash
   docker run -d \
       --net=host \
       --name=kafka \
       -e KAFKA_ZOOKEEPER_CONNECT=localhost:32181 \
       -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:29092 \
       confluentinc/cp-kafka:3.0.0
   ```

   Vérifiez les logs pour confirmer que le broker a démarré avec succès :

   ```bash
   docker logs kafka | grep -i started
   ```

   Vous devriez voir ceci à la fin de la sortie :

   ```text
   ....
   [2016-07-15 23:31:00,295] INFO [Kafka Server 1], started (kafka.server.KafkaServer)
   ...
   [2016-07-15 23:31:00,349] INFO [Controller 1]: New broker startup callback for 1 (kafka.controller.KafkaController)
   ...
   ```
                
4. **Tester que le broker fonctionne correctement**

   **i. Créer un topic**
        
   ```bash
   docker run --net=host --rm confluentinc/cp-kafka:3.0.0 kafka-topics --create --topic foo --partitions 1 --replication-factor 1 --if-not-exists --zookeeper localhost:32181
   ```
        
   **Vous devriez voir :** `Created topic "foo".`
    
   **ii. Vérifier que le topic a été créé avec succès**
    
   ```bash
   docker run --net=host --rm confluentinc/cp-kafka:3.0.0 kafka-topics --describe --topic foo --zookeeper localhost:32181
   ```
        
   **Vous devriez voir :**
   `Topic:foo   PartitionCount:1    ReplicationFactor:1 Configs:`
   `Topic: foo  Partition: 0    Leader: 1001    Replicas: 1001  Isr: 1001`
        
   **iii. Générer des données**
    
   ```bash
   docker run --net=host --rm confluentinc/cp-kafka:3.0.0 bash -c "seq 42 | kafka-console-producer --broker-list localhost:29092 --topic foo && echo 'Produced 42 messages.'"
   ```
        
   **Vous devriez voir :** `Produced 42 messages.`
    
   **iv. Relire les messages avec le consommateur console**
    
   ```bash
   docker run --net=host --rm confluentinc/cp-kafka:3.0.0 kafka-console-consumer --bootstrap-server localhost:29092 --topic foo --new-consumer --from-beginning --max-messages 42
   ```
        
   **Vous devriez voir :**
   `1 ... 42`
   `Processed a total of 42 messages`

   **v. Nettoyage des conteneurs :**

   ```bash
   docker rm -f kafka zookeeper
   docker container prune
   ```

---

#### Utilisation de Docker Compose

0. **Installer Compose v2**
1. **Cloner le dépôt**

   ```bash
   git clone https://github.com/hisi91/KAFKA-LABS.git
   cd KAFKA-LABS/kafka-single-node-zk
   ```
        
2. **Démarrer et exécuter les services**

   ```bash
   docker compose up -d
   ```
    
   Assurez-vous que les services sont opérationnels :
    
   ```bash
   docker compose ps
   ```
        
   Vérifiez les logs de Zookeeper :
    
   ```bash
   docker compose logs zookeeper | grep -i binding
   ```
            
   Vérifiez les logs de Kafka :
    
   ```bash
   docker compose logs kafka | grep -i started
   ```
        
3. **Tester le bon fonctionnement du broker** (Mêmes étapes que précédemment, mais en utilisant le port Zookeeper par défaut `2181` et le port Kafka `9092` configurés dans le fichier compose).

   **on fait attention aux ports utilisés**

   **Nettoyage :** `docker compose down -v`

---

### Cluster Kafka à 3 nœuds avec ZOOKEEPER

#### Utilisation de Docker Compose

0. **Installer Compose v2**
1. **Cloner le dépôt**

   ```bash
   git clone https://github.com/hisi91/KAFKA-LABS.git
   cd KAFKA-LABS/kafka-cluster-zk
   ```
        
2. **Démarrer les services**

   ```bash
   docker compose up -d
   ```
    
   Vérifiez que l'ensemble ZK est prêt :
   ```bash
      for container in zookeeper-1 zookeeper-2 zookeeper-3; do
         echo -n "$container => "
         docker exec $container bash -c "curl -s http://localhost:8080/commands/srvr | python3 -c \"import sys,json; print(json.load(sys.stdin)['server_stats']['server_state'])\""
      done
   ```
   Vous devriez voir un **leader** et deux **followers**.

3. **Tester le cluster**

   **i. Créer un topic avec réplication**
   ```bash
   docker run --net=host --rm confluentinc/cp-kafka:7.6.0 \
   kafka-topics --create --topic bar \
   --partitions 3 \
   --replication-factor 3 \
   --bootstrap-server localhost:9092
   ```
        
   **Vous devriez voir :** `Created topic "bar".`
    
   **ii. Vérifier la description du topic**
   Vous devriez voir les 3 répliques réparties sur les différents brokers (`Leader`, `Replicas`, `Isr`).
    
   ```bash
   docker run --net=host --rm confluentinc/cp-kafka:7.6.0 kafka-topics --describe --topic bar --bootstrap-server localhost:9092
   ```
        
   **Vous devriez voir :**

         Topic: bar      TopicId: x_D1-cfdS7ywnEQkjboStg PartitionCount: 3       ReplicationFactor: 3    Configs: 
               Topic: bar      Partition: 0    Leader: 3       Replicas: 3,2,1 Isr: 3,2,1
               Topic: bar      Partition: 1    Leader: 1       Replicas: 1,3,2 Isr: 1,3,2
               Topic: bar      Partition: 2    Leader: 2       Replicas: 2,1,3 Isr: 2,1,3
        
   **iii. Générer des données**
    
   ```bash
   docker run --net=host --rm confluentinc/cp-kafka:7.6.0 bash -c "seq 42 | kafka-console-producer --broker-list localhost:9092 --topic bar && echo 'Produced 42 messages.'"
   ```
        
   **Vous devriez voir :** `Produced 42 messages.`
    
   **iv. Relire les messages avec le consommateur console**
    
   ```bash
   docker run --net=host --rm confluentinc/cp-kafka:7.6.0 kafka-console-consumer --bootstrap-server localhost:9092 --topic bar --from-beginning --max-messages 42
   ```
        
   **Vous devriez voir :**
   `1 ... 42`
   `Processed a total of 42 messages`

---

### Nettoyage final des conteneurs :

```bash
docker compose down -v
```