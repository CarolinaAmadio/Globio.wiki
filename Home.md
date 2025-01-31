# Welcome to the Globio Wiki!

The **Globio Repository** aims at preparing data to be ingested by a trained NN model in order to reconstruct new observations.   
Each branch processes different datasets to obtain a  quality-checked dataset  with a common  WMO/profiles  structure.

## 🌍 Repository Structure

### Branches and Datasets
- **`main`** → Coriolis Dataset (available via ftp://ftp.ifremer.fr)
- **`SEANOE`** → DM Chl-a Dataset (available at [SEANOE](https://www.seanoe.org/data/00911/102324/))

---

## 📌 Workflow Overview

For each dataset the procedure is divided into two main phases, the downloading and the quality check phases.

![Dataset Structure](https://github.com/user-attachments/assets/558373cb-9d5d-4c41-bc67-73541db5f851) 


### A) Data Downloading
#### **Branch: `main` (Coriolis Dataset)**
The downloading process is automated via  FTP , and structured as follows:  
 **[0_DOWNLOAD_data_from_CORIOLISftp](https://github.com/CarolinaAmadio/Globio/tree/main/0_DOWNLOAD_data_from_CORIOLISftp)**  

At this stage, three separate jobs are executed:
1. **`job_downloader_parallel`** → Handles parallelized downloading  
2. **`job_count_number_of_downloaded`** → Verifies the number of downloaded files  
3. **`job_build_dataset`** → Constructs the dataset  

#### **Branch: `SEANOE`**
The dataset was manually downloaded from the SEANOE website.

###  B) Building a Quality-Checked Dataset
 **[1_BUILD_CHECKED_DATASET](https://github.com/CarolinaAmadio/Globio/tree/main/1_BUILD_CHECKED_DATASET)**  


---

## 📊 Data Analysis

Once the dataset is built, various analysis tasks can be performed using scripts. Since the preliminary steps have created datasets with the same structure, ** 2_DATASET_ANALYSIS ** is common to all datasets.
  
** [2_DATASET_ANALYSIS](https://github.com/CarolinaAmadio/Globio/tree/SEANOE/2_DATASET_ANALYSIS ) ** 


---