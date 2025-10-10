# Use official Maven + JDK image to build the project
FROM maven:3.9.6-eclipse-temurin-17

# Set working directory inside the container
WORKDIR /app

# Copy all backend files into the container
COPY . .

# Build the Spring Boot application (skip tests for faster builds)
RUN mvn clean package -DskipTests

# Expose backend port
EXPOSE 8080

# Run the generated JAR file (update name if different)
CMD ["java", "-jar", "target/agrizen-backend-0.0.1-SNAPSHOT.jar"]
