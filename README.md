<div align="center">

# **Digital Forensics Investigation — Corporate Data Exfiltration Case**

<div>
  <img src="https://img.shields.io/badge/Domain-Digital%20Forensics%20%26%20Incident%20Response-red?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Course-CY5210%20Information%20System%20Forensics-blue?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Evidence-Windows%2010%20Disk%20Image-green?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Violation-Data%20Exfiltration%20%7C%20AUP%20Breach-purple?style=for-the-badge&logoColor=white" />
</div>

<br>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="700">

</div>

## <img src="https://user-images.githubusercontent.com/74038190/212284087-bbe7e430-757e-4901-90bf-4cd2ce3e1852.gif" width="25"> Objective

<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 10px; margin: 10px 0; color: white;">

This project conducts a **comprehensive digital forensic investigation** into a suspected corporate data exfiltration case involving an employee (S. Rogers) who allegedly transferred confidential company documents to unauthorized external storage platforms. The investigation follows **industry-standard forensic methodology** — from evidence acquisition and chain of custody through registry analysis, shell item examination, USB artifact recovery, timeline reconstruction, and malware analysis — culminating in a formal forensic report with evidence-based findings and actionable recommendations.

</div>

<details>
<summary><b>🎯 Click to expand case details and scope</b></summary>
<br>

**Case Origin:** Shield Security Operations Center (SOC) network alert flagging BitTorrent and privacy cleaner downloads  
**Investigation Authority:** Forensic team notified February 4, 2025 — authorization granted for full examination  
**Subject System:** AVENGERS01 (Windows 10 Pro, Build 16299)  
**Subject User:** srogers (Administrator-level privileges)  
**Suspected Violations:** Unauthorized data transfer to Dropbox, USB exfiltration, anti-forensic tool usage, PUP installation  
**Evidence Integrity:** Forensic image acquired via AccessData FTK Imager v4.5.0.3 — hash verification confirmed unaltered

</details>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="25"> Skills Learned

<table>
<tr>
<td width="50%">

### 🔬 **Forensic Analysis Techniques**
- <img src="https://img.shields.io/badge/-Registry%20Forensics-FF6B6B?style=flat-square&logo=windows&logoColor=white" /> **Windows Registry Analysis (SAM, SYSTEM, SOFTWARE, NTUSER.DAT)**
- <img src="https://img.shields.io/badge/-Shell%20Item%20Analysis-4ECDC4?style=flat-square&logo=folder&logoColor=white" /> **Shellbag, LNK File, and Jump List Examination**
- <img src="https://img.shields.io/badge/-USB%20Forensics-45B7D1?style=flat-square&logo=usb&logoColor=white" /> **USB Device Artifact Recovery and Timeline Mapping**
- <img src="https://img.shields.io/badge/-Anti%20Forensics-96CEB4?style=flat-square&logo=eye-slash&logoColor=white" /> **Anti-Forensic Tool Detection and Evidence Recovery**

</td>
<td width="50%">

### ⚖️ **Investigation & Reporting**
- <img src="https://img.shields.io/badge/-Evidence%20Acquisition-FFEAA7?style=flat-square&logo=hard-drive&logoColor=black" /> **Forensic Imaging and Hash Integrity Verification**
- <img src="https://img.shields.io/badge/-Chain%20of%20Custody-DDA0DD?style=flat-square&logo=link&logoColor=white" /> **Chain of Custody Documentation**
- <img src="https://img.shields.io/badge/-Timeline%20Reconstruction-FD79A8?style=flat-square&logo=clock&logoColor=white" /> **Activity Timeline Reconstruction**
- <img src="https://img.shields.io/badge/-Malware%20Analysis-A29BFE?style=flat-square&logo=bug&logoColor=white" /> **Malware Triage and VirusTotal Analysis**

</td>
</tr>
</table>

<div align="center">

### <img src="https://user-images.githubusercontent.com/74038190/212284175-f47d88f3-0e5f-42c0-9d20-93c6e7b83fde.gif" width="25"> Advanced Forensic Competencies

</div>

<details>
<summary><b>🔧 Deep Technical Investigation Skills</b></summary>

- **Windows Artifact Analysis**: Proficient in extracting and interpreting SAM, SYSTEM, SOFTWARE, NTUSER.DAT, and USRCLASS.DAT registry hives
- **Data Exfiltration Tracking**: Reconstructed the complete data movement chain from corporate storage to Dropbox to USB device
- **Deleted File Recovery**: Identified and analyzed artifacts in $Recycle.Bin that the subject attempted to permanently delete
- **UserAssist Analysis**: Decoded program execution history to establish software installation and execution timelines
- **Evidence Correlation**: Cross-referenced registry data, shell items, LNK files, and USB artifacts to build a cohesive investigative narrative

</details>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284119-fbfd994d-8c2a-4b3e-b560-e2ac2b0f8de4.gif" width="25"> Tools and Technologies Used

<div align="center">

### 🔬 **Primary Forensic Tools**
<div>
  <img src="https://img.shields.io/badge/AccessData_FTK-v6.4-FF6B6B?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/FTK_Imager-v3.4.2.6-4ECDC4?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/Autopsy-v4.6.0-45B7D1?style=for-the-badge&logoColor=white" />
</div>

### 🧰 **Zimmerman Forensic Suite**
<div>
  <img src="https://img.shields.io/badge/LECmd-v1.5.0.0-96CEB4?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/JLECmd-v1.5.0.0-FFEAA7?style=for-the-badge&logoColor=black" />
  <img src="https://img.shields.io/badge/PECmd-v1.5.0.0-DDA0DD?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/SBECmd-v2.0.0.0-FD79A8?style=for-the-badge&logoColor=white" />
</div>

### 📊 **Analysis and Validation**
<div>
  <img src="https://img.shields.io/badge/Registry_Ripper-v3.0-A29BFE?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/USBDetective-v1.3.6-00B894?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/VirusTotal-Online-E17055?style=for-the-badge&logoColor=white" />
</div>

</div>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284136-03988914-d899-44b4-b1d9-4eeccf656e44.gif" width="25"> Investigation Methodology

<div align="center">
  <img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="600">
</div>

### <img src="https://img.shields.io/badge/PHASE%201-FF6B6B?style=for-the-badge&logoColor=white" /> Evidence Acquisition and Integrity Verification

> **🔒 Forensic Image Acquisition**

<div style="border-left: 4px solid #FF6B6B; padding-left: 20px; margin: 10px 0;">

<table>
<tr>
<td width="50%">

**Evidence Source:**
- **System:** AVENGERS01
- **OS:** Windows 10 Pro (Build 16299)
- **Acquisition Date:** September 16, 2021
- **Tool:** AccessData FTK Imager v4.5.0.3
- **Image Format:** Forensic disk image

</td>
<td width="50%">

**Integrity Verification:**
- **Method:** Dual-hash verification (MD5 + SHA-1)
- **Acquisition Hash:** Computed during imaging
- **Verification Hash:** Recomputed post-acquisition
- **Result:** Hashes match — image integrity confirmed
- **Chain of Custody:** Documented and maintained

</td>
</tr>
</table>

**Forensic Soundness Measures:**
- Write-blocker employed during evidence acquisition to prevent modification to original media
- Chain of custody document completed per forensic best practices
- All subsequent analysis performed on the forensic image copy — never the original evidence
- Hash verification performed at every transfer point to ensure data integrity

</div>

<details>
<summary><b>🔍 Challenges Faced During Acquisition</b></summary>

**Challenge 1 — Image Format Compatibility Across Tools:**  
The forensic image acquired with FTK Imager needed to be loaded into both Autopsy and FTK for parallel analysis. Autopsy initially failed to parse certain sectors with a "data source ingest error." The issue was resolved by selecting the correct disk image type (raw/dd format) during import rather than the default E01 option that was auto-detected.

**Challenge 2 — Hash Verification Discrepancy (False Alarm):**  
An initial hash comparison appeared to show a mismatch. After investigation, the discrepancy was caused by comparing the MD5 hash from FTK Imager against the SHA-1 hash displayed in Autopsy — two different algorithms. Comparing MD5-to-MD5 and SHA-1-to-SHA-1 confirmed perfect integrity.

**Challenge 3 — Large Image File Handling:**  
The forensic image caused FTK to run slowly during initial indexing. Increasing allocated RAM and moving the image to SSD storage significantly improved processing speed for subsequent analysis.

</details>

---

### <img src="https://img.shields.io/badge/PHASE%202-4ECDC4?style=for-the-badge&logoColor=white" /> Windows Registry Analysis

> **🗂️ System Configuration and User Activity Mining**

<div style="border-left: 4px solid #4ECDC4; padding-left: 20px; margin: 10px 0;">

Analyzed all five primary registry hives using **Registry Ripper v3.0**:

<table>
<tr>
<td width="20%" align="center">**SAM**<br><small>User accounts, groups, login history</small></td>
<td width="20%" align="center">**SYSTEM**<br><small>Hardware, network interfaces, timestamps</small></td>
<td width="20%" align="center">**SOFTWARE**<br><small>Installed apps, autostart programs</small></td>
<td width="20%" align="center">**NTUSER.DAT**<br><small>User settings, activity, searches</small></td>
<td width="20%" align="center">**USRCLASS.DAT**<br><small>Shellbags, folder navigation</small></td>
</tr>
</table>

**Critical Registry Findings:**

```
USER ACCOUNT ANALYSIS
  Username:      srogers
  SID:           S-1-5-21-263698462-3103634936-1936700066-1001
  Last Login:    2019-01-21 18:56:51Z
  Groups:        Administrators (FULL SYSTEM PRIVILEGES)
  Password:      No expiry set | Last changed: 2019-01-19 03:11:57Z
  FINDING:       Admin privileges with no password expiration policy

AUTOSTART PROGRAMS - CRITICAL EVIDENCE
  SecurityHealth   -> Windows Defender (legitimate)
  VMware Tools     -> VM management (legitimate)
  Dropbox Client   -> UNAUTHORIZED cloud storage (AUP violation)
    Location: "C:\Program Files (x86)\Dropbox\Client\Dropbox.exe"
    Flag: /systemstartup (persistent auto-launch configured)
```

**Recent Documents (NTUSER.DAT):**
- `Presentation with Sensitive IP.pptx` — Confirmed confidential intellectual property
- `Confidential Alloy Expense Accounts.xlsx` — Financial data
- `Shield Documents` (folder) — Corporate documents accessed via Dropbox
- `S. Rogers Resume.docx` — Personal file on corporate system
- `USB Backup` (folder) — Evidence of external transfer staging

</div>

<details>
<summary><b>🔍 Challenges Faced During Registry Analysis</b></summary>

**Challenge 1 — Registry Ripper Output Interpretation:**  
Registry Ripper produces text-based output with minimal formatting. Cross-referencing timestamps across SAM, SYSTEM, and NTUSER.DAT required manually aligning events by datetime. Creating a normalized timestamp spreadsheet from each hive made correlation significantly more reliable.

**Challenge 2 — Empty Search History (Suspected Wiping):**  
The WordWheelQuery key in NTUSER.DAT was completely empty. Combined with confirmed Privacy Eraser usage, this strongly suggests anti-forensic activity. Documenting this as "absence of evidence that may itself be evidence" required careful forensic phrasing to maintain objectivity.

**Challenge 3 — Distinguishing Legitimate vs. Suspicious Autostart Entries:**  
VMware Tools was initially flagged as suspicious until confirming the system was a virtual machine. This reinforced the importance of understanding the system environment before drawing conclusions about installed software.

</details>

---

### <img src="https://img.shields.io/badge/PHASE%203-45B7D1?style=for-the-badge&logoColor=white" /> Shell Item and USB Artifact Analysis

> **📂 Data Movement Reconstruction**

<div style="border-left: 4px solid #45B7D1; padding-left: 20px; margin: 10px 0;">

Leveraged **Eric Zimmerman's forensic tools** (LECmd, JLECmd, PECmd, SBECmd) and **USBDetective v1.3.6** to reconstruct the complete data movement chain.

**USB Device Identified:**

<table>
<tr>
<td width="50%">

**Device Details:**
- **Device:** Kingston DataTraveler 2.0
- **Volume Name:** Shield_USB
- **Drive Letter:** E:
- **Serial Number:** 6A018124
- **First Connected:** 2019-01-21 00:00:14
- **Last Removed:** 2019-01-21 12:17:03

</td>
<td width="50%">

**LNK Evidence — Files on USB:**
- `Confidential Alloy Expense Accounts.xlsx` at `E:\Shield Documents\`
- `S. Rogers Resume.docx` at `E:\Personal\`
- `Presentation with Sensitive IP.pptx` in USB Backup staging folder
- `Selection_of_materials.ppt` in USB Backup directory

</td>
</tr>
</table>

**Data Movement Chain Reconstructed:**

```
EXFILTRATION TIMELINE

  2019-01-20 21:13:26  Dropbox installed by srogers
  2019-01-20 21:26:03  BitTorrent downloaded (PUP violation)
  2019-01-21 00:00:14  Kingston DataTraveler USB inserted
  2019-01-21 03:12:00  Shield Documents downloaded FROM Dropbox
  2019-01-21 05:06:00  Shield Documents copied to Downloads (staging)
  2019-01-21 05:07:00  Sensitive IP presentation accessed via USB Backup
  2019-01-21 05:10:14  Tor Browser installed (anonymous browsing)
  2019-01-21 05:12:00  Shield Documents copied to USB drive (E:)
  2019-01-21 12:17:03  USB device removed from system
  2019-01-21 16:57:41  Privacy Eraser installed and ran TWICE
  2019-01-21 18:56:51  Last login by srogers

  CONCLUSION: Cloud download -> Local staging -> USB exfiltration -> Anti-forensic cleanup
```

</div>

<details>
<summary><b>🔍 Challenges Faced During Artifact Analysis</b></summary>

**Challenge 1 — Zimmerman Tool Output Volume:**  
SBECmd generated thousands of shellbag entries. Filtering relevant entries from routine Windows navigation required focusing on user-created folder names, timestamps within the incident window, and paths involving external drives or cloud storage.

**Challenge 2 — LNK File Timestamp Interpretation:**  
LNK files contain multiple timestamps (Target Created, Target Modified, LNK Created). Initially confused the LNK creation timestamp with the target file's modification time. Understanding this distinction was critical for an accurate timeline.

**Challenge 3 — Dropbox vs. Local Copy Distinction:**  
The "Shield Documents" folder appeared both in Dropbox sync and in Downloads. Correlating timestamps showed Dropbox version was created at 03:12 while the Downloads copy appeared at 05:06 — confirming Dropbox was the source and Downloads was the staging area before USB transfer.

**Challenge 4 — USB Drive Letter Confirmation:**  
Had to verify through USBDetective that the E: drive letter was exclusively associated with the Kingston device during the incident, ruling out other devices that may have historically used the same letter.

</details>

---

### <img src="https://img.shields.io/badge/PHASE%204-96CEB4?style=for-the-badge&logoColor=white" /> Anti-Forensic Tool Detection and Malware Analysis

> **🕵️ Counter-Investigation Activity**

<div style="border-left: 4px solid #96CEB4; padding-left: 20px; margin: 10px 0;">

**UserAssist Analysis — Program Execution History:**

UserAssist data from the registry revealed execution of multiple potentially unwanted programs (PUPs):

<table>
<tr>
<td width="50%">

**Anti-Forensic Tools Detected:**
- **Privacy Eraser Installer** — Tool designed to erase browser history, application traces, and Windows artifacts
- **Executed TWICE** after file transfers were completed
- **Timing:** 2019-01-21 16:57:41 — hours after USB device removal
- **Purpose:** Likely attempted to destroy evidence of file transfers and browsing activity

</td>
<td width="50%">

**Recycle Bin Artifacts:**
- `$Recycle.Bin/$RFV3F7W.exe` — Deleted but not securely wiped
- `$Recycle.Bin/$R492Q4Q.exe` — Deleted but recoverable
- **Significance:** Installers were deleted after execution, suggesting deliberate concealment of tool installation
- **Recovery:** Artifacts remain forensically accessible despite deletion attempts

</td>
</tr>
</table>

**Malware Analysis — VirusTotal Results:**

<table>
<tr>
<td width="50%" align="center">

**BitTorrent Installer**
- **Location:** `C:\Users\srogers\Downloads\`
- **VirusTotal Result:** 🔴 **23/70 vendors flagged as malicious**
- **Classification:** Potentially Unwanted Program (PUP)
- **Risk:** May contain trojans, spyware, or adware bundled with installer

</td>
<td width="50%" align="center">

**installer.exe**
- **Location:** `C:\Users\srogers\Downloads\`
- **VirusTotal Result:** 🔴 **26/70 vendors flagged as malicious**
- **Classification:** Potentially malicious executable
- **Risk:** High detection rate indicates likely trojan or backdoor component

</td>
</tr>
</table>

**Critical Finding:**  
Both flagged files were accessed BEFORE sensitive corporate documents were moved to external storage, suggesting the system may have been compromised prior to the data exfiltration. The high VirusTotal detection rates indicate these files could contain trojans, spyware, or backdoors — posing a serious security risk beyond the AUP violation.

</div>

<details>
<summary><b>🔍 Challenges Faced During Malware Analysis</b></summary>

**Challenge 1 — VirusTotal Rate Limiting:**  
Submitting multiple file hashes to VirusTotal in rapid succession triggered rate limiting on the free API tier. Had to space out submissions and use the web interface for manual hash lookups to complete the analysis of all suspicious files.

**Challenge 2 — Determining Intent from Artifacts:**  
The Privacy Eraser installation raised a critical question: did the user install it to hide the data exfiltration, or was it installed for unrelated privacy reasons? The timing — installed hours AFTER the USB transfer and Tor browser installation — creates a strong circumstantial case for anti-forensic intent, but the investigation maintains objectivity by noting this as a finding requiring further inquiry rather than a definitive conclusion.

**Challenge 3 — Distinguishing PUP from Malware:**  
BitTorrent is a legitimate application that many vendors flag as a PUP rather than outright malware. Differentiating between "company policy violation" (installing unauthorized software) and "active security threat" (malware infection) required analyzing the specific vendor classifications on VirusTotal rather than relying solely on the detection count.

</details>

---

### <img src="https://img.shields.io/badge/PHASE%205-FFEAA7?style=for-the-badge&logoColor=black" /> Timeline Reconstruction and Findings

> **⏱️ Complete Activity Timeline**

<div style="border-left: 4px solid #FFEAA7; padding-left: 20px; margin: 10px 0;">

**Reconstructed Activity Timeline:**

| Timestamp (EST) | Event | Evidence Source | Severity |
|---|---|---|---|
| 2019-01-19 03:06:56 | Windows 10 Pro installed on AVENGERS01 | SYSTEM registry | ℹ️ Info |
| 2019-01-19 03:11:57 | srogers password last changed | SAM registry | ℹ️ Info |
| 2019-01-20 21:11:38 | Last system shutdown | SYSTEM registry | ℹ️ Info |
| 2019-01-20 21:13:26 | Dropbox installed by srogers | UserAssist / SOFTWARE | 🔴 Critical |
| 2019-01-20 21:26:03 | BitTorrent downloaded | UserAssist / Downloads | 🟠 High |
| 2019-01-21 00:00:14 | Kingston DataTraveler USB inserted | USBDetective / SYSTEM | 🔴 Critical |
| 2019-01-21 03:12:00 | Shield Documents downloaded from Dropbox | Shellbags / Dropbox folder | 🔴 Critical |
| 2019-01-21 05:06:00 | Shield Documents copied to Downloads | LNK files / Shellbags | 🔴 Critical |
| 2019-01-21 05:10:14 | Tor Browser installed | UserAssist | 🟠 High |
| 2019-01-21 05:12:00 | Shield Documents copied to USB (E:) | LNK files / Shellbags | 🔴 Critical |
| 2019-01-21 12:17:03 | USB device removed | USBDetective / SYSTEM | 🟠 High |
| 2019-01-21 16:57:41 | Privacy Eraser installed and ran twice | UserAssist / $Recycle.Bin | 🔴 Critical |
| 2019-01-21 18:56:51 | Last login by srogers | SAM registry | ℹ️ Info |

</div>

---

### <img src="https://img.shields.io/badge/PHASE%206-DDA0DD?style=for-the-badge&logoColor=white" /> Conclusions and Recommendations

> **📋 Investigative Findings**

<div style="border-left: 4px solid #DDA0DD; padding-left: 20px; margin: 10px 0;">

**Summary of Evidence-Based Findings:**

<table>
<tr>
<td width="50%">

**Confirmed Violations:**
- ✅ Unauthorized Dropbox installation (AUP violation)
- ✅ Confidential files transferred to cloud storage
- ✅ External USB device used to copy corporate documents
- ✅ BitTorrent installation (PUP — policy prohibited)
- ✅ Privacy Eraser used to destroy evidence
- ✅ Tor Browser installed (potential evasion)
- ✅ Admin privileges with no password expiration

</td>
<td width="50%">

**NOT Confirmed (Requires Further Investigation):**
- ❌ No evidence files were shared with third parties
- ❌ No evidence of sale to competitors
- ❌ No direct proof of malicious intent (circumstantial)
- ❌ Dropbox account contents unknown (access needed)
- ❌ USB device not recovered for analysis

</td>
</tr>
</table>

**Recommendations:**
1. **Confiscate and forensically image** the Kingston DataTraveler USB device
2. **Obtain legal access** to the srogers Dropbox account for content analysis
3. **Enforce password expiration policies** — eliminate no-expiry admin accounts
4. **Implement DLP controls** to detect and block unauthorized cloud storage and USB transfers
5. **Deploy application whitelisting** to prevent PUP and unauthorized software installation
6. **Implement centralized, immutable logging** to prevent anti-forensic evidence destruction

</div>

---

## <img src="https://user-images.githubusercontent.com/74038190/212284145-bf2c01a8-c448-4f1a-b911-99c699e5a570.gif" width="25"> Key Achievements and Impact

<div align="center">

### 🏆 **Forensic Investigation Excellence**

<table>
<tr>
<td width="25%" align="center">
<img src="https://img.shields.io/badge/Evidence%20Sources-5%20Registry%20Hives-success?style=for-the-badge&logo=database" />
<br><small>Comprehensive Artifact Extraction</small>
</td>
<td width="25%" align="center">
<img src="https://img.shields.io/badge/Timeline%20Events-12%2B%20Correlated-success?style=for-the-badge&logo=clock" />
<br><small>Complete Activity Reconstruction</small>
</td>
<td width="25%" align="center">
<img src="https://img.shields.io/badge/Forensic%20Tools-10%2B%20Utilized-success?style=for-the-badge&logo=wrench" />
<br><small>Industry-Standard Toolkit</small>
</td>
<td width="25%" align="center">
<img src="https://img.shields.io/badge/Evidence%20Integrity-Hash%20Verified-success?style=for-the-badge&logo=shield-check" />
<br><small>Chain of Custody Maintained</small>
</td>
</tr>
</table>

### 💼 **Professional Competencies Demonstrated**

</div>

<details>
<summary><b>🔬 Digital Forensics Expertise</b></summary>

- **Evidence Acquisition**: Forensically sound imaging with dual-hash verification and documented chain of custody
- **Registry Forensics**: Deep analysis of all 5 Windows registry hives using Registry Ripper to extract user activity, system configuration, and autostart persistence
- **Shell Item Analysis**: Leveraged Zimmerman tools (LECmd, SBECmd, JLECmd) to reconstruct folder navigation, file access patterns, and data staging activities
- **USB Forensics**: Identified and profiled external USB devices using USBDetective, correlating device connections with file transfer events

</details>

<details>
<summary><b>🕵️ Investigation and Analysis</b></summary>

- **Timeline Reconstruction**: Built a minute-by-minute activity timeline correlating evidence from 5+ independent artifact sources
- **Anti-Forensic Detection**: Identified Privacy Eraser usage, empty search history, and deleted installers as indicators of evidence destruction
- **Malware Triage**: Submitted suspicious files to VirusTotal and interpreted multi-vendor detection results to assess threat severity
- **Forensic Objectivity**: Maintained evidence-based conclusions — distinguishing confirmed findings from circumstantial indicators requiring further investigation

</details>

<details>
<summary><b>📋 Reporting and Documentation</b></summary>

- **Executive Summary**: Clear, non-technical overview for management and legal stakeholders
- **Technical Analysis**: Detailed artifact-level findings with supporting evidence for each conclusion
- **Evidence-Based Recommendations**: Actionable security improvements derived directly from investigation findings
- **Chain of Custody**: Maintained forensic documentation standards throughout the investigation lifecycle

</details>

<div align="center">

## <img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="25"> Conclusion

<div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 20px; border-radius: 10px; margin: 20px 0; color: white;">

This **Digital Forensics Investigation** demonstrates the ability to conduct a **complete, evidence-based forensic examination** following industry-standard methodology — from **forensic image acquisition** and **hash integrity verification** through **multi-artifact analysis** (registry, shellbags, LNK files, USB artifacts, $Recycle.Bin) to **timeline reconstruction** and **formal reporting**. The investigation successfully traced the complete data exfiltration chain: **cloud download to local staging to USB transfer to anti-forensic cleanup**.

The project's emphasis on **forensic soundness**, **chain of custody**, **objective evidence interpretation**, and **anti-forensic detection** directly mirrors the workflows used in **DFIR teams**, **corporate investigations**, and **law enforcement forensic units**. The combination of **10+ industry-standard forensic tools**, **multi-source evidence correlation**, and **actionable security recommendations** demonstrates readiness for roles in **digital forensics**, **incident response**, **SOC operations**, and **insider threat investigation**.

</div>

</div>
