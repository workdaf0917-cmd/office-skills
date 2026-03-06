# Command Reference

## All Available Commands

### 1. setup - Environment Configuration

**Syntax:**
```bash
python main.py setup
```

**Description:**
Interactive setup for database connection parameters. Creates or updates `.env` file.

**No options required.**

---

### 2. test - Test Database Connection

**Syntax:**
```bash
python main.py test [OPTIONS]
```

**Options:**
| Option | Short | Type | Default | Description |
|--------|-------|------|---------|-------------|
| --database | -d | TEXT | From .env | Database name to test |

**Examples:**
```bash
# Test default database
python main.py test

# Test specific database
python main.py test -d Water_quality_data
```

**Success Output:**
```
✅ 資料庫連接測試成功!
主機: localhost
端口: 5433
資料庫: Water_quality_data
使用者: postgreRoot
現有表數量: 5
現有表: table_data, table_114_09_01, import_log
```

---

### 3. status - Database Status

**Syntax:**
```bash
python main.py status [OPTIONS]
```

**Options:**
| Option | Short | Type | Default | Description |
|--------|-------|------|---------|-------------|
| --database | -d | TEXT | From .env | Database to check |

**Examples:**
```bash
# Check default database
python main.py status

# Check specific database
python main.py status -d excel_data
```

**Output Format (JSON):**
```json
{
  "connected": true,
  "tables": ["table_data", "table_114_09_01", "import_log"],
  "table_count": 3
}
```

---

### 4. databases - List All Databases (NEW v2.0)

**Syntax:**
```bash
python main.py databases
```

**Description:**
Lists all available databases on PostgreSQL server. Marks current configured database with ⭐.

**No options required.**

**Example Output:**
```
連接到 PostgreSQL 伺服器: localhost:5433
正在獲取資料庫列表...

📊 可用的資料庫：
==================================================
  1. Water_quality_data ⭐ (當前)
  2. excel_data
  3. postgreRoot
  4. public_works
==================================================

總計: 4 個資料庫
```

---

### 5. process - Process Single Excel File

**Syntax:**
```bash
python main.py process EXCEL_FILE [OPTIONS]
```

**Required Arguments:**
| Argument | Type | Description |
|----------|------|-------------|
| EXCEL_FILE | PATH | Path to Excel file (must exist) |

**Options:**
| Option | Short | Type | Default | Description |
|--------|-------|------|---------|-------------|
| --sheet | -s | TEXT | All sheets | Specific sheet name |
| --table | -t | TEXT | Filename | Custom table name |
| --output-dir | -o | TEXT | output | Output directory |
| --database | -d | TEXT | From .env | Target database |
| --interactive | -i | FLAG | False | Interactive database selection |
| --encoding | -e | CHOICE | utf-8-sig | CSV encoding (utf-8/utf-8-sig/gbk/big5) |

**Examples:**
```bash
# Basic - process all sheets
python main.py process data.xlsx

# Process specific sheet
python main.py process report.xlsx -s "Sheet1"

# Interactive database selection (NEW)
python main.py process data.xlsx -i

# Specify database
python main.py process data.xlsx -d Water_quality_data

# Custom table name
python main.py process data.xlsx -t my_custom_table

# Full example
python main.py process report.xlsx -s "月報表" -d analytics_db -e utf-8 -o ./results
```

**Output:**
```json
{
  "excel_path": "data.xlsx",
  "csv_path": "output/data_[table_data].csv",
  "original_table_name": "data",
  "clean_table_name": "table_data",
  "csv_filename": "data_[table_data].csv",
  "analysis": {
    "row_count": 150,
    "column_count": 8
  },
  "success": true
}
```

---

### 6. batch - Batch Process Excel Files

**Syntax:**
```bash
python main.py batch INPUT_DIR [OPTIONS]
```

**Required Arguments:**
| Argument | Type | Description |
|----------|------|-------------|
| INPUT_DIR | PATH | Directory containing Excel files |

**Options:**
| Option | Short | Type | Default | Description |
|--------|-------|------|---------|-------------|
| --pattern | -p | TEXT | *.xlsx | File matching pattern |
| --output-dir | -o | TEXT | output | Output directory |
| --database | -d | TEXT | From .env | Target database |
| --interactive | -i | FLAG | False | Interactive database selection |
| --encoding | -e | CHOICE | utf-8-sig | CSV encoding |

**File Patterns:**
| Pattern | Matches |
|---------|---------|
| `*.xlsx` | All .xlsx files (default) |
| `*.xls` | All .xls files |
| `*.xlsm` | All .xlsm files |
| `report_*.xlsx` | Files starting with "report_" |
| `*_data.xlsx` | Files ending with "_data" |

**Examples:**
```bash
# Basic - process all .xlsx files
python main.py batch ./excel_files

# Custom pattern
python main.py batch ./data -p "*.xls"

# Interactive database selection (NEW)
python main.py batch ./monthly_reports -i

# Specify database
python main.py batch ./reports -d monthly_data

# Full example
python main.py batch ./data_2024 -p "report_*.xlsx" -d analytics_2024 -o ./results
```

**Output:**
```json
{
  "input_dir": "./excel_files",
  "file_pattern": "*.xlsx",
  "files_found": 3,
  "files_processed": 3,
  "success": true,
  "results": [...]
}
```

---

### 7. history - View Import History

**Syntax:**
```bash
python main.py history [OPTIONS]
```

**Options:**
| Option | Short | Type | Default | Description |
|--------|-------|------|---------|-------------|
| --database | -d | TEXT | From .env | Database to query |

**Examples:**
```bash
# View default database history
python main.py history

# View specific database history
python main.py history -d Water_quality_data
```

**Output Format:**
```
匯入歷史記錄:
--------------------------------------------------------------------------------
表名: table_114_09_01
文件: /path/to/file.xlsx
時間: 2024-11-24 14:35:22
行數: 31
狀態: success
--------------------------------------------------------------------------------
```

---

## Option Details

### --database / -d (Database Name)

**Available in:** test, status, process, batch, history

**Usage:**
```bash
# Specify database explicitly
python main.py process data.xlsx -d my_database

# Use with any command
python main.py test -d production_db
python main.py status -d analytics_db
python main.py history -d Water_quality_data
```

**Database Naming Rules:**
- ✅ Letters (a-z, A-Z), numbers (0-9), underscore (_)
- ✅ Must start with letter or underscore
- ✅ Max length: 63 characters
- ❌ No hyphens, spaces, or special characters
- ❌ Cannot start with number
- ❌ No PostgreSQL reserved words (user, public, postgres)

---

### --interactive / -i (Interactive Mode) (NEW v2.0)

**Available in:** process, batch

**Usage:**
```bash
# Enable interactive database selection
python main.py process file.xlsx -i
python main.py batch ./files -i
```

**What it does:**
1. Lists all available databases
2. Shows numbered menu
3. Option to create new database
4. Validates database name
5. Returns selected database

**Interactive Flow:**
```
📊 可用的資料庫：
==================================================
  1. Water_quality_data
  2. excel_data
  3. test_db
  4. [建立新資料庫]
==================================================

請選擇資料庫 (1-4) [1]: 2

✅ 已選擇資料庫: excel_data
```

---

### --encoding / -e (CSV Encoding)

**Available in:** process, batch

**Choices:** utf-8, utf-8-sig, gbk, big5

**Default:** utf-8-sig

**Usage:**
```bash
# Use utf-8-sig (default, recommended for Excel)
python main.py process data.xlsx -e utf-8-sig

# Standard UTF-8
python main.py process data.xlsx -e utf-8

# Simplified Chinese
python main.py process data.xlsx -e gbk

# Traditional Chinese (legacy)
python main.py process data.xlsx -e big5
```

**When to use:**
| Encoding | Use Case |
|----------|----------|
| utf-8-sig | Excel files, Chinese characters (default) |
| utf-8 | Standard UTF-8 files |
| gbk | Simplified Chinese systems |
| big5 | Traditional Chinese legacy systems |

---

## Priority Rules

### Database Selection Priority

When multiple database specifications exist:

1. **Interactive selection** (`-i` flag) - Highest priority
2. **Command-line parameter** (`-d database_name`)
3. **Environment variable** (`.env` file `DB_NAME`) - Lowest priority

**Example:**
```bash
# .env file: DB_NAME=default_db

# Uses interactive selection (priority 1)
python main.py process file.xlsx -i

# Uses analytics_db (priority 2)
python main.py process file.xlsx -d analytics_db

# Uses default_db from .env (priority 3)
python main.py process file.xlsx
```

---

## Common Command Combinations

### First-Time Setup Workflow

```bash
# 1. Setup environment
python main.py setup

# 2. Test connection
python main.py test

# 3. View available databases
python main.py databases

# 4. Import first file (interactive)
python main.py process data.xlsx -i
```

### Daily Operations

```bash
# Quick import to known database
python main.py process new_data.xlsx -d Water_quality_data

# Batch process monthly reports
python main.py batch ./monthly_data -d reports_2024

# Check results
python main.py status -d reports_2024
python main.py history -d reports_2024
```

### Testing Workflow

```bash
# Test database
python main.py process test_file.xlsx -d test_database

# Verify
python main.py status -d test_database

# Production (if test passed)
python main.py process prod_file.xlsx -d production_database
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error (connection, file not found, etc.) |
| Non-zero | Specific error (check error message) |

---

## Help Commands

```bash
# Main help
python main.py --help

# Command-specific help
python main.py process --help
python main.py batch --help
python main.py test --help
```

---

**Version:** v2.0
**Last Updated:** 2024-11-24
