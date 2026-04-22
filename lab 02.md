# Lab 02 : Kafka KRaft avec Docker - 45min

## 🎯 Objectifs
- Découvrir le nouveau mode de fonctionnement KRaft (Kafka Raft) qui élimine la dépendance à Zookeeper.
- Configurer un cluster Kafka moderne où les brokers gèrent eux-mêmes leur propre quorum de métadonnées.
- Comparer les performances et la simplicité de déploiement entre Zookeeper et KRaft.
- Valider la résilience du cluster via l'outil kafka-metadata-quorum.

## 📋 Prérequis
- Docker Compose v2 installé.
- Avoir terminé le Lab 01 (recommandé pour comprendre la différence).
- Utilisation de l'image Docker `confluentinc/cp-kafka:8.2.0 ` ou supérieure.

## 🛠️ Instructions

### Single node avec KRAFT

#### Utilisation de Docker Compose

0. Prérequis : Installer Docker Compose v2.

1. Cloner le dépôt :

		git clone https://github.com/hisi91/KAFKA-LABS.git
		cd KAFKA-LABS/kafka-single-node-kraft
		
2. Démarrer les services :

		docker compose up -d
		
	Vérifiez que les services sont opérationnels :
	
		docker compose ps
		
	Vous devriez voir le service kafka avec le statut Up.
	
		           Name                        Command            State   Ports
		-----------------------------------------------------------------------
		kafka                  /etc/confluent/docker/run          Up
		
	Vérifiez les logs pour confirmer que le broker est prêt :
	
		docker compose logs kafka | grep -i started
		
	Le message attendu doit indiquer :
		
		kafka_1      | [2016-07-25 03:26:06,007] INFO [Kafka Server 1], started (kafka.server.KafkaServer)
		

3. Tester le bon fonctionnement du broker :

	i. Créer un topic :

		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 kafka-topics --create --topic foo --partitions 1 --replication-factor 1 --bootstrap-server localhost:9092 
		
		Created topic "foo".	
	
	ii. Vérifier la création du topic :
	
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 kafka-topics --describe --topic foo --bootstrap-server localhost:9092 
		
	Vous devriez voir 
	
		Topic:foo	PartitionCount:1	ReplicationFactor:1	Configs:
			Topic: foo	Partition: 0	Leader: 1001	Replicas: 1001	Isr: 1001
		
	iii. Générer des données :
	
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 bash -c "seq 42 | kafka-console-producer --bootstrap-server localhost:9092 --topic foo --timeout 5000 && echo 'Produced 42 messages.'" 
		
	Vous devriez voir 
	
		Produced 42 messages.
	
	iv. Relire les messages avec le consommateur console
	
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 kafka-console-consumer --bootstrap-server localhost:9092 --topic foo  --from-beginning --max-messages 42 --timeout-ms 5000
		
	Vous devriez voir 
	
		1
		....
		42
		Processed a total of 42 messages

	iv. nettoyage des containers:

		docker compose down -v

### Cluster Kafka à 3 nœuds (KRaft)

#### Utilisation de Docker Compose

0. Installer Compose v2

1. Cloner le dépôt :

		git clone https://github.com/hisi91/KAFKA-LABS.git
		cd KAFKA-LABS/kafka-cluster-KRAFT
		
2. Demarrer les services

		docker compose up -d
		
	Vérifiez que les serveurs ont démarré :
	
		docker compose ps
		
	Vous devriez voir 
	
	           Name                       Command            State   Ports
		----------------------------------------------------------------------
		kafka-1                  /etc/confluent/docker/run   Up
		kafka-2                  /etc/confluent/docker/run   Up
		kafka-3                  /etc/confluent/docker/run   Up
			
	Vérifier les logs pour confirmer que les brokers ont démarré avec succès :

		docker compose logs kafka-1
		docker compose logs kafka-2
		docker compose logs kafka-3
	
	Ou via une boucle :

	    for i in 1 2 3; do
		   docker compose logs kafka-$i | grep started
		done
		
	Vous devriez voir apparaître les messages de démarrage. Par exemple, pour kafka-3 `docker compose logs kafka-3 | grep started`:
	
		
			kafka-3  | [2026-04-11 11:46:53,502] INFO [KafkaRaftServer nodeId=3] Kafka Server started (kafka.server.KafkaRaftServer)
			kafka-3  | [2026-04-11 11:46:53,502] INFO [KafkaRaftServer nodeId=3] Kafka Server started (kafka.server.KafkaRaftServer)

	Vérifier le contrôleur :

			docker run --net=host --rm confluentinc/cp-kafka:8.2.0 \
				kafka-metadata-quorum --bootstrap-server localhost:9092,localhost:9093,localhost:9094 describe --status

	
	Vous devriez voir des messages similaires à ceux-ci sur le broker agissant comme contrôleur :
	
		ClusterId:              MkU3OEVBNTcwNTJENDM2Qk
		LeaderId:               2
		LeaderEpoch:            1
		HighWatermark:          2038
		MaxFollowerLag:         0
		MaxFollowerLagTimeMs:   334
		CurrentVoters:          [{"id": 1, "endpoints": ["CONTROLLER://kafka-1:9093"]}, {"id": 2, "endpoints": ["CONTROLLER://kafka-2:9093"]}, {"id": 3, "endpoints": ["CONTROLLER://kafka-3:9093"]}]
		CurrentObservers:       []
		
3. Tester le bon fonctionnement du cluster :

	i. Créer un topic
		
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 \
			kafka-topics --create --topic bar \
			--partitions 3 \
			--replication-factor 3 \
			--bootstrap-server localhost:9092,localhost:9093,localhost:9094
		
	Vous devriez voir 
		
		Created topic "bar".	
	
	ii. Vérifier que le topic a été créé avec succès :
	
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 \
  			kafka-topics --describe --topic bar \
		    --bootstrap-server localhost:9092,localhost:9093,localhost:9094

		
	Vous devriez voir 
	
		Topic:bar	PartitionCount:3	ReplicationFactor:3	Configs:
		Topic: bar	Partition: 0	Leader: 1003	Replicas: 1003,1002,1001	Isr: 1003,1002,1001
		Topic: bar	Partition: 1	Leader: 1001	Replicas: 1001,1003,1002	Isr: 1001,1003,1002
		Topic: bar	Partition: 2	Leader: 1002	Replicas: 1002,1001,1003	Isr: 1002,1001,1003
		
	iii. Generer les données:
	
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 bash -c \
			"seq 42 | kafka-console-producer --bootstrap-server localhost:9092,localhost:9093,localhost:9094 --topic bar \
			&& echo 'Produced 42 messages.'"
		
	Vous devriez voir 
	
		Produced 42 messages.
	
	iv. Relire les messages avec le consommateur console :
	
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 \
			kafka-console-consumer --bootstrap-server localhost:9092,localhost:9093,localhost:9094 \
			--topic bar \
			--from-beginning \
			--max-messages 42 \
			--timeout-ms 5000
		
	Vous devriez voir 
	
		1
		4
		7
		10
		13
		16
		....
		41
		Processed a total of 42 messages
	
### nettoyage des containers:

		docker compose down -v


