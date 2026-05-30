# E1 — Infrastructure & Socle

**Issue:** #1

## What was done
- `docker-compose.yml` : Kafka KRaft (3 listeners), Schema Registry, Kafka UI, volume nommé, healthchecks
- `pom.xml` parent : Maven multi-module, dependencyManagement centralisé, versions java/spring-boot/kafka/confluent/avro
- `common/pom.xml` + avro-maven-plugin : génération depuis src/main/avro/ → 7 classes Java
- Schémas Avro : Customer.avsc, Transaction.avsc, FraudAlert.avsc (+ enums RiskProfile, MerchantCategory, RuleTriggered, Severity)
- Stubs Spring Boot : DataGeneratorApplication, FraudDetectorApplication
- `application.yml` stubs pour data-generator et fraud-detector

## Files modified
- docker-compose.yml
- pom.xml
- common/pom.xml
- common/src/main/avro/Customer.avsc
- common/src/main/avro/Transaction.avsc
- common/src/main/avro/FraudAlert.avsc
- data-generator/pom.xml + src/main/java/.../DataGeneratorApplication.java
- fraud-detector/pom.xml + src/main/java/.../FraudDetectorApplication.java

## Build result
`mvn clean install -DskipTests` → BUILD SUCCESS (4 modules)
7 classes Avro générées dans common/target/generated-sources/avro/
