# Search Service Technical Design

## Architecture Overview

The Search Service implements a layered microservice architecture following Domain-Driven Design principles with clear separation of concerns across Presentation, Application, Domain, and Infrastructure layers.

### High-Level Architecture

The service operates as a central coordinator (Component C-01) within a microservices ecosystem, leveraging:

- **Elasticsearch** for high-performance search operations and indexing
- **PostgreSQL** for structured data persistence when needed
- **RabbitMQ** for asynchronous messaging and event-driven updates
- **OAuth 2.0** for secure authentication and authorization
- **REST API** for synchronous client communication

## Technical Approach

### Search Strategy
- **Primary Search Engine**: Elasticsearch for full-text search, aggregations, and complex queries
- **Query Processing**: Multi-stage query parsing with boost factors and relevance tuning
- **Result Ranking**: Combination of Elasticsearch relevance scores and custom business logic
- **Caching Strategy**: Redis-based caching for frequent queries (implementation detail)

### Service Integration Pattern
- **Synchronous**: REST API calls to Filtering Service for result refinement
- **Asynchronous**: RabbitMQ event consumption for real-time index updates
- **Circuit Breaker**: Resilience patterns for external service dependencies
- **Timeout Management**: Configurable timeouts with graceful degradation

### Security Architecture
- **Authentication**: OAuth 2.0 Bearer token validation
- **Authorization**: Role-based access control for search operations
- **API Security**: Rate limiting and request validation through API Gateway
- **Data Protection**: Encrypted communication and secure credential management

## Data Flow

### Search Request Flow
```
Client → API Gateway → Search Service → Elasticsearch
                   ↓
              Filtering Service ← Search Results
                   ↓
              Formatted Response → Client
```

### Index Update Flow
```
Data Source → Indexing Service → RabbitMQ → Search Service Cache Invalidation
```

## API Design Decisions

### RESTful Endpoints
- **GET /search**: Primary search interface with query parameters
- **GET /search/{id}**: Individual result retrieval for detailed views
- **GET /filters**: Dynamic filter discovery for client applications
- **GET /health**: Kubernetes-compatible health checks
- **POST /auth/login**: Centralized authentication endpoint

### Response Format Standardization
- Consistent JSON structure across all endpoints
- Standardized error response format with error codes
- Pagination metadata following RFC 5988 Link header patterns
- ISO 8601 timestamp formatting for temporal data

### API Versioning Strategy
- URL path versioning (v1, v2) for major changes
- Header-based versioning for minor updates
- Backward compatibility maintenance for at least two major versions

## Component Architecture

### Presentation Layer
- **RESTController**: Express.js route handlers for HTTP endpoints
- **ExceptionHandlers**: Centralized error handling and response formatting
- **ValidationMiddleware**: Request parameter validation and sanitization
- **AuthenticationMiddleware**: OAuth 2.0 token validation

### Application Layer
- **SearchService**: Core business logic orchestration
- **SearchQueryHandler**: Query parsing and validation
- **ResultFormatter**: Response formatting and pagination
- **CacheManager**: Search result caching and invalidation

### Domain Layer
- **SearchQuery**: Domain entity encapsulating search operations
- **DateFilter**: Value object for temporal filtering
- **RelevanceFilter**: Value object for relevance-based filtering
- **SearchDomainService**: Domain-specific business rules

### Infrastructure Layer
- **ElasticsearchClient**: Search engine integration
- **DatabaseContext**: PostgreSQL connection and query management
- **MessageQueueClient**: RabbitMQ event handling
- **ConfigurationService**: Environment-specific configuration management

## File and Component Changes

### New Service Files
```
src/
├── controllers/
│   ├── SearchController.js          # REST endpoint implementations
│   └── HealthController.js          # Health check endpoints
├── services/
│   ├── SearchService.js             # Core business logic
│   ├── AuthenticationService.js     # OAuth 2.0 integration
│   └── FilteringServiceClient.js    # External service integration
├── repositories/
│   ├── SearchRepository.js          # Data access abstraction
│   └── ElasticsearchRepository.js   # Elasticsearch operations
├── models/
│   ├── SearchQuery.js               # Domain entity
│   ├── SearchResult.js              # Result domain object
│   └── DTOs/                        # Data transfer objects
├── middleware/
│   ├── AuthMiddleware.js            # Authentication validation
│   ├── ValidationMiddleware.js      # Request validation
│   └── ErrorMiddleware.js           # Error handling
├── clients/
│   ├── ElasticsearchClient.js       # Search engine client
│   ├── FilteringServiceClient.js    # Filtering service client
│   └── MessageQueueClient.js        # RabbitMQ client
└── config/
    ├── database.js                  # Database configuration
    ├── elasticsearch.js             # Search configuration
    └── messaging.js                 # Message queue configuration
```

### Configuration Files
- **package.json**: Node.js dependencies and scripts
- **Dockerfile**: Container build configuration
- **docker-compose.yml**: Local development environment
- **kubernetes/**: Deployment manifests for production
- **.env**: Environment-specific configuration variables

### Database Migrations
- **Initial schema**: Search metadata and user activity logging
- **Index definitions**: PostgreSQL indexes for query performance
- **Elasticsearch mappings**: Field definitions and analyzers

## Performance and Scalability

### Optimization Strategies
- **Connection Pooling**: Database and Elasticsearch connection management
- **Query Optimization**: Elasticsearch query tuning and index optimization
- **Horizontal Scaling**: Stateless service design for multiple instances
- **Load Balancing**: Round-robin distribution across service instances

### Monitoring and Observability
- **Metrics Collection**: Prometheus-compatible metrics endpoints
- **Distributed Tracing**: Correlation IDs for request tracking
- **Structured Logging**: JSON-formatted logs with contextual information
- **Health Checks**: Kubernetes liveness and readiness probes

### Resource Management
- **Memory Management**: Efficient object lifecycle management
- **CPU Optimization**: Asynchronous processing for I/O operations
- **Network Optimization**: HTTP/2 support and compression
- **Storage Optimization**: Elasticsearch index lifecycle management