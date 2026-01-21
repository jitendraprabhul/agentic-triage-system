# Data Flow Diagrams - Agentic Triage System

## 1. Overview

This document describes the complete data flow through the Agentic Triage System, from ticket creation to resolution.

---

## 2. High-Level Data Flow

```
┌─────────────┐
│   Customer  │
│  (Reporter) │
└──────┬──────┘
       │ 1. Submit Ticket
       ▼
┌─────────────────────────────────────────────────────────────┐
│                      Ingestion Layer                        │
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐         │
│  │Email │  │  API │  │ Slack│  │  Web │  │Webhook│         │
│  └───┬──┘  └───┬──┘  └───┬──┘  └───┬──┘  └───┬──┘         │
└──────┼─────────┼─────────┼─────────┼─────────┼─────────────┘
       │         │         │         │         │
       └─────────┴─────────┴─────────┴─────────┘
                         │ 2. Normalize
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                     API Gateway                             │
│  [Auth] → [Validation] → [Rate Limit] → [Route]            │
└─────────────────────┬───────────────────────────────────────┘
                      │ 3. Create Ticket
                      ▼
┌─────────────────────────────────────────────────────────────┐
│              Ticket Management Service                      │
│  • Generate Ticket Number                                   │
│  • Store in PostgreSQL                                      │
│  • Create Timeline Event                                    │
└─────────────────────┬───────────────────────────────────────┘
                      │ 4. Emit Event
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                   Event Bus (Kafka)                         │
│         Topic: ticket.created                               │
└─────────┬───────────────────────────────────────────────────┘
          │
          ├─────────────────┬──────────────────┬──────────────┐
          │ 5a. Process     │ 5b. Notify       │ 5c. Audit    │
          ▼                 ▼                  ▼              │
┌──────────────────┐ ┌─────────────────┐ ┌──────────────┐   │
│ Agent            │ │  Notification   │ │   Audit      │   │
│ Orchestrator     │ │  Service        │ │   Service    │   │
└──────┬───────────┘ └─────────────────┘ └──────────────┘   │
       │ 6. Dispatch Agents                                   │
       ▼                                                      │
┌──────────────────────────────────────────────────────┐     │
│              AI Agent Processing                     │     │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐             │     │
│  │Classify │→ │Priority │→ │ Router  │             │     │
│  └─────────┘  └─────────┘  └─────────┘             │     │
│  ┌─────────┐  ┌─────────┐                          │     │
│  │Sentiment│  │Resolution│                          │     │
│  └─────────┘  └─────────┘                          │     │
└──────┬───────────────────────────────────────────────┘     │
       │ 7. Agent Results                                    │
       ▼                                                     │
┌──────────────────────────────────────────────────────┐     │
│         Update Ticket with AI Insights               │     │
│  • Category, Priority, Assignment                    │     │
│  • Resolution Suggestions                            │     │
└──────┬───────────────────────────────────────────────┘     │
       │ 8. Notify Assignee                                  │
       ▼                                                     │
┌──────────────────────────────────────────────────────┐     │
│              Assigned Agent                          │     │
│           (Human Worker)                             │     │
└──────┬───────────────────────────────────────────────┘     │
       │ 9. Work on Ticket                                   │
       ▼                                                     │
┌──────────────────────────────────────────────────────┐     │
│            Ticket Resolution                         │     │
│  • Add Comments                                      │     │
│  • Update Status                                     │     │
│  • Close Ticket                                      │     │
└──────┬───────────────────────────────────────────────┘     │
       │ 10. Notify Customer                                 │
       ▼                                                     │
┌──────────────────────────────────────────────────────┐     │
│              Customer                                │     │
│          (Receives Resolution)                       │     │
└──────────────────────────────────────────────────────┘     │
       │ 11. Feedback                                        │
       ▼                                                     │
┌──────────────────────────────────────────────────────┐     │
│         Analytics & Learning                         │     │
│  • Update Metrics                                    │ ◄───┘
│  • Retrain Models                                    │
│  • Generate Insights                                 │
└──────────────────────────────────────────────────────┘
```

---

## 3. Detailed Sequence Diagrams

### 3.1 Ticket Creation Flow

```
Actor: Customer
Gateway: API Gateway
Service: Ticket Service
DB: PostgreSQL
Cache: Redis
Queue: Kafka
Orchestrator: Agent Orchestrator

Customer → Gateway: POST /api/v1/tickets
activate Gateway

Gateway → Gateway: Validate JWT
Gateway → Gateway: Check Rate Limit
Gateway → Gateway: Validate Payload

Gateway → Service: createTicket(dto)
activate Service

Service → DB: BEGIN TRANSACTION

Service → DB: INSERT INTO users (if new reporter)
DB → Service: user_id

Service → Service: generateTicketNumber()
Service → Cache: INCR ticket:counter:2026
Cache → Service: counter value

Service → DB: INSERT INTO tickets
DB → Service: ticket_id

Service → DB: INSERT INTO ticket_timeline
Service → DB: INSERT INTO attachments (if any)

Service → DB: COMMIT TRANSACTION
DB → Service: success

Service → Cache: SET ticket:{id} (TTL: 5min)

Service → Queue: PUBLISH ticket.created event
activate Queue
Queue → Service: ack
deactivate Queue

Service → Gateway: ticket object (201 Created)
deactivate Service

Gateway → Customer: JSON response
deactivate Gateway

Note: Async processing starts here

Queue → Orchestrator: CONSUME ticket.created
activate Orchestrator

Orchestrator → Orchestrator: Create agent tasks
Orchestrator → Queue: PUBLISH agent tasks
deactivate Orchestrator
```

### 3.2 AI Agent Processing Flow

```
Orchestrator: Agent Orchestrator
Queue: Task Queue (Bull)
ClassifyAgent: Classifier Agent
MLService: ML Service
DB: PostgreSQL
Cache: Redis

Orchestrator → Queue: enqueue(classify_task)

Queue → ClassifyAgent: process(ticket_id)
activate ClassifyAgent

ClassifyAgent → DB: SELECT ticket WHERE id = ?
DB → ClassifyAgent: ticket data

ClassifyAgent → MLService: POST /predict/classify
activate MLService

MLService → Cache: GET classify:{text_hash}
Cache → MLService: null (cache miss)

MLService → MLService: preprocess_text()
MLService → MLService: model.predict()

MLService → Cache: SET classify:{text_hash} (TTL: 1hr)

MLService → ClassifyAgent: {category, confidence}
deactivate MLService

ClassifyAgent → DB: UPDATE tickets SET category = ?
DB → ClassifyAgent: success

ClassifyAgent → Queue: PUBLISH agent.completed
deactivate ClassifyAgent

Note: Priority Agent waits for Classifier

Queue → PriorityAgent: process(ticket_id)
activate PriorityAgent

PriorityAgent → DB: SELECT ticket with category
DB → PriorityAgent: ticket data

PriorityAgent → PriorityAgent: apply_rules()
PriorityAgent → MLService: POST /predict/priority
MLService → PriorityAgent: priority_score

PriorityAgent → PriorityAgent: combine_scores()

PriorityAgent → DB: UPDATE tickets SET priority = ?
DB → PriorityAgent: success

PriorityAgent → Queue: PUBLISH agent.completed
deactivate PriorityAgent

Note: Router Agent waits for Priority

Queue → RouterAgent: process(ticket_id)
activate RouterAgent

RouterAgent → DB: SELECT ticket, teams, users
DB → RouterAgent: data

RouterAgent → RouterAgent: score_teams()
RouterAgent → RouterAgent: select_best_agent()

RouterAgent → DB: UPDATE tickets SET assignee_id = ?
DB → RouterAgent: success

RouterAgent → Queue: PUBLISH ticket.assigned
deactivate RouterAgent

Queue → NotificationService: CONSUME ticket.assigned
activate NotificationService

NotificationService → NotificationService: render_template()
NotificationService → NotificationService: send_email()
NotificationService → NotificationService: send_slack()

deactivate NotificationService
```

### 3.3 Ticket Update Flow

```
Agent: Assigned Agent (Human)
Gateway: API Gateway
Service: Ticket Service
DB: PostgreSQL
Cache: Redis
Queue: Kafka

Agent → Gateway: PATCH /api/v1/tickets/{id}
activate Gateway

Gateway → Service: updateTicket(id, dto)
activate Service

Service → DB: SELECT ticket WHERE id = ?
DB → Service: existing_ticket

Service → DB: UPDATE tickets SET status = ?
DB → Service: success

Service → Service: detectChanges()

Service → DB: INSERT INTO ticket_timeline
DB → Service: success

Service → Cache: DEL ticket:{id}

Service → Queue: PUBLISH ticket.status_changed
activate Queue
Queue → Service: ack
deactivate Queue

Service → Gateway: updated_ticket
deactivate Service

Gateway → Agent: 200 OK
deactivate Gateway

Queue → NotificationService: CONSUME ticket.status_changed
activate NotificationService

NotificationService → DB: SELECT ticket, reporter
NotificationService → NotificationService: send_notification()

deactivate NotificationService

Queue → AnalyticsService: CONSUME ticket.status_changed
activate AnalyticsService

AnalyticsService → AnalyticsService: update_metrics()
AnalyticsService → ClickHouse: INSERT INTO ticket_events

deactivate AnalyticsService
```

### 3.4 Comment Addition Flow

```
User: User (Agent or Customer)
Gateway: API Gateway
Service: Ticket Service
DB: PostgreSQL
Cache: Redis
Queue: Kafka
AI: AI Service

User → Gateway: POST /api/v1/tickets/{id}/comments
activate Gateway

Gateway → Service: addComment(ticketId, dto)
activate Service

Service → DB: BEGIN TRANSACTION

Service → DB: SELECT ticket WHERE id = ?
DB → Service: ticket

Service → DB: INSERT INTO comments
DB → Service: comment_id

Service → DB: UPDATE tickets SET updated_at = NOW()

Service → DB: INSERT INTO ticket_timeline

Service → DB: COMMIT
DB → Service: success

Service → Cache: DEL ticket:{id}:comments

Service → Queue: PUBLISH ticket.comment_added
activate Queue
Queue → Service: ack
deactivate Queue

Service → Gateway: comment object
deactivate Service

Gateway → User: 201 Created
deactivate Gateway

Note: Async AI processing

Queue → AI: CONSUME ticket.comment_added
activate AI

AI → MLService: analyze_sentiment(comment)
MLService → AI: sentiment_result

alt if sentiment is negative
  AI → Queue: PUBLISH ticket.escalation_needed
end

deactivate AI
```

---

## 4. Data Storage Flow

### 4.1 Write Path

```
┌──────────────┐
│   Client     │
└──────┬───────┘
       │ 1. Write Request
       ▼
┌──────────────────┐
│   Application    │
│     Server       │
└──────┬───────────┘
       │ 2. Write
       ├─────────────────────┬──────────────────┐
       ▼                     ▼                  ▼
┌──────────────┐      ┌──────────────┐  ┌──────────────┐
│  PostgreSQL  │      │    Redis     │  │    Kafka     │
│  (Primary)   │      │   (Cache)    │  │  (Events)    │
└──────┬───────┘      └──────────────┘  └──────┬───────┘
       │ 3. Replicate                           │
       ▼                                        │ 4. Consume
┌──────────────┐                               ▼
│  PostgreSQL  │                        ┌──────────────┐
│  (Replica)   │                        │  ClickHouse  │
└──────────────┘                        │ (Analytics)  │
                                        └──────────────┘
```

### 4.2 Read Path

```
┌──────────────┐
│   Client     │
└──────┬───────┘
       │ 1. Read Request
       ▼
┌──────────────────┐
│   Application    │
│     Server       │
└──────┬───────────┘
       │ 2. Check Cache
       ▼
┌──────────────────┐
│      Redis       │
└──────┬───────────┘
       │
       ├─── Cache Hit ────→ Return Data
       │
       └─── Cache Miss
              │ 3. Read from DB
              ▼
       ┌──────────────┐
       │  PostgreSQL  │
       │  (Replica)   │
       └──────┬───────┘
              │ 4. Populate Cache
              ▼
       ┌──────────────┐
       │    Redis     │
       └──────┬───────┘
              │ 5. Return Data
              ▼
       ┌──────────────┐
       │    Client    │
       └──────────────┘
```

---

## 5. Event-Driven Architecture Flow

### 5.1 Event Types

```typescript
// Domain Events

interface TicketCreatedEvent {
  type: 'ticket.created';
  timestamp: string;
  payload: {
    ticketId: string;
    ticket: Ticket;
    reporter: User;
  };
}

interface TicketAssignedEvent {
  type: 'ticket.assigned';
  timestamp: string;
  payload: {
    ticketId: string;
    assigneeId: string;
    teamId: string;
    assignedBy: string;
  };
}

interface TicketStatusChangedEvent {
  type: 'ticket.status_changed';
  timestamp: string;
  payload: {
    ticketId: string;
    oldStatus: Status;
    newStatus: Status;
    changedBy: string;
  };
}

interface AgentTaskCompletedEvent {
  type: 'agent.task_completed';
  timestamp: string;
  payload: {
    taskId: string;
    agentType: string;
    ticketId: string;
    result: AgentResult;
  };
}

interface SLABreachedEvent {
  type: 'sla.breached';
  timestamp: string;
  payload: {
    ticketId: string;
    breachType: 'response' | 'resolution';
    deadline: string;
  };
}
```

### 5.2 Event Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    Event Producers                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Ticket     │  │    Agent     │  │     SLA      │      │
│  │   Service    │  │ Orchestrator │  │   Monitor    │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
└─────────┼──────────────────┼──────────────────┼─────────────┘
          │                  │                  │
          └──────────────────┴──────────────────┘
                             │
                             ▼
          ┌─────────────────────────────────────┐
          │         Apache Kafka                │
          │  ┌────────────────────────────────┐ │
          │  │  ticket.created               │ │
          │  │  ticket.updated               │ │
          │  │  ticket.assigned              │ │
          │  │  ticket.comment_added         │ │
          │  │  agent.task_completed         │ │
          │  │  sla.breached                 │ │
          │  └────────────────────────────────┘ │
          └─────────┬───────────────────────────┘
                    │
       ┌────────────┼────────────┬──────────────┐
       │            │            │              │
       ▼            ▼            ▼              ▼
┌─────────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐
│   Agent     │ │Notification│Analytics│ │   Audit     │
│Orchestrator │ │  Service │ │ Service │ │   Service   │
└─────────────┘ └─────────┘ └─────────┘ └─────────────┘
```

---

## 6. API Request/Response Flow

### 6.1 Successful Request Flow

```
Client → Load Balancer → API Gateway → Service → Database

1. Client sends HTTPS request
   └─ TLS 1.3 handshake
   └─ HTTP/2 multiplexing

2. Load Balancer
   └─ Round-robin routing
   └─ Health check validation
   └─ SSL termination

3. API Gateway
   └─ Authentication (JWT validation)
   └─ Authorization (RBAC check)
   └─ Rate limiting (token bucket)
   └─ Request validation (JSON schema)
   └─ Request transformation
   └─ Correlation ID injection

4. Service Layer
   └─ Business logic execution
   └─ Cache check (Redis)
   └─ Database query (if cache miss)
   └─ Event emission (Kafka)
   └─ Response formatting

5. Database
   └─ Connection pool
   └─ Query execution
   └─ Transaction management
   └─ Result set return

Response flows back through the same layers
```

### 6.2 Error Handling Flow

```
Service encounters error
       │
       ├─ Operational Error (expected)
       │  └─ Return appropriate HTTP status
       │     └─ 400: Bad Request
       │     └─ 401: Unauthorized
       │     └─ 403: Forbidden
       │     └─ 404: Not Found
       │     └─ 409: Conflict
       │
       └─ System Error (unexpected)
          └─ Log error with context
          └─ Emit error metric
          └─ Return 500: Internal Server Error
          └─ Trigger alert (if critical)
          └─ Circuit breaker (if repeated)
```

---

## 7. ML Model Inference Flow

```
┌──────────────┐
│   Service    │
│  (Node.js)   │
└──────┬───────┘
       │ 1. Inference Request (HTTP)
       ▼
┌─────────────────────────────────────┐
│       ML Service (Python)           │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  2. Check Cache (Redis)      │  │
│  └──────┬───────────────────────┘  │
│         │                           │
│         ├─ Hit → Return cached      │
│         │                           │
│         └─ Miss                     │
│            │                        │
│  ┌─────────▼──────────────────┐    │
│  │  3. Preprocess Input       │    │
│  │   - Tokenization           │    │
│  │   - Normalization          │    │
│  │   - Feature extraction     │    │
│  └─────────┬──────────────────┘    │
│            │                        │
│  ┌─────────▼──────────────────┐    │
│  │  4. Model Inference        │    │
│  │   - Load model (lazy)      │    │
│  │   - Forward pass           │    │
│  │   - Batch if possible      │    │
│  └─────────┬──────────────────┘    │
│            │                        │
│  ┌─────────▼──────────────────┐    │
│  │  5. Post-process Output    │    │
│  │   - Format predictions     │    │
│  │   - Calculate confidence   │    │
│  │   - Apply thresholds       │    │
│  └─────────┬──────────────────┘    │
│            │                        │
│  ┌─────────▼──────────────────┐    │
│  │  6. Cache Result           │    │
│  └─────────┬──────────────────┘    │
└────────────┼────────────────────────┘
             │ 7. Return Result
             ▼
      ┌──────────────┐
      │   Service    │
      └──────────────┘
```

---

## 8. Real-Time Analytics Flow

```
┌─────────────────────────────────────────────────────────────┐
│                  Operational Data Sources                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │PostgreSQL│  │  Kafka   │  │  Logs    │  │  Metrics │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
└───────┼─────────────┼─────────────┼─────────────┼──────────┘
        │             │             │             │
        └─────────────┴─────────────┴─────────────┘
                      │
                      ▼
        ┌─────────────────────────────┐
        │   Stream Processing         │
        │   (Kafka Streams / Flink)   │
        │                             │
        │  - Filter                   │
        │  - Transform                │
        │  - Aggregate                │
        │  - Join                     │
        │  - Window                   │
        └─────────────┬───────────────┘
                      │
                      ▼
        ┌─────────────────────────────┐
        │   ClickHouse                │
        │   (OLAP Database)           │
        │                             │
        │  - Time-series data         │
        │  - Pre-aggregated metrics   │
        │  - Materialized views       │
        └─────────────┬───────────────┘
                      │
                      ▼
        ┌─────────────────────────────┐
        │   Analytics API             │
        │                             │
        │  GET /metrics/tickets       │
        │  GET /metrics/sla           │
        │  GET /metrics/performance   │
        └─────────────┬───────────────┘
                      │
                      ▼
        ┌─────────────────────────────┐
        │   Dashboard (React)         │
        │                             │
        │  - Real-time charts         │
        │  - KPI cards                │
        │  - Alerts                   │
        └─────────────────────────────┘
```

---

## 9. Authentication & Authorization Flow

```
┌──────────────┐
│    Client    │
└──────┬───────┘
       │ 1. POST /auth/login
       │    {email, password}
       ▼
┌─────────────────────────────────────┐
│         Auth Service                │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  2. Validate credentials     │  │
│  └──────┬───────────────────────┘  │
│         │                           │
│  ┌──────▼───────────────────────┐  │
│  │  3. Fetch user & roles       │  │
│  │     (PostgreSQL)             │  │
│  └──────┬───────────────────────┘  │
│         │                           │
│  ┌──────▼───────────────────────┐  │
│  │  4. Generate JWT             │  │
│  │     • Header                 │  │
│  │     • Payload {              │  │
│  │         userId,              │  │
│  │         email,               │  │
│  │         roles,               │  │
│  │         permissions,         │  │
│  │         exp                  │  │
│  │       }                      │  │
│  │     • Signature (RS256)      │  │
│  └──────┬───────────────────────┘  │
└─────────┼──────────────────────────┘
          │ 5. Return JWT
          ▼
   ┌──────────────┐
   │    Client    │
   │ Stores token │
   └──────┬───────┘
          │ 6. Subsequent requests
          │    Authorization: Bearer <JWT>
          ▼
   ┌─────────────────────────────────┐
   │      API Gateway                │
   │                                 │
   │  ┌───────────────────────────┐  │
   │  │  7. Validate JWT          │  │
   │  │     • Verify signature    │  │
   │  │     • Check expiration    │  │
   │  │     • Decode payload      │  │
   │  └───────┬───────────────────┘  │
   │          │                       │
   │  ┌───────▼───────────────────┐  │
   │  │  8. Check permissions     │  │
   │  │     • Resource            │  │
   │  │     • Action              │  │
   │  │     • RBAC evaluation     │  │
   │  └───────┬───────────────────┘  │
   └──────────┼──────────────────────┘
              │ 9. Forward request
              ▼
       ┌──────────────┐
       │   Service    │
       └──────────────┘
```

---

## 10. Batch Processing Flow (Nightly Jobs)

```
┌─────────────────────────────────────────────────────────────┐
│               Cron Scheduler (K8s CronJob)                  │
│                  Daily at 02:00 UTC                         │
└─────────────────────────┬───────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │   Model    │  │  Report    │  │    SLA     │
   │ Retraining │  │Generation  │  │  Monitor   │
   └──────┬─────┘  └──────┬─────┘  └──────┬─────┘
          │                │                │
          │                │                │
          ▼                ▼                ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │ Fetch      │  │ Aggregate  │  │ Check      │
   │ Training   │  │ Metrics    │  │ Deadlines  │
   │ Data       │  │ from       │  │            │
   │            │  │ ClickHouse │  │            │
   └──────┬─────┘  └──────┬─────┘  └──────┬─────┘
          │                │                │
          ▼                ▼                ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │ Train      │  │ Generate   │  │ Send       │
   │ Models     │  │ PDF        │  │ Alerts     │
   │            │  │ Reports    │  │            │
   └──────┬─────┘  └──────┬─────┘  └──────┬─────┘
          │                │                │
          ▼                ▼                ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │ Deploy     │  │ Email      │  │ Create     │
   │ Models     │  │ Reports    │  │ Tasks      │
   └────────────┘  └────────────┘  └────────────┘
```

---

## 11. Data Retention & Archival Flow

```
Active Data (0-90 days)
  ↓
Hot Storage (PostgreSQL)
  - Full CRUD operations
  - Real-time queries
  - Indexed for performance
  ↓
Warm Data (90-365 days)
  ↓
Warm Storage (PostgreSQL + S3)
  - Read-mostly
  - Compressed
  - Less frequently accessed
  ↓
Cold Data (1+ years)
  ↓
Cold Storage (S3 Glacier)
  - Archived
  - Compliance retention
  - Retrieval on demand
  ↓
Purge (7+ years)
  ↓
Delete (with audit trail)
```

---

**Document Version**: 1.0
**Last Updated**: 2026-01-21
