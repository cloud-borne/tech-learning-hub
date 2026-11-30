---
title:  Using IAM roles with RedHat OpenShift
subtitle: How ROSA pods use IAM roles to access AWS services

# Summary for listings and search engines
summary: A step-by-step guide to how a ROSA pod gets temporary AWS credentials through IRSA and uses them to call AWS services.

# Link this post with a project
projects: []

# Date published
date: "2025-09-11T00:00:00Z"

toc: true

# Date updated
lastmod: "2025-09-11T00:00:00Z"

# Is this an unpublished draft?
draft: false

# Show this page in the Featured widget?
featured: false

# Featured image
# Place an image named `featured.jpg/png` in this page's folder and customize its options here.
image:
  caption:
  focal_point: "Center"
  placement: 1
  preview_only: false

authors:
- admin

tags:
- IAM
- S3
- AWS
- ROSA

categories:

---

<!--more-->

### Overview

A pod on RedHat OpenShift can call AWS APIs without any stored access keys. The pod's Kubernetes ServiceAccount is mapped to an AWS IAM role, and the AWS SDK exchanges a short-lived OIDC token for temporary credentials from AWS STS. This is commonly called ```IRSA``` (IAM Roles for Service Accounts).

The mechanism is the same for every AWS service. Whether the application calls **DynamoDB**, **SQS**, **S3**, or **Amazon MSK** (Kafka), only two things change: the **permissions policy** attached to the role and the client library that talks to the service.

### Components

| Component | Role in the flow |
| --- | --- |
| ServiceAccount | Kubernetes identity for the pod. Its `eks.amazonaws.com/role-arn` annotation names the IAM role to assume. |
| Pod identity webhook | Included with ROSA STS clusters. Mutates pods that use an annotated ServiceAccount. |
| Application pod | Runs the app and an AWS SDK. Receives the injected environment variables and token volume. |
| AWS STS | Validates the token and issues temporary credentials through `AssumeRoleWithWebIdentity`. |
| IAM OIDC provider | Registered in your AWS account. Represents the ROSA cluster's service account issuer. |
| IAM role | Has a **trust policy** (who may assume it) and a **permissions policy** (what it may do). |
| Target AWS service | DynamoDB, SQS, S3, MSK, or any service that authorizes requests with IAM. |

### IRSA Component Flow

Solid arrows are the numbered steps in execution order. The dotted arrows are one-time configuration that exists before the pod starts.

```mermaid
graph TD
  SA["ServiceAccount with role ARN annotation"]
  Webhook["Pod identity webhook"]
  Pod["Application pod with AWS SDK"]
  STS["AWS STS"]
  OIDC["IAM OIDC provider"]
  Role["IAM role: trust policy and permissions policy"]
  Target["Target AWS service: DynamoDB, SQS, S3, MSK"]

  Pod -->|"1. Pod created with serviceAccountName"| Webhook
  Webhook -->|"2. Inject role ARN, token path, and token volume"| Pod
  Pod -->|"3. SDK calls AssumeRoleWithWebIdentity with token"| STS
  STS -->|"4. Verify token signature and audience"| OIDC
  STS -->|"5. Check trust policy for ServiceAccount"| Role
  STS -->|"6. Return temporary credentials"| Pod
  Pod -->|"7. Call service with signed request"| Target
  Target -->|"8. Authorize with role permissions policy"| Role
  SA -.->|"role ARN annotation"| Webhook
  SA -.->|"names the role"| Role

```

---

### What Happens at Each Step?

1. **Pod creation:** You deploy a pod whose `serviceAccountName` points to the annotated ServiceAccount. The request passes through the pod identity webhook.
2. **Pod mutation:** The webhook reads the `eks.amazonaws.com/role-arn` annotation and injects, without any change to your Deployment:
   * `AWS_ROLE_ARN`: the ARN of the role to assume
   * `AWS_WEB_IDENTITY_TOKEN_FILE`: `/var/run/secrets/eks.amazonaws.com/serviceaccount/token`
   * an `aws-iam-token` projected volume that holds the OIDC token, bound to the `sts.amazonaws.com` audience
3. **Role request:** The AWS SDK finds those values through its web identity credential provider and calls STS `AssumeRoleWithWebIdentity`, sending the token and the role ARN.
4. **Token validation:** STS checks the token against the IAM OIDC provider: valid signature, expected audience, not expired, and an issuer that matches the provider URL.
5. **Trust check:** STS evaluates the role's trust policy. The token's `sub` claim (`system:serviceaccount:<namespace>:<serviceaccount>`) must be in scope of the policy.
6. **Temporary credentials:** STS returns temporary credentials (access key ID, secret access key, session token). The SDK refreshes them before they expire.
7. **Signed request:** The application calls the target service. The SDK signs the request with the temporary credentials (SigV4), or the service's client library uses them to authenticate.
8. **Authorization:** The service evaluates the role's **permissions policy**. The request succeeds only if the action and resource are allowed.

> Steps 3 to 6 are identical for every service. Getting credentials (steps 1 to 6) is separate from being allowed to use a service (step 8). A pod can obtain credentials successfully and still get `AccessDenied` from the service.

### One-Time Setup

The setup is also the same for every service. These steps follow the [Red Hat documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws_classic_architecture/4/html/authentication_and_authorization/assuming-an-aws-iam-role-for-a-service-account) and use placeholders for your own values.

{{% stepper %}}
<div class="step">

#### Step 1: Find the cluster's OIDC provider

ROSA with STS creates the OIDC provider at install time and uses it as the service account issuer.

```bash
oc get authentication.config.openshift.io cluster -o jsonpath='{.spec.serviceAccountIssuer}'
```

Remove the `https://` prefix to get `<OIDC_PROVIDER>`. The provider ARN is `arn:aws:iam::<ACCOUNT_ID>:oidc-provider/<OIDC_PROVIDER>`. You can also read it with `rosa describe cluster`.

</div>
<div class="step">

#### Step 2: Create the role with a trust policy

The trust policy limits the role to one namespace and ServiceAccount.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/<OIDC_PROVIDER>"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "<OIDC_PROVIDER>:sub": "system:serviceaccount:<namespace>:<serviceaccount>"
        }
      }
    }
  ]
}
```

```bash
aws iam create-role \
  --role-name <role_name> \
  --assume-role-policy-document file://trust-policy.json
```

To allow any ServiceAccount in a namespace, use `system:serviceaccount:<namespace>:*` and change `StringEquals` to `StringLike`.

</div>
<div class="step">

#### Step 3: Attach the permissions policy

This is the **only part that depends on the target service**. Grant the minimum actions on the specific resources.

```bash
aws iam create-policy \
  --policy-name <policy_name> \
  --policy-document file://permissions-policy.json

aws iam attach-role-policy \
  --role-name <role_name> \
  --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/<policy_name>
```

</div>
<div class="step">

#### Step 4: Create the annotated ServiceAccount

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: <serviceaccount>
  namespace: <namespace>
  annotations:
    eks.amazonaws.com/role-arn: "arn:aws:iam::<ACCOUNT_ID>:role/<role_name>"
```

The annotation key is `eks.amazonaws.com/role-arn` even on ROSA, because the pod identity webhook uses the same convention as Amazon EKS.

</div>
<div class="step">

#### Step 5: Run the pod with that ServiceAccount

```yaml
spec:
  template:
    spec:
      serviceAccountName: <serviceaccount>
```

The ServiceAccount and the pod must be in the same namespace. Pods created before the annotation existed need a restart to be mutated.

</div>
<div class="step">

#### Step 6: Verify the identity

```bash
oc describe pod <pod_name> -n <namespace>
# Look for AWS_ROLE_ARN, AWS_WEB_IDENTITY_TOKEN_FILE and the aws-iam-token volume

oc exec -it <pod_name> -n <namespace> -- aws sts get-caller-identity
```

`get-caller-identity` should return an assumed-role ARN for your role. It needs the AWS CLI in the image, so use a debug image if your application image does not include it.

</div>
{{% /stepper %}}

### What Changes Per Service

Only the permissions policy and the client details differ. The trust policy, ServiceAccount, and token flow stay exactly the same.

| Service | Example permissions policy actions | Also needed |
| --- | --- | --- |
| DynamoDB | `dynamodb:GetItem`, `dynamodb:PutItem` on the table ARN | Network path to DynamoDB, such as a VPC gateway endpoint |
| SQS | `sqs:SendMessage`, `sqs:ReceiveMessage` on the queue ARN | Network path to SQS |
| S3 | `s3:GetObject`, `s3:PutObject` on `bucket/*` | A bucket policy if the bucket is in another account |
| Amazon MSK | `kafka-cluster:Connect`, `WriteData`, `ReadData` on cluster, topic, and group ARNs | IAM access control enabled on the cluster, port 9098 reachable, and the MSK IAM auth library |

### Case Study: A Spring Boot API Producing to Amazon MSK

The same pattern was used for a Spring Boot microservice on ROSA that publishes to a Kafka topic on MSK with IAM access control. Nothing about the credential flow is Kafka specific.

**Permissions policy (Step 3).** Kafka permissions are scoped to the cluster, its topics, and its consumer groups:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kafka-cluster:Connect",
        "kafka-cluster:DescribeCluster",
        "kafka-cluster:WriteDataIdempotently"
      ],
      "Resource": "arn:aws:kafka:<region>:<ACCOUNT_ID>:cluster/<cluster_name>/<cluster_uuid>"
    },
    {
      "Effect": "Allow",
      "Action": [
        "kafka-cluster:DescribeTopic",
        "kafka-cluster:WriteData",
        "kafka-cluster:ReadData"
      ],
      "Resource": "arn:aws:kafka:<region>:<ACCOUNT_ID>:topic/<cluster_name>/<cluster_uuid>/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "kafka-cluster:DescribeGroup",
        "kafka-cluster:AlterGroup"
      ],
      "Resource": "arn:aws:kafka:<region>:<ACCOUNT_ID>:group/<cluster_name>/<cluster_uuid>/*"
    }
  ]
}
```

**Client configuration (step 7).** The `aws-msk-iam-auth` library signs the Kafka SASL handshake with the credentials the SDK obtained, so the application stores no keys:

```yaml
spring:
  kafka:
    properties:
      security.protocol: SASL_SSL
      sasl.mechanism: AWS_MSK_IAM
      sasl.jaas.config: software.amazon.msk.auth.iam.IAMLoginModule required;
      sasl.client.callback.handler.class: software.amazon.msk.auth.iam.IAMClientCallbackHandler
```

**Network access.** IAM is only half of the connection. The MSK security group must allow inbound TCP **9098** (the IAM authentication port) from the ROSA worker nodes. Without it the producer fails with `TimeoutException: Topic ... not present in metadata` even though the IAM setup is correct.

### Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `AWS_ROLE_ARN` is missing in the pod | The ServiceAccount is not annotated, the pod uses a different ServiceAccount or namespace, or the pod was created before the annotation. Restart the pod. |
| `AccessDenied` on `AssumeRoleWithWebIdentity` | The trust policy `sub` does not match `system:serviceaccount:<namespace>:<serviceaccount>`, or the OIDC provider ARN is wrong. |
| `AccessDenied` from the target service | Credentials were issued, but the permissions policy lacks the action or resource. |
| Timeouts connecting to the service | A network problem, not IAM. Check security groups, routes, and VPC endpoints. Test with `nc -zv <host> <port>` from the pod. |

### Security Notes

* Prefer **least privilege**: list specific actions and resource ARNs instead of broad wildcards.
* One shared ServiceAccount and role per environment is simple to operate, but every workload using it gets the same access. Use a role per workload where the blast radius matters.
* Never put access keys in environment variables, ConfigMaps, or images. IRSA exists to remove them.
* Enable CloudTrail to audit `AssumeRoleWithWebIdentity` calls and service access.

---

### Official Documentation References

For the identity and credential flow in this guide, see:

* **Red Hat OpenShift Service on AWS:** [Assuming an AWS IAM role for a service account](https://docs.redhat.com/en/documentation/red_hat_openshift_service_on_aws_classic_architecture/4/html/authentication_and_authorization/assuming-an-aws-iam-role-for-a-service-account) describes the pod identity webhook workflow and setup procedure.
* **Amazon MSK:** [IAM access control](https://docs.aws.amazon.com/msk/latest/developerguide/iam-access-control.html) explains the `kafka-cluster` actions and resources.
* **AWS STS API Reference:** [AssumeRoleWithWebIdentity](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html) describes the role-assumption request and response.
* **AWS IAM Documentation:** [OIDC federation and web identity](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) explains how IAM trusts an external OIDC identity provider.
* **Amazon EKS Documentation:** [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) explains the general IRSA token and role association model.
* **Amazon DynamoDB Documentation:** [Using IAM identity-based policies](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/security_iam_id-based-policy-examples.html) provides examples of permissions for DynamoDB actions and resources.