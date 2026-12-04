# BUILD
FROM maven:3.10-eclipse-temurin-25-alpine AS build

WORKDIR /worker

COPY pom.xml .

RUN mvn dependency:resolve

COPY . .

RUN mvn package



# RUNTIME EXECUTION
FROM eclipse-temurin:25-jre

RUN useradd -r -u 2000 worker

USER worker

COPY --from=build /worker/target/worker-jar-with-dependencies.jar /worker/worker.jar

CMD ["java", "-jar", "/worker/worker.jar"]