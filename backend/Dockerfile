# Build
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /src
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY src ./src
RUN mvn -B -q -DskipTests package && cp target/gmail-open-tracker-*.jar /app.jar

# Run
FROM eclipse-temurin:17-jre
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/* \
    && useradd --system --uid 10001 app
USER app
WORKDIR /app
COPY --from=build /app.jar /app/app.jar
EXPOSE 8080
# application.yml reads PORT; pin it so the compose health check and Caddy (port 8080) always match.
ENV PORT=8080
ENV JAVA_TOOL_OPTIONS="-Xmx256m -XX:MaxMetaspaceSize=128m -Xss512k -XX:+UseSerialGC -Duser.timezone=UTC"
ENTRYPOINT ["java", "-jar", "/app/app.jar"]