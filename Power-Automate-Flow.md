# Main Flow Overview

> This Power Automate flow was created to save weekly backups of an online feature layer containing county parcel data. It runs an arcpy script within a python notebook, that saves the backup with the current date in the filename. The flow then saves the backup file to a shared OneDrive folder where all backups of this layer will be stored. This flow automatically runs at the same time every week by utilizing Windows Task Scheduler, and AutoIt. For documentation on the automation process, refer to https://github.com/WhitestownGIS/AutoBackups
![image](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/a8fb1a23-6517-4cb8-b750-b81213b11c56)

***
This flow has 15 total actions, and refers to two different subflows. It requires the ArcGIS Pro application and Windows File Explorer. 


## Action 1: RUN APPLICATION
![image](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/fb089afe-3fb8-44a9-9951-26a140fcd120)

***
This step locates the application we wish to run, and sets the working folder to our backup file destination. 
## Action 2: WAIT FOR WINDOW CONTENT
![image](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/d2f5be8d-70a9-4071-8c37-c1a1365f8fb2)

***
This step waits for the application to load, determined by the enabled state of the button used to select an ArcGIS Pro Project. 
## Action 3: CLICK IU ELEMENT IN WINDOW
![Action3](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/2c774a24-350a-4daa-9503-e0e563e65e41)

***
This step clicks a button on the application window that allows the user to select from a list of ArcGIS Pro projects.
## Action 4: RUN SUBFLOW - Navigate to File
![Action 4](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/1d1717a1-fabd-49d5-9500-377e531d110c)

***
This step selects the subflow 'Navigate to File' that locates the ArcGIS Pro Project within our file system. 
### Navigate to File
All actions in this subflow are set to double-click on the file tree item. This subflow will be dependent on wherever your ArcGIS Pro project is stored. ***Note the 'Exit Subflow' action that returns us to the main flow.**
![Overview](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/7b5df82d-9fab-407e-8f9d-cdd6537ef554)
## Action 5: CLICK IU ELEMENT IN WINDOW
![Action5](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/22a7e38b-eb1b-46a5-8370-035e594753cf)

***
This step double-clicks on the ArcGIS Pro project to open it.
## Action 6: WAIT FOR WINDOW CONTENT
![Action6](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/cc6ee337-935e-4ddd-ac3b-d1e4a944c9d8)

***
This step waits for the project to open, determined by the enabled state of the 'ParcelBackup' window.  
## Action 7: SELECT TAB IN WINDOW
![Action7](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/7b9b4cf3-5e12-4b7f-ade7-4a15e2b67b80)

***
This step selects the python notebook tab within the project. The notebook stores our arcpy script. 
## Action 8: WAIT FOR WINDOW CONTENT
![Action8](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/1d7b21c6-ccab-4982-9c19-3f11dbf0559a)

***
This step waits for the python notebook to load, determined by the enabled state of the button 'Run'. 
## Action 9: CLICK UI ELEMENT IN WINDOW
![Action9](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/3a08d595-6f96-44f0-853e-d047f6f0294f)

***
This step runs the arcpy script. 
## Action 10: WAIT FOR TEXT ON SCREEN (OCR)
![Action10](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/792e282d-83e4-46d2-83d0-bbba0a3bff61)

***
This step waits for the word 'Succeeded' to appear after the script runs. 
## Action 11: CLICK UI ELEMENT IN WINDOW
![Action11](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/b11b7456-a955-4d88-82b6-8f6b6955e8c1)

***
This step saves the python notebook. 
## Action 12: CLICK UI ELEMENT IN WINDOW
![Action12](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/ebefb6d1-d38d-4a91-865e-8b0792c0e118)
***
This step saves the ArcGIS Pro project. 
## Action 13: WAIT FOR TEXT ON SCREEN (OCR)
![Action13](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/d51fdcd3-cc77-438f-9725-e54c6146f958)

***
This step waits for application to save the project before closing. It determines this by waiting for the words 'Saving Project' to disappear from the screen. 
## Action 14: CLOSE WINDOW
![Action14](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/9a462ae0-7521-4ce4-86d3-f10bd46ba20e)

***
This step closes the ArcGIS Pro project window. 
## Action 15: RUN SUBFLOW - Save Layer to OneDrive
![Action15](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/3da39316-69ae-44cf-b49c-eacb0ea00c32)
***
This step selects the subflow 'Save Layer to Onedrive' that copies our backup file to another location within a shared OneDrive.  
### Save Layer to OneDrive
This subflow opens file explorer, and navigates to the local backup file we just created. Next, it copies the backup file to a new location in a shared OneDrive folder and closes the file explorer window. 
![Overview](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/bd44a20d-00d9-45ee-bde2-85737b4312f0)
