The new page "OS Upgrade & Refresh" should enable users to easily access the feature and have all the various actions related to the OS update in one place. 
There are three major actions a user can perform.
1. OS Upgrade allows users to upgrade the OS to the latest version available. 
2. Recovery Partition Update allows users to update the recovery partition when there is a major update available.
3. Refresh OS Install allows users to reinstall the OS while keeping user accounts and files.


## OS Upgrade 

A user should always have the ability to upgrade the OS to the latest version. The design below shows the screen when the OS Upgrade is available. Some users might prefer to wait with upgrading the OS. The system notifies the users about the upgrade once a week but those notifications might become annoying over time. A user can dismiss notifications on the same page in Settings until next release.The notifications will resume when the next upgrade is available. The two designs below show two different states of the button to dismiss notifications. 
![](https://github.com/pop-os/upgrade/blob/6397741802648905713e268c625d80713bbdf372/mockups/OSUpgrade.png)
![](https://github.com/pop-os/upgrade/blob/6397741802648905713e268c625d80713bbdf372/mockups/DismissedNotifications.png)

## Recovery Partition Update

The recovery partition update only shows when there is a major update to the recovery partition. If a user chooses to upgrade the OS, the recovery partition should update along with the OS. If a user chooses to Refresh OS, a recovery partition update should be incorporated into the Refresh. 
Below is the design of the screen that shows where the Recovery Partition Update should appear. 
![](https://github.com/pop-os/upgrade/blob/6397741802648905713e268c625d80713bbdf372/mockups/RecoveryUpdate.png)

## Refresh OS Install

A user should be able to Refresh OS with the ability to keep files and accounts. To ensure the process goes smooth the system should make sure a user's recovery partition is up to date. If a recovery partition is up to date, the system starts to boot. If the recovery partition is not up to date, we should warn the user that the process might take time. Below is the design that shows the message that a user should get if the recovery partition requires updating. 
![](https://github.com/pop-os/upgrade/blob/6397741802648905713e268c625d80713bbdf372/mockups/Warning.png)  

Once the user clicks "Update", the view should change to include the progress bar indicating the status of the recovery partition update. 
![](https://github.com/pop-os/upgrade/blob/6397741802648905713e268c625d80713bbdf372/mockups/Installing.png)

Once a recovery partition is installed the notification informs a user that the system is ready to reboot. Because the update can take some time a user can be working on something else while waiting. The notification would provide the necessary feedback then. A user selects either Refresh or Cancel. 

![](https://github.com/pop-os/upgrade/blob/02c183f4adfa744d53a0877b6a43d4699b819132/Confirmation.png)

If a user selects to Cancel, a user can come back to the Refresh again in the Settings. The design is below.
![](https://github.com/pop-os/upgrade/blob/6397741802648905713e268c625d80713bbdf372/mockups/Ready.png)



