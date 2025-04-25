### **Documentation for the OpenAPI Specification Format**

## **General Structure**

This documentation describes the format of the OpenAPI specification used in your system, including all supported broker types, path structures, and extensions. The documentation is based on test cases from the provided code and includes practical examples of usage.

The specification must be in YAML/JSON format and include the following mandatory elements (YAML is used as an example here):

```yaml
openapi: 3.0.0
info:
  title: Service Name
  version: Service Version
```

---

### **Main Sections**

### **1. Paths**

Defines the paths and endpoints of the service. The path format depends on the type of broker:

#### **Kafka**

```yaml
/kafka/{group}/{topic}/{event}:
  post:
    responses:
      '200':
        description: OK
```

- `group` - Consumer group (optional, specific to Kafka).
- `topic` - Topic name.
- `event` - Event name (must be defined in the `components` section).

#### **JMS**

```yaml
/jms/{topic}/{event}:
  post:
    responses:
      '200':
        description: OK
```

#### **RabbitMQ**

```yaml
/rabbitmq/{topic}/{event}:
  post:
    responses:
      '200':
        description: OK
```

---

### **2. Components**

The `components` section contains descriptions of event schemas:

```yaml
components:
  schemas:
    EventName:
      type: object
      x-incoming:
        topics: [topic1, topic2]
      x-outgoing:
        topics: [topic3, topic4]
```

---

### **Extensions for Schema (Extensions)**

#### **x-incoming**

Defines incoming topics for an event:

```yaml
x-incoming:
  topics: [topic_name1, topic_name2]
```

The topic must be defined in the `paths` section.

#### **x-outgoing**

Defines outgoing topics for an event:

```yaml
x-outgoing:
  topics: [topic_name1, topic_name2]
```

Or in JSON format (same behavior applies to YAML):

```json
"x-outgoing": {
  "topics": [
    {
      "name": "rabbitmq/topicOutRabbitMQ",
      "tags": ["commonOutgoingTag", "service2"]
    },
    {
      "name": "rabbitmq/rabbitService2",
      "tags": ["commonOutgoingTag", "rabbitService2"]
    }
  ]
}
```

---

### **Features and Limitations**

1. Each event must have a unique name within the specification.

2. Supported broker types:
   - **KAFKA**
   - **JMS**
   - **RABBITMQ**

3. For **Kafka**, specifying a consumer group in the path is optional.

4. Events can be both incoming (`x-incoming`) and outgoing (`x-outgoing`) simultaneously.

---

### **Examples**

#### **Simple Service with One Event**

```yaml
openapi: 3.0.0
info:
  title: Test Service
  version: 1.0.0
paths:
  /kafka/group1/topic1/Event1:
    post:
      responses:
        '200':
          description: OK
components:
  schemas:
    Event1:
      type: object
      x-incoming:
        topics: [topic1]
```

---

#### **Service with Multiple Brokers**

```yaml
openapi: 3.0.0
info:
  title: Complex Service
  version: 1.0.0
paths:
  /kafka/group1/topicA/EventA:
    post:
      responses:
        '200':
          description: OK
  /jms/topicB/EventB:
    post:
      responses:
        '200':
          description: OK
components:
  schemas:
    EventA:
      type: object
      x-incoming:
        topics: [topicA]
    EventB:
      type: object
      x-incoming:
        topics: [topicB]
      x-outgoing:
        topics: [topicA]
```

---

### **Key Notes**

- The `x-incoming` and `x-outgoing` extensions allow you to define the relationships between events and topics explicitly.
- Tags in `x-outgoing` can be used for filtering or categorizing outgoing topics.
- The OpenAPI structure ensures compatibility with tools like Swagger UI or Redoc for interactive API documentation.

This documentation provides a clear and comprehensive guide for defining services and their interactions using the OpenAPI specification in your system.