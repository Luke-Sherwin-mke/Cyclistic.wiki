# Step by step guide on the process of the Cyclistic data analyst project.

### Downloaded all 12 months of data into Google cloud since the files were too large to be uploaded to BigQuery locally

<img width="1062" height="589" alt="Cloud" src="https://github.com/user-attachments/assets/51d7c459-daed-4864-8362-9e432707cc2f" />
rl)

### Uploaded all 12 months into BigQuery and use UNION ALL to combine them all into one table

<img width="855" height="605" alt="Union" src="https://github.com/user-attachments/assets/830b5406-4615-444b-9cc0-e7704bf5671b" />

### Checked format to make sure all variables are the correct type

<img width="735" height="596" alt="Format" src="https://github.com/user-attachments/assets/5a26593f-d8b9-42be-8b6d-fc48daa0bf30" />

### Used DISTINCT to make sure there were no duplicates

<img width="1032" height="596" alt="Distinct1" src="https://github.com/user-attachments/assets/129fa633-3dba-4046-9db3-d718f9f8d388" />

### Used DELETENULL to remove unusable entries

<img width="1070" height="597" alt="DeleteNull" src="https://github.com/user-attachments/assets/d78b9557-a0e4-45a1-8b69-463d91f5cb07" />

### Used DELETETIME to remove entries where the start time was after the end time

<img width="1004" height="592" alt="Time" src="https://github.com/user-attachments/assets/e9d705aa-10be-4125-96d6-94db2d739198" />

### Exported the cleaned data back to Google cloud and then to Google Sheets

<img width="1209" height="597" alt="Clean" src="https://github.com/user-attachments/assets/adc162e3-423b-4039-abe1-9bcacf4e710d" />

### Extracted only the necessary data needed for Analysis

<img width="400" height="612" alt="Extract" src="https://github.com/user-attachments/assets/d722430a-83ee-48fd-ada8-423bcca14424" />

### Used a subtraction formula to find the trip duration

<img width="496" height="571" alt="ExtractTime" src="https://github.com/user-attachments/assets/7306b821-2a54-4a4f-b76c-993fd79b4c0b" />

### Used a RIGHT LEN formula to remove the date from the start time for easier analysis

<img width="587" height="603" alt="ExtractStart" src="https://github.com/user-attachments/assets/b4cef941-b4af-4807-83cd-3a8df23734dc" />

### Used a LEFT LEN formula to get the starting hour of each ride

<img width="678" height="572" alt="ExtractStartHour" src="https://github.com/user-attachments/assets/2d35e3cc-1817-4cfe-a982-8b1bf6bca94d" />

### Used an IF VALUE = formula to assign "Before" or "After" to rides in relation to noon

<img width="802" height="598" alt="ExtractStartAfter" src="https://github.com/user-attachments/assets/cf3f0cec-7dc9-4879-9641-40f3bdba65a9" />

### Made pivot tables and visualization for all of the results of the analysis

<img width="1366" height="768" alt="PivotVis1" src="https://github.com/user-attachments/assets/f081c930-49b2-42c2-aeed-bbaa453fa01f" />

<img width="571" height="616" alt="PivotVis2" src="https://github.com/user-attachments/assets/c016c20a-b8d0-4fd1-9cc8-5bf2ba7dc362" />

<img width="524" height="596" alt="PivotVis3" src="https://github.com/user-attachments/assets/92d8c6ab-e805-496b-bdf2-3c2a56440941" />

### The above results were used to make the following presentation:

[Cyclistic presentation](https://docs.google.com/presentation/d/1I8duFguO9XIB3JbE_bP3LERQi1GsgAJlILHtDisNCLA/edit?usp=sharing)

### As well as the report that is on the readme page but can also be found here:

[Cyclistic report](https://docs.google.com/document/d/1VIBVF57c1CQ3iA1-R2bEAseQhZDLWW-XmqY7wnAWb6Q/edit?usp=sharing)










