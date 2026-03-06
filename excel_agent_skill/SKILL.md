---
name: excel-to-postgresql-agent
description: Import Excel files to PostgreSQL with database selection
---

# Excel to PostgreSQL Agent Skill

## 🎯 When to Use This Skill

Use this skill when you need to:
- Convert Excel files (.xlsx, .xls, .xlsm) to PostgreSQL database
- Import Excel data into PostgreSQL automatically
- Manage multiple databases and dynamically select target database
- Process single or batch Excel files
- Validate and transform Excel data for database import
- Handle Chinese/multilingual Excel files with proper encoding

## 📋 Quick Start

### Basic Commands

```bash
# View available databases
python main.py databases

# Interactive database selection and import
python main.py process data.xlsx -i

# Import to specific database
python main.py process data.xlsx -d Water_quality_data

# Batch process multiple files
python main.py batch ./excel_files -i
```

## 🔧 Core Features

### 1. Dynamic Database Selection (v2.0 NEW)

**List all databases:**
```bash
python main.py databases
```

**Interactive selection:**
```bash
python main.py process file.xlsx --interactive
python main.py batch ./files --interactive
```

**Create new database on-the-fly:**
- Select "[建立新資料庫]" in interactive mode
- Automatic validation of database names
- Instant creation and usage

### 2. Single File Processing

```bash
# Process all sheets
python main.py process data.xlsx

# Process specific sheet
python main.py process data.xlsx --sheet "Sheet1"

# Specify table name
python main.py process data.xlsx --table custom_name

# Specify encoding
python main.py process data.xlsx --encoding utf-8-sig
```

### 3. Batch Processing

```bash
# Process all .xlsx files in directory
python main.py batch ./data_folder

# Custom file pattern
python main.py batch ./data --pattern "*.xls"

# With database selection
python main.py batch ./monthly_data -d analytics_2024
```

### 4. Database Management

```bash
# Test connection
python main.py test

# Check database status
python main.py status

# View import history
python main.py history

# Setup environment
python main.py setup
```

## 📚 Command Reference

### Available Commands

| Command | Description | Options |
|---------|-------------|---------|
| `setup` | Configure environment | - |
| `test` | Test database connection | `-d` database |
| `status` | Show database status | `-d` database |
| `databases` | List all databases | - |
| `process` | Process single Excel file | `-i`, `-d`, `-s`, `-t`, `-e` |
| `batch` | Batch process Excel files | `-i`, `-d`, `-p`, `-e` |
| `history` | View import history | `-d` database |

### Common Options

| Option | Short | Description | Default |
|--------|-------|-------------|---------|
| `--database` | `-d` | Specify database name | From .env |
| `--interactive` | `-i` | Interactive database selection | Off |
| `--sheet` | `-s` | Specify sheet name | All sheets |
| `--table` | `-t` | Specify table name | Filename |
| `--output-dir` | `-o` | Output directory | `output` |
| `--pattern` | `-p` | File pattern | `*.xlsx` |
| `--encoding` | `-e` | CSV encoding | `utf-8-sig` |

## 💡 Common Patterns

### Pattern 1: Water Quality Data Management

```bash
# Setup database
python main.py databases

# Import turbidity data
python main.py process 近五年高屏溪濁度資料.xlsx -d Water_quality_data

# Import water supply data
python main.py process 大高雄地區各淨水場供水量114.09.01.xlsx -d Water_quality_data

# Check results
python main.py status -d Water_quality_data
python main.py history -d Water_quality_data
```

### Pattern 2: Monthly Report Processing

```bash
# Interactive mode for first time
python main.py batch ./monthly_reports/2024/01 -i

# Select or create "monthly_reports_2024" database
# All files imported to same database

# Later months can use direct mode
python main.py batch ./monthly_reports/2024/02 -d monthly_reports_2024
```

### Pattern 3: Multi-Project Management

```bash
# Project A
python main.py process project_a_data.xlsx -d project_a_db

# Project B
python main.py process project_b_data.xlsx -d project_b_db

# View all projects
python main.py databases
```

### Pattern 4: Testing and Production

```bash
# Test environment
python main.py process test_data.xlsx -d test_database
python main.py status -d test_database

# Verify results, then production
python main.py process production_data.xlsx -d production_database
```

## 🔍 Code Architecture

### Main Components

1. **main.py** - CLI interface with Click framework
   - Command definitions
   - Interactive database selection
   - Error handling

2. **config/database.py** - Database configuration
   - Connection string management
   - Database validation
   - List and create databases

3. **src/agent.py** - Main agent orchestration
   - Workflow coordination
   - Single and batch processing

4. **src/db_manager.py** - PostgreSQL operations
   - Database connection
   - Table creation
   - CSV import
   - Import logging

5. **src/excel_processor.py** - Excel file handling
   - Read Excel files
   - Analyze data structure
   - Extract sheets

6. **src/csv_converter.py** - Data transformation
   - Convert DataFrames to CSV
   - Handle encoding

### Data Flow

```
Excel File (.xlsx)
    ↓
ExcelProcessor (read + analyze)
    ↓
DataFrame (pandas)
    ↓
CSVConverter (transform)
    ↓
CSV File (output/)
    ↓
PostgreSQLManager (import)
    ↓
PostgreSQL Database
```

## ⚙️ Configuration

### Environment Variables (.env)

```env
# PostgreSQL Configuration
DB_HOST=localhost
DB_PORT=5433
DB_NAME=excel_data
DB_USER=postgreRoot
DB_PASSWORD=your_password

# Optional
OUTPUT_DIR=output
LOG_LEVEL=INFO
```

### Database Naming Rules

✅ **Allowed:**
- Letters: `a-z`, `A-Z`
- Numbers: `0-9` (not at start)
- Underscore: `_`
- Example: `water_quality_data`, `project_2024`

❌ **Not Allowed:**
- Special characters: `-`, `.`, `space`
- Starting with number: `2024_data`
- PostgreSQL reserved words: `user`, `public`, `postgres`
- Max length: 63 characters

### Encoding Options

| Encoding | Use Case |
|----------|----------|
| `utf-8-sig` | Excel files (default, recommended) |
| `utf-8` | Standard UTF-8 files |
| `gbk` | Simplified Chinese |
| `big5` | Traditional Chinese (legacy) |

## 🐛 Error Handling

### Common Errors

**Cannot connect to database:**
```bash
# Check Docker container
docker ps | grep postgres

# Test connection
python main.py test
```

**Database doesn't exist:**
```bash
# Use interactive mode to create
python main.py process file.xlsx -i
# Select [建立新資料庫]
```

**Authentication failed:**
```bash
# Reconfigure environment
python main.py setup
```

**Invalid database name:**
```
Use valid format: letters, numbers, underscore only
Must start with letter or underscore
```

## 📊 Best Practices

### 1. Database Organization

```
project/
├── Water_quality_data      # Water quality datasets
├── monthly_reports_2024    # Monthly reports
├── project_a_db           # Project A data
├── project_b_db           # Project B data
└── test_database          # Testing
```

### 2. File Organization

```
data/
├── raw/              # Original Excel files
├── processed/        # Processed files
└── archive/          # Historical files
```

### 3. Regular Backups

```bash
# Backup database
pg_dump -U postgreRoot -d Water_quality_data > backup.sql

# Restore
psql -U postgreRoot -d Water_quality_data < backup.sql
```

### 4. Pre-import Checklist

```bash
✅ python main.py test              # Connection OK
✅ python main.py databases         # Database exists
✅ ls -lh data.xlsx                 # File exists
✅ python main.py status -d target  # Target status
```

## 🚀 Advanced Usage

### Automation Script

```bash
#!/bin/bash
# auto_import.sh

DATABASE="analytics_2024"

# Check database exists
python main.py databases | grep -q "$DATABASE" || {
  echo "Creating database..."
  python main.py process dummy.xlsx -i
}

# Batch import
python main.py batch ./data \
  --database "$DATABASE" \
  --encoding utf-8-sig

# Check results
python main.py status -d "$DATABASE"
python main.py history -d "$DATABASE"
```

### Conditional Processing

```bash
#!/bin/bash
# conditional_import.sh

for file in *.xlsx; do
  if [[ $file == *"water"* ]]; then
    DB="Water_quality_data"
  elif [[ $file == *"report"* ]]; then
    DB="monthly_reports"
  else
    DB="general_data"
  fi

  python main.py process "$file" -d "$DB"
done
```

## 📖 Key Concepts

### 1. Table Name Cleaning

Original filename with Chinese/special characters:
```
大高雄地區各淨水場供水量114.09.01.xlsx
```

Cleaned table name:
```
table_114_09_01
```

CSV filename includes both:
```
大高雄地區各淨水場供水量114.09.01_[table_114_09_01].csv
```

### 2. Import Logging

Every import is logged in `import_log` table:
- Table name
- Source file path
- Import timestamp
- Row count
- Success/failure status

### 3. Priority Order

Database selection priority:
1. Interactive selection (`-i`)
2. Command-line parameter (`-d`)
3. Environment variable (`.env` DB_NAME)

## 🎓 Learning Resources

### Full Documentation

- **使用指南.md** (25 KB) - Complete user guide with all syntax
- **DATABASE_SELECTION.md** (6.8 KB) - Database selection feature guide
- **QUICK_REFERENCE.md** (3.0 KB) - Quick reference card
- **FEATURE_SUMMARY.md** (7.1 KB) - Technical implementation details
- **文件索引.md** (8.0 KB) - Documentation index

### Code Examples

See references section for complete code implementations of:
- Database configuration and validation
- Excel processing and analysis
- PostgreSQL operations
- CLI interface design
- Error handling patterns

## 🔗 Dependencies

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

## 📝 Quick Tips

- Always use `-i` for first-time database selection
- Use `utf-8-sig` encoding for Excel files with Chinese characters
- Check `history` command to verify imports
- Test with small files first
- Backup databases before major imports
- Use meaningful database names for easy management

## 🎯 Success Criteria

After import, verify:
```bash
# 1. Connection successful
python main.py test -d your_database

# 2. Tables created
python main.py status -d your_database

# 3. Data imported
python main.py history -d your_database

# 4. Row count matches
# Check import_log table for row counts
```

---

**Version:** v2.0
**Last Updated:** 2024-11-24
**Status:** Production Ready
