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

**Note**: We use [Single Message Transforms](https://www.confluent.io/blog/kafka-connect-single-message-transformation-tutorial-with-examples/) in the connect [configuration](https://github.com/JeffersonLab/epics2kafka/blob/master/examples/connect-config/distributed-alarms/ca-source.json) to convert the messages from epics2kafka into the format required by the alarm system.  The _alarmTest_ gradle task pulls in a custom transform jar.

**Note**: We need to setup a Kafka Streams service that feeds the "epics-channels" topic by filtering the "registered-alarms" topic for messages with field "producer" = "DirectCAAlarm"