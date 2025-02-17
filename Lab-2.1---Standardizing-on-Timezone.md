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
For deliverable 3 I am supposed to show a screenshot of the increased fidelity as well as timezone/offset information for log01.
The error I received: 
![image](https://github.com/user-attachments/assets/f125c714-3114-49cc-99be-9e94c2cc0ae8)

I am sure this is due to memory issues and the fact that there were many people on the server at once. Upon doing my research I found that the exact error means that the 'soft lockup' error is a bug that causes the kernel to loop in kernel mode for more than 20 seconds without giving other tasks a chance to run.

***

The solution to this error was (waiting a few days) clearing the cache. 
Resolution: to clear page pagecache, dentries, and inodes: _sudo sync; echo 3 > /proc/sys/vm/drop_caches_