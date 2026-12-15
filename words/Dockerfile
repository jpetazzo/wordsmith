FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn verify

FROM gcr.io/distroless/java17-debian12
WORKDIR /app
COPY --from=build /app/target/words.jar .
COPY --from=build /app/target/dependency ./dependency
EXPOSE 8080
CMD ["-Xmx8m", "-Xms8m", "-jar", "words.jar"]