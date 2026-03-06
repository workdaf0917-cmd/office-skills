# Troubleshooting Guide

## Common Issues and Solutions

### Issue 1: Cannot Connect to Database

**Error Message:**
```
❌ 無法連接到 PostgreSQL 服務器 (localhost:5433)
請檢查:
  1. PostgreSQL 服務是否正在運行
  2. 主機和端口設定是否正確
  3. 防火牆設定是否允許連接
```

**Diagnosis:**
```bash
# Check if PostgreSQL container is running
docker ps | grep postgres

# Check if port is accessible
nc -zv localhost 5433

# Check Docker Compose status
docker-compose ps
```

**Solutions:**

**Solution 1: Start PostgreSQL**
```bash
# Using Docker Compose
docker-compose up -d

# Or start specific container
docker start postgres_container
```

**Solution 2: Check Configuration**
```bash
# Verify .env settings
cat .env | grep DB_

# Expected:
# DB_HOST=localhost
# DB_PORT=5433
# DB_NAME=excel_data
# DB_USER=postgreRoot
# DB_PASSWORD=****
```

**Solution 3: Test Connection Manually**
```bash
psql -U postgreRoot -h localhost -p 5433 -d postgres
# If this works, the issue is with Python configuration
```

---

### Issue 2: Authentication Failed

**Error Message:**
```
❌ 資料庫認證失敗
請檢查 .env 文件中的設定:
  - DB_USER (目前使用者名稱)
  - DB_PASSWORD (密碼)
```

**Solution:**
```bash
# 1. Reconfigure environment
python main.py setup

# 2. Or manually edit .env
nano .env

# 3. Verify credentials in Docker Compose
cat docker-compose.yml | grep -A 5 POSTGRES

# 4. Test new configuration
python main.py test
```

---

### Issue 3: Database Does Not Exist

**Error Message:**
```
❌ 資料庫 'my_database' 不存在且無法自動創建
可能的解決方案:
  1. 檢查資料庫名稱是否正確
  2. 手動創建資料庫
  3. 確認使用者有創建資料庫的權限
```

**Solution 1: Use Interactive Mode**
```bash
python main.py process file.xlsx -i
# Select [建立新資料庫] option
```

**Solution 2: Create Manually**
```bash
psql -U postgreRoot -h localhost -p 5433 -d postgres
# In psql:
CREATE DATABASE my_database;
\q
```

**Solution 3: Grant Permissions**
```sql
-- In psql as superuser
ALTER USER postgreRoot CREATEDB;

-- Or make superuser
ALTER USER postgreRoot WITH SUPERUSER;
```

---

### Issue 4: Invalid Database Name

**Error Message:**
```
❌ 資料庫名稱無效: 資料庫名稱只能包含字母、數字和底線，且必須以字母或底線開頭
```

**Invalid Examples:**
```
❌ my-database     # Hyphens not allowed
❌ 123_database    # Cannot start with number
❌ my database     # Spaces not allowed
❌ user            # Reserved word
```

**Valid Examples:**
```
✅ my_database
✅ database_2024
✅ water_quality_data
✅ _temp_db
```

**Solution:**
Use valid format and try again:
```bash
python main.py process file.xlsx -d water_quality_data
```

---

### Issue 5: File Not Found

**Error Message:**
```
Error: Invalid value for 'EXCEL_FILE': File 'data.xlsx' does not exist.
```

**Diagnosis:**
```bash
# Check current directory
pwd

# List files
ls -la *.xlsx

# Find file
find . -name "data.xlsx"
```

**Solutions:**

**Solution 1: Use Correct Path**
```bash
# Relative path
python main.py process ./data/file.xlsx

# Absolute path
python main.py process /Users/username/data/file.xlsx
```

**Solution 2: Change Directory**
```bash
cd /path/to/excel/files
python main.py process data.xlsx
```

---

### Issue 6: Permission Denied

**Error Message:**
```
❌ 建立資料庫失敗: permission denied to create database
```

**Solution:**
```sql
-- Connect to postgres as superuser
psql -U postgres -h localhost -p 5433

-- Grant CREATE DATABASE permission
ALTER USER postgreRoot CREATEDB;

-- Or grant all privileges
ALTER USER postgreRoot WITH SUPERUSER;

-- Verify
\du postgreRoot
```

---

### Issue 7: Encoding Errors

**Error Message:**
```
UnicodeDecodeError: 'utf-8' codec can't decode byte...
```

**Solution: Try Different Encodings**
```bash
# UTF-8-sig (best for Excel)
python main.py process file.xlsx -e utf-8-sig

# Simplified Chinese
python main.py process file.xlsx -e gbk

# Traditional Chinese (legacy)
python main.py process file.xlsx -e big5

# Standard UTF-8
python main.py process file.xlsx -e utf-8
```

---

### Issue 8: Empty or Corrupt Excel File

**Error Message:**
```
❌ 處理Excel文件失敗: Excel file is empty or corrupt
```

**Diagnosis:**
```bash
# Check file size
ls -lh file.xlsx

# Try opening in Excel
open file.xlsx  # macOS
xdg-open file.xlsx  # Linux

# Check file type
file file.xlsx
```

**Solution:**
1. Re-download or re-export the file
2. Try opening and re-saving in Excel
3. Check if file is actually .csv renamed to .xlsx

---

### Issue 9: Table Already Exists

**Behavior:**
By default, tables are replaced (if_exists='replace').

**If You Want to Append:**
Currently not configurable via CLI. Edit code:
```python
# In src/db_manager.py, line ~178
df.to_sql(
    name=table_name,
    con=self.engine,
    if_exists='append',  # Change from 'replace' to 'append'
    index=False
)
```

---

### Issue 10: Out of Memory

**Error Message:**
```
MemoryError: Unable to allocate array
```

**Solution:**

**For Large Files:**
```bash
# Process in chunks (not implemented in current version)
# Workaround: Split Excel file into smaller files

# Check available memory
free -h  # Linux
vm_stat  # macOS

# Close other applications
# Restart Python process
```

---

### Issue 11: Import Takes Too Long

**Symptoms:**
- Scraping hangs
- No progress for long time

**Solutions:**

**Solution 1: Check Network**
```bash
ping your_postgresql_host
```

**Solution 2: Check Database Load**
```bash
# Connect to database
psql -U postgreRoot -h localhost -p 5433 -d postgres

# Check active connections
SELECT * FROM pg_stat_activity;

# Check locks
SELECT * FROM pg_locks;
```

**Solution 3: Optimize**
- Reduce `rate_limit` in configuration
- Use smaller `max_pages` for testing
- Check disk space: `df -h`

---

### Issue 12: CSV File Contains Garbled Characters

**Symptoms:**
Chinese characters appear as `???` or garbled text in CSV.

**Solution:**
```bash
# Always use utf-8-sig for Chinese data
python main.py process chinese_file.xlsx -e utf-8-sig

# Verify CSV encoding
file output/file.csv

# Should show: UTF-8 Unicode (with BOM) text
```

---

### Issue 13: Module Not Found

**Error Message:**
```
ModuleNotFoundError: No module named 'click'
```

**Solution:**
```bash
# Install all dependencies
pip install -r requirements.txt

# Or install individually
pip install click pandas openpyxl psycopg2-binary sqlalchemy python-dotenv

# Check installation
python -c "import click; print(click.__version__)"
```

---

### Issue 14: Docker Container Not Running

**Error Message:**
```
could not connect to server: Connection refused
```

**Solution:**
```bash
# Check Docker status
docker ps -a

# Start Docker (if not running)
# macOS
open -a Docker

# Linux
sudo systemctl start docker

# Start container
docker-compose up -d

# Check logs
docker-compose logs postgres
```

---

### Issue 15: Port Already in Use

**Error Message:**
```
Error: Port 5433 is already in use
```

**Solution:**

**Option 1: Find and Kill Process**
```bash
# Find process using port
lsof -i :5433  # macOS/Linux
netstat -ano | findstr :5433  # Windows

# Kill process
kill -9 <PID>
```

**Option 2: Use Different Port**
```bash
# Edit docker-compose.yml
ports:
  - "5434:5432"  # Use 5434 instead

# Update .env
DB_PORT=5434

# Restart
docker-compose down
docker-compose up -d
```

---

## Debugging Tips

### Enable Verbose Logging

```python
# In main.py, add at top:
import logging
logging.basicConfig(level=logging.DEBUG)
```

### Check Import Log Table

```sql
-- Connect to database
psql -U postgreRoot -h localhost -p 5433 -d your_database

-- View recent imports
SELECT * FROM import_log ORDER BY import_time DESC LIMIT 10;

-- Count imports
SELECT COUNT(*) FROM import_log;

-- Check failed imports
SELECT * FROM import_log WHERE status != 'success';
```

### Test Database Connection with Python

```python
import psycopg2

try:
    conn = psycopg2.connect(
        host="localhost",
        port=5433,
        database="excel_data",
        user="postgreRoot",
        password="your_password"
    )
    print("✅ Connection successful")
    conn.close()
except Exception as e:
    print(f"❌ Connection failed: {e}")
```

### Verify CSV Output

```bash
# Check CSV was created
ls -lh output/*.csv

# View first few lines
head -n 5 output/your_file.csv

# Count lines
wc -l output/your_file.csv

# Check encoding
file output/your_file.csv
```

---

## Getting Help

### Before Asking for Help

1. ✅ Run `python main.py test`
2. ✅ Check `python main.py status`
3. ✅ Review `python main.py history`
4. ✅ Check Docker: `docker ps`
5. ✅ Review `.env` file
6. ✅ Check error message carefully

### Include in Bug Report

- Error message (full text)
- Command used
- Python version: `python --version`
- Operating system
- Database configuration (without password)
- Steps to reproduce

### Useful Commands for Diagnosis

```bash
# System info
uname -a
python --version
pip list | grep -E '(click|pandas|psycopg2|sqlalchemy)'

# Docker info
docker --version
docker-compose --version
docker ps -a

# Database info
psql -U postgreRoot -h localhost -p 5433 -d postgres -c "SELECT version();"

# Disk space
df -h

# Memory
free -h  # Linux
vm_stat  # macOS
```

---

## Quick Fix Checklist

```bash
# If nothing works, try this sequence:

# 1. Restart Docker
docker-compose down
docker-compose up -d

# 2. Test connection
python main.py test

# 3. If still fails, recreate environment
rm .env
python main.py setup

# 4. Test again
python main.py test

# 5. Try simple import
python main.py process simple_file.xlsx -i

# 6. Check logs
docker-compose logs postgres | tail -50
```

---

**Most issues are related to:**
1. Database connection (70%)
2. File paths (15%)
3. Encoding (10%)
4. Permissions (5%)

**Always start with:**
```bash
python main.py test
```

If test passes, issue is likely with file or command syntax.
If test fails, issue is with database connection or configuration.
