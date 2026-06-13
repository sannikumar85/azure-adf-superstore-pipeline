# Azure Cloud Fundamentals and Data Pipeline Implementation using ADF

![Azure Data Factory Pipeline Architecture Cover](architecture/architecture_design_of_project.png)

**Author:** Sanni Kumar

## Project objective

This mini project demonstrates the core workflow of **Azure Cloud Fundamentals** by building an end-to-end data pipeline with **Azure Blob Storage** and **Azure Data Factory (ADF)**.

The goal is to:

- understand Azure portal basics,
- create and manage cloud resources,
- upload a CSV file to Blob Storage,
- build an ADF pipeline,
- validate metadata before copy,
- copy the CSV file to a destination container,
- and verify access control through IAM role assignments.

## Problem statement

Build a complete pipeline that reads a CSV file from Blob Storage and processes it using Azure Data Factory.

### Requirements

- **Source:** CSV file in Blob Storage
- **Core components:** Linked Service + Dataset + Pipeline
- **Process:** Copy Data + Metadata check
- **Destination:** New file/location
- **Validation:** Pipeline must execute successfully and the data must be copied to the sink container

## Solution summary

The project was implemented using the following Azure resources and ADF components:

- **Resource Group:** `ADF-Assignment-RG`
- **Storage Account:** `sanniadfstorage2026`
- **Source Container:** `source-container`
- **Sink Container:** `sink-container`
- **Source File:** `Sample - Superstore.csv`
- **Copied File:** `Copied-Superstore.csv`
- **ADF Factory:** `sanni-adf`
- **Linked Service:** `LS_BlobStorage`
- **Datasets:** `DS_SourceCSV`, `DS_SinkCSV`
- **Pipeline:** `PL_CopyCSV`

## Architecture overview

The following diagram shows the overall flow used in this project.

![Azure Data Factory Pipeline Architecture](architecture/architecture_design_of_project.png)

**Flow:** Source Blob Container → ADF Get Metadata Activity → ADF Copy Data Activity → Sink Blob Container

## Repository structure

```text
Azure-ADF-Superstore-Data-Pipeline/
├── adf-json/
│   ├── DS_SinkCSV.json
│   ├── DS_SourceCSV.json
│   ├── LS_BlobStorage.json
│   └── PL_CopyCSV.json
├── architecture/
│   └── architecture_design_of_project.png
├── dataset/
│   └── Sample - Superstore.csv
├── report/
└── screenshots/
```

## Azure resources used

### 1) Resource group

- **Resource Group:** `ADF-Assignment-RG`
- Used to organize all Azure resources for the assignment in one logical scope.

### 2) Storage account and containers

- **Storage Account:** `sanniadfstorage2026`
- **Source container:** `source-container`
- **Sink container:** `sink-container`

The source container stores the uploaded CSV file, and the sink container receives the copied output after pipeline execution.

### 3) Azure Data Factory

- **Data Factory:** `sanni-adf`
- Used to author, monitor, and manage the pipeline.

### 4) ADF artifacts

- **Linked Service:** `LS_BlobStorage`
- **Source dataset:** `DS_SourceCSV`
- **Sink dataset:** `DS_SinkCSV`
- **Pipeline:** `PL_CopyCSV`

## Task-by-task implementation

### Task 1: Explore Azure Portal and create a Resource Group

**What was done**

- Explored the Azure Portal interface.
- Created the resource group `ADF-Assignment-RG`.

**Deliverable evidence**

![Resource Group screenshot](screenshots/Task1_ResourceGroup.png.png)

---

### Task 2: Storage setup

**What was done**

- Created the storage account `sanniadfstorage2026`.
- Created the blob containers:
  - `source-container`
  - `sink-container`
- Uploaded the CSV file `Sample - Superstore.csv` into the source container.

**Deliverable evidence**

**Storage account**

![Storage Account screenshot](screenshots/Task2_StorageAccount.png.png)

**Blob container**

![Blob Container screenshot](screenshots/Task2_BlobContainer.png.png)

**Uploaded CSV file**

![Uploaded CSV screenshot](screenshots/Task2_uploadcsvfile.png)

---

### Task 3: ADF basics

**What was done**

- Created Azure Data Factory `sanni-adf`.
- Explored the ADF interface:
  - **Author**
  - **Monitor**
  - **Manage**
- Created the linked service `LS_BlobStorage`.
- Created datasets for source and destination:
  - `DS_SourceCSV`
  - `DS_SinkCSV`
- Configured **Get Metadata** activity to inspect the source file.

**Deliverable evidence**

**ADF Studio home / overview**

![ADF Studio Home screenshot](screenshots/Task3_ADF_Studio_Home.png.png)

**ADF overview page**

![ADF Overview screenshot](screenshots/Task3_ADF_Overview.png.png)

**Linked service**

![Linked Service screenshot](screenshots/Task3_LinkedService_BlobStorage.png)

**Get Metadata activity**

![Get Metadata screenshot](screenshots/Task3_GetMetadata_Activity.png)

---

### Task 4: Pipeline development

**What was done**

- Built pipeline `PL_CopyCSV`.
- Added **Get Metadata** activity.
- Added **Copy Data** activity to move the file from source to sink.
- Configured source and destination datasets.
- Included pipeline structure suitable for scale-out if more files are added later.

**Deliverable evidence**

![Pipeline design screenshot](screenshots/Task4_pipelineDesign.png)

**Dataset published view**

![Dataset published screenshot](screenshots/Task4_Dataset_Published.png)

---

### Task 5: Pipeline execution

**What was done**

- Executed the pipeline using **Debug / Trigger**.
- Verified that the pipeline completed successfully.
- Confirmed that the copied file appeared in the sink container.

**Deliverable evidence**

![Pipeline run success screenshot](screenshots/Task5_PipelineRunSuccess.png)

**Output file in sink container**

![Output file in sink container screenshot](screenshots/Task3_OutputFileInSinkContainer.png)

---

### Task 6: IAM roles

**What was done**

- Assigned Azure roles to support access control and storage operations.
- Verified role assignment visibility in IAM.
- Demonstrated the roles required for Storage and ADF-related access.

**Roles shown in the screenshots**

- **Reader**
- **Contributor**
- **Storage Blob Data Contributor**

**Deliverable evidence**

**Role assignments overview**

![Role assignments screenshot](screenshots/Task6_RoleAssignments.png)

**Additional role assignments**

![Role assignments 2 screenshot](screenshots/Task6_RoleAssignments2.png)

**Reader role**

![Reader role screenshot](screenshots/Task6_ReaderRole.png)

**Contributor role**

![Contributor role screenshot](screenshots/Task6_ContributorRole.png)

## Final mini project result

### What the pipeline does

1. Reads the CSV file `Sample - Superstore.csv` from the source blob container.
2. Uses **Get Metadata** to validate the source file.
3. Uses **Copy Data** to move the file to the sink container.
4. Produces the output file `Copied-Superstore.csv` in the destination container.

### Validation result

- Pipeline run status: **Succeeded**
- Metadata check: **Completed**
- Destination output: **Created successfully**

## JSON artifacts

The ADF definitions exported in this repository are stored here:

- `adf-json/LS_BlobStorage.json`
- `adf-json/DS_SourceCSV.json`
- `adf-json/DS_SinkCSV.json`
- `adf-json/PL_CopyCSV.json`

These files capture the core reusable assets for the solution.

## Screenshot index

| Task | Screenshot | Purpose |
|---|---|---|
| Task 1 | `screenshots/Task1_ResourceGroup.png.png` | Resource group creation evidence |
| Task 2 | `screenshots/Task2_StorageAccount.png.png` | Storage account overview |
| Task 2 | `screenshots/Task2_BlobContainer.png.png` | Container listing |
| Task 2 | `screenshots/Task2_uploadcsvfile.png` | Uploaded CSV file |
| Task 3 | `screenshots/Task3_ADF_Studio_Home.png.png` | ADF studio home |
| Task 3 | `screenshots/Task3_ADF_Overview.png.png` | ADF overview page |
| Task 3 | `screenshots/Task3_LinkedService_BlobStorage.png` | Linked service configuration |
| Task 3 | `screenshots/Task3_GetMetadata_Activity.png` | Metadata activity setup |
| Task 4 | `screenshots/Task4_pipelineDesign.png` | Pipeline canvas design |
| Task 4 | `screenshots/Task4_Dataset_Published.png` | Published dataset evidence |
| Task 5 | `screenshots/Task5_PipelineRunSuccess.png` | Successful pipeline run |
| Task 5 | `screenshots/Task3_OutputFileInSinkContainer.png` | Output file in destination |
| Task 6 | `screenshots/Task6_RoleAssignments.png` | IAM assignments overview |
| Task 6 | `screenshots/Task6_RoleAssignments2.png` | IAM assignments extra view |
| Task 6 | `screenshots/Task6_ReaderRole.png` | Reader role evidence |
| Task 6 | `screenshots/Task6_ContributorRole.png` | Contributor role evidence |

## Conclusion

This project successfully demonstrates a complete Azure data pipeline using Blob Storage and Azure Data Factory. The solution satisfies the assignment requirements by:

- creating the Azure resources,
- uploading the source CSV file,
- building the ADF linked service, datasets, and pipeline,
- validating metadata,
- copying the data to the sink container,
- and confirming successful execution with role-based access control in place.
