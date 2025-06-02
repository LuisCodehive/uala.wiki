## Quick Start

### Prerequisites

- Go 1.22.3+
- Docker & Docker Compose
- Make (optional)

### Using Docker Compose (Recommended)

1. Clone the repository:
```bash
git clone <repository-url>
cd twitter-clone
```

2. Copy environment variables:
```bash
cp .env.example .env
```

3. Start all services:
```bash
make docker-run
# or
docker-compose up -d
```

4. Check logs:
```bash
make docker-logs
# or
docker-compose logs -f
```

The API will be available at `http://localhost:8080`

### Manual Setup

1. Install dependencies:
```bash
make dev-setup
```

2. Start PostgreSQL and Redis:
```bash
# PostgreSQL
docker run -d --name postgres \
  -e POSTGRES_DB=twitter_clone \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -p 5432:5432 postgres:15-alpine

# Redis
docker run -d --name redis -p 6379:6379 redis:7-alpine
```

3. Run migrations:
```bash
make install-migrate
make migrate-up
```

4. Start the application:
```bash
make run
```

## API Endpoints

### Tweets
- `POST /api/v1/tweets` - Create a new tweet
- `GET /api/v1/tweets/:id` - Get tweet by ID
- `GET /api/v1/users/:id/tweets` - Get user's tweets

### Users
- `POST /api/v1/users/:id/follow` - Follow a user
- `DELETE /api/v1/users/:id/follow` - Unfollow a user
- `GET /api/v1/users/:id/followers` - Get user's followers
- `GET /api/v1/users/:id/following` - Get users that user follows

### Timeline
- `GET /api/v1/timeline` - Get personalized timeline

### Request Headers

All requests require a `X-User-ID` header with the user's ID.

### Example Requests

#### Create a Tweet
```bash
curl -X POST http://localhost:8080/api/v1/tweets \
  -H "Content-Type: application/json" \
  -H "X-User-ID: 1" \
  -d '{"content": "Hello, Twitter Clone!"}'
```

#### Follow a User
```bash
curl -X POST http://localhost:8080/api/v1/users/2/follow \
  -H "X-User-ID: 1"
```

#### Get Timeline
```bash
curl -X GET http://localhost:8080/api/v1/timeline \
  -H "X-User-ID: 1"
```

## Development

### Running Tests
```bash
make test
```

### Building
```bash
make build
```

### Database Migrations

Create a new migration:
```bash
migrate create -ext sql -dir migrations -seq migration_name
```

Apply migrations:
```bash
make migrate-up
```

Rollback migrations:
```bash
make migrate-down
```

## Configuration

Environment variables can be set in `.env` file:

- `DB_HOST` - PostgreSQL host (default: localhost)
- `DB_PORT` - PostgreSQL port (default: 5432)
- `DB_USER` - PostgreSQL username (default: postgres)
- `DB_PASSWORD` - PostgreSQL password (default: postgres)
- `DB_NAME` - PostgreSQL database name (default: twitter_clone)
- `REDIS_ADDR` - Redis address (default: localhost:6379)
- `KAFKA_BROKERS` - Kafka brokers (default: localhost:9092)
- `PORT` - Server port (default: 8080)

## Performance Features

- **Connection Pooling**: Configured PostgreSQL connection pool
- **Redis Caching**: Caches frequently accessed tweets and users
- **Rate Limiting**: 100 requests per minute per IP
- **Database Indexing**: Optimized queries with proper indexes
- **Graceful Shutdown**: Proper cleanup on application termination

## Monitoring

The application includes:
- Request ID tracking
- Structured logging
- CORS support
- Health check endpoints (can be added)

## Production Considerations

- Set `GIN_MODE=release` in production
- Use proper secrets management
- Configure proper logging levels
- Set up monitoring and alerting
- Use load balancers for high availability
- Configure database backups
- Set up SSL/TLS termination

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request