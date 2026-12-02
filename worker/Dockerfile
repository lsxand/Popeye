# WORKER
### Do multi-satging
FROM maven:3.10-eclipse-temurin-25-alpine AS worker

WORKDIR /worker

COPY pom.xml .

RUN mvn dependency:resolve \
    && mvn package

COPY . .

RUN java -jar target/worker-jar-with-dependencies.jar