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