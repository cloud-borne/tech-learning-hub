# Phishing Messaging API - AWS MSK Integration Setup Guide

This comprehensive guide walks you through connecting the **phishingMessagingApi** Spring Boot microservice to AWS Managed Streaming for Apache Kafka (MSK) using IAM Access Control and deploying it to Red Hat OpenShift on AWS (ROSA).

---

## Prerequisites

- AWS CLI configured with appropriate credentials
- Access to AWS MSK cluster with IAM authentication enabled
- Red Hat OpenShift CLI (`oc`) installed and authenticated to ROSA cluster
- Docker installed for building container images
- Java 17+ and Gradle 8.14+ installed locally

**AWS Resources:**
- MSK Cluster Name: `farmersmsk`
- MSK Cluster UUID: `d2ac6094-5331-4673-9676-efa0800eb9e7-6`
- AWS Account ID: `181782414897`
- AWS Region: `us-east-2`
- Bootstrap Servers: `b-1.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com:9098,b-2.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com:9098`

---

## Phase 1: Create Kafka Topics via AWS CLI

The MSK cluster uses AWS IAM Access Control, requiring the AWS MSK IAM authentication library to generate short-lived tokens for topic creation.

### Step 1.1: Download Required Tools

Download Apache Kafka binaries and the AWS MSK IAM Auth library:

```bash
# Download Apache Kafka binaries (match your MSK version)
wget https://archive.apache.org/dist/kafka/3.8.0/kafka_2.12-3.8.0.tgz
tar -xzf kafka_2.12-3.8.0.tgz
cd kafka_2.12-3.8.0

# Download AWS MSK IAM Auth library
wget https://github.com/aws/aws-msk-iam-auth/releases/download/v2.3.6/aws-msk-iam-auth-2.3.6-all.jar

# Set classpath
export CLASSPATH=$PWD/aws-msk-iam-auth-2.3.6-all.jar
```

### Step 1.2: Create Client Configuration

Create `client.properties` file in your Kafka directory:

```properties
security.protocol=SASL_SSL
sasl.mechanism=AWS_MSK_IAM
sasl.jaas.config=software.amazon.msk.auth.iam.IAMLoginModule required;
sasl.client.callback.handler.class=software.amazon.msk.auth.iam.IAMClientCallbackHandler
```

### Step 1.3: Authenticate and Create Topics

Export your IAM credentials and create the required topics:

```bash
# Export AWS credentials (use your IAM user credentials)
export AWS_ACCESS_KEY_ID="ASIAXXXXXXXXXXXXXXXX"
export AWS_SECRET_ACCESS_KEY="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
# If using temporary credentials, also export:
# export AWS_SESSION_TOKEN="AQoDYXdz..."

# Set bootstrap servers
export BOOTSTRAP_SERVERS="b-1.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com:9098,b-2.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com:9098"

# Create phishing-raw-events topic
./bin/kafka-topics.sh --create \
  --bootstrap-server $BOOTSTRAP_SERVERS \
  --command-config client.properties \
  --replication-factor 2 \
  --partitions 2 \
  --topic phishing-raw-events

# Create phishing-enriched-events topic
./bin/kafka-topics.sh --create \
  --bootstrap-server $BOOTSTRAP_SERVERS \
  --command-config client.properties \
  --replication-factor 2 \
  --partitions 2 \
  --topic phishing-enriched-events

# Verify topics were created
./bin/kafka-topics.sh --list \
  --bootstrap-server $BOOTSTRAP_SERVERS \
  --command-config client.properties
```

**Expected Output:**
```
phishing-raw-events
phishing-enriched-events
```

---

## Phase 2: Create IAM Role and Policies for Producer

Configure Fine-Grained IAM Roles for Service Accounts (IRSA) to enable secure pod-to-AWS authentication without hardcoded credentials.

### Step 2.1: Create IAM Permissions Policy for MSK Producer

Create `msk-producer-policy-dev.json`:

```json
{
    "Statement": [
        {
            "Action": [
                "kafka-cluster:Connect",
                "kafka-cluster:AlterCluster",
                "kafka-cluster:DescribeCluster",
                "kafka-cluster:WriteDataIdempotently",
                "ec2:DescribeNetworkInterfaces"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:kafka:us-east-2:181782414897:cluster/farmersmsk/d2ac6094-5331-4673-9676-efa0800eb9e7-6"
        },
        {
            "Action": [
                "kafka-cluster:DescribeTopic",
                "kafka-cluster:WriteData",
                "kafka-cluster:ReadData",
                "kms:Decrypt"
            ],
            "Effect": "Allow",
            "Resource": "arn:aws:kafka:us-east-2:181782414897:topic/farmersmsk/d2ac6094-5331-4673-9676-efa0800eb9e7-6/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "kafka-cluster:DescribeGroup",
                "kafka-cluster:AlterGroup"
            ],
            "Resource": "arn:aws:kafka:us-east-2:181782414897:group/farmersmsk/d2ac6094-5331-4673-9676-efa0800eb9e7-6/*"
        }
    ],
    "Version": "2012-10-17"
}
```

**Note:** This policy contains **only Kafka permissions** for the producer application. S3 permissions are managed separately in the MSK Connect role (Phase 7, Step 7.2) which handles automatic delivery of messages to S3.

**Policy Scope:** This single policy and role work for **all transactions** in the Dev environment (phishing, xactAnalysisService, etc.). The wildcard `*` in topic and group resources allows access to all Kafka topics and consumer groups.

Create the policy:

```bash
aws iam create-policy \
  --policy-name MSKProducerPolicy-Dev \
  --policy-document file://msk-producer-policy-dev.json \
  --region us-east-2
```

**Note the Policy ARN from the output** - you'll need it in the next step.

### Step 2.2: Extract ROSA OIDC Provider Details

```bash
# Login to ROSA cluster (if not already logged in)
oc login --token=<your-token> --server=<your-rosa-api-url>

# Extract OIDC URL
RAW_OIDC_URL=$(oc get authentication.config.openshift.io cluster -o jsonpath='{.spec.serviceAccountIssuer}')

# Strip protocol prefix
OIDC_PROVIDER=$(echo $RAW_OIDC_URL | sed 's/https:\/\///')

echo "OIDC Provider: $OIDC_PROVIDER"
```

### Step 2.3: Create Trust Relationship

Create `trust-policy.json` (replace `OIDC_PROVIDER_PLACEHOLDER` with your actual OIDC provider):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::181782414897:oidc-provider/oidc.op1.openshiftapps.com/2n50r6s4r0svl724hbgq784qscrr4nd2"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.op1.openshiftapps.com/2n50r6s4r0svl724hbgq784qscrr4nd2:sub": "system:serviceaccount:fe-claims-cig-dev:msk-producer-sa"
        }
      }
    }
  ]
}
```

**OIDC Provider**: `oidc.op1.openshiftapps.com/2n50r6s4r0svl724hbgq784qscrr4nd2`

**Note on Naming:**
- **Namespace**: `fe-claims-cig-dev` - Development namespace for claims CIG (Claims Integration Gateway) microservices
- **ServiceAccount**: `msk-producer-sa` - Generic name for any MSK producer in the claims domain
- **Role**: `MSK_Producer_Dev_Role` - One role per environment for ALL transactions
- **Policy**: `MSKProducerPolicy-Dev` - One policy per environment with wildcard access to all topics/groups
- This setup allows multiple applications across ALL transactions (phishing, xactAnalysisService, etc.) to share the same ServiceAccount and IAM role

### Step 2.4: Create IAM Role and Attach Policy

```bash
# Create the IAM role (one per environment for ALL transactions)
aws iam create-role \
  --role-name MSK_Producer_Dev_Role \
  --assume-role-policy-document file://trust-policy.json \
  --region us-east-2

# Attach the policy (use the ARN from Step 2.1)
aws iam attach-role-policy \
  --role-name MSK_Producer_Dev_Role \
  --policy-arn arn:aws:iam::181782414897:policy/MSKProducerPolicy-Dev \
  --region us-east-2

# Verify the role was created
aws iam get-role --role-name MSK_Producer_Dev_Role
```

### Step 2.5: Configure MSK Cluster Security Group (CRITICAL)

**⚠️ This step is REQUIRED or you will get timeout errors!**

The MSK cluster security group must allow inbound traffic on port **9098** (IAM authentication port) from your ROSA cluster.

#### Option 1: Allow from ROSA Cluster Security Group

```bash
# Get MSK cluster security group ID
MSK_SG_ID=$(aws kafka describe-cluster \
  --cluster-arn arn:aws:kafka:us-east-2:181782414897:cluster/farmersmsk/d2ac6094-5331-4673-9676-efa0800eb9e7-6 \
  --region us-east-2 \
  --query 'ClusterInfo.BrokerNodeGroupInfo.SecurityGroups[0]' \
  --output text)

echo "MSK Security Group ID: $MSK_SG_ID"

# Get ROSA worker nodes security group (replace with your actual SG ID)
ROSA_WORKER_SG_ID="sg-xxxxxxxxxxxxxxxxx"  # Find this in EC2 console or from ROSA cluster details

# Add inbound rule to allow traffic from ROSA workers to MSK brokers on port 9098
aws ec2 authorize-security-group-ingress \
  --group-id $MSK_SG_ID \
  --protocol tcp \
  --port 9098 \
  --source-group $ROSA_WORKER_SG_ID \
  --region us-east-2
```

#### Option 2: Allow from ROSA VPC CIDR (Less Secure)

```bash
# Get ROSA VPC CIDR
ROSA_VPC_CIDR="10.0.0.0/16"  # Replace with your actual ROSA VPC CIDR

# Add inbound rule
aws ec2 authorize-security-group-ingress \
  --group-id $MSK_SG_ID \
  --protocol tcp \
  --port 9098 \
  --cidr $ROSA_VPC_CIDR \
  --region us-east-2
```

#### Verify Security Group Rule

```bash
# Check security group rules
aws ec2 describe-security-groups \
  --group-ids $MSK_SG_ID \
  --region us-east-2 \
  --query 'SecurityGroups[0].IpPermissions[?ToPort==`9098`]'
```

**Expected Output:**
```json
[
    {
        "FromPort": 9098,
        "IpProtocol": "tcp",
        "ToPort": 9098,
        "UserIdGroupPairs": [
            {
                "GroupId": "sg-xxxxxxxxxxxxxxxxx",
                "UserId": "181782414897"
            }
        ]
    }
]
```

---

## Phase 3: Spring Boot Application Configuration

Configure the **phishingMessagingApi** application to connect to AWS MSK using IAM authentication.

### Step 3.1: Add Gradle Dependencies

The dependencies are already configured in your `build.gradle`. Verify these entries exist:

```gradle
dependencies {
    // Spring Kafka
    implementation "org.springframework.kafka:spring-kafka"
    
    // AWS MSK IAM Auth Library
    implementation "software.amazon.msk:aws-msk-iam-auth:1.1.9"
    
    // Other existing dependencies...
}
```

If not present, add them to the `dependencies` block in `phishingMessagingApi/build.gradle`.

### Step 3.2: Update Application Configuration

Update `phishingMessagingApi/src/main/resources/config/application.yml`:

```yaml
spring:
  application:
    name: phishingMessagingApi
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP_SERVERS:b-1.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com:9098,b-2.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com:9098}
    properties:
      security.protocol: SASL_SSL
      sasl.mechanism: AWS_MSK_IAM
      sasl.jaas.config: software.amazon.msk.auth.iam.IAMLoginModule required;
      sasl.client.callback.handler.class: software.amazon.msk.auth.iam.IAMClientCallbackHandler
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all
      retries: 3
      properties:
        linger.ms: 10
        compression.type: gzip
    consumer:
      group-id: phishing-messaging-api-group
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: com.farmers.phishing.messaging.service.api.dto

# Kafka topics configuration
kafka:
  topics:
    phishing-raw-events: phishing-raw-events
    phishing-enriched-events: phishing-enriched-events
```

### Step 3.3: Create Kafka Configuration Class

Create `phishingMessagingApi/src/main/java/com/farmers/phishing/messaging/config/KafkaProducerConfig.java`:

```java
package com.farmers.phishing.messaging.config;

import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.common.serialization.StringSerializer;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.core.DefaultKafkaProducerFactory;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.core.ProducerFactory;
import org.springframework.kafka.support.serializer.JsonSerializer;

import java.util.HashMap;
import java.util.Map;

@Configuration
public class KafkaProducerConfig {

    @Value("${spring.kafka.bootstrap-servers}")
    private String bootstrapServers;

    @Bean
    public ProducerFactory<String, Object> producerFactory() {
        Map<String, Object> configProps = new HashMap<>();
        configProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        configProps.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        configProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        
        // IAM authentication properties
        configProps.put("security.protocol", "SASL_SSL");
        configProps.put("sasl.mechanism", "AWS_MSK_IAM");
        configProps.put("sasl.jaas.config", "software.amazon.msk.auth.iam.IAMLoginModule required;");
        configProps.put("sasl.client.callback.handler.class", "software.amazon.msk.auth.iam.IAMClientCallbackHandler");
        
        // Producer optimizations
        configProps.put(ProducerConfig.ACKS_CONFIG, "all");
        configProps.put(ProducerConfig.RETRIES_CONFIG, 3);
        configProps.put(ProducerConfig.LINGER_MS_CONFIG, 10);
        configProps.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "gzip");
        
        return new DefaultKafkaProducerFactory<>(configProps);
    }

    @Bean
    public KafkaTemplate<String, Object> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }
}
```

### Step 3.4: Create Kafka Producer Service

Create `phishingMessagingApi/src/main/java/com/farmers/phishing/messaging/service/PhishingEventProducer.java`:

```java
package com.farmers.phishing.messaging.service;

import com.farmers.phishing.messaging.service.api.dto.PhishingEvent;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.support.SendResult;
import org.springframework.stereotype.Service;

import java.util.concurrent.CompletableFuture;

@Service
public class PhishingEventProducer {

    private static final Logger log = LoggerFactory.getLogger(PhishingEventProducer.class);

    private final KafkaTemplate<String, Object> kafkaTemplate;

    @Value("${kafka.topics.phishing-raw-events}")
    private String rawEventsTopic;

    @Value("${kafka.topics.phishing-enriched-events}")
    private String enrichedEventsTopic;

    public PhishingEventProducer(KafkaTemplate<String, Object> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    /**
     * Publish a raw phishing event to Kafka
     */
    public CompletableFuture<SendResult<String, Object>> publishRawEvent(PhishingEvent event) {
        String key = event.getEventId();
        log.debug("Publishing raw phishing event with key: {}", key);

        CompletableFuture<SendResult<String, Object>> future = kafkaTemplate.send(rawEventsTopic, key, event);
        
        future.whenComplete((result, ex) -> {
            if (ex == null) {
                log.info("Successfully published raw event - Topic: {}, Partition: {}, Offset: {}", 
                    result.getRecordMetadata().topic(),
                    result.getRecordMetadata().partition(),
                    result.getRecordMetadata().offset());
            } else {
                log.error("Failed to publish raw event with key: {}", key, ex);
            }
        });

        return future;
    }

    /**
     * Publish an enriched phishing event to Kafka
     */
    public CompletableFuture<SendResult<String, Object>> publishEnrichedEvent(PhishingEvent event) {
        String key = event.getEventId();
        log.debug("Publishing enriched phishing event with key: {}", key);

        CompletableFuture<SendResult<String, Object>> future = kafkaTemplate.send(enrichedEventsTopic, key, event);
        
        future.whenComplete((result, ex) -> {
            if (ex == null) {
                log.info("Successfully published enriched event - Topic: {}, Partition: {}, Offset: {}", 
                    result.getRecordMetadata().topic(),
                    result.getRecordMetadata().partition(),
                    result.getRecordMetadata().offset());
            } else {
                log.error("Failed to publish enriched event with key: {}", key, ex);
            }
        });

        return future;
    }
}
```

### Step 3.5: Update API Delegate Implementation

Update `phishingMessagingApi/src/main/java/com/farmers/phishing/messaging/web/rest/PhishingEventsApiDelegateImpl.java`:

```java
package com.farmers.phishing.messaging.web.rest;

import com.farmers.phishing.messaging.service.PhishingEventProducer;
import com.farmers.phishing.messaging.service.api.dto.*;
import com.farmers.phishing.messaging.web.api.PhishingEventsApiDelegate;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Service;

import java.time.OffsetDateTime;
import java.util.UUID;

@Service
public class PhishingEventsApiDelegateImpl implements PhishingEventsApiDelegate {
    
    private static final Logger log = LoggerFactory.getLogger(PhishingEventsApiDelegateImpl.class);
    
    private final PhishingEventProducer eventProducer;
    
    public PhishingEventsApiDelegateImpl(PhishingEventProducer eventProducer) {
        this.eventProducer = eventProducer;
    }
    
    @Override
    public ResponseEntity<PhishingEventResponse> getPhishingEvents(
        String eventId,
        String status,
        Integer page,
        Integer size
    ) {
        log.info("Retrieving phishing events - eventId: {}, status: {}, page: {}, size: {}", 
            eventId, status, page, size);
        
        // TODO: Implement retrieval logic from database or cache
        PhishingEventResponse response = new PhishingEventResponse();
        return ResponseEntity.ok(response);
    }
    
    @Override
    public ResponseEntity<PhishingEvent> createPhishingEvent(
        CreatePhishingEventRequest createRequest
    ) {
        log.info("Creating phishing event for recipient: {}", createRequest.getRecipientEmail());
        
        try {
            // Create the event
            PhishingEvent event = new PhishingEvent();
            event.setEventId(UUID.randomUUID().toString());
            event.setStatus(PhishingEvent.StatusEnum.PENDING);
            event.setMessage(createRequest.getMessage());
            event.setRecipientEmail(createRequest.getRecipientEmail());
            event.setSenderEmail(createRequest.getSenderEmail());
            event.setSubject(createRequest.getSubject());
            event.setTimestamp(OffsetDateTime.now());
            
            // Publish to Kafka
            eventProducer.publishRawEvent(event)
                .whenComplete((result, ex) -> {
                    if (ex != null) {
                        log.error("Failed to publish event to Kafka", ex);
                    }
                });
            
            log.info("Successfully created phishing event with ID: {}", event.getEventId());
            return ResponseEntity.status(201).body(event);
            
        } catch (Exception e) {
            log.error("Error creating phishing event", e);
            throw new RuntimeException("Failed to create phishing event", e);
        }
    }
}
```

### Step 3.6: Build and Test Locally

```bash
# From project root
cd phishingMessagingApi

# Build the application
..\gradlew.bat clean build

# Run locally (requires AWS credentials in environment)
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
..\gradlew.bat bootRun

# Or use the helper script
..\start-phishingMessagingApi.ps1
```

Test the endpoint:

```bash
curl -X POST http://localhost:8080/api/v1/phishingEvents \
  -H "Content-Type: application/json" \
  -d '{
    "recipientEmail": "test@example.com",
    "senderEmail": "phishing@malicious.com",
    "subject": "Urgent: Verify your account",
    "message": "Click here to verify your account"
  }'
```

---

## Phase 4: Dockerize the Application

Create a production-ready Docker image using multi-stage builds.

### Step 4.1: Create Dockerfile

Create `phishingMessagingApi/Dockerfile`:

```dockerfile
# Stage 1: Build the application
FROM gradle:8.14-jdk17 AS builder

WORKDIR /workspace

# Copy gradle configuration files
COPY build.gradle settings.gradle gradle.properties ./
COPY gradle ./gradle

# Copy source code
COPY src ./src

# Copy shared-libs if needed (adjust path as necessary)
COPY ../shared-libs ../shared-libs

# Build the application
RUN gradle clean bootJar -x test --no-daemon

# Stage 2: Create runtime image
FROM eclipse-temurin:17-jre-alpine

WORKDIR /application

# Create non-root user for security
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Copy the built JAR from builder stage
COPY --from=builder /workspace/build/libs/*.jar app.jar

# Change ownership to non-root user
RUN chown -R appuser:appgroup /application

# Switch to non-root user
USER appuser

# Expose application port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=60s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8080/api/v1/phishingMessagingApi/management/health || exit 1

# Run the application
ENTRYPOINT ["java", \
    "-XX:+UseContainerSupport", \
    "-XX:MaxRAMPercentage=75.0", \
    "-Djava.security.egd=file:/dev/./urandom", \
    "-jar", "app.jar"]
```

### Step 4.2: Build and Push Image

```bash
# Navigate to phishingMessagingApi directory
cd phishingMessagingApi

# Build the Docker image
docker build -t quay.io/farmers-cig/phishing-messaging-api:latest .

# Tag with version
docker tag quay.io/farmers-cig/phishing-messaging-api:latest \
  quay.io/farmers-cig/phishing-messaging-api:v1.0.0

# Push to container registry (Quay, ECR, or other)
docker push quay.io/farmers-cig/phishing-messaging-api:latest
docker push quay.io/farmers-cig/phishing-messaging-api:v1.0.0
```

**For AWS ECR:**

```bash
# Authenticate to ECR
aws ecr get-login-password --region us-east-2 | \
  docker login --username AWS --password-stdin 181782414897.dkr.ecr.us-east-2.amazonaws.com

# Create ECR repository (if not exists)
aws ecr create-repository \
  --repository-name farmers-cig/phishing-messaging-api \
  --region us-east-2

# Tag and push
docker tag quay.io/farmers-cig/phishing-messaging-api:latest \
  181782414897.dkr.ecr.us-east-2.amazonaws.com/farmers-cig/phishing-messaging-api:latest

docker push 181782414897.dkr.ecr.us-east-2.amazonaws.com/farmers-cig/phishing-messaging-api:latest
```

---

## Phase 5: Deploy to ROSA Cluster

Deploy the containerized application to your Red Hat OpenShift on AWS cluster with proper IAM role bindings.

### Step 5.1: Create Kubernetes Manifests

Create `phishingMessagingApi/k8s/rosa-deployment.yaml`:

```yaml
---
apiVersion: v1
kind: Namespace
metadata:
  name: fe-claims-cig-dev
  labels:
    domain: claims
    environment: dev
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: msk-producer-sa
  namespace: fe-claims-cig-dev
  annotations:
    # This maps the AWS IAM Role to the OpenShift ServiceAccount
    # One role per environment works for ALL transactions (phishing, xactAnalysisService, etc.)
    eks.amazonaws.com/role-arn: "arn:aws:iam::181782414897:role/MSK_Producer_Dev_Role"
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: phishing-messaging-config
  namespace: fe-claims-cig-dev
data:
  KAFKA_BOOTSTRAP_SERVERS: "b-1.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com:9098,b-2.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com:9098"
  SPRING_PROFILES_ACTIVE: "prod"
  JAVA_OPTS: "-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: phishing-messaging-api
  namespace: fe-claims-cig-dev
  labels:
    app: phishing-messaging-api
    version: v1.0.0
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: phishing-messaging-api
  template:
    metadata:
      labels:
        app: phishing-messaging-api
        version: v1.0.0
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/api/v1/phishingMessagingApi/management/prometheus"
    spec:
      serviceAccountName: msk-producer-sa
      containers:
      - name: phishing-messaging-api
        image: quay.io/farmers-cig/phishing-messaging-api:latest
        imagePullPolicy: Always
        ports:
        - containerPort: 8080
          name: http
          protocol: TCP
        env:
        - name: KAFKA_BOOTSTRAP_SERVERS
          valueFrom:
            configMapKeyRef:
              name: phishing-messaging-config
              key: KAFKA_BOOTSTRAP_SERVERS
        - name: SPRING_PROFILES_ACTIVE
          valueFrom:
            configMapKeyRef:
              name: phishing-messaging-config
              key: SPRING_PROFILES_ACTIVE
        - name: JAVA_OPTS
          valueFrom:
            configMapKeyRef:
              name: phishing-messaging-config
              key: JAVA_OPTS
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            cpu: 1000m
            memory: 1Gi
        livenessProbe:
          httpGet:
            path: /api/v1/phishingMessagingApi/management/health/liveness
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 30
          timeoutSeconds: 5
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /api/v1/phishingMessagingApi/management/health/readiness
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: phishing-messaging-api-service
  namespace: fe-claims-cig-dev
  labels:
    app: phishing-messaging-api
spec:
  type: ClusterIP
  ports:
  - port: 8080
    targetPort: 8080
    protocol: TCP
    name: http
  selector:
    app: phishing-messaging-api
---
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: phishing-messaging-api-route
  namespace: fe-claims-cig-dev
  labels:
    app: phishing-messaging-api
spec:
  to:
    kind: Service
    name: phishing-messaging-api-service
  port:
    targetPort: http
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
```

### Step 5.2: Deploy to ROSA

```bash
# Login to ROSA cluster
oc login --token=<your-token> --server=<your-rosa-api-url>

# Apply the manifests
oc apply -f phishingMessagingApi/k8s/rosa-deployment.yaml

# Verify deployment
oc get all -n fe-claims-cig-dev

# Check pod status
oc get pods -n fe-claims-cig-dev -w

# View logs
oc logs -f deployment/phishing-messaging-api -n fe-claims-cig-dev

# Describe pod to verify AWS credentials injection
oc describe pod -l app=phishing-messaging-api -n fe-claims-cig-dev
```

**Look for these environment variables in the pod description:**
- `AWS_ROLE_ARN`
- `AWS_WEB_IDENTITY_TOKEN_FILE`

These indicate that IRSA is working correctly.

### Step 5.3: Verify AWS IAM Role Assumption

```bash
# Exec into the pod
POD_NAME=$(oc get pods -n fe-claims-cig-dev -l app=phishing-messaging-api -o jsonpath='{.items[0].metadata.name}')
oc exec -it $POD_NAME -n fe-claims-cig-dev -- sh

# Inside the pod, check AWS credentials
echo $AWS_ROLE_ARN
echo $AWS_WEB_IDENTITY_TOKEN_FILE
cat $AWS_WEB_IDENTITY_TOKEN_FILE

# Test AWS STS assume role
apk add --no-cache aws-cli
aws sts get-caller-identity
```

### Step 5.4: Test the Deployed Application

```bash
# Get the route URL
ROUTE_URL=$(oc get route phishing-messaging-api-route -n fe-claims-cig-dev -o jsonpath='{.spec.host}')

echo "Application URL: https://$ROUTE_URL"

# Test health endpoint
curl https://$ROUTE_URL/api/v1/phishingMessagingApi/management/health

# Test Swagger UI
echo "Swagger UI: https://$ROUTE_URL/swagger-ui.html"

# Create a phishing event
curl -X POST https://$ROUTE_URL/api/v1/phishingEvents \
  -H "Content-Type: application/json" \
  -d '{
    "recipientEmail": "victim@company.com",
    "senderEmail": "fake-admin@phishing-site.com",
    "subject": "Urgent: Account Verification Required",
    "message": "Your account will be suspended unless you verify within 24 hours."
  }'
```

### Step 5.5: Monitor Application

```bash
# View application logs
oc logs -f deployment/phishing-messaging-api -n fe-claims-cig-dev

# View metrics
curl https://$ROUTE_URL/api/v1/phishingMessagingApi/management/prometheus

# Check Kafka connectivity
oc logs deployment/phishing-messaging-api -n fe-claims-cig-dev | grep -i kafka
```

---

## Phase 6: Verify Kafka Integration

### Step 6.1: Verify Messages in Kafka

```bash
# From your Kafka tools directory
cd kafka_2.12-3.8.0

# Set environment variables
export AWS_ACCESS_KEY_ID="your-key"
export AWS_SECRET_ACCESS_KEY="your-secret"
export BOOTSTRAP_SERVERS="b-1.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com:9098,b-2.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com:9098"

# Consume messages from phishing-raw-events topic
./bin/kafka-console-consumer.sh \
  --bootstrap-server $BOOTSTRAP_SERVERS \
  --consumer.config client.properties \
  --topic phishing-raw-events \
  --from-beginning

# Consume messages from phishing-enriched-events topic
./bin/kafka-console-consumer.sh \
  --bootstrap-server $BOOTSTRAP_SERVERS \
  --consumer.config client.properties \
  --topic phishing-enriched-events \
  --from-beginning
```

### Step 6.2: Check Topic Lag

```bash
# Check consumer group lag
./bin/kafka-consumer-groups.sh \
  --bootstrap-server $BOOTSTRAP_SERVERS \
  --command-config client.properties \
  --group phishing-messaging-api-group \
  --describe
```

---

## Troubleshooting

### Issue: Pods not starting

```bash
# Check pod events
oc describe pod -l app=phishing-messaging-api -n fe-claims-cig-dev

# Check logs
oc logs -l app=phishing-messaging-api -n fe-claims-cig-dev --previous
```

### Issue: AWS IAM authentication failing

```bash
# Verify IAM role exists
aws iam get-role --role-name MSK_Producer_Dev_Role

# Verify policy is attached
aws iam list-attached-role-policies --role-name MSK_Producer_Dev_Role

# Check OIDC provider configuration
oc get authentication.config.openshift.io cluster -o yaml
```

### Issue: Kafka connection errors (TimeoutException: Topic not present in metadata)

**⚠️ MOST COMMON CAUSE: Security Group Not Configured**

If you see:
```
org.apache.kafka.common.errors.TimeoutException: Topic phishing-raw-events not present in metadata after 60000 ms.
```

This usually means the MSK security group is **blocking** traffic from your ROSA cluster.

#### Step 1: Test Network Connectivity

```bash
# Test from pod
oc exec -it deployment/phishing-messaging-api -n fe-claims-cig-dev -- \
  nc -zv b-1.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com 9098
```

**If connection times out** → Security group issue (most likely)
**If connection succeeds** → Check IAM permissions or topic existence

#### Step 2: Verify MSK Security Group Allows Port 9098

```bash
# Get MSK security group ID
MSK_SG_ID=$(aws kafka describe-cluster \
  --cluster-arn arn:aws:kafka:us-east-2:181782414897:cluster/farmersmsk/d2ac6094-5331-4673-9676-efa0800eb9e7-6 \
  --region us-east-2 \
  --query 'ClusterInfo.BrokerNodeGroupInfo.SecurityGroups[0]' \
  --output text)

# Check inbound rules for port 9098
aws ec2 describe-security-groups \
  --group-ids $MSK_SG_ID \
  --region us-east-2 \
  --query 'SecurityGroups[0].IpPermissions[?ToPort==`9098`]'
```

**If no rules found** → Add inbound rule (see Phase 2.5)

### Issue: MSK Connect LimitExceededException - Worker Quota Exceeded

If you see an error when creating MSK Connect connectors:
```
LimitExceededException: You tried to create a connector with X worker instances, 
but you can create only -Y worker instances before you reach the quota of 60 
connect worker instances per region
```

**Quick Fix:**
1. Reduce worker count in `connector-capacity.json` from 5 to 1 (for dev) or 2 (for qa)
2. Delete unused connectors: `aws kafkaconnect delete-connector --connector-arn <arn>`
3. See **Phase 7, Step 7.10** for detailed troubleshooting steps and quota management

**Root Cause:** AWS has a 60-worker quota per region across ALL connectors. Using 5 workers per connector quickly exceeds this limit.

#### Step 3: Add Security Group Rule (if missing)

```bash
# Get ROSA worker nodes security group
ROSA_WORKER_SG_ID="sg-xxxxxxxxxxxxxxxxx"  # Replace with actual value

# Add inbound rule
aws ec2 authorize-security-group-ingress \
  --group-id $MSK_SG_ID \
  --protocol tcp \
  --port 9098 \
  --source-group $ROSA_WORKER_SG_ID \
  --region us-east-2
```

#### Step 4: Verify VPC Peering/Transit Gateway (if applicable)

If MSK and ROSA are in different VPCs:
```bash
# Check VPC peering connection status
aws ec2 describe-vpc-peering-connections --region us-east-2

# Check route tables have routes to peer VPC
aws ec2 describe-route-tables --region us-east-2
```

### Issue: Messages not appearing in Kafka

```bash
# Check application logs for Kafka errors
oc logs deployment/phishing-messaging-api -n fe-claims-cig-dev | grep -i "kafka\|error"

# Verify AWS IAM permissions are correct
# Test with AWS CLI from within the pod
```

---

## Security Best Practices

1. **Never hardcode credentials** - Use IRSA for authentication
2. **Use least privilege** - Grant only necessary Kafka permissions
3. **Enable encryption** - Use SASL_SSL for all Kafka connections
4. **Rotate credentials** - Regularly rotate IAM policies and roles
5. **Network isolation** - Use security groups and NACLs appropriately
6. **Monitor access** - Enable CloudTrail for IAM and MSK
7. **Use secrets** - Store sensitive config in OpenShift Secrets, not ConfigMaps

---

## Performance Optimization

### Kafka Producer Settings

```yaml
spring:
  kafka:
    producer:
      batch-size: 16384          # Batch messages for efficiency
      buffer-memory: 33554432    # 32MB buffer
      linger-ms: 10              # Wait 10ms to batch messages
      compression-type: gzip     # Compress messages
      acks: all                  # Wait for all replicas
```

### Container Resource Tuning

```yaml
resources:
  requests:
    cpu: 500m      # Minimum CPU
    memory: 512Mi  # Minimum memory
  limits:
    cpu: 1000m     # Maximum CPU (2 cores)
    memory: 1Gi    # Maximum memory
```

### Horizontal Pod Autoscaler

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: phishing-messaging-api-hpa
  namespace: fe-claims-cig-dev
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: phishing-messaging-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

---

## Phase 7: Setup MSK Connect S3 Sink for Automatic Delivery

Automatically deliver Kafka messages to S3 for long-term storage, compliance, and analytics without writing any application code.

### Step 7.1: Create S3 Bucket per environment:

```bash
# Create S3 bucket for Kafka events (one per environment)
aws s3api create-bucket \
  --bucket farmers-dev-kafka-events \
  --region us-east-2 \
  --create-bucket-configuration LocationConstraint=us-east-2

# Enable versioning (recommended for compliance)
aws s3api put-bucket-versioning \
  --bucket farmers-dev-kafka-events \
  --versioning-configuration Status=Enabled

# Enable encryption
aws s3api put-bucket-encryption \
  --bucket farmers-dev-kafka-events \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      },
      "BucketKeyEnabled": true
    }]
  }'

# Add lifecycle policy (optional - expire old events after 180 days)
aws s3api put-bucket-lifecycle-configuration \
  --bucket farmers-dev-kafka-events \
  --lifecycle-configuration file://s3-lifecycle.json
```

**Environment-Specific Buckets:**
- **Dev**: `farmers-dev-kafka-events`
- **QA**: `farmers-qa-kafka-events`
- **Performance**: `farmers-perf-kafka-events`
- **UAT**: `farmers-uat-kafka-events`
- **Production**: `farmers-prod-kafka-events` (In Prod account)

**Benefits of One Bucket Per Environment:**
- ✅ Simplified management (5 buckets instead of N×5 where N = number of transactions)
- ✅ Clear environment separation for access control and lifecycle policies
- ✅ Scalable - easily add new business transactions without creating buckets
- ✅ Consistent IAM policies across all Kafka-based services
- ✅ Easier cross-transaction analytics within same environment

Create `s3-lifecycle.json`:

```json
{
  "Rules": [
    {
      "Id": "ExpireOldKafkaEvents",
      "Status": "Enabled",
      "Prefix": "",
      "Expiration": {
        "Days": 180
      },
      "NoncurrentVersionExpiration": {
        "NoncurrentDays": 30
      }
    }
  ]
}
```

**Note**: Empty prefix applies lifecycle policy to **all transactions** in the bucket. All Kafka events expire after 180 days regardless of transaction type (phishing, xactAnalysisService, etc.).

### Step 7.2: Create IAM Role for MSK Connect

MSK Connect needs its own IAM role to read from Kafka and write to S3.

**Role Scope:** This single role and policy work for **all transactions** in the Dev environment (phishing, xactAnalysisService, etc.). The wildcard `*` in S3 Resource ARNs allows access to all transaction prefixes.

Create `msk-connect-trust-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "kafkaconnect.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Create `msk-connect-s3-policy-dev.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowMSKClusterRead",
      "Effect": "Allow",
      "Action": [
        "kafka-cluster:Connect",
        "kafka-cluster:DescribeCluster",
        "kafka-cluster:ReadData",
        "kafka-cluster:DescribeTopic",
        "kafka-cluster:DescribeGroup",
        "kafka-cluster:AlterGroup"
      ],
      "Resource": [
        "arn:aws:kafka:us-east-2:181782414897:cluster/farmersmsk/d2ac6094-5331-4673-9676-efa0800eb9e7-6",
        "arn:aws:kafka:us-east-2:181782414897:topic/farmersmsk/d2ac6094-5331-4673-9676-efa0800eb9e7-6/*",
        "arn:aws:kafka:us-east-2:181782414897:group/farmersmsk/d2ac6094-5331-4673-9676-efa0800eb9e7-6/*"
      ]
    },
    {
      "Sid": "AllowListS3Bucket",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation",
        "s3:ListBucketMultipartUploads"
      ],
      "Resource": "arn:aws:s3:::farmers-dev-kafka-events"
    },
    {
      "Sid": "AllowS3ObjectActions",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:AbortMultipartUpload",
        "s3:ListMultipartUploadParts"
      ],
      "Resource": [
        "arn:aws:s3:::farmers-dev-kafka-events/*"
      ]
    },
    {
      "Sid": "AllowCloudWatchLogs",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:us-east-2:181782414897:log-group:/aws/msk-connect/*"
    }
  ]
}
```

**Policy Structure:**
- **MSK Cluster Read**: Consume from Kafka topics (read-only access to MSK)
- **S3 Bucket-Level Actions**: List bucket contents and get bucket metadata
- **S3 Object-Level Actions**: Write, read, and manage objects for Kafka message delivery (wildcard `*` allows all transactions)
- **CloudWatch Logs**: Write connector logs for monitoring and troubleshooting

**Note:** The wildcard `arn:aws:s3:::farmers-dev-kafka-events/*` in S3 Object Actions allows MSK Connect to write to **all transaction prefixes** (phishing/*, xactAnalysisService/*, etc.) without needing separate policies per transaction.

Create the role and attach policy:

```bash
# Create IAM role for MSK Connect (one per environment for ALL transactions)
aws iam create-role \
  --role-name MSKConnect-S3Sink-Dev-Role \
  --assume-role-policy-document file://msk-connect-trust-policy.json \
  --region us-east-2

# Create policy
aws iam create-policy \
  --policy-name MSKConnectS3SinkPolicy-Dev \
  --policy-document file://msk-connect-s3-policy-dev.json \
  --region us-east-2

# Attach policy to role (use ARN from previous command output)
aws iam attach-role-policy \
  --role-name MSKConnect-S3Sink-Dev-Role \
  --policy-arn arn:aws:iam::181782414897:policy/MSKConnectS3SinkPolicy-Dev
```

### Step 7.3: Create Custom Plugin for S3 Sink Connector

MSK Connect requires a custom plugin with the S3 Sink Connector JAR.

```bash
# Download Confluent S3 Sink Connector
wget https://d1i4a15mxbxib1.cloudfront.net/api/plugins/confluentinc/kafka-connect-s3/versions/10.5.13/confluentinc-kafka-connect-s3-10.5.13.zip

# Extract and repackage for MSK Connect
unzip confluentinc-kafka-connect-s3-10.5.13.zip
cd confluentinc-kafka-connect-s3-10.5.13
zip -r ../kafka-connect-s3.zip .

# Upload to S3
aws s3 cp kafka-connect-s3.zip s3://farmers-dev-kafka-events/msk-connect-plugins/

# Create custom plugin in MSK Connect
aws kafkaconnect create-custom-plugin \
  --custom-plugin-name phishing-s3-sink-plugin \
  --content-type ZIP \
  --location s3Location="{bucketArn=arn:aws:s3:::farmers-dev-kafka-events,fileKey=msk-connect-plugins/kafka-connect-s3.zip}" \
  --region us-east-2
```

**Note the Custom Plugin ARN** from the output - you'll need it in the next step.

### Step 7.4: Create S3 Sink Connector Configurations

**Strategy**: Use **two separate connectors** for cleaner directory structure.

#### Step 7.4a: Raw Events Connector Configuration

Create `s3-sink-connector-raw-config.json`:

```json
{
  "connector.class": "io.confluent.connect.s3.S3SinkConnector",
  "tasks.max": "2",
  "topics": "phishing-raw-events",
  
  "s3.bucket.name": "farmers-dev-kafka-events",
  "s3.region": "us-east-2",
  "topics.dir": "phishing/raw",
  
  "flush.size": "1000",
  "rotate.interval.ms": "60000",
  "rotate.schedule.interval.ms": "300000",
  
  "storage.class": "io.confluent.connect.s3.storage.S3Storage",
  "format.class": "io.confluent.connect.s3.format.json.JsonFormat",
  "partitioner.class": "io.confluent.connect.storage.partitioner.TimeBasedPartitioner",
  "partition.duration.ms": "3600000",
  "path.format": "'year'=YYYY/'month'=MM/'day'=dd/'hour'=HH",
  "locale": "en-US",
  "timezone": "America/New_York",
  
  "schema.compatibility": "NONE",
  "schema.generator.class": "io.confluent.connect.storage.hive.schema.DefaultSchemaGenerator",
  
  "errors.tolerance": "all",
  "errors.log.enable": "true",
  "errors.log.include.messages": "true"
}
```

#### Step 7.4b: Enriched Events Connector Configuration

Create `s3-sink-connector-enriched-config.json`:

```json
{
  "connector.class": "io.confluent.connect.s3.S3SinkConnector",
  "tasks.max": "2",
  "topics": "phishing-enriched-events",
  
  "s3.bucket.name": "farmers-dev-kafka-events",
  "s3.region": "us-east-2",
  "topics.dir": "phishing/enriched",
  
  "flush.size": "1000",
  "rotate.interval.ms": "60000",
  "rotate.schedule.interval.ms": "300000",
  
  "storage.class": "io.confluent.connect.s3.storage.S3Storage",
  "format.class": "io.confluent.connect.s3.format.json.JsonFormat",
  "partitioner.class": "io.confluent.connect.storage.partitioner.TimeBasedPartitioner",
  "partition.duration.ms": "3600000",
  "path.format": "'year'=YYYY/'month'=MM/'day'=dd/'hour'=HH",
  "locale": "en-US",
  "timezone": "America/New_York",
  
  "schema.compatibility": "NONE",
  "schema.generator.class": "io.confluent.connect.storage.hive.schema.DefaultSchemaGenerator",
  
  "errors.tolerance": "all",
  "errors.log.enable": "true",
  "errors.log.include.messages": "true"
}
```

**Key Differences:**
- **Raw Connector**: `"topics": "phishing-raw-events"`, `"topics.dir": "phishing/raw"`
- **Enriched Connector**: `"topics": "phishing-enriched-events"`, `"topics.dir": "phishing/enriched"`

**Result**: Clean S3 paths without redundant topic subdirectories:
```
phishing/raw/year=2026/month=06/day=17/hour=14/phishing-raw-events+0+0000000000.json
phishing/enriched/year=2026/month=06/day=17/hour=14/phishing-enriched-events+0+0000000000.json
```

✅ **One Bucket Per Environment, Multiple Transactions**
- All Kafka topics in **dev environment** write to: `farmers-dev-kafka-events`
- Each business transaction has its own prefix (e.g., `phishing/`, `xactAnalysisService/`)
- Topics are separated by event type: `raw` vs `enriched`

**S3 Directory Structure:**
```
farmers-dev-kafka-events/
├── phishing/
│   ├── raw/                          ← Raw phishing events (all raw topics)
│   │   └── year=2026/
│   │       └── month=06/
│   │           └── day=17/
│   │               └── hour=14/
│   │                   ├── phishing-raw-events+0+0000000000.json
│   │                   ├── phishing-raw-events+0+0000001000.json
│   │                   └── ...
│   └── enriched/                     ← Enriched phishing events (all enriched topics)
│       └── year=2026/
│           └── month=06/
│               └── day=17/
│                   └── hour=14/
│                       ├── phishing-enriched-events+0+0000000000.json
│                       ├── phishing-enriched-events+0+0000001000.json
│                       └── ...
├── xactAnalysisService/
│   ├── raw/
│   │   └── year=2026/month=06/day=17/hour=14/
│   │       ├── xact-raw-events+0+0000000000.json
│   │       └── ...
│   └── enriched/
│       └── year=2026/month=06/day=17/hour=14/
│           ├── xact-enriched-events+0+0000000000.json
│           └── ...
└── msk-connect-plugins/              ← Connector plugin storage
```

**How Topics are Identified:**
1. **By Transaction Prefix**: Each business transaction has a top-level prefix
   - Phishing: `s3://farmers-dev-kafka-events/phishing/`
   - xactAnalysisService: `s3://farmers-dev-kafka-events/xactAnalysisService/`

2. **By Event Type**: `raw/` vs `enriched/` subdirectories
   - Raw events: `s3://farmers-dev-kafka-events/phishing/raw/year=2026/...`
   - Enriched events: `s3://farmers-dev-kafka-events/phishing/enriched/year=2026/...`

3. **By File Prefix**: Files are named with the topic name
   - Raw: `phishing-raw-events+{partition}+{offset}.json`
   - Enriched: `phishing-enriched-events+{partition}+{offset}.json`

3. **By Hive Partitioning**: Each topic maintains separate time-based partitions
   - Enables efficient querying in Athena/Glue
   - Example query: `WHERE topic='phishing-raw-events' AND year=2026`

**Complete S3 Path Structure:**
```
s3://farmers-dev-kafka-events/phishing/raw/year=2026/month=06/day=17/hour=14/phishing-raw-events+0+0000000000.json
s3://farmers-dev-kafka-events/phishing/enriched/year=2026/month=06/day=17/hour=14/phishing-enriched-events+0+0000000000.json
```

**Why Use Separate Connectors?**

To achieve the clean directory structure without redundant topic subdirectories, we use **two separate MSK Connect connectors**:

1. **Raw Events Connector**: Handles `phishing-raw-events` → writes to `phishing/raw/`
2. **Enriched Events Connector**: Handles `phishing-enriched-events` → writes to `phishing/enriched/`

This approach provides:
- ✅ **Cleaner Paths**: No redundant topic name in path
- ✅ **Better Organization**: Clear separation by event type
- ✅ **Independent Scaling**: Scale raw and enriched connectors separately
- ✅ **Flexible Configuration**: Different flush/rotate settings per event type
- ✅ **Easier Athena Queries**: Simpler LOCATION paths

**Configuration Parameters Explained:**
- `topics`: Comma-separated list of Kafka topics to consume from
- `topics.dir`: Transaction prefix in S3 (e.g., `phishing` - all phishing topics go under this)
- `flush.size`: Write to S3 after 1000 messages **per topic**
- `rotate.interval.ms`: Write to S3 after 60 seconds (whichever comes first)
- `rotate.schedule.interval.ms`: Force rotation every 5 minutes
- `partition.duration.ms`: Create new partition every hour
- `path.format`: Hive-style partitioning by year/month/day/hour
- `errors.tolerance`: Continue processing on errors (log them)

**Benefits of Environment-Based Bucket Strategy:**
- ✅ **Scalable**: Add new transactions without creating buckets
- ✅ **Simplified Management**: 5 buckets (1 per env) instead of N×5 (N transactions × 5 envs)
- ✅ **Clear Environment Separation**: Dev/QA/Perf/UAT/Prod isolated at bucket level
- ✅ **Consistent IAM Policies**: Same policy structure across all Kafka services
- ✅ **Centralized Lifecycle Policies**: Manage retention per environment or per transaction
- ✅ **Cross-Transaction Analytics**: Query multiple business domains in same environment
- ✅ **Easier Cost Tracking**: Environment-level cost allocation tags

### Step 7.5: Deploy S3 Sink Connector

**Recommended Approach: Use Separate JSON Files**

Instead of embedding complex JSON in the CLI command, create separate configuration files for better readability and maintainability.

#### Step 7.5a: Get MSK Cluster Network Details

```bash
# Get MSK cluster ARN
CLUSTER_ARN="arn:aws:kafka:us-east-2:181782414897:cluster/farmersmsk/d2ac6094-5331-4673-9676-efa0800eb9e7-6"

# Get VPC and subnets from MSK cluster
aws kafka describe-cluster --cluster-arn $CLUSTER_ARN --region us-east-2 \
  --query 'ClusterInfo.BrokerNodeGroupInfo.{Subnets:ClientSubnets,SecurityGroups:SecurityGroups}' \
  --output json

# Store subnet IDs (replace with actual values from above output)
SUBNET_1="subnet-xxxxxxxxxxxxxxxxx"
SUBNET_2="subnet-yyyyyyyyyyyyyyyyy"

# Get security group ID
SECURITY_GROUP=$(aws kafka describe-cluster \
  --cluster-arn $CLUSTER_ARN \
  --region us-east-2 \
  --query 'ClusterInfo.BrokerNodeGroupInfo.SecurityGroups[0]' \
  --output text)

echo "Subnet 1: $SUBNET_1"
echo "Subnet 2: $SUBNET_2"
echo "Security Group: $SECURITY_GROUP"
```

#### Step 7.5b: Create Configuration Files

Create `kafka-cluster-config.json`:

```json
{
  "apacheKafkaCluster": {
    "bootstrapServers": "b-1.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com:9098,b-2.farmersmsk.hf0snh.c6.kafka.us-east-2.amazonaws.com:9098",
    "vpc": {
      "subnets": [
        "subnet-xxxxxxxxxxxxxxxxx",
        "subnet-yyyyyyyyyyyyyyyyy"
      ],
      "securityGroups": [
        "sg-xxxxxxxxxxxxxxxxx"
      ]
    }
  }
}
```

Create `kafka-cluster-auth.json`:

```json
{
  "authenticationType": "IAM"
}
```

Create `kafka-cluster-encryption.json`:

```json
{
  "encryptionType": "TLS"
}
```

Create `connector-capacity.json`:

**⚠️ IMPORTANT - Worker Quota Limits:**
- AWS MSK Connect has a **60 worker quota per region** across ALL connectors
- Each connector's worker count contributes to this total
- Exceeding the quota will cause `LimitExceededException` errors
- Choose worker count based on environment and throughput needs

**Recommended Worker Counts by Environment:**

**For Development/Testing (`connector-capacity-dev/qa.json`):**
```json
{
  "provisionedCapacity": {
    "mcuCount": 1,
    "workerCount": 1
  }
}
```
*Use 1 worker for dev/qa environments - sufficient for testing and low throughput*

**For Perf (`connector-capacity-perf.json`):**
```json
{
  "provisionedCapacity": {
    "mcuCount": 1,
    "workerCount": 2
  }
}
```
*Use 2 workers for Perf - handles moderate load testing*

**For Production (`connector-capacity-prod.json`):**
```json
{
  "provisionedCapacity": {
    "mcuCount": 2,
    "workerCount": 3
  }
}
```
*Use 3-4 workers for production - adjust based on actual throughput requirements*

**Worker Sizing Guidelines:**
- **1 worker**: Dev/test environments, < 1 MB/s throughput
- **3-4 workers**: Production, < 10 MB/s throughput per topic

For this guide, we'll use the **dev configuration** with 1 worker.

Create `connector-plugins.json`:

```json
[
  {
    "customPlugin": {
      "customPluginArn": "arn:aws:kafkaconnect:us-east-2:181782414897:custom-plugin/phishing-s3-sink-plugin/xxxx-xxxx-xxxx",
      "revision": 1
    }
  }
]
```

Create `connector-log-delivery.json`:

```json
{
  "workerLogDelivery": {
    "cloudWatchLogs": {
      "enabled": true,
      "logGroup": "/aws/msk-connect/phishing-s3-sink"
    }
  }
}
```

#### Step 7.5c: Create the Connectors

**Create Raw Events Connector:**

```bash
# Create the MSK Connect connector for raw events
aws kafkaconnect create-connector \
  --connector-name phishing-s3-sink-raw-connector \
  --connector-configuration file://s3-sink-connector-raw-config.json \
  --kafka-cluster file://kafka-cluster-config.json \
  --kafka-cluster-client-authentication file://kafka-cluster-auth.json \
  --kafka-cluster-encryption-in-transit file://kafka-cluster-encryption.json \
  --capacity file://connector-capacity-dev.json \
  --kafka-connect-version "2.7.1" \
  --plugins file://connector-plugins.json \
  --service-execution-role-arn "arn:aws:iam::181782414897:role/MSKConnect-S3Sink-Dev-Role" \
  --log-delivery file://connector-log-delivery.json \
  --region us-east-2
```

**Create Enriched Events Connector:**

```bash
# Create the MSK Connect connector for enriched events
aws kafkaconnect create-connector \
  --connector-name phishing-s3-sink-enriched-connector \
  --connector-configuration file://s3-sink-connector-enriched-config.json \
  --kafka-cluster file://kafka-cluster-config.json \
  --kafka-cluster-client-authentication file://kafka-cluster-auth.json \
  --kafka-cluster-encryption-in-transit file://kafka-cluster-encryption.json \
  --capacity file://connector-capacity-dev.json \
  --kafka-connect-version "2.7.1" \
  --plugins file://connector-plugins.json \
  --service-execution-role-arn "arn:aws:iam::181782414897:role/MSKConnect-S3Sink-Dev-Role" \
  --log-delivery file://connector-log-delivery.json \
  --region us-east-2
```

**Note:** For QA/Production environments, change `--capacity file://connector-capacity-dev.json` to use `connector-capacity-qa.json` or `connector-capacity-prod.json` respectively.

**Benefits of File-Based Approach:**
- ✅ Easier to read and maintain
- ✅ No escaping of quotes needed
- ✅ Can be version controlled
- ✅ Reusable for multiple environments
- ✅ Less error-prone than inline JSON
- ✅ Easy to adjust worker counts per environment

**Alternative: Inline JSON Approach (Not Recommended)**

If you prefer embedding JSON directly (not recommended), you would use escaped quotes:

```bash
aws kafkaconnect create-connector \
  --connector-name phishing-s3-sink-connector \
  --connector-configuration file://s3-sink-connector-config.json \
  --kafka-cluster "{\"apacheKafkaCluster\":{\"bootstrapServers\":\"...\"}}" \
  # ... rest of inline parameters
```

### Step 7.6: Verify Connector Status

```bash
# List all connectors
aws kafkaconnect list-connectors --region us-east-2

# Get raw connector details
RAW_CONNECTOR_ARN="arn:aws:kafkaconnect:us-east-2:181782414897:connector/phishing-s3-sink-raw-connector/xxxx-xxxx-xxxx"

aws kafkaconnect describe-connector \
  --connector-arn $RAW_CONNECTOR_ARN \
  --region us-east-2

# Check raw connector state (should be RUNNING)
aws kafkaconnect describe-connector \
  --connector-arn $RAW_CONNECTOR_ARN \
  --region us-east-2 \
  --query 'ConnectorState'

# Get enriched connector details
ENRICHED_CONNECTOR_ARN="arn:aws:kafkaconnect:us-east-2:181782414897:connector/phishing-s3-sink-enriched-connector/xxxx-xxxx-xxxx"

aws kafkaconnect describe-connector \
  --connector-arn $ENRICHED_CONNECTOR_ARN \
  --region us-east-2

# Check enriched connector state (should be RUNNING)
aws kafkaconnect describe-connector \
  --connector-arn $ENRICHED_CONNECTOR_ARN \
  --region us-east-2 \
  --query 'ConnectorState'
```

**Expected Output:**
```
"RUNNING"
```

### Step 7.7: Monitor Connector Logs

```bash
# View CloudWatch logs
aws logs tail /aws/msk-connect/phishing-s3-sink --follow --region us-east-2

# Check for errors
aws logs filter-log-events \
  --log-group-name /aws/msk-connect/phishing-s3-sink \
  --filter-pattern "ERROR" \
  --region us-east-2
```

### Step 7.8: Verify Messages in S3

```bash
# List all phishing events in S3 bucket
aws s3 ls s3://farmers-dev-kafka-events/phishing/ --recursive

# List only raw phishing events
aws s3 ls s3://farmers-dev-kafka-events/phishing/raw/ --recursive

# List only enriched phishing events
aws s3 ls s3://farmers-dev-kafka-events/phishing/enriched/ --recursive

# List all transactions in the bucket
aws s3 ls s3://farmers-dev-kafka-events/ --recursive
```

**Expected directory structure:**
```
s3://farmers-dev-kafka-events/
├── phishing/
│   ├── raw/
│   │   └── year=2026/month=06/day=17/hour=14/
│   │       ├── phishing-raw-events+0+0000000000.json
│   │       ├── phishing-raw-events+0+0000001000.json
│   │       └── phishing-raw-events+1+0000000000.json
│   └── enriched/
│       └── year=2026/month=06/day=17/hour=14/
│           ├── phishing-enriched-events+0+0000000000.json
│           ├── phishing-enriched-events+0+0000001000.json
│           └── phishing-enriched-events+1+0000000000.json
├── xactAnalysisService/
│   ├── raw/
│   │   └── year=2026/month=06/day=17/hour=14/
│   │       ├── xact-raw-events+0+0000000000.json
│   │       └── ...
│   └── enriched/
│       └── year=2026/month=06/day=17/hour=14/
│           ├── xact-enriched-events+0+0000000000.json
│           └── ...
└── msk-connect-plugins/
    └── kafka-connect-s3.zip
```

**Download and view sample files from both topics:**

```bash
# Download a raw phishing event file
aws s3 cp s3://farmers-dev-kafka-events/phishing/raw/year=2026/month=06/day=17/hour=14/phishing-raw-events+0+0000000000.json ./phishing-raw-sample.json

# View raw phishing events
cat phishing-raw-sample.json | jq .

# Download an enriched phishing event file
aws s3 cp s3://farmers-dev-kafka-events/phishing/enriched/year=2026/month=06/day=17/hour=14/phishing-enriched-events+0+0000000000.json ./phishing-enriched-sample.json

# View enriched phishing events
cat phishing-enriched-sample.json | jq .

# Download events from another transaction (example)
aws s3 cp s3://farmers-dev-kafka-events/xactAnalysisService/raw/year=2026/month=06/day=17/hour=14/xact-raw-events+0+0000000000.json ./xact-raw-sample.json
```

**Sample Raw Event Object:**
```json
{
  "eventId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": "PENDING",
  "recipientEmail": "victim@company.com",
  "senderEmail": "fake-admin@phishing-site.com",
  "subject": "Urgent: Account Verification Required",
  "message": "Your account will be suspended...",
  "timestamp": "2026-06-17T14:23:45.123Z"
}
```

**Sample Enriched Event Object:**
```json
{
  "eventId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": "ANALYZED",
  "recipientEmail": "victim@company.com",
  "senderEmail": "fake-admin@phishing-site.com",
  "subject": "Urgent: Account Verification Required",
  "message": "Your account will be suspended...",
  "timestamp": "2026-06-17T14:23:45.123Z",
  "enrichmentTimestamp": "2026-06-17T14:23:46.789Z",
  "threatLevel": "HIGH",
  "phishingIndicators": ["urgent_language", "suspicious_domain", "credential_request"]
}
```

**Count objects by transaction and event type:**
```bash
# Count raw phishing event files
aws s3 ls s3://farmers-dev-kafka-events/phishing/raw/ --recursive | wc -l

# Count enriched phishing event files
aws s3 ls s3://farmers-dev-kafka-events/phishing/enriched/ --recursive | wc -l

# Count all phishing events (raw + enriched)
aws s3 ls s3://farmers-dev-kafka-events/phishing/ --recursive | wc -l

# Count events for another transaction
aws s3 ls s3://farmers-dev-kafka-events/xactAnalysisService/ --recursive | wc -l
```

### Step 7.9: Query S3 Data with Athena (Optional)

Create Athena tables to query phishing events stored in S3. Since both topics are in the same bucket but different directories, create **separate tables** for each:

#### Create Table for Raw Events

```sql
CREATE EXTERNAL TABLE phishing_raw_events (
  eventId string,
  status string,
  recipientEmail string,
  senderEmail string,
  subject string,
  message string,
  timestamp timestamp
)
PARTITIONED BY (
  year int,
  month int,
  day int,
  hour int
)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
LOCATION 's3://farmers-dev-kafka-events/phishing/raw/'
TBLPROPERTIES ('has_encrypted_data'='false');

-- Load partitions
MSCK REPAIR TABLE phishing_raw_events;
```

#### Create Table for Enriched Events

```sql
CREATE EXTERNAL TABLE phishing_enriched_events (
  eventId string,
  status string,
  recipientEmail string,
  senderEmail string,
  subject string,
  message string,
  timestamp timestamp,
  enrichmentTimestamp timestamp,
  enrichmentSource string
)
PARTITIONED BY (
  year int,
  month int,
  day int,
  hour int
)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
LOCATION 's3://farmers-dev-kafka-events/phishing/enriched/'
TBLPROPERTIES ('has_encrypted_data'='false');

-- Load partitions
MSCK REPAIR TABLE phishing_enriched_events;
```

#### Example Queries

**Query raw events from today:**
```sql
SELECT *
FROM phishing_raw_events
WHERE year = 2026
  AND month = 6
  AND day = 17
LIMIT 10;
```

**Query enriched events from today:**
```sql
SELECT *
FROM phishing_enriched_events
WHERE year = 2026
  AND month = 6
  AND day = 17
LIMIT 10;
```

**Compare raw vs enriched event counts:**
```sql
SELECT 
  'raw' AS event_type,
  year, 
  month, 
  day, 
  hour, 
  COUNT(*) as event_count
FROM phishing_raw_events
WHERE year = 2026 AND month = 6
GROUP BY year, month, day, hour

UNION ALL

SELECT 
  'enriched' AS event_type,
  year, 
  month, 
  day, 
  hour, 
  COUNT(*) as event_count
FROM phishing_enriched_events
WHERE year = 2026 AND month = 6
GROUP BY year, month, day, hour

ORDER BY year, month, day, hour DESC, event_type;
```

**Join raw and enriched events to track enrichment:**
```sql
SELECT 
  r.eventId,
  r.recipientEmail,
  r.timestamp AS raw_timestamp,
  e.enrichmentTimestamp,
  TIMESTAMP_DIFF(e.enrichmentTimestamp, r.timestamp, SECOND) AS enrichment_latency_seconds
FROM phishing_raw_events r
LEFT JOIN phishing_enriched_events e
  ON r.eventId = e.eventId
WHERE r.year = 2026 
  AND r.month = 6 
  AND r.day = 17
LIMIT 100;
```

**Find events that were NOT enriched:**
```sql
SELECT r.*
FROM phishing_raw_events r
LEFT JOIN phishing_enriched_events e
  ON r.eventId = e.eventId
WHERE e.eventId IS NULL
  AND r.year = 2026 
  AND r.month = 6 
  AND r.day = 17;
```

### Step 7.10: Troubleshooting MSK Connect

#### Issue: Connector stuck in CREATING state

```bash
# Check connector state
aws kafkaconnect describe-connector \
  --connector-arn $CONNECTOR_ARN \
  --region us-east-2 \
  --query '{State: ConnectorState, Reason: StateDescription.Message}'

# Verify IAM role has correct permissions
aws iam get-role --role-name MSKConnect-S3Sink-Dev-Role
aws iam list-attached-role-policies --role-name MSKConnect-S3Sink-Dev-Role
```

#### Issue: Messages not appearing in S3

```bash
# Check if connector is consuming from topics
aws kafkaconnect describe-connector \
  --connector-arn $CONNECTOR_ARN \
  --region us-east-2

# Check CloudWatch logs for errors
aws logs filter-log-events \
  --log-group-name /aws/msk-connect/phishing-s3-sink \
  --filter-pattern "?ERROR ?WARN ?Exception" \
  --start-time $(date -u -d '1 hour ago' +%s)000 \
  --region us-east-2

# Verify S3 bucket permissions
aws s3api get-bucket-policy --bucket farmers-dev-kafka-events
```

#### Issue: Connector FAILED state

```bash
# Get failure reason
aws kafkaconnect describe-connector \
  --connector-arn $CONNECTOR_ARN \
  --region us-east-2 \
  --query 'StateDescription'

# Delete and recreate connector if needed
aws kafkaconnect delete-connector \
  --connector-arn $CONNECTOR_ARN \
  --region us-east-2

# Wait for deletion, then recreate with corrected configuration
```

#### Issue: LimitExceededException - Worker Quota Exceeded

**Error Message:**
```
creating MSK Connect Connector: operation error KafkaConnect: CreateConnector, 
exceeded maximum number of attempts, 25, https response error StatusCode: 412, 
RequestID: xxxx-xxxx-xxxx, api error LimitExceededException: 
Invalid parameter workerCount: You tried to create a connector with X (max) 
worker instances, but you can create only -Y worker instances before you reach 
the quota of 60 connect worker instances per region, across all connectors.
```

**Root Cause:** AWS MSK Connect has a **60 worker quota per region** across ALL connectors. If you have multiple connectors running (e.g., for different transactions/environments), the total worker count can quickly exceed this limit.

**Solution 1: Audit Current Worker Usage**

Create a PowerShell script to check all connectors:

```powershell
# Audit MSK Connect Workers
$region = "us-east-2"
$connectors = aws kafkaconnect list-connectors --region $region --query 'connectors[*].[connectorArn,connectorName,connectorState]' --output json | ConvertFrom-Json

Write-Host "=== MSK Connect Worker Usage Audit ===" -ForegroundColor Cyan
$totalWorkers = 0

foreach ($connector in $connectors) {
    $arn = $connector[0]
    $name = $connector[1]
    $state = $connector[2]
    
    $details = aws kafkaconnect describe-connector --connector-arn $arn --region $region --query 'capacity.provisionedCapacity' --output json | ConvertFrom-Json
    $workerCount = $details.workerCount
    $totalWorkers += $workerCount
    
    Write-Host "$name : $workerCount workers (State: $state)" -ForegroundColor $(if($state -eq 'RUNNING'){'Green'}else{'Yellow'})
}

Write-Host "`nTotal Workers Used: $totalWorkers / 60 quota" -ForegroundColor $(if($totalWorkers -gt 60){'Red'}else{'Green'})
Write-Host "Available: $(60 - $totalWorkers) workers" -ForegroundColor $(if($totalWorkers -gt 60){'Red'}else{'Green'})
```

**Solution 2: Reduce Workers Per Connector**

Update your `connector-capacity-dev.json` to use fewer workers:

```json
{
  "provisionedCapacity": {
    "mcuCount": 1,
    "workerCount": 1  
  }
}
```

Then update existing connectors:

```bash
# Update connector capacity
aws kafkaconnect update-connector \
  --connector-arn $CONNECTOR_ARN \
  --capacity file://connector-capacity-dev.json \
  --region us-east-2
```

**Solution 3: Delete Unused Connectors**

```bash
# List all connectors
aws kafkaconnect list-connectors --region us-east-2

# Delete old/unused connectors
aws kafkaconnect delete-connector \
  --connector-arn arn:aws:kafkaconnect:us-east-2:181782414897:connector/old-connector-name/xxxx \
  --region us-east-2
```

**Solution 4: Request Quota Increase**

1. Navigate to **AWS Service Quotas Console**
2. Search for "Kafka Connect"
3. Select "Connect worker instances per Region"
4. Click "Request quota increase"
5. Request increase to **120** or **150**
6. Justification example:
   ```
   We are running [X] S3 sink connectors for multi-topic data archival 
   across dev/qa/prod environments. Current quota of 60 workers is 
   insufficient for [Y] connectors. Request increase to [120] to support 
   production workloads.
   ```

**Best Practices to Avoid Quota Issues:**
- ✅ Use 1 worker for dev/test environments
- ✅ Use 2 workers for QA/staging
- ✅ Use 3-4 workers only for high-volume production
- ✅ Delete connectors when environments are decommissioned
- ✅ Monitor total worker usage regularly
- ✅ Consider consolidating topics into fewer connectors where possible

### Step 7.11: Performance Tuning

**For High Throughput:**
```json
{
  "tasks.max": "4",
  "flush.size": "10000",
  "rotate.interval.ms": "300000"
}
```

**For Low Latency (real-time analytics):**
```json
{
  "tasks.max": "2",
  "flush.size": "100",
  "rotate.interval.ms": "30000"
}
```

**For Cost Optimization (larger files):**
```json
{
  "tasks.max": "1",
  "flush.size": "50000",
  "rotate.interval.ms": "600000",
  "s3.part.size": "26214400"
}
```

### Benefits of MSK Connect S3 Sink

✅ **Zero Code** - No application changes needed  
✅ **Automatic Partitioning** - Time-based Hive partitioning for Athena/Glue  
✅ **Managed Service** - AWS handles scaling, failures, retries  
✅ **Cost Effective** - Only pay for connector capacity (MCU hours)  
✅ **Compression** - Automatic GZIP compression for storage savings  
✅ **Exactly-once** - No duplicate messages in S3  
✅ **Monitoring** - CloudWatch metrics and logs out of the box  

---

## Conclusion

You now have a fully functional phishingMessagingApi microservice connected to AWS MSK using IAM authentication and deployed on ROSA. Messages are automatically delivered to S3 for long-term storage via MSK Connect.

**Architecture Summary:**
```
phishingMessagingApi (ROSA)
       ↓ (publishes)
AWS MSK (Kafka)
       ↓ (automatic)
MSK Connect S3 Sink
       ↓ (writes)
S3 Buckets (Environment-Based)
  ├── farmers-dev-kafka-events
  │   ├── phishing/ (raw & enriched)
  │   └── xactAnalysisService/ (raw & enriched)
  ├── farmers-qa-kafka-events
  ├── farmers-perf-kafka-events
  ├── farmers-uat-kafka-events
  └── farmers-prod-kafka-events
       ↓ (query)
Athena / Glue / EMR
```

**Next Steps:**
1. Implement consumer logic to process events in real-time
2. Add message enrichment pipeline
3. Implement dead letter queue (DLQ) handling
4. Add monitoring and alerting with Prometheus/Grafana
5. Configure log aggregation with ELK or CloudWatch
6. Set up Athena queries for compliance reporting
7. Create Glue crawlers for automatic schema discovery

For support, contact the CIG Integration Services team.
