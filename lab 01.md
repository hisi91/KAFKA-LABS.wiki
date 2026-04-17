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
   docker logs zookeeper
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
   docker logs kafka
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
   wget https://github.com/hisi91/KAFKA-LABS/tree/main/kafka-single-node-zk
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

   **Nettoyage :** `docker compose down -v`

---

### Cluster Kafka à 3 nœuds avec ZOOKEEPER

#### Utilisation de Docker Compose

0. **Installer Compose v2**
1. **Cloner le dépôt**

   ```bash
   wget https://github.com/hisi91/KAFKA-LABS/tree/main/kafka-cluster-zk
   cd KAFKA-LABS/kafka-cluster-zk
   ```
        
2. **Démarrer les services**

   ```bash
   docker compose up -d
   ```
    
   Vérifiez que l'ensemble ZK est prêt :
   ```bash
   for i in 22181 32181 42181; do
       docker run --net=host --rm confluentinc/cp-zookeeper:3.0.0 bash -c "echo stat | nc localhost $i | grep Mode"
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

   **ii. Vérifier la description du topic**
   Vous devriez voir les 3 répliques réparties sur les différents brokers (`Leader`, `Replicas`, `Isr`).

---

### Nettoyage final des conteneurs :

```bash
docker container prune 
# ou
docker system prune -a --volumes
```