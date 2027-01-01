FROM eclipse-temurin:21-jre-alpine
ARG JAR_FILE
ARG JAVA_OPTS
RUN mkdir -p /app/logs
WORKDIR /app
ADD target/${JAR_FILE} /app/lib/service.jar
EXPOSE 8080
CMD java ${JAVA_OPTS} -jar /app/lib/service.jar
