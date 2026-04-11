# Getting Started with CP on Docker

- Overview
- Getting started on Mac / Linux
	- Single node
		- Manually
		- Compose
	- Bridged Network (Not supported or recommended)
- Secure cluster
- Docker on mac ?
- How to develop ?
- How to extend the images ?
- Best Practices
- Caveats

installation de docker compose v2


## Single node with Zookeeper

### Using Docker client

1. Install docker

If you have Docker Toolbox you can skip this section.  
If you have the newer Docker for Mac client you need to do the following:

```
docker-machine start default
eval $(docker-machine env default)
```

The `default` is the name of the docker machine on your host.

2. Run Zookeeper

		docker run -d \
			--net=host \
			--name=zookeeper \
			-e ZOOKEEPER_CLIENT_PORT=32181 \
			-e ZOOKEEPER_TICK_TIME=2000 \
			confluentinc/cp-zookeeper:3.0.0
			
	Check the logs to see the server has booted up successfully

		docker logs zookeeper

	You should see this at the end of the log output

		[2016-07-24 05:15:35,453] INFO binding to port 0.0.0.0/0.0.0.0:32181 (org.apache.zookeeper.server.NIOServerCnxnFactory)

		
3. Run Kafka

		docker run -d \
			--net=host \
			--name=kafka \
      		-e KAFKA_ZOOKEEPER_CONNECT=localhost:32181 \
      		-e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:29092 \
			confluentinc/cp-kafka:3.0.0

	Check the logs to see the broker has booted up successfully

		docker logs kafka

	You should see this at the end of the log output

		....
		[2016-07-15 23:31:00,295] INFO [Kafka Server 1], started (kafka.server.KafkaServer)
		[2016-07-15 23:31:00,295] INFO [Kafka Server 1], started (kafka.server.KafkaServer) 
		...
		...
		[2016-07-15 23:31:00,349] INFO [Controller 1]: New broker startup callback for 1 (kafka.controller.KafkaController)
		[2016-07-15 23:31:00,349] INFO [Controller 1]: New broker startup callback for 1 (kafka.controller.KafkaController)
		[2016-07-15 23:31:00,350] INFO [Controller-1-to-broker-1-send-thread], Starting  (kafka.controller.RequestSendThread)
		...
				
4. Test that the broker is working fine

	i. Create a topic
		
		docker run --net=host --rm confluentinc/cp-kafka:3.0.0 kafka-topics --create --topic foo --partitions 1 --replication-factor 1 --if-not-exists --zookeeper localhost:32181
		
	You should see 
		
		Created topic "foo".	
	
	ii. Verify that the topic is created successfully
	
		docker run --net=host --rm confluentinc/cp-kafka:3.0.0 kafka-topics --describe --topic foo --zookeeper localhost:32181
		
	You should see
	
		Topic:foo	PartitionCount:1	ReplicationFactor:1	Configs:
			Topic: foo	Partition: 0	Leader: 1001	Replicas: 1001	Isr: 1001
		
	iii. Generate data
	
		docker run --net=host --rm confluentinc/cp-kafka:3.0.0 bash -c "seq 42 | kafka-console-producer --broker-list localhost:29092 --topic foo && echo 'Produced 42 messages.'"
		
	You should see 
	
		Produced 42 messages.
	
	iv. Read back the message using the Console consumer
	
		docker run --net=host --rm confluentinc/cp-kafka:3.0.0 kafka-console-consumer --bootstrap-server localhost:29092 --topic foo --new-consumer --from-beginning --max-messages 42
		
	You should see 
	
		1
		....
		42
		Processed a total of 42 messages

	iv. nettoyage des container:

		docker rm -f kafka zookeeper
		docker container prune


## Using docker compose

0. Install compose
1. Clone the repo

		git clone https://github.com/hisi91/KAFKA-LABS/tree/main/kafka-single-node-zk
		cd KAFKA-LABS/kafka-single-node-zk
		
2. Start et run les services

		docker compose up -d
		
	Make sure the services are up and running
	
		docker compose ps
		
	You should see
	
		           Name                        Command            State   Ports
		-----------------------------------------------------------------------
		kafka                  /etc/confluent/docker/run          Up
		zookeeper              /etc/confluent/docker/run          Up
		
	Check the zookeeper logs to verify that Zookeeper is healthy
	
		docker compose logs zookeeper | grep -i binding
		
	You should see message like the following 
		
		zookeeper_1  | [2016-07-25 03:26:04,018] INFO binding to port 0.0.0.0/0.0.0.0:32181 (org.apache.zookeeper.server.NIOServerCnxnFactory)
		
			
	Check the kafka logs to verify that broker is healthy
	
		docker compose logs kafka | grep -i started
		
	You should see message like the following 
		
		kafka_1      | [2016-07-25 03:26:06,007] INFO [Kafka Server 1], started (kafka.server.KafkaServer)
		
3. Test that the broker is working fine

	i. Create a topic

		docker run --net=host --rm confluentinc/cp-kafka:3.0.0 kafka-topics --create --topic foo --partitions 1 --replication-factor 1 --zookeeper localhost:2181

		
	You should see 
		
		Created topic "foo".	
	
	ii. Verify that the topic is created successfully
	
		docker run --net=host --rm confluentinc/cp-kafka:3.0.0 kafka-topics --describe --topic foo --zookeeper localhost:2181 
		
	You should see
	
		Topic:foo	PartitionCount:1	ReplicationFactor:1	Configs:
			Topic: foo	Partition: 0	Leader: 1001	Replicas: 1001	Isr: 1001
		
	iii. Generate data
	
		docker run --net=host --rm confluentinc/cp-kafka:3.0.0 bash -c "seq 42 | kafka-console-producer --broker-list localhost:9092 --topic foo --timeout 5000 && echo 'Produced 42 messages.'" 
		
	You should see 
	
		Produced 42 messages.
	
	iv. Read back the message using the Console consumer
	
		docker run --net=host --rm confluentinc/cp-kafka:3.0.0 kafka-console-consumer --bootstrap-server localhost:9092 --topic foo --new-consumer --from-beginning --max-messages 42 --timeout 5000
		
	You should see 
	
		1
		....
		42
		Processed a total of 42 messages

	iv. nettoyage des containers:

		docker compose down -v

## Single node with KRAFT

## Using docker compose

0. Install compose
1. Clone the repo

		git clone https://github.com/hisi91/KAFKA-LABS/tree/main/kafka-single-node-kraft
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

## 3 node Kafka cluster

### Using docker compose ZOOKEEPER

0. Install compose
1. Clone the repo

		git clone https://github.com/hisi91/KAFKA-LABS/tree/main/kafka-single-node-kraft
		cd KAFKA-LABS/kafka-single-node-kraft
		
2. Start et run les services

		docker compose up -d
		
	Make sure the services are up and running
	
		docker compose ps

	You should see

				Name                       Command            State   Ports
		----------------------------------------------------------------------
		kafkacluster_kafka-1_1        /etc/confluent/docker/run   Up
		kafkacluster_kafka-2_1        /etc/confluent/docker/run   Up
		kafkacluster_kafka-3_1        /etc/confluent/docker/run   Up
		kafkacluster_zookeeper-1_1    /etc/confluent/docker/run   Up
		kafkacluster_zookeeper-2_1    /etc/confluent/docker/run   Up
		kafkacluster_zookeeper-3_1    /etc/confluent/docker/run   Up
	
	Check the zookeeper logs to verify that Zookeeper is healthy. For example, for service zookeeper-1

 		docker-compose log zookeeper-1

	You should see messages like the following

		zookeeper-1_1  | [2016-07-25 04:58:12,901] INFO Created server with tickTime 2000 minSessionTimeout 4000 maxSessionTimeout 40000 datadir /var/lib/zookeeper/log/version-2 snapdir /var/lib/zookeeper/data/version-2 (org.apache.zookeeper.server.ZooKeeperServer)
		zookeeper-1_1  | [2016-07-25 04:58:12,902] INFO FOLLOWING - LEADER ELECTION TOOK - 235 (org.apache.zookeeper.server.quorum.Learner)
		Verify that ZK ensemble is ready

		for i in 22181 32181 42181; do
			docker run --net=host --rm confluentinc/cp-zookeeper:3.0.0 bash -c "echo stat | nc localhost $i | grep Mode"
		done

	You should see one leader and two follower

		Mode: follower
		Mode: leader
		Mode: follower

	Check the logs to see the broker has booted up successfully

		docker-compose logs kafka-1
		docker-compose logs kafka-2
		docker-compose logs kafka-3

	You should see start see bootup messages. For example, `docker compose logs kafka-3 | grep started` shows the following
	
		
			kafka-3  | [2026-04-11 11:46:53,502] INFO [KafkaRaftServer nodeId=3] Kafka Server started (kafka.server.KafkaRaftServer)
			kafka-3  | [2026-04-11 11:46:53,502] INFO [KafkaRaftServer nodeId=3] Kafka Server started (kafka.server.KafkaRaftServer)

	You should see the messages like the following on the broker acting as controller.

3. Test that the broker is working fine

	i. Create a topic
		
		docker run --net=host --rm confluentinc/cp-kafka:7.6.0 \
		kafka-topics --create --topic bar \
		--partitions 3 \
		--replication-factor 3 \
		--bootstrap-server localhost:9092
		
	You should see 
		
		Created topic "bar".	
	
	ii. Verify that the topic is created successfully
	
		docker run --net=host --rm confluentinc/cp-kafka:7.6.0 \
		kafka-topics --describe --topic bar \
		--bootstrap-server localhost:9092

		
	You should see
	
		Topic:bar	PartitionCount:3	ReplicationFactor:3	Configs:
		Topic: bar	Partition: 0	Leader: 1003	Replicas: 1003,1002,1001	Isr: 1003,1002,1001
		Topic: bar	Partition: 1	Leader: 1001	Replicas: 1001,1003,1002	Isr: 1001,1003,1002
		Topic: bar	Partition: 2	Leader: 1002	Replicas: 1002,1001,1003	Isr: 1002,1001,1003
		
	iii. Generate data
	
		docker run --net=host --rm confluentinc/cp-kafka:7.6.0 bash -c \
		"seq 42 | kafka-console-producer --bootstrap-server localhost:9092 --topic bar \
		&& echo 'Produced 42 messages.'"
		
	You should see 
	
		Produced 42 messages.
	
	iv. Read back the message using the Console consumer
	
		docker run --net=host --rm confluentinc/cp-kafka:7.6.0 \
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

	iv. nettoyage des containers:

		docker compose down -v


### Using docker compose KRAFT

0. Install compose
1. Clone the repo

		git clone https://github.com/hisi91/KAFKA-LABS/blob/main/kafka-cluster-kraft/docker-compose.yml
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

	iv. nettoyage des containers:

		docker compose down -v

## 3 node Kafka cluster with SSL

## 3 node Kafka cluster with SASL/SSL and Kerberos

## External volumes for data for ZK and Kafka

## Using JMX

How to get some data ?

Example of JMXTrans + Influx + Grafana
	
## nettoyage des containers:

		docker container prune 
		or
		docker system prune -a --volumes


