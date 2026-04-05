# CST8917 – Serverless Applications  
## Assignment 2 – Serverless Service Alternatives Report  
## Username - pate1595
---

## Overview
This report compares Microsoft Azure serverless services with equivalent services in AWS and Google Cloud Platform.  
The comparison focuses on features, triggers, integration, monitoring, pricing, and overall strengths and weaknesses.

---

# 1. Azure Functions

## Service Mapping
| Cloud | Service |
|------|--------|
| Azure | Azure Functions |
| AWS | AWS Lambda |
| GCP | Cloud Functions |

## Comparison Table
| Feature | Azure Functions | AWS Lambda | GCP Cloud Functions |
|--------|----------------|------------|---------------------|
| Triggers | HTTP, Timer, Queue, Event Grid | API Gateway, S3, DynamoDB | HTTP, Pub/Sub, Storage |
| Bindings | Built-in input/output bindings | No native bindings | Limited |
| Scaling | Automatic | Automatic | Automatic |
| Languages | C#, JavaScript, Python, Java | Multiple | Multiple |
| Integration | Native Azure services | AWS ecosystem | GCP ecosystem |
| Monitoring | App Insights + Azure Monitor | CloudWatch + X-Ray | Cloud Logging |
| Pricing | Execution + memory + time | Execution + duration | Execution + duration |

## Analysis
Azure Functions is very developer-friendly due to built-in bindings which reduce code complexity. It integrates deeply with Azure services and provides strong monitoring using Application Insights. AWS Lambda is more flexible and supports a wider range of triggers, but requires more setup. GCP Cloud Functions is simple and easy to use but has fewer advanced features compared to Azure and AWS.

## Pricing Insight
- Azure: Free tier plus pay per execution and execution time  
- AWS: Free tier plus cost based on duration and memory  
- GCP: Similar to AWS with free tier  

---

# 2. Durable Functions

## Service Mapping
| Cloud | Service |
|------|--------|
| Azure | Durable Functions |
| AWS | Step Functions |
| GCP | Workflows |

## Comparison Table
| Feature | Durable Functions | AWS Step Functions | GCP Workflows |
|--------|------------------|-------------------|--------------|
| Orchestration | Code-based | Visual plus JSON | YAML-based |
| Fan-out/Fan-in | Yes | Yes | Yes |
| State Management | Built-in | Managed | Managed |
| Integration | Azure Functions | Lambda | Cloud Functions |
| Monitoring | App Insights | CloudWatch | Cloud Logging |

## Analysis
Durable Functions allows orchestration using normal programming code, which is easier for developers. AWS Step Functions is very powerful and provides visual workflows, but can be complex. GCP Workflows is simple but less flexible and has fewer features.

## Strengths and Weaknesses
- Azure: Easy coding model but Azure-dependent  
- AWS: Very powerful but complex  
- GCP: Simple but limited features  

---

# 3. Azure Logic Apps

## Service Mapping
| Cloud | Service |
|------|--------|
| Azure | Logic Apps |
| AWS | Step Functions / EventBridge |
| GCP | Workflows / App Integration |

## Comparison Table
| Feature | Logic Apps | AWS | GCP |
|--------|-----------|-----|-----|
| Visual Designer | Yes | Limited | Limited |
| Connectors | 200 plus connectors | Many | Many |
| Integration | SaaS plus Azure services | AWS services | GCP services |
| Monitoring | Azure Monitor | CloudWatch | Cloud Logging |
| Coding Required | No (low-code) | Partial | Partial |

## Analysis
Logic Apps is very user-friendly and supports low-code development using a visual designer. It is ideal for business workflows and integrations. AWS and GCP alternatives are more developer-focused and require more technical knowledge.

## Use Case
- Automating emails  
- Integrating SaaS apps  
- Workflow automation  

---

# 4. Azure Service Bus

## Service Mapping
| Cloud | Service |
|------|--------|
| Azure | Service Bus |
| AWS | SQS plus SNS |
| GCP | Pub/Sub |

## Comparison Table
| Feature | Service Bus | AWS SQS/SNS | GCP Pub/Sub |
|--------|-------------|-------------|-------------|
| Queues | Yes | Yes | Yes |
| Topics | Yes | Yes | Yes |
| Ordering | Yes (FIFO) | FIFO queues | Limited |
| Delivery | At-least-once | At-least-once | At-least-once |
| Dead-lettering | Yes | Yes | Yes |

## Analysis
Azure Service Bus is enterprise-grade with advanced features like message sessions and dead-letter queues. AWS splits functionality into SQS and SNS which gives flexibility. GCP Pub/Sub is highly scalable but simpler.

## Strengths
- Azure: Advanced messaging features  
- AWS: Flexible architecture  
- GCP: High scalability  

---

# 5. Azure Event Grid

## Service Mapping
| Cloud | Service |
|------|--------|
| Azure | Event Grid |
| AWS | EventBridge |
| GCP | Eventarc |

## Comparison Table
| Feature | Event Grid | EventBridge | Eventarc |
|--------|------------|-------------|----------|
| Event Routing | Yes | Yes | Yes |
| Filtering | Advanced filtering | Advanced | Basic |
| Latency | Low | Low | Low |
| Integration | Azure services | AWS services | GCP services |

## Analysis
Event Grid is lightweight and optimized for event-driven architectures. AWS EventBridge provides more advanced routing and integration features. GCP Eventarc is simpler and still evolving.

## Use Case
- Microservices communication  
- Event-driven apps  
- Real-time notifications  

---

# 6. Azure Event Hubs

## Service Mapping
| Cloud | Service |
|------|--------|
| Azure | Event Hubs |
| AWS | Kinesis |
| GCP | Pub/Sub |

## Comparison Table
| Feature | Event Hubs | AWS Kinesis | GCP Pub/Sub |
|--------|------------|-------------|-------------|
| Streaming | Yes | Yes | Yes |
| Throughput | High | High | High |
| Partitioning | Yes | Yes | Yes |
| Retention | Configurable | Configurable | Limited |
| Use Case | Big data streaming | Real-time analytics | Messaging and streaming |

## Analysis
Event Hubs and Kinesis are very similar in terms of real-time streaming and big data processing. GCP Pub/Sub is easier to use but provides less control over streaming pipelines.

## Strengths and Weaknesses
- Azure: Strong integration with analytics tools  
- AWS: Very powerful streaming platform  
- GCP: Simple but less configurable  

---

# Final Conclusion

- Azure is best for developer productivity and integration  
- AWS is best for flexibility and enterprise scale  
- GCP is best for simplicity and ease of use  

Each cloud platform provides strong serverless capabilities, and the choice depends on project requirements.

---

# References

- Azure Functions: https://learn.microsoft.com/en-us/azure/azure-functions/  
- Durable Functions: https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview  
- Azure Logic Apps: https://learn.microsoft.com/en-us/azure/logic-apps/  
- Azure Service Bus: https://learn.microsoft.com/en-us/azure/service-bus-messaging/  
- Azure Event Grid: https://learn.microsoft.com/en-us/azure/event-grid/  
- Azure Event Hubs: https://learn.microsoft.com/en-us/azure/event-hubs/  

- AWS Lambda: https://docs.aws.amazon.com/lambda/  
- AWS Step Functions: https://docs.aws.amazon.com/step-functions/  
- Amazon SQS: https://docs.aws.amazon.com/sqs/  
- Amazon SNS: https://docs.aws.amazon.com/sns/  
- Amazon EventBridge: https://docs.aws.amazon.com/eventbridge/  
- Amazon Kinesis: https://docs.aws.amazon.com/kinesis/  

- Google Cloud Functions: https://cloud.google.com/functions/docs  
- Google Workflows: https://cloud.google.com/workflows/docs  
- Google Pub/Sub: https://cloud.google.com/pubsub/docs  
- Google Eventarc: https://cloud.google.com/eventarc/docs  
