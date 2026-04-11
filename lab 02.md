# Lab 02 : Kafka KRAFT avec Docker - 45min

## Single node with KRAFT

### Using docker compose

0. Install compose v2
1. Clone the repo

		wget https://github.com/hisi91/KAFKA-LABS/tree/main/kafka-single-node-kraft
		cd KAFKA-LABS/kafka-single-node-kraft
		
2. Start et run les services

		docker compose up -d
		
	Make sure the services are up and running
	
		docker compose ps
		
	You should see
	
		           Name                        Command            State   Ports
		-----------------------------------------------------------------------
		kafka                  /etc/confluent/docker/run          Up
		
	Check the kafka logs to verify that broker is healthy
	
		docker compose logs kafka | grep -i started
		
	You should see message like the following 
		
		kafka_1      | [2016-07-25 03:26:06,007] INFO [Kafka Server 1], started (kafka.server.KafkaServer)
		
3. Test that the broker is working fine

	i. Create a topic

		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 kafka-topics --create --topic foo --partitions 1 --replication-factor 1 --bootstrap-server localhost:9092 

		
	You should see 
		
		Created topic "foo".	
	
	ii. Verify that the topic is created successfully
	
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 kafka-topics --describe --topic foo --bootstrap-server localhost:9092 
		
	You should see
	
		Topic:foo	PartitionCount:1	ReplicationFactor:1	Configs:
			Topic: foo	Partition: 0	Leader: 1001	Replicas: 1001	Isr: 1001
		
	iii. Generate data
	
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 bash -c "seq 42 | kafka-console-producer --bootstrap-server localhost:9092 --topic foo --timeout 5000 && echo 'Produced 42 messages.'" 
		
	You should see 
	
		Produced 42 messages.
	
	iv. Read back the message using the Console consumer
	
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 kafka-console-consumer --bootstrap-server localhost:9092 --topic foo  --from-beginning --max-messages 42 --timeout-ms 5000
		
	You should see 
	
		1
		....
		42
		Processed a total of 42 messages

	iv. nettoyage des containers:

		docker compose down -v

## 3 nodes Kafka cluster KRAFT

### Using docker compose 

0. Install compose v2
1. Clone the repo

		wget https://github.com/hisi91/KAFKA-LABS/blob/main/kafka-cluster-kraft
		cd cp-docker-images/examples/kafka-cluster-KRAFT
		
2. Start the services

		docker compose up -d
		
	Make sure the services are up and running
	
		docker compose ps
		
	You should see
	
	           Name                       Command            State   Ports
		----------------------------------------------------------------------
		kafka-1                  /etc/confluent/docker/run   Up
		kafka-2                  /etc/confluent/docker/run   Up
		kafka-3                  /etc/confluent/docker/run   Up
			
	Check the logs to see the broker has booted up successfully

		docker compose logs kafka-1
		docker compose logs kafka-2
		docker compose logs kafka-3
	
	or:

	    for i in 1 2 3; do
		   docker compose logs kafka-$i | grep started
		done
		
	You should see start see bootup messages. For example, `docker compose logs kafka-3 | grep started` shows the following
	
		
			kafka-3  | [2026-04-11 11:46:53,502] INFO [KafkaRaftServer nodeId=3] Kafka Server started (kafka.server.KafkaRaftServer)
			kafka-3  | [2026-04-11 11:46:53,502] INFO [KafkaRaftServer nodeId=3] Kafka Server started (kafka.server.KafkaRaftServer)

	check the controller:

			docker run --net=host --rm confluentinc/cp-kafka:8.2.0 \
				kafka-metadata-quorum --bootstrap-server localhost:9092 describe --status

	
	You should see the messages like the following on the broker acting as controller.
	
		ClusterId:              MkU3OEVBNTcwNTJENDM2Qk
		LeaderId:               2
		LeaderEpoch:            1
		HighWatermark:          2038
		MaxFollowerLag:         0
		MaxFollowerLagTimeMs:   334
		CurrentVoters:          [{"id": 1, "endpoints": ["CONTROLLER://kafka-1:9093"]}, {"id": 2, "endpoints": ["CONTROLLER://kafka-2:9093"]}, {"id": 3, "endpoints": ["CONTROLLER://kafka-3:9093"]}]
		CurrentObservers:       []
		
3. Test that the broker is working fine

	i. Create a topic
		
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 \
			kafka-topics --create --topic bar \
			--partitions 3 \
			--replication-factor 3 \
			--bootstrap-server localhost:9092
		
	You should see 
		
		Created topic "bar".	
	
	ii. Verify that the topic is created successfully
	
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 \
  			kafka-topics --describe --topic bar \
		    --bootstrap-server localhost:9092

		
	You should see
	
		Topic:bar	PartitionCount:3	ReplicationFactor:3	Configs:
		Topic: bar	Partition: 0	Leader: 1003	Replicas: 1003,1002,1001	Isr: 1003,1002,1001
		Topic: bar	Partition: 1	Leader: 1001	Replicas: 1001,1003,1002	Isr: 1001,1003,1002
		Topic: bar	Partition: 2	Leader: 1002	Replicas: 1002,1001,1003	Isr: 1002,1001,1003
		
	iii. Generate data
	
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 bash -c \
			"seq 42 | kafka-console-producer --bootstrap-server localhost:9092 --topic bar \
			&& echo 'Produced 42 messages.'"
		
	You should see 
	
		Produced 42 messages.
	
	iv. Read back the message using the Console consumer
	
		docker run --net=host --rm confluentinc/cp-kafka:8.2.0 \
			kafka-console-consumer --bootstrap-server localhost:9092 \
			--topic bar \
			--from-beginning \
			--max-messages 42 \
			--timeout-ms 5000
		
	You should see 
	
		1
		4
		7
		10
		13
		16
		....
		41
		Processed a total of 42 messages
	
## nettoyage des containers:

		docker container prune 
		or
		docker system prune -a --volumes


