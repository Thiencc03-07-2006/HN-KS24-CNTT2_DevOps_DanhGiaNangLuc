# Stage 1: Build with Gradle and JDK 17 + create minimal JRE 17 with jlink
FROM gradle:8.10.2-jdk17-alpine AS build
WORKDIR /app

COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle bootJar --no-daemon
RUN jlink \
      --add-modules java.base,java.logging,java.xml,java.sql,java.naming,java.desktop,java.management,java.security.jgss,java.instrument,jdk.unsupported,jdk.crypto.ec \
      --strip-debug \
      --no-man-pages \
      --no-header-files \
      --compress=2 \
      --output /opt/jre

# Stage 2: Runtime with JRE 17 only (no JDK, no Gradle, no source)
FROM alpine:3.21
WORKDIR /app

RUN addgroup -g 1001 -S app && adduser -u 1001 -S app -G app

ENV JAVA_HOME=/opt/jre
ENV PATH="${JAVA_HOME}/bin:${PATH}"

COPY --from=build /opt/jre /opt/jre
COPY --from=build --chown=1001:1001 /app/build/libs/shoplite.jar ./app.jar

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER 1001
EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

