
### Purpose

In a federated GraphQL architecture, we must decide how our subgraph services are structured. Two dominant patterns have emerged across the industry.

1. **Wrapper Subgraph**: The GraphQL Subgraph is a thin API translation layer that delegates all business logic and data persistence to a separate backend microservice via REST, gRPC or other protocols.
2. **Native Subgraph**: The GraphQL Subgraph is the microservice itself. This is not a subgraph that contains business logic, it is more a microservice that integrates GraphQL. It owns it's own domain data, contains business logic, connects to it's own database and exposes it's capabilities exclusively through the GraphQL schema.

This document provides a comprehensive analysis on both patterns so that we can make informed architectural decisions. It also addresses the critical question of how services should communicate with each other behind the federated GraphQL gateway layer and how the Orchestration team will be federated.

### Architecture Overview: Two Patterns

| Aspect                  | Wrapper Subgraph                                                           | Native Subgraph                                                                           |
| ----------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Data Ownership**      | Subgraph does not own data;<br>It delegates to backend services            | Subgraph owns the data                                                                    |
| **Business Logic**      | Lives in downstream REST/gRPC<br>microservices                             | Lives inside the microservice with GraphQL support                                        |
| **Database Access**     | None - Subgraph is stateless                                               | Direct access                                                                             |
| **Deployment**          | 2+ Services (Subgraph + Microservice)                                      | Singular Microservice                                                                     |
| **Schema Relationship** | Schema maps to downstream APIs                                             | Schema maps directly to domain model                                                      |
| **Team Boundary**       | Orchestration team maintains subgraph. Domain team maintains microservice. | Domain aligned team where Orchestration engineers work within domain teams, (dotted line) |

### Pattern: Wrapper Subgraph

In this pattern, the GraphQL subgraph acts an an API gateway or BFF (Backend for Frontend) layer. It receives queries from the federated router, translates them into one or more calls to downstream microservices (typically via REST), aggregates the response, maps them to GraphQL schema types and returns the result. 

The subgraph itself it stateless. This has no database, no persistence, no business rules beyond orchestration and data transformation.

#### Architecture Diagram

![[Screenshot 2026-02-25 at 11.28.13 AM.png]]

#### Advantages

1. **Incremental Adoption**: Allows teams to introduce GraphQL federation on top of existing REST microservices without rewriting them. This is the fastest path to federation with existing services.
2. **Separation of Concerns**: The Orchestration team can focus on schema design, data aggregation and client-facing API ergonomics. All while the domain team (with Orchestration-Domain engineers) can continue to own business logic and data.
3. **Backend Reuse**: The same microservice can serve multiple consumers. The GraphQL Subgraph, Internal Dashboards, Batch Jobs, Partner Integrations etc.
4. **Independent Scaling**: The stateless wrapper subgraph and the stateful backend can be scaled independently.
5. **Technology Flexibility**: Backend services can be written in any language or framework. The wrapper subgraph only needs an HTTP client to call them. 
6. **Risk Isolation**: A bug in the GraphQL mapping layer does not corrupt data. The microservice data integrity remains intact since it controls all writes.
7. **Brownfield Friendly**: Ideal for wrapping legacy systems that can not be modified or replaced. The GraphQL layer provides a modern interface without touching the legacy system/

#### Disadvantages

1. **Added Latency**: Every GraphQL request adds a network hop. The subgraph must call the downstream service, wait for a response and then map it. For latency-sensitive paths this overhead is non trivial (5-10ms per hop)
2. **Data Over-Fetching from Microservices**: REST APIs return fixed responses. Even if the GraphQL query requests only two fields, the subgraph may have to fetch the entire resource and discard the rest. This is wasteful to backend processing and bandwidth.
3. **Mapping Complexity**: The subgraph must maintain data mappers between the microservice DTOs and the GraphQL schema types. These mappers are a constant source of bugs, especially when the backend evolves independently and fields names or types drift.
4. **Dual Deployment Coordination**: Schema changes that require backend API changes must be coordinated across two codebases, two pipelines and two teams.
5. **Schema / API Drift**: The GraphQL schema and the backend REST API are two separate contracts. Over time they can diverge and create confusion on whom is the source of truth.

### Pattern: Native Subgraph

In this pattern, the GraphQL subgraph is the microservice. It owns it's domains data (database, event store etc.), contains all business logic and exposes it's capabilities exclusively through the GraphQL schema. The is no downstream service. The microservice is the subgraph.
#### Architectural Diagram

![[Screenshot 2026-02-25 at 11.31.50 AM.png]]

#### Advantages

1. **Low Latency**: No intermediate network hop. The resolver queries the database directly, eliminating the REST round trip.
2. **No Schema / API Drift**: There is only one contract: The GraphQL schema. The domain model, business logic and API all live int he same codebase. Changes are atomic, you cannot deploy a schema change without the corresponding logic change.
3. **Optimal Data Access**: Resolvers can query the exact columns and rows they need. No over-fetching from a fixed REST response. 
4. **Singular Deployment:** One codebase, one CI/CD, one deployment. Schema changes and business logic are deployed without cross-team coordination.
5. **EDA**: The subgraph can produce and consume Kafka or other EDA events directly, enabling event sourcing, CQRS, and real-time capabilities (subscriptions) without an intermediary. 

#### Disadvantages

1. **No REST fallback**: If non GQL consumers (batch jobs, partner APIs, legacy systems) need to access domains data, you must either add a REST controller to the subgraph or build a separate consumer.
2. Requires full stack team (dotted line from Orchestration): Team must be proficient in GQL, this is why we would have a dotted line from the Orchestration team to domain specific teams.
3. **Schema = Public API Lock-In**: Since the GQL schema is the only interface, it becomes harder to refactor internal domain models. In the wrapper patterns, the internal REST api acts as a buffer.

### Special ThirdParty Circumstances

Some ThirdParty systems like ALFA have hundreds of APIs that may not fit into a singular microservice. We also do not want domain teams to rebuild APIs that have been built before. To ensure we are enforcing DRY we would build an adapter between the thirdparty service and the subgraph to consume. 

![[Screenshot 2026-02-25 at 11.32.49 AM.png]]

### Service to Service Communication (Behind the Orchestration Layer)

Regardless of which subgraph pattern we choose, services behind the Orchestration layer must communicate with each other and ThirdParty services. This section covers the four primary communication protocols, their tradeoffs and when to use each.

#### Communication Protocol Options 

1. Synchronous REST (HTTP/JSON) - Req/Res over HTTP
2. Asynchronous Messaging (Kafka) - Event driven, decoupled communication
3. gRPC (Protocol buffers over HTTP/2) - High performance, strongly types RPC
4. Federated Entity Resolution - Router orchestrates cross-subgraph data fetching natively


#### Subgraph Communication

This should default to federated entity resolution which we are currently using. The router can resolve entities across subgraphs using `@key` directives and entity reference resolvers. This is the most native form of communication for GraphQL

##### When to use
- Composing data between multiple subgraphs
- Extending an entity owned by another subgraph with fields from another.
- Whenever the data you need is already exposed in another subgraphs schema. 

#### ThirdParty Service Communication

Communication should happen directly by the subgraph or adapter and never go back to the router to make outside service calls. It is an industry standard that only the client should hit the router. 

