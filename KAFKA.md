- Check brokers via clj [lib](https://github.com/pingles/clj-kafka)
- Check messages in broker
`./bin/kafka-run-class.sh kafka.tools.GetOffsetShell --broker-list <BROKER-URL>:9092 --topic <TOPIC_NAME> --time -1 --offsets 1 | awk -F  ":" '{sum += $3} END {print sum}'`  
- Show consumer groups `./bin/kafka-consumer-groups.sh --zookeeper <IP_ADDRESS>/kafka --list`
- Offset checker `/bin/kafka-consumer-offset-checker.sh --zookeeper 127.0.0.1:2188 --group clj-kafka.consumer`
- Alter kafka conf `/bin/kafka-topics.sh --zookeeper <IP_ADDRESS>:2181/kafka --alter --topic <TOPIC_NAME> --config retention.ms=100`
- Describe kafka conf `./bin/kafka-topics.sh --describe --zookeeper <IP_ADDRESS>:2181/kafka --topic <TOPIC_NAME>`
