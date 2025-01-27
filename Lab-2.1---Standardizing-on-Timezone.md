## Commands on rw01:

* _date_ for date output: Sat Jan 21 07:07:10 PM EST 2023
* _logger -t test whattimeisit_

* nano /etc/rysylog.conf
* comment out the line: ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
* _sudo cat /var/log/syslog | grep whattimeisit_

## Commands on web01:

* logger -t test timelonweb01
* sudo cat /var/log/messages | grep timelonweb01
* *output*
* sudo systemctl restart ryslog
* logger -t test time2onweb01
* *output*

## Commands on log01:
* logger -t test time10nlog01
* sudo cat /var/log/messages | grep time1
* *output*
* sudo systemctl restart rsyslog
* logger -t test time20nlog01
* sudo cat /var/log/messages | greptime2
* *output*
***

## **Deliverable 1:** 
![{6881EA2E-7FFA-49D8-A352-F77CA1E8BDF8}](https://github.com/user-attachments/assets/664c3453-cac0-4c92-bb7e-b0341b532307)
## **Deliverable 2:**
![{357569C7-CF12-411A-9E0B-FB05BB172DB2}](https://github.com/user-attachments/assets/6780065c-67bd-4f0c-a0cd-36e3def0cf52)
## **Deliverable 3:**
