# Main Flow Overview
![image](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/a8fb1a23-6517-4cb8-b750-b81213b11c56)

***
This flow has 15 total actions, and refers to two different subflows. It requires the ArcGIS Pro application and File Explorer. 


## Action 1: RUN APPLICATION
![image](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/fb089afe-3fb8-44a9-9951-26a140fcd120)

***

This step locates the program we wish to run, and sets the working folder to our backup file destination. 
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
### Navigate to Subflow
All actions in this subflow are set to double-click on the file tree item. This subflow will be dependent on wherever your ArcGIS Pro project is stored. 
_*Note the 'Exit Subflow' action that returns us to the main flow. _
![Overview](https://github.com/WhitestownGIS/AutoBackups/assets/147406870/7b5df82d-9fab-407e-8f9d-cdd6537ef554)
