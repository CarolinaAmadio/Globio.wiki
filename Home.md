Welcome to the Globio wiki!

The Repository aims at preparing data to be ingested by a trained NN model in order to reconstruct new observations. 
Each branch aims at manipulating different datasets in order to obtain a Quality checked dataset with a WMO/profiles structure :

Branch: main   --> Coriolis Dataset available at ftp.ifremer.fr 
Branch: SEANOE --> DM chla  Dataset available at https://www.seanoe.org/data/00911/102324/)

My work can be essentially divided into 2 phases:

1. downloading of data: 
Branch: main : Coriolis dataset the downloading of files occurs via ftp, the procedure is automatised as follows:
[0_DOWNLOAD_data_from_CORIOLISftp](https://github.com/CarolinaAmadio/Globio/tree/main/0_DOWNLOAD_data_from_CORIOLISftp)

at this step we run 3 different jobs:
1a job_downloader_parallel
1b job_count_number_of_downloaded
1c job_build_dataset

Branch: SEANOE the download was done manually from the SEANOE website


2. building of a qced dataset [1_BUILD_CHECKED_DATASET](https://github.com/CarolinaAmadio/Globio/tree/main/1_BUILD_CHECKED_DATASET)


after that some Analysis can be performed. 


