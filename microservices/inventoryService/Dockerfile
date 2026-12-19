FROM eclipse-temurin:25-jdk-alpine AS builder
WORKDIR /builder
COPY build/libs/*.jar application.jar
RUN java -Djarmode=tools -jar application.jar extract --layers --destination extracted

FROM eclipse-temurin:25-jre-alpine
WORKDIR /application
COPY --from=builder /builder/extracted/dependencies/ ./
COPY --from=builder /builder/extracted/spring-boot-loader/ ./
COPY --from=builder /builder/extracted/snapshot-dependencies/ ./
COPY --from=builder /builder/extracted/application/ ./
ENV SERVER_PORT=8082
ENV SPRING_KAFKA_BOOTSTRAP_SERVERS=kafka:9092
EXPOSE $SERVER_PORT
ENTRYPOINT ["java", "-jar", "application.jar"]