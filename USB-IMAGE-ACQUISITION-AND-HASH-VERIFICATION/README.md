# CIP-B102 LAB 4: FORENSIC USB ACQUISITION AND HASH VERIFICATION

## STUDENT INFORMATION

| Particulars | Details |
|---|---|
| Student Name | MARIAM BLESSING AJAO |
| Registration Number | C11/26/FCDF/17166 |
| Course | Digital Forensics |
| Practical Exercise | CIP-B102 Lab 4 |
| Operating System | Windows |
| Forensic Imaging Tool | Exterro FTK Imager 8.3.1.6 |
| Evidence Type | USB Flash Drive |
| USB Drive Letter | D: |
| Physical Disk Number | 1 |
| Acquisition Format | DD (RAW) |
| Date of Acquisition | 18 December 2026 |

---

# 1. INTRODUCTION

Digital forensics is the process of identifying, acquiring, preserving, examining and documenting digital evidence in a manner that maintains its integrity and supports reliable investigation. It plays an important role in investigating digital incidents, recovering information and establishing what data is present on electronic storage devices.

This practical exercise, CIP-B102 Lab 4, focused on the forensic acquisition and examination of a USB flash drive using Exterro FTK Imager 8.3.1.6 on a Windows computer.

The exercise was designed to provide practical experience in preparing a USB flash drive as controlled test evidence, establishing a forensic working environment, identifying a physical storage device, creating a forensic image, calculating cryptographic hash values and examining the acquired image.

The practical began with the preparation of a USB flash drive by creating a designated evidence folder and a text file containing student identification and practical information. A separate forensic workspace was then created on the computer to organise the acquisition image, hash records, screenshots, reports and other investigation-related documents.

Windows PowerShell was used to identify the USB flash drive and obtain its device information, including its physical disk number, model description, serial number and storage capacity.

Exterro FTK Imager 8.3.1.6 was subsequently used to acquire the physical USB drive in DD (RAW) format. The acquisition process generated a forensic image and an accompanying acquisition report. MD5 and SHA1 hash values were calculated by FTK Imager and independently verified using the Windows CertUtil utility.

Following acquisition and hash verification, the forensic image was loaded into FTK Imager for examination. The partition structure, FAT32 file system, root directory and available text file entries were inspected.

Throughout the practical, attention was given to evidence identification, preservation, integrity verification and documentation. The activities were recorded through screenshots and supporting information to provide a clear record of the procedures performed.

# 2. AIM AND OBJECTIVES

## 2.1 Aim

The aim of this practical was to acquire and examine a USB flash drive using an approved forensic imaging tool while maintaining evidence integrity through appropriate documentation and hash verification.

## 2.2 Objectives

The objectives of the exercise were to:

1. Prepare a USB flash drive as controlled test evidence.
2. Create a structured forensic working environment on the Windows computer.
3. Identify the USB flash drive using Windows system tools.
4. Record the relevant details of the physical evidence device.
5. Download, install and prepare Exterro FTK Imager.
6. Acquire a forensic image of the USB flash drive in DD (RAW) format.
7. Generate and document MD5 and SHA1 hash values.
8. Independently verify the calculated hash values using Windows CertUtil.
9. Load the acquired forensic image into FTK Imager.
10. Examine the partition structure and FAT32 file system.
11. Inspect the root directory and identify available text file entries.
12. Document the entire process using screenshots and written observations.

# 3. TOOLS AND MATERIALS USED

The following tools and materials were used during the practical:

| Tool/Material | Purpose |
|---|---|
| Windows Computer | Main system used for the practical |
| USB Flash Drive | Source evidence device |
| Windows File Explorer | Creating and viewing the USB evidence folder |
| Windows PowerShell | Identifying the physical USB device |
| Windows Command Prompt | Running independent hash verification commands |
| Exterro FTK Imager 8.3.1.6 | Forensic acquisition and image examination |
| Windows CertUtil | Independent MD5 and SHA1 hash calculation |
| Text Editor | Creating the evidence preparation and acquisition information records |
| Screenshots | Documenting the practical activities |

# 4. METHODOLOGY AND PROCEDURES

## 4.1 PART A: USB EVIDENCE PREPARATION

### 4.1.1 Introduction to Evidence Preparation

The first stage involved preparing the USB flash drive as controlled test evidence for the forensic acquisition exercise.

The purpose was to create identifiable content on the USB device that could later be located during examination of the acquired forensic image.

### 4.1.2 Procedure

The following steps were carried out:

1. A USB flash drive was connected to the Windows computer.
2. The USB drive was identified under File Explorer as drive **D:**.
3. A new folder named `CIP-B102-Lab4-Evidence` was created on the USB drive.
4. A text document named `Mariam_Ajao.txt` was created inside the evidence folder.
5. The text document contained the student's identification details, registration number, preparation information and a statement explaining that the USB was prepared for a controlled forensic acquisition exercise.
6. The file extension was checked to ensure that the document had only one `.txt` extension.

### 4.1.3 USB Evidence Folder Structure

The USB evidence folder was organised as follows:

```text
D:\
|
|-- CIP-B102-Lab4-Evidence\
    |
    |-- Mariam_Ajao.txt
```

### 4.1.4 Purpose of the Preparation

The text document served as a known evidence file that could be identified during the subsequent forensic examination.

Preparing the USB in this manner provided identifiable content for the practical and made it possible to compare the prepared evidence with the contents displayed in the acquired image.

### 4.1.5 Part A Results

The USB flash drive was successfully prepared for the practical exercise. The designated evidence folder and identification text file were created.

**Evidence screenshot:** `Screenshot_01_USB_Evidence_Preparation.png`

---

## 4.2 PART B: FORENSIC WORKSPACE SETUP AND EVIDENCE IDENTIFICATION

### 4.2.1 Forensic Workspace Preparation

The second stage involved preparing the forensic working environment on the Windows computer.

A main working directory named `CIP-B102-Lab4` was created inside the Documents directory.

The following subfolders were created:

```text
Documents\
|
|-- CIP-B102-Lab4\
    |
    |-- Acquisition\
    |
    |-- Hashes\
    |
    |-- Screenshots\
    |
    |-- Reports\
    |
    |-- Logs\
```

### 4.2.2 Purpose of the Working Folders

| Folder | Purpose |
|---|---|
| Acquisition | To store the acquired forensic image and acquisition report. |
| Hashes | To store hash values and integrity verification records. |
| Screenshots | To store screenshots captured during the practical. |
| Reports | To store the final forensic report. |
| Logs | To store evidence notes and acquisition information. |

This directory structure helped maintain an organised working environment and provided separate locations for the different outputs generated during the investigation.

### 4.2.3 USB Device Identification

Windows PowerShell was used to identify the physical USB flash drive connected to the computer.

The following command was executed:

```powershell
Get-Partition -DriveLetter D | Get-Disk | Format-List Number,FriendlyName,SerialNumber,Size
```

The command returned the following device information:

| Particular | Result |
|---|---|
| Evidence Type | USB Flash Drive |
| USB Drive Letter | D: |
| USB Physical Disk Number | 1 |
| USB Manufacturer/Model | VendorCo ProductCode |
| USB Serial Number | 9790321130102582710 |
| USB Capacity | 62,914,560,000 bytes |
| Approximate Capacity | 58.59 GiB |

The output confirmed that the USB drive assigned to drive letter `D:` was associated with physical Disk 1.

Identifying the physical device before acquisition was important because it helped distinguish the source evidence from other storage devices connected to the computer.

### 4.2.4 Evidence Acquisition Information Record

A text document named `Evidence_Acquisition_Information` was created and saved in the `Logs` folder.

The document recorded important information about the practical, student, USB device and planned acquisition process.

The information recorded included:

- Lab identification number.
- Student name and registration number.
- USB drive letter and physical disk number.
- Device description and serial number.
- USB storage capacity.
- Evidence folder and text filename.
- Planned acquisition method and image format.
- Planned image storage location.
- Hash algorithm information.

The document provided a reference for recording the evidence details and acquisition arrangements.

### 4.2.5 Part B Results

The forensic working environment was successfully established.

The required subfolders were created, the USB flash drive was identified using Windows PowerShell, and the evidence acquisition information record was saved in the appropriate Logs folder.

**Evidence screenshots:**

- `Screenshot_02_Forensic_Workspace.png`
- `Screenshot_03_USB_Device_Identification.png`
- `Screenshot_04_Evidence_Acquisition_Information.png`

---

## 4.3 PART C: INSTALLATION AND PREPARATION OF FTK IMAGER

### 4.3.1 Introduction

The third stage involved obtaining and preparing a forensic imaging tool for the acquisition process.

Exterro FTK Imager was selected because it supports physical drive acquisition, forensic image creation, hash calculation and evidence examination.

### 4.3.2 Downloading FTK Imager

FTK Imager was accessed through the official Exterro download page.

The download process required registration before access to the installation package was provided.

After completing the registration process, the installation package was downloaded as a ZIP archive.

The downloaded archive was used to obtain the FTK Imager installation files.

### 4.3.3 Installation and Application Preparation

After downloading the installation package, FTK Imager was prepared for use on the Windows computer.

The application was opened to confirm that it was available for the acquisition exercise.

The version used was:

**Exterro FTK Imager 8.3.1.6**

The tool was selected because it provides the functionality required to acquire a physical storage device, generate a forensic image and calculate hash values.

### 4.3.4 Preparation for Forensic Acquisition

After opening FTK Imager, I prepared to acquire the USB flash drive identified in Part B.

The acquisition destination was selected as the `Acquisition` folder inside the forensic working directory.

The planned image filename was:

```text
CIPB102_Lab4_Mariam_Ajao_USB.001
```

The DD (RAW) format was selected for the forensic acquisition.

This preparation ensured that the imaging tool and destination folder were ready before the acquisition process began.

### 4.3.5 Part C Results

Exterro FTK Imager 8.3.1.6 was successfully prepared for the acquisition process. The acquisition destination and image filename were also selected.

**Evidence screenshots:**

- `Screenshot_05_FTK_Imager_Download.png`
- `Screenshot_06_FTK_Imager_Installation.png`
- `Screenshot_07_FTK_Imager_Application_Launched.png`

---

## 4.4 PART D: FORENSIC ACQUISITION AND HASH VERIFICATION

### 4.4.1 Forensic Acquisition Using FTK Imager

The fourth stage involved acquiring a forensic image of the USB flash drive using Exterro FTK Imager 8.3.1.6.

The acquisition was performed using the following procedure:

1. Opened Exterro FTK Imager.
2. Selected the option to create a disk image.
3. Selected the physical drive as the evidence source.
4. Identified and selected the USB flash drive associated with physical Disk 1.
5. Selected DD (RAW) as the image format.
6. Entered the required case and evidence information.
7. Selected the destination folder for the acquired image.
8. Entered the image filename `CIPB102_Lab4_Mariam_Ajao_USB.001`.
9. Started the acquisition process.
10. Allowed FTK Imager to complete the acquisition.

The acquisition process completed successfully.

### 4.4.2 Acquisition Output

The acquisition generated the following files:

| Filename | Description |
|---|---|
| `CIPB102_Lab4_Mariam_Ajao_USB.001` | Acquired forensic disk image |
| `CIPB102_Lab4_Mariam_Ajao_USB.001.txt` | Acquisition report |

The files were saved in the following directory:

```text
C:\Users\user\OneDrive\Documents\CIP-B102-Lab4\Acquisition
```

### 4.4.3 Acquisition Details

The acquisition produced the following results:

| Item | Result |
|---|---|
| Image Filename | CIPB102_Lab4_Mariam_Ajao_USB.001 |
| Image Format | DD (RAW) |
| Image Size | 62,914,560,000 bytes |
| Sector Count | 122,880,000 |
| Sector Size | 512 bytes |
| Acquisition Duration | Approximately 55 minutes, 47 seconds |
| Bad Blocks | None found |
| Acquisition Status | Completed successfully |

FTK Imager reported that no bad blocks were found during the acquisition.

The acquisition report was also generated successfully and saved alongside the forensic image.

### 4.4.4 Purpose of Hash Verification

Hash values are used in digital forensics to help establish and verify the integrity of digital evidence.

A cryptographic hash function generates a fixed-length value based on the contents of a file. If the contents of a file change, its calculated hash value will normally change.

For this practical, MD5 and SHA1 algorithms were used to verify the consistency of the acquired forensic image.

### 4.4.5 Hash Values Generated by FTK Imager

After the acquisition was completed, FTK Imager generated the following hash values:

| Algorithm | Hash Value | Result |
|---|---|---|
| MD5 | `b48d74eee80709231ef536a8ccf8443c` | Match |
| SHA1 | `1a56b60b479b80d030eabb4c98524cd3c6e3f76a` | Match |

FTK Imager reported matching hash values for the acquired image.

### 4.4.6 Independent Hash Verification Using Windows CertUtil

To independently verify the hash values, I used the Windows Command Prompt and the built-in CertUtil utility.

**MD5 verification**

The following command was executed:

```cmd
certutil -hashfile "CIPB102_Lab4_Mariam_Ajao_USB.001" MD5
```

The calculated MD5 value was:

```text
b48d74eee80709231ef536a8ccf8443c
```

**SHA1 verification**

The following command was executed:

```cmd
certutil -hashfile "CIPB102_Lab4_Mariam_Ajao_USB.001" SHA1
```

The calculated SHA1 value was:

```text
1a56b60b479b80d030eabb4c98524cd3c6e3f76a
```

### 4.4.7 Hash Verification Results

The independently calculated hash values were compared with the corresponding values generated by FTK Imager.

| Algorithm | FTK Imager Result | CertUtil Result | Verification |
|---|---|---|---|
| MD5 | `b48d74eee80709231ef536a8ccf8443c` | `b48d74eee80709231ef536a8ccf8443c` | Match |
| SHA1 | `1a56b60b479b80d030eabb4c98524cd3c6e3f76a` | `1a56b60b479b80d030eabb4c98524cd3c6e3f76a` | Match |

The MD5 and SHA1 values calculated independently using Windows CertUtil matched the values reported by FTK Imager.

This confirmed that the acquired image remained consistent during the independent hash verification process.

### 4.4.8 Part D Results

The USB flash drive was successfully acquired using FTK Imager in DD (RAW) format.

The acquisition generated a forensic image and an accompanying report. No bad blocks were reported.

Independent MD5 and SHA1 calculations using Windows CertUtil produced values that matched those generated by FTK Imager.

**Evidence screenshots:**

- `Screenshot_08_FTK_Imager_Acquisition_Settings.png`
- `Screenshot_09_FTK_Imager_Acquisition_Progress.png`
- `Screenshot_10_FTK_Imager_Acquisition_Complete.png`
- `Screenshot_11_FTK_Imager_Hash_Summary.png`
- `Screenshot_12_Independent_MD5_Verification.png`
- `Screenshot_13_Independent_SHA1_Verification.png`

---

## 4.5 PART E: FORENSIC IMAGE EXAMINATION AND FINDINGS

### 4.5.1 Loading the Acquired Image into FTK Imager

After completing the acquisition and hash verification, I reopened Exterro FTK Imager 8.3.1.6 to examine the acquired forensic image.

I selected the option to add an evidence item and loaded the following image:

```text
CIPB102_Lab4_Mariam_Ajao_USB.001
```

The image appeared in the Evidence Tree, confirming that it had been successfully loaded into FTK Imager.

I expanded the evidence item to examine its partition structure and file system.

### 4.5.2 Partition and File System Examination

During the examination, FTK Imager displayed the following structure:

```text
CIPB102_Lab4_Mariam_Ajao_USB.001
|
|-- Partitioned
|
|-- Unpartitioned Space
|
|-- NONAME [FAT32]
    |
    |-- [root]
    |
    |-- [unallocated space]
```

The examination identified a FAT32 volume named `NONAME`.

The volume contained a root directory and an unallocated space section.

This allowed me to examine the file system structure and view the files stored within the acquired USB image.

### 4.5.3 Examination of the Root Directory

I expanded the `[root]` directory in FTK Imager to view the files and folders contained in the USB flash drive image.

The root directory displayed the available files and folders, allowing me to inspect the contents of the acquired image without directly examining the original USB device.

A screenshot of the root directory was captured as part of the examination evidence.

**Evidence screenshot:** `Screenshot_14_USB_Root_Directory.png`

### 4.5.4 Identification of the Expected Evidence File

During Part A, a text file named `Mariam_Ajao.txt` was created inside the `CIP-B102-Lab4-Evidence` folder on the USB flash drive.

The purpose of this file was to serve as known evidence that could be identified during the forensic examination.

The expected evidence folder structure was:

```text
D:\
|
|-- CIP-B102-Lab4-Evidence\
    |
    |-- Mariam_Ajao.txt
```

During examination of the acquired image, I observed text file entries ending in `.TXT`, including an entry displayed as:

```text
MARIAM_AJAO.TXT
```

Another entry ending in `.TXT` was also observed.

The entries were recorded as examination findings. Their complete filenames and locations should be compared before concluding whether they are duplicate copies or separate files.

The observation of the text file entry was documented with a screenshot.

**Evidence screenshot:** `Screenshot_15_Expected_TXT_File.png`

### 4.5.5 Part E Results

The acquired forensic image was successfully loaded into FTK Imager and examined.

The examination identified a FAT32 volume named `NONAME`, its root directory and available file entries.

Text file entries ending in `.TXT`, including an entry displayed as `MARIAM_AJAO.TXT`, were observed and documented.

**Evidence screenshots:**

- `Screenshot_14_USB_Root_Directory.png`
- `Screenshot_15_Expected_TXT_File.png`

# 5. SUMMARY OF FINDINGS

The following findings were recorded during the practical:

1. A USB flash drive was successfully prepared as controlled test evidence.
2. A folder named `CIP-B102-Lab4-Evidence` was created on the USB drive.
3. A text file named `Mariam_Ajao.txt` was created inside the evidence folder.
4. The USB flash drive was identified under drive letter `D:`.
5. Windows PowerShell identified the USB as physical Disk 1.
6. The USB manufacturer/model was displayed as `VendorCo ProductCode`.
7. The USB capacity was identified as 62,914,560,000 bytes.
8. A forensic working directory and the required subfolders were created.
9. An evidence acquisition information record was saved in the Logs folder.
10. Exterro FTK Imager 8.3.1.6 was used for forensic acquisition.
11. The acquisition was performed using the DD (RAW) format.
12. The acquired image was saved as `CIPB102_Lab4_Mariam_Ajao_USB.001`.
13. The acquired image size was 62,914,560,000 bytes.
14. The image contained 122,880,000 sectors, with a sector size of 512 bytes.
15. FTK Imager reported that no bad blocks were found.
16. The MD5 hash value was `b48d74eee80709231ef536a8ccf8443c`.
17. The SHA1 hash value was `1a56b60b479b80d030eabb4c98524cd3c6e3f76a`.
18. Independent hash calculations using Windows CertUtil produced matching values.
19. The acquired image was successfully loaded into FTK Imager for examination.
20. A FAT32 volume named `NONAME` was identified.
21. The root directory and its contents were successfully viewed.
22. Text file entries ending in `.TXT` were observed, including an entry displayed as `MARIAM_AJAO.TXT`.

# 6. DISCUSSION

This practical demonstrated the importance of following a structured process when handling and examining digital evidence.

The preparation of the USB flash drive provided identifiable test content that could be inspected after acquisition. Creating a separate forensic workspace also helped organise the evidence image, reports, hash records and screenshots.

Identifying the physical USB device before acquisition was an important step because selecting the wrong storage device could result in acquiring unrelated data. Windows PowerShell provided the device information required to distinguish the USB flash drive from other connected storage devices.

The use of Exterro FTK Imager made it possible to acquire the physical USB drive in DD (RAW) format. The acquisition generated an image file and an accompanying report, while the tool also calculated hash values.

Independent verification using Windows CertUtil provided an additional integrity check. The matching MD5 and SHA1 values showed that the hash values calculated independently were consistent with those reported by FTK Imager.

During examination, the acquired image was loaded into FTK Imager, and the FAT32 volume, root directory and available text file entries were inspected. This demonstrated how a forensic image can be examined without relying on continued access to the original USB device.

The practical also highlighted the importance of recording observations accurately. Where multiple text file entries are observed, their complete filenames and directory locations should be examined before determining whether they represent duplicate files or separate evidence.

# 7. CHALLENGES AND OBSERVATIONS

The practical involved several stages that required careful attention, particularly device identification, acquisition preparation and hash verification.

The acquisition process required sufficient storage space because the resulting forensic image was approximately 62.9 GB.

Another important consideration was ensuring that the correct physical USB device was selected before beginning acquisition.

During image examination, text file entries ending in `.TXT` were observed. Their complete names and paths need to be compared before making any conclusion about whether they are duplicates.

Despite these considerations, the acquisition and independent hash verification were completed successfully, and the acquired image was available for examination in FTK Imager.

# 8. CONCLUSION

This practical provided hands-on experience in preparing, acquiring and examining digital evidence using forensic tools.

The USB flash drive was first prepared as controlled test evidence by creating a designated evidence folder and a text file containing the student's identification and practical information.

A forensic working environment was then established on the Windows computer. The USB device was identified using Windows PowerShell, and an evidence acquisition information record was created to document the device details and acquisition arrangements.

Exterro FTK Imager 8.3.1.6 was used to acquire the USB flash drive in DD (RAW) format. The acquisition generated a forensic image and an accompanying acquisition report.

The integrity of the acquired image was checked using MD5 and SHA1 hash algorithms. Independent hash calculations performed with Windows CertUtil produced values that matched those generated by FTK Imager.

The acquired image was subsequently loaded into FTK Imager for examination. The FAT32 file system, root directory and available file entries were identified and inspected. Text file entries ending in `.TXT`, including an entry displayed as `MARIAM_AJAO.TXT`, were observed during the examination.

Overall, the practical demonstrated the importance of preparing controlled test evidence, identifying storage devices, creating forensic images, verifying image integrity and documenting examination findings in a structured and repeatable manner.

# 9. RECOMMENDATIONS

Based on the activities performed during this practical, the following recommendations are made:

1. Evidence devices should be properly identified and documented before acquisition.
2. A structured forensic workspace should be created to organise investigation-related files.
3. Original evidence should be protected from unnecessary modification during forensic investigations.
4. Forensic images should be stored securely and accessed through appropriate forensic tools.
5. Hash values should be calculated and independently verified to help establish evidence integrity.
6. Acquisition reports and screenshots should be retained as supporting documentation.
7. File names and directory paths should be carefully examined before making conclusions about duplicate files.
8. Sufficient storage space should be available before acquiring large storage devices.
9. Forensic procedures should be documented clearly to make the investigation repeatable and easier to review.

# 10. SCREENSHOT EVIDENCE

The following screenshots document the activities performed during the practical.

The filenames below are suggested labels and should be adjusted to match the actual screenshot files saved during the exercise.

| Screenshot | Description |
|---|---|
| `Screenshot_01_USB_Evidence_Preparation.png` | USB evidence folder and text file created during Part A |
| `Screenshot_02_Forensic_Workspace.png` | Forensic working directory and subfolders |
| `Screenshot_03_USB_Device_Identification.png` | Windows PowerShell output identifying the USB device |
| `Screenshot_04_Evidence_Acquisition_Information.png` | Evidence acquisition information record |
| `Screenshot_05_FTK_Imager_Download.png` | FTK Imager download |
| `Screenshot_06_FTK_Imager_Installation.png` | FTK Imager installation |
| `Screenshot_07_FTK_Imager_Application_Launched.png` | FTK Imager application opened |
| `Screenshot_08_FTK_Imager_Acquisition_Settings.png` | Acquisition settings |
| `Screenshot_09_FTK_Imager_Acquisition_Progress.png` | Acquisition progress |
| `Screenshot_10_FTK_Imager_Acquisition_Complete.png` | Successful acquisition completion |
| `Screenshot_11_FTK_Imager_Hash_Summary.png` | Hash values generated by FTK Imager |
| `Screenshot_12_Independent_MD5_Verification.png` | Independent MD5 verification using CertUtil |
| `Screenshot_13_Independent_SHA1_Verification.png` | Independent SHA1 verification using CertUtil |
| `Screenshot_14_USB_Root_Directory.png` | Root directory displayed in FTK Imager |
| `Screenshot_15_Expected_TXT_File.png` | Text file entry displayed during examination |

# 11. ACQUISITION OUTPUT FILES

The following files were generated during the acquisition:

```text
CIPB102_Lab4_Mariam_Ajao_USB.001
CIPB102_Lab4_Mariam_Ajao_USB.001.txt
```

**Acquisition folder:**

```text
C:\Users\user\OneDrive\Documents\CIP-B102-Lab4\Acquisition
```

The original USB flash drive was safely removed after the acquisition process was completed.

# 12. FINAL HASH RECORD

The following table summarises the hash values calculated during the acquisition and independently verified using Windows CertUtil.

| Algorithm | Verified Hash Value |
|---|---|
| MD5 | `b48d74eee80709231ef536a8ccf8443c` |
| SHA1 | `1a56b60b479b80d030eabb4c98524cd3c6e3f76a` |

Both independently calculated values matched the corresponding values reported by FTK Imager.

---

## STUDENT DECLARATION

**Student Name:** MARIAM BLESSING AJAO

**Registration Number:** C11/26/FCDF/17166

**Course:** Digital Forensics

**Practical Exercise:** CIP-B102 Lab 4 – Forensic USB Acquisition and Examination

**Forensic Tool:** Exterro FTK Imager 8.3.1.6

**Date:** 18 December 2026

---

**END OF REPORT**
