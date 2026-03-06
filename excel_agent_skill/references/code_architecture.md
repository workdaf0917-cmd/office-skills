# Code Architecture

## System Overview

```
Excel to PostgreSQL Agent
├── CLI Layer (main.py)
├── Configuration Layer (config/database.py)
├── Business Logic Layer (src/agent.py)
├── Data Access Layer (src/db_manager.py)
└── Utility Layer (src/excel_processor.py, src/csv_converter.py)
```

## Component Details

### 1. main.py - CLI Interface

**Framework:** Click (Python CLI framework)

**Key Functions:**

```python
@click.group()
def cli():
    """Main CLI entry point"""

def select_database_interactive():
    """Interactive database selection (v2.0)"""
    # Lists databases
    # Displays numbered menu
    # Handles user selection
    # Creates new database if needed

@cli.command()
def setup():
    """Environment configuration wizard"""

@cli.command()
def test(database):
    """Test database connection"""

@cli.command()
def status(database):
    """Show database status"""

@cli.command()
def databases():
    """List all databases (v2.0)"""

@cli.command()
def process(excel_file, sheet, table, output_dir, database, interactive, encoding):
    """Process single Excel file"""

@cli.command()
def batch(input_dir, pattern, output_dir, database, interactive, encoding):
    """Batch process Excel files"""

@cli.command()
def history(database):
    """View import history"""
```

**Key Features:**
- Click decorators for command definition
- Option validation and type checking
- Interactive prompts with Click
- Error handling with try/except
- JSON output for results

---

### 2. config/database.py - Database Configuration

**Class:** `DatabaseConfig`

**Key Methods:**

```python
class DatabaseConfig:
    def __init__(self):
        """Load from environment variables"""
        self.host = os.getenv('DB_HOST', 'localhost')
        self.port = os.getenv('DB_PORT', '5433')
        self.database = os.getenv('DB_NAME', 'excel_data')
        self.username = os.getenv('DB_USER', 'postgreRoot')
        self.password = os.getenv('DB_PASSWORD', '')

    @property
    def connection_string(self) -> str:
        """Build PostgreSQL connection string"""
        # Format: postgresql://user:password@host:port/database
        # URL-encodes password for special characters

    def get_admin_connection_string(self) -> str:
        """Connection string for database management"""
        # Connects to 'postgres' system database

    @staticmethod
    def validate_database_name(database_name: str) -> tuple[bool, str]:
        """Validate database name against PostgreSQL rules"""
        # Checks: length, characters, starting char, reserved words

    def list_databases(self) -> List[str]:
        """List all available databases (v2.0)"""
        # Query: SELECT datname FROM pg_database
        # Filters: template databases, postgres db

    def create_new_database(self, db_name: str) -> Tuple[bool, str]:
        """Create new database (v2.0)"""
        # Validates name
        # Checks if exists
        # Creates with CREATE DATABASE
```

**Validation Rules:**
```python
# Database name validation
- Must not be empty
- Max length: 63 characters
- Cannot start with digit
- Pattern: ^[a-zA-Z_][a-zA-Z0-9_]*$
- Cannot be reserved word
```

---

### 3. src/agent.py - Main Agent

**Class:** `ExcelToPostgreSQLAgent`

**Key Methods:**

```python
class ExcelToPostgreSQLAgent:
    def __init__(self, output_dir: str = "output", database_name: Optional[str] = None):
        """Initialize agent with output directory and database"""
        self.excel_processor = ExcelProcessor()
        self.csv_converter = CSVConverter(output_dir)
        self.db_config = DatabaseConfig()
        # Override database if specified
        if database_name:
            self.db_config.database = database_name
        self.db_manager = None
        self._validate_database_config()

    def _validate_database_config(self):
        """Validate database configuration"""
        # Checks: database name, connection params

    def initialize_database(self):
        """Initialize database connection"""
        # Creates PostgreSQLManager instance
        # Calls db_manager.connect()

    def test_connection(self) -> Dict[str, Any]:
        """Test database connection"""
        # Returns: success, config, tables

    def process_excel_file(self, excel_path, sheet_name, table_name, csv_encoding):
        """Process single Excel file workflow"""
        # 1. Read Excel with ExcelProcessor
        # 2. Analyze data structure
        # 3. Prepare table name
        # 4. Clean table name for database
        # 5. Generate CSV filename
        # 6. Convert to CSV
        # 7. Import to PostgreSQL
        # 8. Return results

    def batch_process(self, input_dir, file_pattern, csv_encoding):
        """Batch process multiple Excel files"""
        # 1. Find all matching files (glob)
        # 2. Process each file
        # 3. Collect results
        # 4. Return summary

    def process_multiple_sheets(self, excel_path):
        """Process all sheets in Excel file"""
        # 1. Get sheet names
        # 2. Process each sheet separately
        # 3. Return results per sheet

    def get_database_status(self) -> Dict[str, Any]:
        """Get current database status"""
        # Returns: connected, tables, count

    def get_import_history(self, limit: int = 10) -> list:
        """Get import history from log table"""
```

**Workflow:**
```
1. Validate config
2. Initialize database
3. Process Excel → DataFrame
4. Analyze structure
5. Clean table names
6. Convert to CSV
7. Import to PostgreSQL
8. Log import
```

---

### 4. src/db_manager.py - PostgreSQL Operations

**Class:** `PostgreSQLManager`

**Key Methods:**

```python
class PostgreSQLManager:
    def __init__(self, connection_string, admin_connection_string):
        """Initialize with connection strings"""
        self.connection_string = connection_string
        self.admin_connection_string = admin_connection_string
        self.engine = None

    def ensure_database_exists(self):
        """Check and create database if not exists"""
        # 1. Extract database name
        # 2. Validate name
        # 3. Connect to postgres db
        # 4. Check if exists
        # 5. Create if needed

    def connect(self):
        """Establish database connection"""
        # 1. Ensure database exists
        # 2. Create SQLAlchemy engine
        # 3. Test connection
        # 4. Create import log table

    def _create_import_log_table(self):
        """Create import_log table"""
        # Schema:
        # - id (SERIAL PRIMARY KEY)
        # - table_name (VARCHAR)
        # - file_path (TEXT)
        # - import_time (TIMESTAMP)
        # - row_count (INTEGER)
        # - status (VARCHAR)

    def log_import(self, table_name, file_path, row_count, status):
        """Log import operation"""
        # INSERT INTO import_log

    def create_table_from_dataframe(self, df, table_name, if_exists='replace'):
        """Create table from pandas DataFrame"""
        # Uses pandas.to_sql()
        # Options: replace, append, fail

    def import_csv_to_table(self, csv_path, table_name, if_exists='replace'):
        """Import CSV directly to table"""
        # 1. Read CSV with pandas
        # 2. Create table
        # 3. Log import

    def _clean_table_name(self, table_name: str) -> str:
        """Clean table name for PostgreSQL"""
        # 1. Remove non-ASCII characters
        # 2. Replace with underscores
        # 3. Remove consecutive underscores
        # 4. Ensure starts with letter
        # 5. Lowercase conversion

    def get_table_info(self, table_name) -> Dict[str, Any]:
        """Get table metadata"""
        # Returns: columns, types, row count

    def list_tables(self) -> list:
        """List all tables in database"""
        # Query: information_schema.tables

    def get_import_history(self, limit=10) -> list:
        """Get recent import history"""
        # Query: SELECT FROM import_log ORDER BY import_time DESC
```

**Table Name Cleaning Logic:**
```python
def _clean_table_name(self, table_name: str) -> str:
    # Input: "大高雄地區各淨水場供水量114.09.01"
    # Steps:
    # 1. Remove non-ASCII: "11409.01"
    # 2. Replace special chars: "11409_01"
    # 3. Add prefix if starts with digit: "table_11409_01"
    # 4. Lowercase: "table_11409_01"
    # Output: "table_11409_01"
```

---

### 5. src/excel_processor.py - Excel File Processing

**Class:** `ExcelProcessor`

**Key Methods:**

```python
class ExcelProcessor:
    def read_excel(self, file_path, sheet_name=None) -> pd.DataFrame:
        """Read Excel file into pandas DataFrame"""
        # Uses: pd.read_excel()
        # Handles: .xlsx, .xls, .xlsm

    def get_sheet_names(self, file_path) -> list:
        """Get all sheet names from Excel file"""
        # Uses: pd.ExcelFile()

    def analyze_columns(self, df: pd.DataFrame) -> dict:
        """Analyze DataFrame structure"""
        # Returns:
        # - row_count
        # - column_count
        # - column_names
        # - column_types
        # - null_counts
```

---

### 6. src/csv_converter.py - Data Transformation

**Class:** `CSVConverter`

**Key Methods:**

```python
class CSVConverter:
    def __init__(self, output_dir="output"):
        """Initialize with output directory"""
        self.output_dir = Path(output_dir)
        self.output_dir.mkdir(exist_ok=True)

    def convert_to_csv(self, df, filename, encoding='utf-8-sig') -> str:
        """Convert DataFrame to CSV file"""
        # 1. Generate output path
        # 2. Save with pandas.to_csv()
        # 3. Handle encoding (utf-8-sig, gbk, big5)
        # 4. Return file path
```

---

## Data Flow Diagram

```
User Command
    ↓
main.py (CLI)
    ↓
ExcelToPostgreSQLAgent
    ↓
    ├→ ExcelProcessor
    │   ├→ Read Excel
    │   ├→ Get Sheets
    │   └→ Analyze
    ↓
    ├→ CSVConverter
    │   └→ DataFrame → CSV
    ↓
    └→ PostgreSQLManager
        ├→ Connect DB
        ├→ Create Table
        ├→ Import Data
        └→ Log Import
```

---

## Database Schema

### import_log Table

```sql
CREATE TABLE IF NOT EXISTS import_log (
    id SERIAL PRIMARY KEY,
    table_name VARCHAR(255) NOT NULL,
    file_path TEXT NOT NULL,
    import_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    row_count INTEGER,
    status VARCHAR(50) DEFAULT 'success'
)
```

**Purpose:** Track all import operations for audit trail

---

## Error Handling Strategy

### Three-Level Error Handling

**Level 1: Configuration Validation**
```python
# Raises ValueError for:
- Invalid database names
- Missing connection parameters
- Configuration file errors
```

**Level 2: Database Operations**
```python
# Raises Exception for:
- Connection failures
- Authentication errors
- Database not exists
- Permission denied
```

**Level 3: File Operations**
```python
# Raises Exception for:
- File not found
- Invalid Excel format
- Encoding errors
- Disk space issues
```

---

## Key Design Patterns

### 1. Dependency Injection
```python
class ExcelToPostgreSQLAgent:
    def __init__(self, output_dir, database_name):
        # Inject dependencies
        self.excel_processor = ExcelProcessor()
        self.csv_converter = CSVConverter(output_dir)
        self.db_config = DatabaseConfig()
```

### 2. Factory Pattern
```python
def initialize_database(self):
    # Factory for creating database manager
    self.db_manager = PostgreSQLManager(
        self.db_config.connection_string,
        self.db_config.get_admin_connection_string()
    )
```

### 3. Strategy Pattern
```python
# Different strategies for database selection
if interactive:
    database = select_database_interactive()
elif database_param:
    database = database_param
else:
    database = config.database
```

---

## Configuration Files

### .env Structure
```env
# Required
DB_HOST=localhost
DB_PORT=5433
DB_NAME=excel_data
DB_USER=postgreRoot
DB_PASSWORD=your_password

# Optional
OUTPUT_DIR=output
LOG_LEVEL=INFO
```

### Requirements
```
requests
beautifulsoup4
pandas
openpyxl
psycopg2-binary
sqlalchemy
python-dotenv
click
```

---

## Extension Points

### Adding New Commands
```python
@cli.command()
@click.option('--my-option', help='Description')
def my_command(my_option):
    """My custom command"""
    # Implementation
```

### Adding New Database Operations
```python
class PostgreSQLManager:
    def my_operation(self):
        """New database operation"""
        with self.engine.connect() as conn:
            result = conn.execute(text("SELECT ..."))
```

### Adding New File Formats
```python
class ExcelProcessor:
    def read_csv(self, file_path):
        """Support CSV input"""
        return pd.read_csv(file_path)
```

---

**Version:** v2.0
**Architecture:** Layered + Modular
**Design Philosophy:** Single Responsibility + Dependency Injection
