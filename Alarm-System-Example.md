Extend the [Kafka Alarm System](https://github.com/JeffersonLab/kafka-alarm-system) with EPICS alarms.
1. Launch compose
```
gradlew alarmTest
docker-compose -f docker-compose.yml -f docker-compose-alarms.yml up
```
2. Monitor active-alarms
```
docker exec -it console /scripts/active-alarms/list-active.py --monitor
```
3. Trip an EPICS alarm
```
docker exec softioc caput channel1 1
```

## Message Formatting
The format of messages from _epics2kafka_ and the _kafka-alarm-system_ are very different.  To reconcile the differences Kafka provides several strategies:
   1. Connect converters - only converts between message packaging (serialization) such as AVRO, ProtocolBuffers, or JSON - does not modify fields
   1. Connect [Single Message Transforms](https://www.confluent.io/blog/kafka-connect-single-message-transformation-tutorial-with-examples/) - can modify structure: fields, headers, and metadata, but cannot split stream into multiple topics or aggregate multiple messages and are not intended for heavy processing or external API calls.
   1. Kafka [Streams](https://kafka.apache.org/documentation/streams/)
   1. Confluent ksqldb (built on Streams)
   1. Any other stream processing server (Apache confusingly has at least 8: [Flink](https://flink.apache.org/), [Spark](https://spark.apache.org/), [Storm](https://storm.apache.org/), [Flume](https://flume.apache.org/), [Heron](https://incubator.apache.org/clutch/heron.html), [Samza](http://samza.apache.org/), [Apex](https://apex.apache.org/), and [NiFi](https://nifi.apache.org/))

We use Connect converters in the [configuration](https://github.com/JeffersonLab/epics2kafka/blob/master/examples/connect-config/distributed-alarms/ca-source.json) to ensure the messages are serialized with AVRO as the kafka-alarm-system requires.  We use a custom Transform to convert epics2kafka messages into kafka-alarm-system structure (and also provide hints to the AVRO converter about the priority enum).

**Note**: The _alarmTest_ gradle task pulls in [jtransforms](https://github.com/JeffersonLab/jtransforms), a custom transform jar.

**Note**: We need to setup a Kafka Streams service that feeds the "epics-channels" topic by filtering the "registered-alarms" topic for messages with field "producer" = "DirectCAAlarm".   Confluent ksqldb might have been a good option if it supported unions, which the registered-alarms topic requires, but ksqldb [does not](https://github.com/confluentinc/ksql/issues/1910).