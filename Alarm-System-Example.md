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
   1. Connect converters (only converts between message packaging such as AVRO, ProtocolBuffers, or JSON - does not modify fields)
   1. Connect [Single Message Transforms](https://www.confluent.io/blog/kafka-connect-single-message-transformation-tutorial-with-examples/)
   1. Kafka [Streams](https://kafka.apache.org/documentation/streams/)
   1. Confluent ksqldb (built on Streams)
   1. Any other stream processing server (Apache confusingly has at least 8: [Flink](https://flink.apache.org/), [Spark](https://spark.apache.org/), [Storm](https://storm.apache.org/), [Flume](https://flume.apache.org/), [Heron](https://incubator.apache.org/clutch/heron.html), [Samza](http://samza.apache.org/), [Apex](https://apex.apache.org/), and [NiFi](https://nifi.apache.org/))

We use Connect converters in the [configuration](https://github.com/JeffersonLab/epics2kafka/blob/master/examples/connect-config/distributed-alarms/ca-source.json) to ensure the messages are in AVRO format as the kafka-alarm-system requires.  An initial attempt using Transforms was made to drop unnecessary fields, and replace others.  However, it turns out Transforms aren't flexible enough as they can't handle AVRO unions or enums, which the _kafka-alarm-system_ schema includes.

**Note**: The _alarmTest_ gradle task pulls in a custom transform jar.  TODO: remove; add Streams container instead.

**Note**: We need to setup a Kafka Streams service that feeds the "epics-channels" topic by filtering the "registered-alarms" topic for messages with field "producer" = "DirectCAAlarm"