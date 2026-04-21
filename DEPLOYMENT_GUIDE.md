# pgvector Deployment Guide for AnythingLLM

## Overview

This guide covers deploying PostgreSQL 16 with pgvector extension for use with AnythingLLM's AI embeddings search functionality. The setup is optimized for vector similarity searches required by AnythingLLM's document retrieval features.

## System Requirements

- Docker and Docker Compose installed (Docker 20.10+ or Docker Desktop)
- At least 2GB available RAM
- At least 5GB disk space for vector data
- Linux, macOS, or Windows with Docker Desktop

## Files Included

1. **docker-compose.yml** - Main compose configuration
2. **init-db.sql** - Database initialization script with pgvector extension
3. **.env.template** - Environment variables template for AnythingLLM

---

## Installation Method 1: Standard Docker Compose (Command Line)

### Step 1: Create Project Directory

```bash
mkdir -p ~/anythingllm-pgvector
cd ~/anythingllm-pgvector
```

### Step 2: Download or Create Configuration Files

Copy the following files into your directory:
- docker-compose.yml
- init-db.sql
- .env.template

Your directory structure should look like:
```
anythingllm-pgvector/
├── docker-compose.yml
├── init-db.sql
└── .env.template
```

### Step 3: Customize Configuration (Optional)

Edit docker-compose.yml to change credentials:

```bash
nano docker-compose.yml
```

Find and change these variables:
```yaml
POSTGRES_USER: your-username
POSTGRES_PASSWORD: your-secure-password
POSTGRES_DB: your-database-name
```

Save the file (Press Ctrl+X, then Y, then Enter in nano).

### Step 4: Start the pgvector Container

```bash
docker compose up -d
```

This command:
- Downloads the pgvector image
- Creates the database with vector extension
- Starts the PostgreSQL container in background
- Initializes tables from init-db.sql

### Step 5: Verify the Deployment

Check if the container is running:

```bash
docker compose ps
```

You should see output showing pgvector-anythingllm is running and healthy.

Test the connection:

```bash
docker exec -it pgvector-anythingllm psql -U anythingllm -d anythingllm_vectors -c "SELECT * FROM information_schema.tables WHERE table_name = 'anythingllm_vectors';"
```

Verify pgvector extension is installed:

```bash
docker exec -it pgvector-anythingllm psql -U anythingllm -d anythingllm_vectors -c "SELECT extname FROM pg_extension WHERE extname = 'vector';"
```

You should see "vector" in the output confirming the extension is active.

### Step 6: Connect AnythingLLM to pgvector

If AnythingLLM is running in Docker on the same network:

Create or edit AnythingLLM's .env file:

```bash
VECTOR_DB=pgvector
PGVECTOR_CONNECTION_STRING=postgresql://anythingllm:anythingllm_secure_password@pgvector:5432/anythingllm_vectors
```

If AnythingLLM is running on your host machine:

On macOS or Windows:
```bash
PGVECTOR_CONNECTION_STRING=postgresql://anythingllm:anythingllm_secure_password@host.docker.internal:5432/anythingllm_vectors
```

On Linux:
```bash
PGVECTOR_CONNECTION_STRING=postgresql://anythingllm:anythingllm_secure_password@172.17.0.1:5432/anythingllm_vectors
```

### Step 7: Test Database Connection from AnythingLLM

In AnythingLLM's settings, verify the pgvector connection and test the vector search capability.

### Stopping and Removing Containers

Stop the container:
```bash
docker compose down
```

Stop and remove all data:
```bash
docker compose down -v
```

---

## Installation Method 2: Dockge Web Interface

Dockge is a web-based Docker Compose manager. This method requires Dockge to be installed first.

### Prerequisites

Dockge must be installed on your system. To install Dockge:

```bash
mkdir -p /opt/dockge
cd /opt/dockge
curl "https://raw.githubusercontent.com/louislam/dockge/master/compose.yaml" --output compose.yaml
docker compose up -d
```

Access Dockge at http://localhost:5001

### Step 1: Log into Dockge

Open your browser and navigate to http://your-server-ip:5001

Create your admin account on first login.

### Step 2: Create a New Stack

In Dockge dashboard:
1. Click the plus icon (+) in the bottom right corner
2. Click "Compose" to create a new compose stack
3. Name the stack: "pgvector-anythingllm"

### Step 3: Add Compose Configuration

In the compose editor, paste the entire content of docker-compose.yml:

```yaml
version: '3.8'

services:
  pgvector:
    image: pgvector/pgvector:pg16
    container_name: pgvector-anythingllm
    restart: unless-stopped
    
    environment:
      POSTGRES_USER: anythingllm
      POSTGRES_PASSWORD: anythingllm_secure_password
      POSTGRES_DB: anythingllm_vectors
    
    ports:
      - "5432:5432"
    
    volumes:
      - pgvector_data:/var/lib/postgresql/data
      - ./init-db.sql:/docker-entrypoint-initdb.d/init-db.sql
    
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U anythingllm -d anythingllm_vectors"]
      interval: 10s
      timeout: 5s
      retries: 5
    
    networks:
      - anythingllm-network

networks:
  anythingllm-network:
    driver: bridge

volumes:
  pgvector_data:
    driver: local
```

### Step 4: Create init-db.sql File

Before deploying, create the init-db.sql file in your stacks directory:

In Dockge, open a web terminal or use SSH:

```bash
# Navigate to your stacks directory
cd /opt/stacks/pgvector-anythingllm

# Create the init-db.sql file
cat > init-db.sql << 'EOF'
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE IF NOT EXISTS anythingllm_vectors (
    id BIGSERIAL PRIMARY KEY,
    documentId TEXT NOT NULL,
    content TEXT NOT NULL,
    metadata JSONB,
    embedding vector(384),
    createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updatedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_embedding ON anythingllm_vectors USING ivfflat (embedding vector_cosine_ops);
CREATE INDEX IF NOT EXISTS idx_documentId ON anythingllm_vectors(documentId);

GRANT ALL PRIVILEGES ON TABLE anythingllm_vectors TO anythingllm;
GRANT ALL PRIVILEGES ON SEQUENCE anythingllm_vectors_id_seq TO anythingllm;
GRANT USAGE ON SCHEMA public TO anythingllm;
EOF
```

### Step 5: Deploy the Stack

Back in Dockge:
1. Click "Deploy" button
2. Wait for the deployment to complete (should take 30-60 seconds)
3. Check the status in the left sidebar

You should see "pgvector-anythingllm" listed and marked as active.

### Step 6: Monitor Logs and Health

In Dockge:
1. Click on the "pgvector-anythingllm" stack
2. View real-time logs in the bottom panel
3. Verify "pg_isready" messages indicate the database is healthy

### Step 7: Connect AnythingLLM

Configure AnythingLLM with the connection string:

```
PGVECTOR_CONNECTION_STRING=postgresql://anythingllm:anythingllm_secure_password@pgvector:5432/anythingllm_vectors
```

If using a different Dockge stacks directory, adjust the path accordingly.

### Managing Your Stack in Dockge

Stop the stack:
1. Click on the stack
2. Click the "Stop" button

Restart the stack:
1. Click on the stack
2. Click the "Restart" button

Update to latest image:
1. Click on the stack
2. Click the "Update" button (pulls latest pgvector:pg16 image)

Remove the stack:
1. Click on the stack
2. Click the "Remove" button (data persists in pgvector_data volume)

---

## Configuration for AnythingLLM Integration

AnythingLLM requires these environment variables to use pgvector as its vector database.

### For Docker-based AnythingLLM

If running both pgvector and AnythingLLM in Docker Compose together:

```yaml
version: '3.8'

services:
  pgvector:
    # pgvector configuration (see above)
    
  anythingllm:
    image: mintplexlabs/anythingllm:pg
    container_name: anythingllm
    restart: unless-stopped
    
    ports:
      - "3001:3001"
    
    environment:
      VECTOR_DB: pgvector
      DATABASE_CONNECTION_STRING: postgresql://anythingllm:anythingllm_secure_password@pgvector:5432/anythingllm_vectors
      STORAGE_DIR: /app/server/storage
      LLM_PROVIDER: ollama
      EMBEDDING_ENGINE: ollama
    
    volumes:
      - anythingllm_storage:/app/server/storage
    
    networks:
      - anythingllm-network
    
    depends_on:
      pgvector:
        condition: service_healthy

volumes:
  anythingllm_storage:
  pgvector_data:

networks:
  anythingllm-network:
    driver: bridge
```

### For Host-based AnythingLLM

If AnythingLLM is running on your host machine (not Docker):

Create or update AnythingLLM's .env file with:

**macOS/Windows:**
```
VECTOR_DB=pgvector
PGVECTOR_CONNECTION_STRING=postgresql://anythingllm:anythingllm_secure_password@host.docker.internal:5432/anythingllm_vectors
```

**Linux:**
```
VECTOR_DB=pgvector
PGVECTOR_CONNECTION_STRING=postgresql://anythingllm:anythingllm_secure_password@172.17.0.1:5432/anythingllm_vectors
```

---

## Database Connection Reference

| Platform | Connection String |
|----------|------------------|
| Docker Compose (same network) | postgresql://anythingllm:anythingllm_secure_password@pgvector:5432/anythingllm_vectors |
| macOS/Windows Host | postgresql://anythingllm:anythingllm_secure_password@host.docker.internal:5432/anythingllm_vectors |
| Linux Host | postgresql://anythingllm:anythingllm_secure_password@172.17.0.1:5432/anythingllm_vectors |
| Remote Server | postgresql://anythingllm:anythingllm_secure_password@your-server-ip:5432/anythingllm_vectors |

---

## Troubleshooting

### Container won't start

Check logs:
```bash
docker compose logs pgvector-anythingllm
```

Common issues:
- Port 5432 already in use: Change port in docker-compose.yml
- Insufficient disk space: Allocate more storage

### Connection refused error

Verify container is running:
```bash
docker compose ps
```

Check if port is accessible:
```bash
curl localhost:5432
```

### Vector extension not available

Verify extension was created:
```bash
docker exec pgvector-anythingllm psql -U anythingllm -d anythingllm_vectors -c "\dx"
```

### AnythingLLM cannot find database

Check connection string format matches your setup (see reference table above).

Test connection directly:
```bash
psql postgresql://anythingllm:anythingllm_secure_password@localhost:5432/anythingllm_vectors
```

---

## Performance Optimization

The init-db.sql includes an IVFFlat index for faster vector similarity searches:

```sql
CREATE INDEX idx_embedding ON anythingllm_vectors USING ivfflat (embedding vector_cosine_ops);
```

This index accelerates cosine similarity searches used by AnythingLLM's embedding search functionality.

For large deployments with millions of vectors, consider:
1. Increasing PostgreSQL shared_buffers and work_mem settings
2. Using HNSW index instead of IVFFlat (requires pgvector 0.5+)
3. Scaling with PostgreSQL streaming replication

---

## Backup and Recovery

### Backup database

```bash
docker exec pgvector-anythingllm pg_dump -U anythingllm anythingllm_vectors > backup.sql
```

### Restore database

```bash
docker exec -i pgvector-anythingllm psql -U anythingllm anythingllm_vectors < backup.sql
```

### Backup volume data

```bash
docker run --rm -v pgvector_data:/data -v $(pwd):/backup \
  alpine tar czf /backup/pgvector-backup.tar.gz -C /data .
```

---

## Security Considerations

For production deployments:

1. Change default credentials in docker-compose.yml
2. Use strong passwords (minimum 16 characters)
3. Do not expose port 5432 to the internet
4. Use environment variables for sensitive data
5. Enable PostgreSQL SSL/TLS for remote connections
6. Implement database access controls and role-based permissions
7. Regular backup and disaster recovery testing

---

## Additional Resources

- AnythingLLM uses pgvector as the vector database for semantic memory and embeddings
- AnythingLLM expects vector dimensions to match the embedding model (default is 384 dimensions)
- pgvector supports vector similarity searches for AI-powered features

## Support

For AnythingLLM pgvector setup issues:
- GitHub: https://github.com/Mintplex-Labs/anything-llm
- Documentation: https://docs.anythingllm.com

For pgvector issues:
- GitHub: https://github.com/pgvector/pgvector
- Docker Hub: https://hub.docker.com/r/pgvector/pgvector
