README


Opening and running the submission:

To load this submission, please right click on the zip file and extract files. Navigate to VS code, alternatively, enter "Project_SB" >>> notebooks >>> right click on analysis_SB.ipynb and open with whatever platform you use to read Jupyter Notebooks.

(For VS code) In the top left select file >>> Open folder >>> click on "Project_SB" >>> select folder.

Then, from the explorer on the left hand side, under 'notebooks' open analysis_SB. 

Run the code in the 'Checking stage'. If you see the message: "Imports Successful!", then feel free to progress to the next stage of the EDA project.

Follow along as you scroll down, there are mark-down notes to guide you as to the findings and the steps that were taken. Focus is centred on data quality in section 1, whereas section 2 delves into findings and graphical analysis with matplotlib and seaborn.




Dictionary:

The Data folder contains the data that will be loaded into the project.

src stands for *source code directory*. It contains functions that the notebook calls upon. It contains loader.py which creates a relational path from the data file so that the file is verifiable to others. It also contains cleaning.py which is an initial cleaning stage that was applied to the raw data. It concatenates the time data by police force, giving 5 different files.

Notebooks contains the file which runs the EDA.

statement_of_work contains information about what this stage of the project sets out to achieve.

Flowchart shows the logical steps that were taken in the making of this EDA report

Link to Trello Board: https://trello.com/invite/b/6980f7dca878d0ec01c212ab/ATTI92ebdfc2db4ab9e5ea1a2bf65e0cf3a47515B2C5/my-trello-board


Other things to note:

For the first part of this project (the experimentation phase), experiments were conducted on Google Colab. It became difficult to append CSVs via this method, so a switch to VS Code was necessary.

However, to get VS Code to work, anaconda had to be uninstalled and reinstalled on this machine. It took a significant amount of time to get the relative path in the Checking stage to work. I was unable to find out why .read_csv was not working. This is why loaders had to be created, to import the data.

When using AI, such use was responsible. Outputs were questioned and varied. AI was of particular use in the loading functions (i.e. the creation of relative paths)

