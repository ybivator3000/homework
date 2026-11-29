FROM eclipse-temurin:21-jre
WORKDIR /app
COPY notification-service/target/notification-service-1.0-SNAPSHOT.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
