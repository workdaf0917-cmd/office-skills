# Common Usage Examples

## Example 1: First-Time Setup and Import

**Scenario:** Brand new installation, first time using the tool.

**Steps:**
```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Setup environment configuration
python main.py setup
# Follow prompts:
# Host: localhost
# Port: 5433
# Database: excel_data
# User: postgreRoot
# Password: ****

# 3. Test connection
python main.py test
# Output: ✅ 資料庫連接測試成功!

# 4. View available databases
python main.py databases
# Shows list of databases

# 5. Import first file (interactive mode)
python main.py process data.xlsx -i
# Select database from list or create new one

# 6. Verify results
python main.py status
python main.py history
```

**Time:** ~5 minutes

---

## Example 2: Water Quality Data Management

**Scenario:** Managing water quality data from multiple sources.

**Files:**
- `近五年高屏溪濁度資料.xlsx` - Turbidity data
- `大高雄地區各淨水場供水量114.09.01.xlsx` - Water supply data

**Commands:**
```bash
# 1. Check if Water_quality_data database exists
python main.py databases
# If not, it will be created on first import

# 2. Import turbidity data
python main.py process 近五年高屏溪濁度資料.xlsx \
  --database Water_quality_data \
  --encoding utf-8-sig

# Output:
# 數據分析完成: 156 行, 4 列
# 數據表 'table_data' 創建成功，共 156 行數據

# 3. Import water supply data
python main.py process 大高雄地區各淨水場供水量114.09.01.xlsx \
  --database Water_quality_data \
  --encoding utf-8-sig

# Output:
# 數據分析完成: 31 行, 5 列
# 數據表 'table_114_09_01' 創建成功，共 31 行數據

# 4. Check database status
python main.py status -d Water_quality_data

# Output (JSON):
{
  "connected": true,
  "tables": ["table_data", "table_114_09_01", "import_log"],
  "table_count": 3
}

# 5. View import history
python main.py history -d Water_quality_data

# Shows:
# - table_data: 156 rows from 近五年高屏溪濁度資料.xlsx
# - table_114_09_01: 31 rows from 大高雄地區各淨水場供水量114.09.01.xlsx
```

**Result:** Two tables in Water_quality_data database, ready for SQL queries.

---

## Example 3: Monthly Report Batch Processing

**Scenario:** Process monthly Excel reports from a directory.

**Directory Structure:**
```
monthly_reports/
├── 2024/
│   ├── 01/
│   │   ├── report_2024_01_01.xlsx
│   │   ├── report_2024_01_02.xlsx
│   │   └── report_2024_01_03.xlsx
│   ├── 02/
│   │   ├── report_2024_02_01.xlsx
│   │   └── report_2024_02_02.xlsx
│   └── 03/
│       └── report_2024_03_01.xlsx
```

**Commands:**
```bash
# 1. Process January reports (interactive mode for first time)
python main.py batch monthly_reports/2024/01 \
  --pattern "*.xlsx" \
  --interactive

# Interactive selection:
# 📊 可用的資料庫：
# 1. Water_quality_data
# 2. excel_data
# 3. [建立新資料庫]
#
# 請選擇資料庫: 3
# 請輸入新資料庫名稱: monthly_reports_2024
# ✅ 資料庫 'monthly_reports_2024' 建立成功

# Output:
# 找到 3 個Excel文件
# ✅ 成功: report_2024_01_01.xlsx
# ✅ 成功: report_2024_01_02.xlsx
# ✅ 成功: report_2024_01_03.xlsx
# 批量處理結果: files_processed: 3

# 2. Process February reports (use same database)
python main.py batch monthly_reports/2024/02 \
  --database monthly_reports_2024

# 3. Process March reports
python main.py batch monthly_reports/2024/03 \
  --database monthly_reports_2024

# 4. View all imports
python main.py history -d monthly_reports_2024 | head -20
```

**Result:** 6 tables in monthly_reports_2024 database.

---

## Example 4: Multi-Project Management

**Scenario:** Managing data for multiple projects in separate databases.

**Projects:**
- Project A: Environmental monitoring
- Project B: Water supply analysis
- Project C: Air quality tracking

**Commands:**
```bash
# Project A
python main.py process env_monitoring_data.xlsx -d project_a_env

# Project B
python main.py process water_supply_analysis.xlsx -d project_b_water

# Project C
python main.py process air_quality_tracking.xlsx -d project_c_air

# View all project databases
python main.py databases

# Output:
# 📊 可用的資料庫：
# 1. project_a_env
# 2. project_b_water
# 3. project_c_air
# 4. Water_quality_data
# ...

# Check individual project status
python main.py status -d project_a_env
python main.py status -d project_b_water
python main.py status -d project_c_air
```

**Result:** Clean separation of project data.

---

## Example 5: Testing and Production Workflow

**Scenario:** Test imports before deploying to production.

**Commands:**
```bash
# 1. Import to test database
python main.py process new_dataset.xlsx -d test_database

# 2. Verify test import
python main.py status -d test_database
python main.py history -d test_database

# 3. Query test data (using psql or other tools)
psql -U postgreRoot -h localhost -p 5433 -d test_database
# Run SQL queries to validate data

# 4. If test passed, import to production
python main.py process new_dataset.xlsx -d production_database

# 5. Verify production
python main.py status -d production_database
python main.py history -d production_database
```

**Safety:** Always test first!

---

## Example 6: Handling Different Encodings

**Scenario:** Import Excel files with different character encodings.

**Files:**
- English data: standard UTF-8
- Chinese data: requires UTF-8-sig
- Legacy Chinese: might need GBK or Big5

**Commands:**
```bash
# UTF-8-sig (default, recommended for Excel with Chinese)
python main.py process chinese_data.xlsx -e utf-8-sig -d my_database

# Standard UTF-8
python main.py process english_data.xlsx -e utf-8 -d my_database

# Simplified Chinese (GBK)
python main.py process simplified_chinese.xlsx -e gbk -d my_database

# Traditional Chinese (Big5)
python main.py process traditional_chinese.xlsx -e big5 -d my_database

# Batch with specific encoding
python main.py batch ./chinese_files -e utf-8-sig -d chinese_database
```

**Note:** Try utf-8-sig first; it works for most cases.

---

## Example 7: Working with Specific Sheets

**Scenario:** Excel file with multiple sheets, only need specific one.

**File:** `annual_report.xlsx`
- Sheet1: Summary
- Sheet2: Detailed Data (needed)
- Sheet3: Charts

**Commands:**
```bash
# Process only "Detailed Data" sheet
python main.py process annual_report.xlsx \
  --sheet "Detailed Data" \
  --table annual_detailed_data \
  --database reports_2024

# Verify
python main.py status -d reports_2024

# Should show:
# "tables": ["annual_detailed_data", "import_log"]
```

**Result:** Only the needed sheet is imported.

---

## Example 8: Custom Table Names

**Scenario:** Want specific table names instead of auto-generated.

**Commands:**
```bash
# Auto-generated (default)
python main.py process sales_data_Q1.xlsx -d sales_db
# Creates: table_sales_data_q1

# Custom table name
python main.py process sales_data_Q1.xlsx \
  --table sales_q1_2024 \
  --database sales_db

# Batch with custom naming (not supported, each file gets own table)
python main.py batch ./quarterly_data -d sales_db
# Creates: table_q1_data, table_q2_data, etc.
```

---

## Example 9: Automation with Shell Script

**Scenario:** Automate daily imports.

**Script:** `daily_import.sh`
```bash
#!/bin/bash
# Daily import automation script

DATE=$(date +%Y%m%d)
LOG_FILE="logs/import_${DATE}.log"
DATA_DIR="/path/to/daily/data"
DATABASE="daily_reports"

echo "===== Starting daily import at $(date) =====" | tee -a $LOG_FILE

# Check connection
if python main.py test -d $DATABASE >> $LOG_FILE 2>&1; then
    echo "✅ Database connection OK" | tee -a $LOG_FILE
else
    echo "❌ Database connection failed" | tee -a $LOG_FILE
    exit 1
fi

# Process files
python main.py batch $DATA_DIR \
    --database $DATABASE \
    --encoding utf-8-sig \
    --pattern "*.xlsx" >> $LOG_FILE 2>&1

# Check status
python main.py status -d $DATABASE >> $LOG_FILE 2>&1

echo "===== Completed at $(date) =====" | tee -a $LOG_FILE
```

**Usage:**
```bash
chmod +x daily_import.sh
./daily_import.sh

# Or with cron (daily at 2 AM)
0 2 * * * /path/to/daily_import.sh
```

---

## Example 10: Error Recovery

**Scenario:** Import failed, need to retry.

**Commands:**
```bash
# First attempt (fails)
python main.py process large_file.xlsx -d my_database
# Error: connection timeout

# Check what was imported
python main.py history -d my_database
# Shows: No recent imports or partial import

# Fix issue (restart PostgreSQL, check network)
docker restart postgres_container

# Retry (will replace existing table if any)
python main.py process large_file.xlsx -d my_database
# Success!

# Verify
python main.py status -d my_database
python main.py history -d my_database
```

---

## Example 11: Comparing Data Across Databases

**Scenario:** Compare same dataset in test vs production.

**Commands:**
```bash
# Import to both databases
python main.py process dataset.xlsx -d test_db
python main.py process dataset.xlsx -d production_db

# Check status of both
python main.py status -d test_db > test_status.json
python main.py status -d production_db > prod_status.json

# Compare
diff test_status.json prod_status.json

# Query both with psql
psql -U postgreRoot -h localhost -p 5433 -d test_db -c "SELECT COUNT(*) FROM table_dataset"
psql -U postgreRoot -h localhost -p 5433 -d production_db -c "SELECT COUNT(*) FROM table_dataset"
```

---

## Example 12: Interactive Database Creation

**Scenario:** Need new database, don't know what to call it yet.

**Commands:**
```bash
# Start import with interactive mode
python main.py process new_project_data.xlsx -i

# Interactive flow:
# 📊 可用的資料庫：
# 1. Water_quality_data
# 2. monthly_reports_2024
# 3. [建立新資料庫]
#
# 請選擇資料庫: 3
# 請輸入新資料庫名稱: new_project_2024
# ✅ 資料庫 'new_project_2024' 建立成功
#
# ✅ 已選擇資料庫: new_project_2024

# Continue with import...
# Database created and data imported in one step!
```

---

## Tips for All Examples

### Pre-flight Checklist
```bash
✓ python main.py test          # Connection works
✓ python main.py databases      # Target exists
✓ ls -lh your_file.xlsx        # File exists
✓ file your_file.xlsx          # File format correct
```

### Post-import Verification
```bash
✓ python main.py status -d your_db     # Tables created
✓ python main.py history -d your_db    # Import logged
✓ Check row counts match
✓ Query data to verify content
```

### Common Patterns
```bash
# Always use interactive mode for first time
python main.py process file.xlsx -i

# Use explicit database for scripts
python main.py process file.xlsx -d specific_database

# Always specify encoding for Chinese data
python main.py process file.xlsx -e utf-8-sig
```

---

**All examples tested and verified on v2.0**
