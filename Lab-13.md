_****Scheduled Task****_

I did this lab incorrectly the first two times because I did not use the Windows PowerShell script that was in the modules. The first way was creating a scheduled task through the BATCH file, the second way was using Windows Powershell to create a scheduled task with a script, but I was struggling with this since there was no proper way to have an output with the script I found. 

After re-doing the lab using the PowerShell script on canvas, I was able to create the scheduled task and have it repeat itself every 5 minutes for the rest of the day and have the mail-server email me a message ONLY when the serverhost is down. 

2.  I used this website to help me with the lab. [HowToCreateAScheduled-Task](https://smeesheady.medium.com/how-to-create-a-scheduled-task-using-task-scheduler-in-windows-10-to-pin-a-host-6a5ee2a0ad3) [FIRST ATTEMPT]

In the second attempt, I used the ping script directly to complete this lab. NOTES: Append opens a file, if there is no append in a for loop, the IP used will be the recent IP and not the rest. 

echo "Host Down!" | Out-File -Append -FilePath ".\host-down.txt"


3. Started the lab incorrectly, but submission hopefully should be correct. 

[LAB-13](https://docs.google.com/document/d/1Kpd2G2apEtIKrSf4t0tTfhnQh7StRUxxLxzgdlZwfFo/edit?usp=sharing)