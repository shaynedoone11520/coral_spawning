# Examining Coral Spawning of the Florida Keys Reef
*Capstone project for the YSE ENvironmental Data Science Certificate.*
*Shayne Doone November 2026

## Project Description
Coral reef cover in the Florida Reef Tract has been declining for decades and it poses severe environmental and economic problems to the surrounding areas. Coral reefs are a foundational species that support a range of life in addition to the economic prosperity they bring for coastal communities. Tracking and understanding how spawning yield are changing is vital in the efforts to restore this species. In addition to understanding the yield it is important to record and learn what genotypes are still reproducing to ensure genetic variability remains. This project will examine how coral spawning time varies by genotype, year, and location on the reef. 

## Research Question
** How does coral spawning time vary by genotype and location across multiple years? Is there a correlation between spawning time and the percent of the colony that spawned? 

## Data
| File |         Description        | Source |
|------|----------------------------|--------|
|raw_data/CREMP_SCOR_Summaries_LTA_2024_.csv | Coral Reef Evaluation and Monitoring Programs recording from 2011-2024 for Stony Coral species cover| [ Florida Fish and Wildlife's /  CREMP_SCOR_Summaries_LTA_2024, https://geodata.myfwc.com/documents/2ab2e706c83d4247855f8e4e689c7cba/about] - downloaded 11/15/26
#Mote Marine Labs data is not sharable at this point with the public but I have previously worked with the lab so I have a strong knowledge about the work and the results. 
##I primarily will be looking at time, location, and possibly percents when looking at the percent per colony that spawned. When looking at how these are characterized in r they primarily make up dttm, time, dbl, and integers. I found that the genotype and colony should be identified as integers to ensure that errors did not arise. Formatting the time was a bit of an issue as they showed up as decimals or werent transfering well from the .xslx. I figured out how to change it and was able to formatt it correctly. I plan on correlating CREMPs map of Acropora cericornus along the Florida reef tract with the ex-situ spawning that occurs at mote.

## Repository Structure
├──README.md    <- This serves as the information directory and you are currently here
├── raw_data/  <- This is the original unedited data
    ├── CREMP_SCOR_Summaries_LTA_2024_.csv
├──clean_data/  <- output of 1_data_clean.ipynb
    ├── fl_coral_cover_2024_f.csv
├── figures/    <- plots and tables
├── scripts/    <- notebooks, ordered chronologically
    ├──0_project_setup.ipynb
    ├──1_data_clean.ipynb

## How to run the code
All scripts are written in R using Google Colab notebooks. These scripts run in chronological order
1. scripts/0_project_setup.ipynb creates the project folder and subfolders in Google Drive.
2. scripts/1_data_clean.ipynb reads the raw data files, filters them, cleans them and writes fl_coral_cover_2024_f.csv
3. scripts 2_data_clean.ipybn reads the raw data files, filters the, and mutates them
4. 2_data_clean_csv this is the clean file for 2022. This cna also be found here https://drive.google.com/file/d/1_Ibg2l29PuOs3Ph5tIe9OT8qRhSax6Un/view?usp=sharing
Each notebook mounts Google Drive with the initial cell utilizing Python ('drive.mount()'), then switches to the R runtime. See the notes at the top of each notebook. 

## Data Cleaning Steps ('1_data_clean.ipynb')
1. Following the step where the raw data is read in and names to ('fl_coral_presence_raw') this data is then filtered to only include the sample year of 2024. This decreases the rows from 2197 to 160. The function dim('fl_coral_presence_2024') was used to determine the new row count.
2. The naming used in the raw data could cause confusion later, so all of the column names, other than the species names, were changed to be formatted to name_name instead of using capitol letters.
3. The second column, sample date was originally categorized as a character string instead of date so this was changed utilizing the mutate function and the as.date function.

## Data Cleaning Steps ('2_data_clean.ipybn')
In this I needed to utilize a few new packages, "readxl" and "hms", to accurately clean the data. The data was read in as mote_2022_spawning_data_hk. I started by renaming the column names, and adding row numbers for ease. In addition I dropped 4 rows from the data since they were missing key information and I wouldn't have been able to analyze the rows. I dropped 12 unnecessary columns. I then converted the time columns from bdl to numeric and then utilized as_hms to convert it to time. In addition, I changed the "genotype" and "colony" columns to be integers to mitigate any potential error. I ran into some problems with changing the bdl to time variables and utilized stack overflow and other sites to problem shoot. 

## Exploratory Data Analysis (1_Exploratory_Data_Analysis.ipybn
In the exploratory data analysis I first needed to create another column that would serve as total_spawn_time and it would allow me to analyze the difference between spawning time based on various factors. Following this I created a box plot that included the mean to examine the spread, skewness and outliers. There appear to be 2 outliers, the spread seems to be pretty close to even and there is a right skew. This was confirmed when I examined the histogram. 
    
  **Known Data Issues**
   At this point in time some of the data that is still in the data set may not be necessary for the capstone project. I plan to remove the data the further along in the project we get.

   ## Status and Next Steps
   - [x] set up the project folder and GitHub Repo
   - [x] clean and combine raw data
   - [ x] import more of the data set from Mote, this current data will be used to show what the current coral cover looks like, while the spawning data will help draw more conclusions about coral reproduction
   - [ ] Exploratory plots: reproduction abundance by location, and genetic makeup
   - [ ] colocate reproduction locations from Mote with FFWC monitoring infromation
   - [ ] create ecological model that can predict future reproduction

