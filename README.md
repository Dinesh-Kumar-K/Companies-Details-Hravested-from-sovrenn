
- Pages scraped: **1 to 26**

---

## ⚙️ Processing Steps
1. **Define timestamp function**  
 - `date_time()` → returns current IST time in `YYYY-MM-DD_HH-MM-SS` format.

2. **Parse API JSON** (`extractions`)  
 - Input: raw JSON response (converted to Python dict with `eval`)  
 - Extracts:
   - `company_name` → from `company_Id.company_name`
   - `website` → from news blocks if available
   - `url` → source API endpoint  

3. **Async fetch function** (`fetch`)  
 - Sends GET request with `aiohttp`  
 - Parses result with `extractions`

4. **Main async runner** (`run`)  
 - Creates tasks for all URLs  
 - Runs tasks sequentially with 1s delay  
 - Collects all results into list of tuples

5. **Output DataFrame**
 - Columns:  
   - `company_name`  
   - `website`  
   - `url`

6. **Save results**
 - Excel file path:  
   ```
   /content/drive/MyDrive/Company Projects/Sovrenn/data/Companies Details Hravested from sovrenn output file 05-12-2024.xlsx
   ```

---

## 📊 Output
- **Row count:** equal to total news items scraped  
- **Columns:**
- `company_name` → Company name from Sovrenn news  
- `website` → Extracted company website (if present)  
- `url` → API endpoint from which record was fetched  

---

## 🚀 Next Steps
- Add retry logic for failed requests  
- Replace `eval` with `json.loads()` for safer parsing  
- Handle pagination dynamically (auto-detect last page instead of hardcoding 26)  
- Add deduplication of companies by name or website  

