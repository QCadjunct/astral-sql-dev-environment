# astral-sql-dev-environment
# 🗄️ Multi-Database SQL Development Environment with Astral UV/UVX/Ruff

A modern, high-performance multi-database development environment built with Astral's cutting-edge Python toolchain.

## 🚀 Features

- **Ultra-fast Python setup** with UV package manager
- **Lightning-fast linting** with Ruff
- **Secure dependency management** with UVX
- **Multi-database support**: PostgreSQL (+ pg_duckdb), SQL Server, MySQL, Neo4j, DuckDB
- **Dual notebook environments**: Jupyter Lab + Marimo
- **Three analytical facets**: Direct DB, External DuckDB, Embedded pg_duckdb
- **Cloud data lake integration**: S3, GCS, Azure
- **SSH access with Tailscale VPN**

## 📋 Quick Start

```bash
# Clone repository
git clone https://github.com/yourusername/astral-sql-dev-environment.git
cd astral-sql-dev-environment

# Make setup script executable  
chmod +x setup.sh

# One command setup (installs UV, creates environment, starts containers)
./setup.sh

# Access services
# Jupyter Lab: http://localhost:15006 (token: devtoken123)
# Marimo: http://localhost:15007
```

## 🏗️ Architecture

This environment provides three complementary approaches to multi-database analytics:

### 1. 🔌 Direct Database Connections
- Native SQL client connections
- Traditional RDBMS operations
- Optimized for transactional workloads

### 2. 🦆 External DuckDB Analytics Engine
- Cross-database analytical queries
- High-performance OLAP operations
- Data lake integration (Parquet, CSV, JSON)

### 3. 🐘 Embedded pg_duckdb Extension  
- PostgreSQL + DuckDB hybrid
- In-database analytical processing
- Seamless switching between engines

## 📦 Container Services

| Service | Port | Purpose | Credentials |
|---------|------|---------|-------------|
| 📓 Jupyter Lab | 15006 | Python notebooks | Token: `devtoken123` |
| 🎯 Marimo | 15007 | Modern Python notebooks | None |
| 🗄️ SQL Server | 15001 | MSSQL database | sa / DevPassword123! |
| 🐘 PostgreSQL + pg_duckdb | 15002 | Hybrid OLTP+OLAP | devuser / devpass123 |
| 🐬 MySQL | 15003 | MySQL database | devuser / devpass123 |
| 🔗 Neo4j | 15004, 15005 | Graph database | neo4j / devpass123 |
| 🔐 SSH Server | 15008 | Remote access | devuser / devpass123 |
| 🌐 Tailscale VPN | - | Secure networking | Configure in .env |

## 🛠️ Technology Stack

### Core Astral Tools
- **[UV](https://github.com/astral-sh/uv)**: Ultra-fast Python package manager and resolver
- **[UVX](https://github.com/astral-sh/uv)**: Secure tool execution without global installs  
- **[Ruff](https://github.com/astral-sh/ruff)**: Extremely fast Python linter and formatter

### Database Technologies
- **PostgreSQL 16** with pg_duckdb extension
- **SQL Server 2022**
- **MySQL 8.0**
- **Neo4j 5.x**
- **DuckDB** (latest) for analytics

### Python Environment
- **Python 3.12** (managed by UV)
- **Jupyter Lab** for interactive development
- **Marimo** for reactive notebooks
- **Data science stack**: pandas, numpy, matplotlib, seaborn
- **Database drivers**: psycopg2, pymssql, mysql-connector, py2neo
- **Analytics**: duckdb, polars, pyarrow

## 📁 Repository Structure

```
astral-sql-dev-environment/
├── 📄 README.md                    # This file
├── 🔧 setup.sh                     # One-command setup script
├── 🐳 docker-compose.yml           # Container orchestration
├── 🔐 .env.template                # Environment configuration template
├── ⚙️ pyproject.toml               # UV project configuration + Ruff settings
├── 📌 uv.lock                      # Dependency lock file (auto-generated)
│
├── 🐳 docker/                      # Container configurations
│   ├── jupyter/                    # Jupyter Lab setup with UV
│   │   ├── Dockerfile
│   │   └── requirements.in         # UV dependency specifications
│   ├── marimo/                     # Marimo setup with UV  
│   │   ├── Dockerfile
│   │   └── requirements.in
│   └── postgres/                   # PostgreSQL + pg_duckdb
│       ├── Dockerfile
│       └── install-pg-duckdb.sh
│
├── 📊 notebooks/                   # Development notebooks
│   ├── 🦆 duckdb-analytics/        # Cross-database analytics
│   ├── 🐘 pg-duckdb-notebooks/     # Hybrid PostgreSQL+DuckDB
│   ├── 🔌 direct-connections/      # Traditional SQL connections
│   └── 🌊 data-lake-examples/      # Cloud data integration
│
├── 🗃️ init-scripts/               # Database initialization
│   ├── sqlserver/                  # SQL Server setup
│   ├── postgres/                   # PostgreSQL + pg_duckdb setup  
│   ├── mysql/                      # MySQL setup
│   └── neo4j/                      # Neo4j setup
│
├── 🦆 duckdb-configs/              # External DuckDB configuration
│   ├── extensions.sql              # DuckDB extensions
│   ├── attach-templates.sql        # Database attachment templates
│   ├── sample-queries.sql          # Example cross-DB queries
│   └── health-check.py             # Integration health check
│
├── 🐘 pg-duckdb-configs/           # pg_duckdb extension configuration
│   ├── install-extension.sql       # Extension installation
│   ├── configuration.sql           # Runtime configuration
│   ├── hybrid-queries.sql          # PostgreSQL+DuckDB examples
│   ├── data-lake-examples.sql      # Cloud data integration
│   └── health-check.py             # Extension health check
│
├── 📁 data/                        # Sample data files
│   ├── sample.csv                  # Sample CSV data
│   ├── sample.parquet              # Sample Parquet data
│   └── sample.json                 # Sample JSON data
│
├── 🔐 ssh-keys/                    # SSH key storage (generated)
├── 🔍 scripts/                     # Utility scripts
│   ├── verify-setup.sh             # Installation verification
│   ├── health-check.sh             # Service health monitoring
│   ├── backup-data.sh              # Data backup utility
│   └── cleanup.sh                  # Environment cleanup
│
└── 📚 docs/                        # Documentation
    ├── installation.md             # Detailed installation guide
    ├── usage.md                    # Usage examples
    ├── troubleshooting.md          # Common issues and solutions
    └── architecture.md             # Technical architecture details
```

## 🔧 Development Workflow

### 1. Project Setup (UV)
```bash
# UV handles everything automatically
./setup.sh

# Or manually:
curl -LsSf https://astral.sh/uv/install.sh | sh
uv sync                           # Install dependencies
uv run jupyter lab                # Run Jupyter with UV
```

### 2. Code Quality (Ruff)
```bash
# Ruff configuration is in pyproject.toml
uv run ruff check .               # Lint code
uv run ruff format .              # Format code  
uv run ruff check --fix .         # Auto-fix issues
```

### 3. Tool Execution (UVX)
```bash
# Run tools without installing globally
uvx jupyter lab                   # Run Jupyter via UVX
uvx marimo edit notebook.py       # Run Marimo via UVX
uvx ruff check .                  # Lint via UVX
```

## ⚙️ Configuration

### Environment Variables (.env)
```bash
# Copy template and configure
cp .env.template .env

# Required: Database passwords (change for production!)
POSTGRES_PASSWORD=devpass123
MYSQL_PASSWORD=devpass123  
SQLSERVER_PASSWORD=DevPassword123!
NEO4J_PASSWORD=devpass123
SSH_PASSWORD=devpass123

# Optional: Tailscale VPN
TS_AUTHKEY=tskey-auth-your-key-here

# Optional: Cloud storage credentials for data lake access
AWS_ACCESS_KEY_ID=your-aws-key
AWS_SECRET_ACCESS_KEY=your-aws-secret
GCS_SERVICE_ACCOUNT_KEY=/path/to/gcs-key.json
AZURE_STORAGE_CONNECTION_STRING=your-azure-connection

# Optional: Notebook configuration  
JUPYTER_TOKEN=devtoken123
JUPYTER_PORT=15006
MARIMO_PORT=15007
```

### UV Configuration (pyproject.toml)
```toml
[project]
name = "astral-sql-dev-environment"
version = "1.0.0"
requires-python = ">=3.12"
dependencies = [
    # Database drivers
    "psycopg2-binary>=2.9.0",
    "pymssql>=2.2.0", 
    "mysql-connector-python>=8.0.0",
    "py2neo>=2021.2.0",
    
    # Analytics engines
    "duckdb>=0.9.0",
    "polars>=0.20.0",
    "pyarrow>=14.0.0",
    
    # Data science stack
    "pandas>=2.1.0",
    "numpy>=1.24.0",
    "matplotlib>=3.7.0",
    "seaborn>=0.12.0",
    "plotly>=5.17.0",
    
    # Notebook environments
    "jupyterlab>=4.0.0",
    "marimo>=0.2.0",
    "ipywidgets>=8.1.0",
]

[tool.ruff]
target-version = "py312"
line-length = 88
select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings  
    "F",   # Pyflakes
    "I",   # isort
    "B",   # flake8-bugbear
    "C4",  # flake8-comprehensions
    "UP",  # pyupgrade
]
ignore = [
    "E501",  # line too long, handled by formatter
    "B008",  # do not perform function calls in argument defaults
]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
skip-magic-trailing-comma = false
line-ending = "auto"

[tool.ruff.isort]
force-single-line = false
force-sort-within-sections = true
```

## 🔍 Verification & Testing

### Quick Health Check
```bash
# Run comprehensive health check
./scripts/health-check.sh

# Check specific components
./scripts/verify-setup.sh --component postgres
./scripts/verify-setup.sh --component duckdb  
./scripts/verify-setup.sh --component pg-duckdb
```

### Manual Testing
```bash
# Test UV installation
uv --version

# Test Ruff installation  
uv run ruff --version

# Test database connections
docker-compose exec postgres psql -U devuser -d devdb -c "SELECT 1;"
docker-compose exec postgres psql -U devuser -d devdb -c "SELECT duckdb.version();"

# Test notebook environments
curl -f http://localhost:15006 >/dev/null && echo "Jupyter OK"
curl -f http://localhost:15007 >/dev/null && echo "Marimo OK"
```

## 📊 Usage Examples

### 1. Cross-Database Analytics with External DuckDB
```python
import duckdb

# Connect to multiple databases simultaneously  
conn = duckdb.connect()

# Attach all database connections
conn.execute("""
    ATTACH 'host=localhost port=15002 user=devuser password=devpass123 dbname=devdb' 
    AS pg (TYPE postgres);
""")

conn.execute("""
    ATTACH 'host=localhost port=15003 user=devuser password=devpass123 database=devdb'
    AS mysql (TYPE mysql);  
""")

# Cross-database analytical query
result = conn.execute("""
    SELECT 
        pg.users.name as pg_name,
        mysql.users.name as mysql_name,
        pg.users.created_at
    FROM pg.users 
    FULL OUTER JOIN mysql.users ON pg.users.id = mysql.users.id
    ORDER BY pg.users.created_at DESC
""").fetchall()

print(result)
```

### 2. Hybrid Analytics with pg_duckdb
```python
import psycopg2

# Connect to PostgreSQL with pg_duckdb extension
conn = psycopg2.connect(
    host='localhost', port=15002,
    database='devdb', user='devuser', password='devpass123'
)
cursor = conn.cursor()

# Switch to DuckDB engine for analytics
cursor.execute("SET duckdb.force_execution = true;")

# Analytical query with DuckDB performance
cursor.execute("""
    SELECT 
        date_trunc('month', created_at) as month,
        count(*) as user_count,
        avg(extract(epoch from age(now(), created_at))) as avg_age_seconds
    FROM users 
    GROUP BY date_trunc('month', created_at)
    ORDER BY month;
""")

results = cursor.fetchall()
print(results)

# Join with external data lake files
cursor.execute("""
    SELECT u.name, d.value
    FROM users u
    JOIN read_csv('/workspace/data/sample.csv') d ON u.id = d.id;
""")

lake_results = cursor.fetchall()
print(lake_results)
```

### 3. Data Lake Integration
```python
import psycopg2

conn = psycopg2.connect(
    host='localhost', port=15002,
    database='devdb', user='devuser', password='devpass123'
)
cursor = conn.cursor()

# Enable DuckDB for external data access
cursor.execute("SET duckdb.force_execution = true;")

# Query cloud storage (requires credentials in .env)
cursor.execute("""
    SELECT * FROM read_parquet('s3://your-bucket/data/*.parquet')
    WHERE date >= '2024-01-01'
    LIMIT 10;
""")

cloud_data = cursor.fetchall()
print(cloud_data)
```

## 🚀 Performance Benefits

### UV Package Manager
- **10-100x faster** than pip for dependency resolution
- **Deterministic builds** with uv.lock
- **Unified toolchain** for Python project management

### Ruff Linter/Formatter  
- **10-100x faster** than traditional linters (pylint, flake8)
- **Rust-powered** performance
- **Drop-in replacement** for multiple tools

### UVX Tool Runner
- **Secure execution** without global installs
- **Automatic dependency management**
- **Isolated tool environments**

### DuckDB Analytics
- **Columnar storage** for analytical workloads
- **Vectorized execution** engine
- **Zero-copy data access** where possible

### pg_duckdb Extension
- **Hybrid processing** (OLTP + OLAP)
- **In-process analytics** without data movement  
- **PostgreSQL compatibility** with DuckDB performance

## 🔐 Security Features

- **Isolated containers** for each service
- **Non-root users** in all containers
- **SSH key-based authentication**
- **Tailscale VPN integration** for secure remote access
- **Environment-based secrets** management
- **Network isolation** between container groups

## 📚 Documentation

- **[Installation Guide](docs/installation.md)**: Detailed setup instructions
- **[Usage Examples](docs/usage.md)**: Comprehensive usage examples  
- **[Troubleshooting](docs/troubleshooting.md)**: Common issues and solutions
- **[Architecture](docs/architecture.md)**: Technical architecture details

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Install development dependencies: `uv sync --dev`
4. Lint your code: `uv run ruff check --fix .`
5. Format your code: `uv run ruff format .`
6. Commit changes: `git commit -m 'Add amazing feature'`
7. Push to branch: `git push origin feature/amazing-feature`  
8. Open a Pull Request

### Development Setup
```bash
# Clone your fork
git clone https://github.com/yourusername/astral-sql-dev-environment.git
cd astral-sql-dev-environment

# Install with development dependencies
uv sync --dev

# Set up pre-commit hooks (optional)
uv run pre-commit install
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **[Astral](https://astral.sh/)** for creating UV, UVX, and Ruff
- **[DuckDB](https://duckdb.org/)** for the incredible analytical engine  
- **[pg_duckdb](https://github.com/duckdb/pg_duckdb)** for PostgreSQL integration
- **[Marimo](https://marimo.io/)** for reactive Python notebooks
- **Docker** and **Docker Compose** for containerization

## 🆘 Support

- **GitHub Issues**: For bug reports and feature requests
- **GitHub Discussions**: For questions and community support
- **Documentation**: Check the `docs/` directory for detailed guides

---

**Built with ❤️ using Astral's cutting-edge Python toolchain**
