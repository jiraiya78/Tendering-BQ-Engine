# 🏗️ Smart BQ Generator

An automated engine that transforms rough Excel drafts into professionally formatted, fully itemized, and ready-to-submit **Bill of Quantities (BQ)** documents in both PDF and Excel formats. 

No manual numbering, no tedious margin adjustments, and no complex formatting required.

<a href="https://github.com/jiraiya78/Tendering-BQ-Engine/releases/download/alpha/TenderProject.exe">Download</a>

<img width="626" height="819" alt="image" src="https://github.com/user-attachments/assets/b6788a93-d3c0-4868-b875-92f3b5c72fa5" />

---

## 🚀 Key Features

* **Complete BQ Automation:** Instantly convert a basic text-and-quantity layout into a formal BQ contract document.
* **Minimal Data Input:** Only requires **three mandatory columns**: *Description*, *Unit*, and *Qty*.
* **Intelligent Auto-Numbering:** Eliminates manual item numbering. The engine automatically structures items hierarchically.
* **Auto-Generated Financial Summaries:** Automatically builds **Collection Pages** and final **Summary Pages** with dynamic, error-free arithmetic roll-ups.
* **Dynamic Pagination:** Handles precise text-wrapping, auto-paging, and professional page numbering for the PDF layout.
* **Custom Document Prefixes:** Define custom page prefixes to match specific contract packages (e.g., `BILL 1 /`, `MECH/`, `CIVIL/`).
* **Flexible Typography:** Choose from 4 professional web-and-print safe fonts:
  * 🔤 Arial
  * 🔤 Times New Roman
  * 🔤 Consolas
  * 🔤 Courier
* **Custom Styling & Branding:** Pick tailored cell shading colors for table headers and collection rows to match your corporate identity.

---

## 📖 Usage Instructions

### 1. Prepare Your Input Excel Sheet
Format your source Excel sheet according to these structural rules so the smart engine can parse your items correctly:

| Row Number | Content Rule | Example / Format |
| :--- | :--- | :--- |
| **Row 1** | **Bill Title** | `Electrical Services` |
| **Row 2** | **Table Headers** | Must be exactly: `Description` \| `Unit` \| `Qty` |
| **Row 3+** | **BQ Items & Elements** | *See parsing rules below* |

#### 🔍 Smart Row Detection Rules
The formatting of the **Description** column dictates how the engine interprets and processes each line:

* **Priced Item:** Any row where the **Unit** and **Qty** columns are populated. (Engine attaches auto-numbering).
* **Section Head:** Description text styled with **Bold & Underline** formatting.
* **Sub-Section Head:** Description text styled with **Bold** formatting only.
* **Notes / Remarks:** Description text styled with *Italic* formatting only.

---

### 2. Run the Application
1. **Launch** the Smart BQ Generator application.
2. Click the **Browse** button to upload your rough Excel file.
3. Input your official **Tender Title**.
4. *(Optional)* Configure your preferences: Font family, Custom Page Prefix, or Header Shading Colors.
5. Click **Generate PDF BQ** or **Generate Excel BQ**.

### 📂 Output Path
The system processes the file safely without overwriting your original file. The finalized document is saved directly in the **same directory** as your source file, named as follows:
* `[Your_Source_Filename]_BQ.pdf`
* `[Your_Source_Filename]_BQ.xlsx`

---
