# Data Modeling

## System Constraints (MANDATORY)

 **These rules MUST be followed during all operations:**

1. **Don't create any relationships** - Relationship creation is excluded from this phase
2. **Don't create any calculations** - Calculation/measure creation is excluded from this phase
3. **Don't create extra Tables** - Only import tables from the provided input
4. **Perform only specified tasks** - Stick strictly to specified requirements
5. **Follow the Input** - Never deviate from the provided input data and structure. Do not make any assumptions beyond the given information.

## Purpose

Automate the complete Power BI data model creation workflow by:

1. **Starting Power BI MCP Server** - Start Power BI MCP server to facilitate communication
2. **Prompting User for Manual Launch** - Instruct user to open Power BI Desktop manually
3. **Waiting for User Confirmation** - Pause workflow until user confirms Power BI is open
4. **Establishing MCP Connection** - Connect to running Power BI Desktop instance after confirmation
5. **Importing Tables** - Load all tables from given input sequence one after another using MCP tools. 
6. **Table Count Validation** - Ensure all tables are imported successfully
7. **Providing Progress Update** - Notify the user about the progress

---

### STEP 1.1: Start Power BI MCP Server

**Purpose:** Establish connection to Power BI Desktop for programmatic model operations.

**Process:**

1. **Check if MCP Server is already running:**

- Execute PowerShell to find the server process (adjust "MCP-Server-Name" to your actual executable name):

```powershell
$mcp = Get-Process | Where-Object { $_.ProcessName -like "*MCP*PowerBI*" }
if ($mcp) { Write-Output "[INFO] MCP Server is already running (PID: $($mcp.Id))" }

```

2. **Start the MCP Server (if stopped):**

- **Action:** If no process is found, launch the executable.

```powershell
# Replace with your actual MCP server launch command
Start-Process -FilePath "cmd.exe" -ArgumentList "/k python C:\Path\To\mcp_server.py" -WindowStyle Minimized

```

- **Wait:** Pause for 5-10 seconds to allow initialization.

3. **Verify Connectivity (Port Check):**

- **Crucial Step:** Do not proceed without a handshake.

```powershell
$connection = Test-NetConnection -ComputerName localhost -Port 5000 -InformationLevel Quiet
if ($connection) { Write-Output "[SUCCESS] Connected to MCP Server on Port 5000" }
else { Write-Error "[ERROR] MCP Server not responding. Check configuration." }

```

### STEP 1.2: Check Running Power BI Instances

**Purpose:** Verify no other Power BI instances are interfering with the new model session (optional check).

**Process:**

1. **Query Active Interactive Instances (Optional):**

- Filter specifically for `PBIDesktop` processes that have a visible window title:

```powershell
$instances = Get-Process -Name "PBIDesktop" -ErrorAction SilentlyContinue | Where-Object { $_.MainWindowTitle -ne "" }
```

2. **Display Summary:**

- If instances are found, log them:

```
[INFO] X running Power BI instance(s) detected:
- Instance: [MainWindowTitle] (PID: [Id])
```

- If `$instances` is null/empty:
- Log: `[INFO] No active Power BI instances found`
- Proceed to Step 2.

---

### STEP 1.3: Ready for User Action

**Purpose:** Complete initialization phase and prepare for manual Power BI Desktop launch.

**Process:**

1. **Log Readiness:**
   - Log: `[INFO] MCP Server initialized and ready`
   - Log: `[READY] Waiting for user to open Power BI Desktop manually`

2. **Proceed to STEP 2:**
   - Agent will now prompt user to open Power BI Desktop
   - No automatic launch or termination will occur



## STEP 2: LAUNCH POWER BI DESKTOP

### STEP 2.1: Prompt User to Open Power BI Desktop Manually

**Purpose:** Initiate Power BI Desktop through user action, avoiding automated launch issues and permission restrictions.

**Process:**

1. **Display User Instruction:**

   Display a clear prompt to the user:
   
   ```
   [ACTION REQUIRED]
   
   Please open Power BI Desktop manually on your system.
   
   You can launch Power BI Desktop by:
   - Double-clicking the Power BI Desktop application
   - Searching for "Power BI Desktop" in Windows Start menu
   - Or by running: Start-Process "PBIDesktopStore.exe" (if installed via Store)
   
   Waiting for your confirmation...
   ```

2. **Log the Request:**
   - Log: `[INFO] Awaiting user to open Power BI Desktop manually`

---

### STEP 2.2: Wait for User Confirmation

**Purpose:** Pause workflow until user explicitly confirms Power BI Desktop is open and ready.

**Process:**

1. **Confirmation Prompt:**

   Ask the user to confirm:
   
   ```
   ✓ Is Power BI Desktop now open on your system?
   
   [YES - Power BI Desktop is opened]  [NO - Still opening]
   ```

2. **Validation Logic:**

   ```
   IF User clicks [YES]:
       → Proceed to STEP 2.3 (Verify local instance)
       → Log: [INFO] User confirmed Power BI Desktop is open
   
   ELSE IF User clicks [NO]:
       → Display retry message
       → Re-display instruction from STEP 2.1
       → Wait for next confirmation attempt
       → Log: [INFO] User not ready. Awaiting confirmation again.
   ```

---

### STEP 2.3: Verify Local Power BI Instance Running

**Purpose:** Confirm that Power BI Desktop process is active before attempting MCP connection.

**Process:**

1. **Check Power BI Process:**

   ```powershell
   $pbi = Get-Process -Name "PBIDesktop" -ErrorAction SilentlyContinue | Where-Object { $_.MainWindowTitle -ne "" }
   ```

2. **Validation Results:**

   ```
   IF $pbi process found:
       → Log: [SUCCESS] Power BI Desktop process detected (PID: $($pbi.Id))
       → Extract Port Number from instance
       → Proceed to STEP 3 (Configure via MCP Server)
   
   ELSE IF $pbi not found:
       → Log: [WARNING] Power BI Desktop process not detected
       → Display message: "Power BI Desktop was not found. Please ensure it is fully loaded and try again."
       → Return to STEP 2.2 (Wait for confirmation again)
   ```

3. **Log Instance Details:**
   - Log: `[INFO] Power BI Instance Ready`
   - Log: `[INFO] Main Window Title: [MainWindowTitle]`

---

### STEP 2.4: Establish MCP Connection and Grant Permissions

**Purpose:** Establish MCP Server connection to the running Power BI instance and grant write-action permissions.

**Process:**

1. **List Local Instances:**
   - Use MCP Server connection_operations to list running Power BI instances:
   
   ```json
   {
      "request": {
         "operation": "ListLocalInstances"
      }
   }
   ```

2. **Extract Connection Port:**
   - Retrieve the port number from the running Power BI instance
   - Log: `[INFO] Detected Power BI instance port: <port>`

3. **Establish MCP Connection:**
   - Create MCP connection to specified port:
   
   ```json
   {
      "request": {
         "operation": "Connect",
         "dataSource": "localhost:<port>",
         "connectionString": "Data Source=localhost:<port>;Application Name=MCP-PBIModeling"
      }
   }
   ```
   - Log: `[INFO] Establishing connection to Power BI instance on localhost:<port>`

4. **Grant Write-Action Permissions:**
   - Use MCP Server to request write permissions from Power BI Desktop:
   
   ```json
   {
      "request": {
         "operation": "GrantPermissions",
         "permission": "WriteActions",
         "connectionName": "MCP-PBIModeling"
      }
   }
   ```
   - Log: `[INFO] Requesting write-action permissions from Power BI Desktop`
   - Wait for user authorization in Power BI Desktop (if prompt appears)
   - Log: `[SUCCESS] Write-action permissions granted`

5. **Validate Connection Handshake:**
   - MCP server performs connection test to verify bidirectional communication
   - Log: `[SUCCESS] Connected to Power BI instance on localhost:<port>`
   - Log: `[SUCCESS] MCP ↔ Power BI handshake verified`
   - Proceed to STEP 3 (Load Tables)

## STEP 3: LOAD AND REFRESH TABLES SEQUENTIALLY VIA MCP SERVER (table_operations)

### STEP 3.1: Import and Refresh Tables One at a Time

**Purpose:** Load each table from input structure into Power BI Desktop instance and immediately refresh it before proceeding to the next table.

**Input Format:** Table definitions with M Query (Power Query) specifications
```
Table 1: CUSTOMER_SNOWFLAKE
mquery: [Power Query M code]

Table 2: ORDERS
mquery: [Power Query M code]

Table 3: LINEITEM_SNOWFLAKE
mquery: [Power Query M code]
```

**Process:**

1. **Sequential Load-Refresh Cycle:**
   - MCP server retrieves table definitions from input structure one at a time
   - For each table in sequence:
     - Extract table name (e.g., "CUSTOMER_SNOWFLAKE")
     - Extract M Query code (Power Query formula)
     - Create new query in Power BI data model
     - Initiate query load
     - Log: `[LOADING] Table [N] of [Total]: [TableName]`
     - Wait for table load to complete
     - Log: `[SUCCESS] Table [TableName] loaded into Power BI`
     
     **IMMEDIATELY REFRESH THIS TABLE:**
     - Initiate refresh for this specific table only
     - Log: `[REFRESHING] Table [N] of [Total]: [TableName]`
     - Monitor refresh progress for this table
     - Wait for table refresh to complete
     - Log: `[REFRESH SUCCESS] Table [TableName] refreshed successfully`
     
     - Proceed to next table

2. **Sequential Load-Refresh Completion:**
   - MCP server waits for each table's load AND refresh to complete before proceeding to next table
   - Track load-refresh status for each table sequentially
   - After all tables complete load-refresh cycle: Log: `[COMPLETE] All [N] tables loaded and refreshed successfully`
   - Proceed to STEP 4

3. **Load-Refresh Status Validation:**
   - After each table's load-refresh cycle completes, verify no errors occurred
   - If any table failed to load or refresh, mark it for retry in STEP 4.4
   - Log: `[VALIDATION] Table [TableName] load-refresh cycle completed successfully`

---

## STEP 4: TABLE COUNT VALIDATION AND FAILED TABLE RETRY

### STEP 4.1: Count Tables in Power BI Instance

**Purpose:** Verify all tables from input have been successfully loaded and refreshed into Power BI.

**Process:**

1. **Query Power BI Instance:**
   - MCP server connects to active Power BI Desktop instance
   - MCP server retrieves list of all loaded tables
   - MCP server counts total number of tables in Power BI: **PowerBI_Table_Count**
   - Log: `[INFO] Power BI Instance Table Count: [PowerBI_Table_Count]`

2. **Count Tables in Input:**
   - MCP server counts total number of table definitions in input structure: **Input_Table_Count**
   - Log: `[INFO] Input Structure Table Count: [Input_Table_Count]`

---

### STEP 4.2: Validate Table Counts Match

**Purpose:** Ensure all input tables have been loaded and refreshed to Power BI.

**Validation Logic:**

1. **Compare Counts:**
   ```
   IF PowerBI_Table_Count == Input_Table_Count:
       → PROCEED to STEP 5 (Completion Notification)
       → Log: [VALIDATED] Table count verification: PASSED ✓
   
   ELSE IF PowerBI_Table_Count < Input_Table_Count:
       → IDENTIFY MISSING TABLES (Go to STEP 4.3 - Identify Failed Tables)
       → Log: [ERROR] Table count mismatch detected
   
   ELSE IF PowerBI_Table_Count > Input_Table_Count:
       → LOG WARNING: Extra tables detected in Power BI
       → PROCEED to STEP 5 (Completion Notification)
   ```

2. **Logging:**
   - If counts match: `[VALIDATED] Table count verification: PASSED ✓`
   - If counts differ: `[ERROR] Table count mismatch - Initiating failed table identification`

---

### STEP 4.3: Identify Failed Tables

**Purpose:** Identify tables that failed to load or refresh during the sequential load-refresh phase.

**Process (If Table Count Mismatch):**

1. **Compare Table Lists:**
   - MCP server compares input table names against loaded table names in Power BI
   - MCP server creates list of missing/failed tables: **Failed_Tables**
   - Log: `[ALERT] Failed Tables Identified: [Failed_Table_Name_1], [Failed_Table_Name_2]`
   - Count total failed tables: **Failed_Table_Count**

2. **Log Failed Table Details:**
   - For each failed table, log:
     - Table name
     - Expected M Query code
     - Reason for failure (load error or refresh error)

3. **Proceed to STEP 4.4 (Reload Failed Tables)**

---

### STEP 4.4: Reload and Refresh Failed Tables Only

**Purpose:** Reload and immediately refresh only the tables that failed during the initial sequential load-refresh phase.

**Process:**

1. **Selective Load-Refresh Cycle (SEQUENTIAL - Failed Tables Only):**
   - MCP server initiates loading for ONLY the failed tables in sequence
   - For each failed table in order:
     - Retrieve table definition from input
     - Create/recreate query in Power BI data model
     - Initiate query load
     - Log: `[RETRY] Reloading failed table [N] of [Failed_Count]: [TableName]`
     - Wait for table load to complete
     - Log: `[RETRY SUCCESS] Table [TableName] loaded`
     
     **IMMEDIATELY REFRESH THIS FAILED TABLE:**
     - Initiate refresh for this specific table only
     - Log: `[RETRY REFRESH] Refreshing failed table [N] of [Failed_Count]: [TableName]`
     - Monitor refresh progress
     - Wait for table refresh to complete
     - Log: `[RETRY REFRESH SUCCESS] Table [TableName] refreshed successfully`
     
     - Proceed to next failed table

2. **Sequential Reload-Refresh Completion:**
   - MCP server waits for each failed table's load AND refresh to complete before retrying next
   - After all failed tables complete: Log: `[RETRY COMPLETE] All failed tables reloaded and refreshed`
   - Proceed to validation

3. **Return to Validation:**
   - After reload-refresh completes, return to STEP 4.1 (Count Tables)
   - Return to STEP 4.2 (Compare Counts)
   - If counts still don't match, repeat STEP 4.3-4.4 validation cycle
   - If counts match, proceed to STEP 5 (Completion Notification)

---

## STEP 5: COMPLETION NOTIFICATION

### STEP 5.1: Display Success Notification to User

**Purpose:** Notify user that data load and validation are complete.

**Process (When Table Count Validation PASSES):**

1. **Display User Notification Popup:**

   **Popup Title:** "✓ Data Model Loading Complete"

   **Popup Message:**
   ```
   ✓ Data load and validation completed successfully!
   ```