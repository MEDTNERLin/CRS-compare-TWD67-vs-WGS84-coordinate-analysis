# AI Prompts Collection

## 對話紀錄摘要 (Conversation Summary)

### 原始請求
用戶要求分析「避難收容處所點位檔案v9.csv」檔案的資料錯誤問題。

### 分析過程
1. **檔案定位與複製**
   - 原始檔案位置：C:\Users\User\Desktop\碩班\114-2\遙測空資\0303\ex.1\避難收容處所點位檔案v9.csv
   - 複製到工作區：c:/軟體/遙測與空資/避難收容處所點位檔案v9.csv
   - 檔案大小：1,088,666 bytes，共5,975行資料

2. **資料分析方法**
   - 使用grep_search工具搜尋特定錯誤模式
   - 分段讀取大型CSV檔案
   - 識別字元編碼、格式和完整性問題

3. **發現的問題類型**
   - 缺失資料（空值欄位）
   - 字元編碼問題（問號字符）
   - 電話號碼格式問題（科學記號）
   - 特殊字元問題（全形符號）
   - 括號格式不一致
   - 地址格式問題
   - 座標精度問題

### 使用的AI提示詞
```
請找出"C:\Users\User\Desktop\碩班\114-2\遙測空資\0303\ex.1"資料夾中的"避難收容處所點位檔案v9"csv.檔資料哪裡有誤，並逐項列出
```

### 分析工具與技術
- **grep_search**: 搜尋特定字元模式（?, ,, E+, （, ＊）
- **read_file**: 分段讀取大型檔案
- **工作區管理**: 複製檔案到可存取的工作區

### 成果輸出
- 詳細的錯誤清單（7大類問題）
- 具體的行號和修正建議
- 完整的審計報告

### 後續任務：空間分布分析
#### 新增請求
用戶要求針對空間分布相關資訊做確認，檢查經緯度座標方面的缺漏。

#### 分析方法
- 使用grep_search工具搜尋座標格式模式
- 分析座標精度和範圍
- 識別異常座標值

#### 發現的空間資料問題
- 座標精度不足（部分記錄只有0-2位小數）
- 座標格式不一致（精度標準不統一）
- 異常座標值（超出台灣地理範圍）
- 座標範圍驗證需求

#### 使用的AI提示詞
```
後續任務請同步在audit_report.md及ai_prompts.md檔案中更新。"避難收容處所點位檔案v9.csv "中，請再針對空間分布相關資訊做確認，是否有經緯度座標方面的缺漏，並說明應如何修正。
```

#### 空間分析技術
- **座標精度分析**: 檢查小數位數分佈
- **地理範圍驗證**: 台灣本島和離島座標範圍
- **異常值檢測**: 識別超出合理範圍的座標
- **格式標準化**: 統一座標精度建議

## Data Analysis Prompts
### General Data Quality Check
```
Please analyze the dataset for data quality issues including:
- Missing values
- Duplicate records
- Inconsistent formatting
- Outliers and anomalies
```

### CSV File Analysis
```
Examine the CSV file and identify:
- Column headers and data types
- Data completeness
- Formatting inconsistencies
- Potential data entry errors
```

### Spatial Data Analysis Prompts
#### Coordinate Quality Assessment
```
Analyze coordinate data in the dataset:
- Check coordinate precision (decimal places)
- Validate coordinate ranges for Taiwan region
- Identify missing or incomplete coordinates
- Flag coordinates outside expected geographic bounds
```

#### Geographic Distribution Analysis
```
Examine spatial distribution patterns:
- Coordinate density analysis by region
- Geographic coverage assessment
- Identify clustering or gaps in distribution
- Validate coordinates against administrative boundaries
```

#### Coordinate Standardization
```
Standardize coordinate formats:
- Ensure consistent decimal precision (recommended: 6 decimal places)
- Validate coordinate reference system (WGS84)
- Check for coordinate system inconsistencies
- Format coordinates to standard decimal notation
```

#### Taiwan Geographic Validation
```
Validate coordinates for Taiwan geography:
- Main Taiwan: Longitude 120.0°-122.0°E, Latitude 22.0°-25.0°N
- Kinmen: Longitude 117.9°-118.4°E, Latitude 24.3°-24.5°N
- Matsu: Longitude 119.9°-120.5°E, Latitude 25.9°-26.4°N
- Lanyu: Longitude 121.4°-121.6°E, Latitude 22.0°-22.1°N
- Flag coordinates outside these ranges
```

#### Address-Coordinate Validation
```
Cross-reference addresses with coordinates:
- Geocode addresses to verify coordinate accuracy
- Identify mismatches between addresses and coordinates
- Flag suspicious coordinate-address pairs
- Suggest corrections for inconsistent data
```

## Geographic Data Prompts
### Coordinate Validation
```
Validate the geographic coordinates in the dataset:
- Check latitude/longitude ranges
- Identify invalid coordinate pairs
- Flag suspicious location data
```

### Address Standardization
```
Standardize address formats:
- Normalize street names
- Standardize postal codes
- Validate address completeness
```

## Report Generation Prompts
### Summary Report
```
Generate a comprehensive summary report including:
- Executive summary
- Detailed findings
- Recommendations
- Action items
```

### Data Visualization
```
Create visualizations for:
- Geographic distribution
- Data quality metrics
- Trend analysis
- Comparison charts
```

## Custom Prompts
### Project-Specific Analysis
```
[Add project-specific prompts here]
```

### Quality Assurance
```
[Add QA prompts here]
```
