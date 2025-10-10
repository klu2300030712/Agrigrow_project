# Use Maven with OpenJDK 21
FROM maven:3.9.3-openjdk-21 AS build

# Set working directory
WORKDIR /app

# Copy pom.xml and download dependencies first (caching)
COPY pom.xml .
RUN mvn dependency:go-offline

# Copy the source code
COPY src ./src

# Build the Spring Boot app (skip tests for faster builds)
RUN mvn clean package -DskipTests

# Use a minimal JDK image for running
FROM eclipse-temurin:21-jre

# Set working directory
WORKDIR /app

# Copy the built jar from previous stage
COPY --from=build /app/target/*.jar app.jar

# Expose backend port
EXPOSE 8080

# Run the application
ENTRYPOINT ["java", "-jar", "app.jar"]
