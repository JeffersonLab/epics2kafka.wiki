- [Schema](https://github.com/JeffersonLab/epics2kafka/wiki/Developer-Notes#schema)   
- [Timestamp](https://github.com/JeffersonLab/epics2kafka/wiki/Developer-Notes#timestamp)  
- [Tests](https://github.com/JeffersonLab/epics2kafka/wiki/Developer-Notes#tests)
- [Logging](https://github.com/JeffersonLab/epics2kafka/wiki/Developer-Notes#logging)  
- [Docker](https://github.com/JeffersonLab/epics2kafka/wiki/Developer-Notes#docker)  

## Schema
Internally the connector transforms the EPICS CA time Database Record (DBR_TIME) event data into Kafka Connect [Schema](https://kafka.apache.org/26/javadoc/org/apache/kafka/connect/data/Schema.html) structures of the form:
```
{
  "status":int8,
  "severity":int8,
  "doubleValues":float64[] optional,
  "floatValues":float32[] optional,
  "stringValues":string[] optional,
  "intValues":int32[] optional
  "shortValues":int16[] optional
  "byteValues":int8[] optional
}
```
[Source](https://github.com/JeffersonLab/epics2kafka/blob/master/src/main/java/org/jlab/kafka/connect/CASourceTask.java#L43-L54)

**Note**: Only one of the values arrays will be non-null, but union types are expressed with optional (nullable) fields in Kafka Connect Schema language.

**Note**: Channel Access supports various extended DBR types,  but DBR_TIME types are the only ones that provide a [timestamp](https://github.com/JeffersonLab/epics2kafka/wiki/Developer-Notes#timestamp), which is often useful for monitoring.  As a consequence alarm status and severity are always included as DBR_TIME types always include them.   If not needed they can be ignored, or a Kafka Connect Transform can be used to drop the fields.   Other extended types such as DBR_CTRL and DBR_GR are not supported by this Connector, as it rarely makes sense for these complex structures to be monitored as a whole.  However, individual fields can be explicitly monitored by overriding the default field of .VAL.  For example the fields for precision, units, or limits can be monitored individually using pv suffixes such as .PREC, .UNITS, .HOPR, .LOPR.

## Timestamp
The timestamp provided by the Channel Access DBR_TIME record is inserted into the Kafka record [metadata](https://kafka.apache.org/26/javadoc/org/apache/kafka/clients/producer/RecordMetadata.html#timestamp--), and therefore it is unnecessary to include the timestamp as part of the record value.   The Kafka configuration options [message.timestamp.type](https://kafka.apache.org/documentation/#message.timestamp.type) defaults to CreateTime, which preserves the timestamp as provided by CA.   The option [message.difference.max.ms](https://kafka.apache.org/documentation/#message.timestamp.difference.max.ms) defaults to 9223372036854775807 (max long), which effectively disables difference checking, but if a smaller value is provided and an EPICS CA IOC provides a timestamp greater than the difference between the broker's LogAppendTime the message will be dropped.   Use message.timestamp.type LogAppendTime to ignore the CA timestamp, which may be unreliable, and instead use the broker time (better order guarentees).   If both timestamps are desired a connect transform could be used to copy the timestamp metadata into a field in the message value and the message could then be routed to a new topic with LogAppendTime type - the options are per topic (with broker defaults).

## Tests
### Unit Tests
Uses JUnit and are performed by the Gradle build unless the "-x test" argument is used.  The tests use an Embedded EPICS CA IOC (Java).   An HTML test report is generated at the path:
```
build/reports/tests/test/index.html
```
### Integration Tests
Uses Docker containers and are separate from unit tests.  Can be run with:
```
gradlew integrationTest
```
An HTML test report is generated at the path:
```
build/reports/tests/integrationTest/index.html
```
## Logging
Kafka uses the [SLF4J](http://www.slf4j.org/) logger with [Log4J](https://logging.apache.org/log4j/2.x/), and therefore epics2kafka uses them as well.  Log levels can be controlled by including a _log4j.properties_ file on the classpath.  The epics2kafka logger root begins with _org.jlab.kafka.connect_.   The unit tests have a separate configuration file in the _test/resources_ directory and the epics2kafka logger is set to TRACE.  The integration tests have minimal formatting configured at _integration/resources/log4j.properties_ since container messages are streamed to standard out and already include multiple columns such as timestamp, level, and class.  The Dockerfile includes both a _logging.properties_ and _log4j.properties_ from _examples/logging_ to help quiet noisy messages from various dependencies.

## Docker
```
docker pull slominskir/epics2kafka
docker image tag slominskir/epics2kafka epics2kafka
```
Image hosted on [DockerHub](https://hub.docker.com/r/slominskir/epics2kafka)