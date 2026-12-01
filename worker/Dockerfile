FROM maven:3.10-eclipse-temurin-25-alpine

WORKDIR /worker

COPY pom.xml .

RUN mvn dependency:resolve

COPY . .

RUN mvn package \
    && java -jar target/worker-jar-with-dependencies.jar




# FROM postgres
# WORKDIR /postgres