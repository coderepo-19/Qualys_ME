# Sharing Guide: Qualys-ME Integration

---
#### **Customer Setup & Automation Instructions**

**Step 1: Environment Setup**
1.  **Extract** the Zip file to your desired folder.
2.  **Open PowerShell** as Administrator and navigate to the extracted folder.
3.  **Run the Setup Script**:
    ```powershell
    .\scripts\Slave\setup_env.ps1
    ```
    *This will automatically create a fresh environment and install the latest versions of all required libraries.*

**Step 2: Configuration**
*   Update `Config\.env` with your Qualys and ServiceDesk Plus credentials.

**Step 3: Permanent Automation (Windows Task Scheduler)**
1.  Open `Config\.env`.
2.  Set your desired schedule in the **Automation Settings** section (Frequency, Time, Day).
3.  Run the automation script:
    ```powershell
    .\scripts\Slave\automate_task.ps1
    ```
    *This script will now read your .env settings and create a daily/weekly/monthly task in Windows automatically.*

---

### Why this is the best "Workaround":
*   **No Version Conflicts**: The script will always install the latest versions directly on the customer's machine.
*   **Zero Manual Setup**: Your customer doesn't need to manually open Task Scheduler or find `python.exe` paths—the scripts handle it all.
*   **Small Share Size**: The Zip file will be tiny (less than 1MB).
