# Main Flow Overview

> This Power Automate flow was created to save regular backups of online layers. It runs an arcpy script within a python notebook, that saves the backup with the current date in the filename. The flow then saves the backup file to a shared OneDrive folder where all backups of this layer will be stored. This flow automatically runs by utilizing Windows Task Scheduler, and AutoIt. For documentation on the automation process, refer to https://github.com/WhitestownGIS/AutoBackups

We utilize two copies of this flow, with slight modifications based on the backup frequency. The weekly and monthly flows have all the same steps, but they point to different folders and layers. This step-by-step description will feature the weekly backup flow. This flow requires the ArcGIS Pro application and Windows File Explorer. 


## Action 1: RUN APPLICATION
![Action1](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/7d77d6ef-7e78-4260-ae13-5047fdb6c252)

***
This step locates the application we wish to run, and sets the working folder to our backup file destination. 
## Action 2: WAIT FOR WINDOW CONTENT
![Action2](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/1f6ed9c4-4ecf-426e-b458-a971a192a490)

***
This step waits for the ArcGIS Pro application to load, determined by the enabled state of the window. 
## Action 3: CLICK IU ELEMENT IN WINDOW
![Action3](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/39f293af-e01e-4ea1-8cb6-f191881a9eed)

***
This step clicks a button on the application window that allows the user to select from a list of ArcGIS Pro projects.
## Action 4: RUN SUBFLOW - Navigate to File
![Action4](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/8ed0030f-d70c-4b61-a446-6f29a945160c)

***
This action triggers the subflow 'Navigate to File' that locates the ArcGIS Pro Project within our file system. 
### Navigate to File
All actions in this subflow are set to double-click on the file tree item. This subflow will be dependent on wherever your ArcGIS Pro project is stored. ***Note the 'Exit Subflow' action that returns us to the main flow.**
![Overview](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/a330b47e-a6da-4dbd-b93a-d6cbca71f8e3)

## Action 5: CLICK IU ELEMENT IN WINDOW
![Action5](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/957a02bd-a321-404e-aee6-89afd82d7ab7)

***
This step opens up the folder containing the ArcGIS Pro project. 
## Action 6: CLICK UI ELEMENT IN WINDOW
![Action6](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/a974a3b5-1a00-4994-827d-097c9db37416)

***
This step double-clicks on the ArcGIS Pro project to open it.

## Action 7: WAIT FOR WINDOW CONTENT
![Action7](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/5db2c800-00ba-424a-8e37-2512c3238b11)

***
This step waits for the project to open, determined by the enabled state of the window. 

## Action 8: SELECT TAB IN WINDOW
![Action8](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/b571a659-884b-4798-81b2-4e0a2c8c59f3)

***
This step selects the python notebook tab in the project. 

## Action 9: WAIT FOR WINDOW CONTENT
![Action9](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/0f86b4a3-031a-425e-a3d7-cae22a53015a)

***
This step waits for the python notebook to open, determined by the enabled state of the 'run' button. 
## Action 10: CLICK UI ELEMENT IN WINDOW
![Action10](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/62099076-1d55-4864-9a90-7a1f0bc68d5b)

***
This step runs the script in the python notebook, which saves a current version of the layers within the map. 
## Action 11: WAIT FOR TEXT ON SCREEN (OCR)
![Action11](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/dc6b440f-fec6-464f-bee7-bda117ed4a5e)

***
This step confirms the script ran successfully before moving on, determined by the appearance of the word 'PARCELS'. Users will need to change the text to find depending what the first (or only) layer they are backing up. The print function in the script should not be changed. 

## Action 12: CLICK UI ELEMENT IN WINDOW
![Action12](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/e25cd427-e039-4188-817a-2c4647d848e9)

***
This step saves the python notebook. 

## Action 13: CLICK UI ELEMENT IN WINDOW
![Action13](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/78d3f5b3-e573-44a0-b7ad-068286af246d)

***
This step selects the Project tab from ribbon.  

## Action 14: CLICK UI ELEMENT IN WINDOW
![Action14](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/08676209-5445-4361-9cac-3886ea13fbd6)

***
This step selects Save Project from the sidebar. 

##Action 15: WAIT FOR TEXT ON SCREEN (OCR)
![Action15](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/2d77de05-6399-41a7-ab09-641d2a8c81a0)

***
This step waits for the text 'Saving Project' to disappear from the screen, an indication that the save is complete. 

## Action 16: CLOSE WINDOW
![Action16](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/fef04df6-2a75-4aa9-982c-1a7186dc09c1)

***
This step closes the ArcGIS Pro window.

## Action 17: Run Subflow
![Action17](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/79e379fb-1c2e-4046-a2b3-b6874b2b582f)

***
This action triggers the subflow 'Save Layer to Onedrive' that saves the newly made backups to our shared OneDrive location. 
### Save Layer to OneDrive
The Copy file(s) action is repeated in this subflow for each layer, moving each one from the output location to our OneDrive.
![Overview](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/84cbc7f8-03bc-4f46-b156-f8c24c890617)
