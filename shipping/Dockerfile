# Stage 1: Build
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /app
# Copy Maven dependencies configuration
COPY pom.xml .
# Copy source code
COPY src ./src
# Download dependencies
RUN mvn clean package
# Rename generated JAR
RUN mv target/shipping-1.0.jar shipping.jar


# Stage 2: Production
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
# Create roboshop user with fixed UID/GID
RUN addgroup -S roboshop && \
    adduser -S roboshop -G roboshop
# Copy JAR with correct ownership
COPY --from=builder --chown=roboshop:roboshop /app/shipping.jar ./shipping.jar
# Environment variables
ENV CART_ENDPOINT=cart:8080 \
    DB_HOST=mysql
# Run as non-root
USER roboshop
EXPOSE 8080
CMD ["java", "-jar", "shipping.jar"]
















#FROM maven
#WORKDIR /app
#COPY pom.xml .
#COPY src /app/src
#RUN mvn clean package
#RUN mv /app/target/shipping-1.0.jar /app/shipping.jar
#ENV CART_ENDPOINT="cart:8080" \
#    DB_HOST="mysql"
#CMD ["java","-jar","shipping.jar"]
