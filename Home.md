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

The entire procedure was automatised by filling and submitting the file job_launcher_plots :
1. **`Time_Series_1plot.py`** → based on the bit.sea package (freely downoadable at https://github.com/inogs/bit.sea/tree/master) it create and save *csv files per each variables with main informations. This avoids the need to create a profile list and loop through each profile every time we generate a plot. An example of file is here attached:

![Screen Shot 2025-01-31 at 14 38 07](https://github.com/user-attachments/assets/b2834828-d2a5-4c82-aa71-d787621b9e8c)

 
2. **`1_plotbar_basin.py`** →  (Deprecated). The file paths must be set within the script before running it. Taking as input the previously created files and processing one variable at a time, it generates bar plots showing profile availability per basin for a single spatial variable.

For examplefor nitrate in the SEANOE_QCed dataset: 

<img src="https://github.com/user-attachments/assets/11f1de4e-a3f3-4625-9d03-341115535fbd" width="400" style="display: block; margin: auto;">

3. **`1_plot_map_mission_b_allvars.py`** → it create a map of all the BGC sensors position
![multi_variable_map_21](https://github.com/user-attachments/assets/f9d3bd3f-bfd6-4d0b-8643-334cb67ff09f)
4. **`2_table_distribution.py`** → It create a barplot to detect the seasonal distribution of profiles per variables


![basin_season_O2o](https://github.com/user-attachments/assets/5025579e-9621-4ae8-8787-c9af2008c21c)

Here the link to the directory
** [2_DATASET_ANALYSIS](https://github.com/CarolinaAmadio/Globio/tree/SEANOE/2_DATASET_ANALYSIS ) ** 




---