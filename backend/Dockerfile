FROM eclipse-temurin:25.0.5.1_2-jdk-jammy@sha256:43d6f1775a0660b561c1c42edfdf8538a89672a040961acb3730c3ccc53c53de AS build

WORKDIR /usr/src/app
COPY .mvn/ .mvn
COPY mvnw pom.xml ./
# deps live in a layer, not a cache mount: CI exports layers to the gha cache but never mount contents
RUN ./mvnw -Dmaven.repo.local=/root/.m2 dependency:go-offline

COPY ./src ./src
RUN ./mvnw -Dmaven.repo.local=/root/.m2 package -DskipTests

WORKDIR /usr/src/app/target
RUN mv ./*.jar application.jar
RUN java -Djarmode=tools -jar application.jar extract --layers --destination extracted

# PROD IMAGE
FROM eclipse-temurin:25.0.5.1_2-jre-alpine@sha256:69c2a26e9894016e274c880fa542956d005b3755f84db765145185e87405bd89
RUN addgroup -S app && adduser -S -G app app
USER app:app

ENV PORT=5000
EXPOSE $PORT

WORKDIR /usr/src/app
COPY --from=build /usr/src/app/target/extracted/dependencies/ ./
COPY --from=build /usr/src/app/target/extracted/spring-boot-loader/ ./
COPY --from=build /usr/src/app/target/extracted/snapshot-dependencies/ ./
COPY --from=build /usr/src/app/target/extracted/application/ ./

HEALTHCHECK --interval=30s --timeout=10s --retries=3 --start-period=120s --start-interval=2s CMD wget -nv -t1 --spider http://localhost:$PORT/actuator/health/liveness || exit 1

# exit on OOM so the container restarts instead of limping on
CMD ["java", "-XX:+ExitOnOutOfMemoryError", "-XX:MaxRAMPercentage=60", "-jar", "application.jar", "--spring.profiles.active=prod" ]
