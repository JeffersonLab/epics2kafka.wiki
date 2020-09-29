Extend the [Kafka Alarm System](https://github.com/JeffersonLab/kafka-alarm-system) with EPICS alarms.
1. Launch compose
```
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

**Note**: We need to setup [Single Message Transforms](https://www.confluent.io/blog/kafka-connect-single-message-transformation-tutorial-with-examples/) to convert the messages from epics2kafka into the format required by the alarm system.   It's on my TODO list...

**Note**: We need to setup a Kafka Streams service that feeds the "epics-channels" topic by filtering the "registered-alarms" topic for messages with field "producer" = "DirectCAAlarm"