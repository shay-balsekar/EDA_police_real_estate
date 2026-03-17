Flowchart



1. Select small subsection of data. In this case, 1 force \& 3 months' worth of data.
   
2. Combine subsection (success)
   
3. Download appended (success)
   
4. Restart process with all dates for Essex police force
   
5. Download combined CSV file. Store in Google Drive
   
6. Do essential preprocessing steps and note what is wrong with data frame data. In this case, the column names were displaced by numbers. This was solves by combined.iloc\[0] and then combined.reset\_index(drop=True). Also, note the shape of the data and summary figures. 
   

   
8. 
