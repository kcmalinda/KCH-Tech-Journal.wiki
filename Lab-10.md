# use the Get-WMI cmdlet
# Get-WmiObject -Class Win32_service | select Name, PathName, ProcessIds
## Run this cmdlet and save it to a file and if there is a suspected compromise system, you could compare this orginal file to the suspected compromised system to see if there is a new service that is running
## Rath will be different if malicious, pay attention to path, not just the name.


# Get-WMIobject -list
## On the left-hand side there are classes that you can modify
 
#get-wmiobject -list | where { $_.Name -ilike "win32_*" } | sort-object
## "win32_n*" or "win32_[n-o]*" is going to sort 'n' and 'o' and it will only list those particular classes
## sort-object is going to look at the first collum and sort in alphabetical order.
## Added the (*) to only receive the classes I'm looking for. In this case, I am only looking for win32 service classes.

#Get-wmiobject -Class win32_Account | Get-Member
## ^ List all accounts for local systems and domains as well (users and groups on a system)
## (when adding get-members to the line) Install date is important to see if the user is legit
## SID is great since there is a local string for administrators, you can see if someone created an account or elevated an existing account as an admin
## Password required is important because a person would like to not have a password to get into an account, so they could set that up for them to log in later on
## Password expires and password required good for system admins to review
## Some of the settings you will not be able to see if you are no an administrator

# Task: Grab the network adapter information using the WMI class
# Get the IP address, default gateway, and the DNS servers.
# BONUS: get the DHCP server (some malware install their own DHCP server, so that clients will be forced to use it for whatever the malicious purposes are).


Get-wmiobject -Class win32_NetworkAdapterConfiguration -Filter IPEnabled=TRUE

I was having a hard trying to print out the IP address as well as the other addresses needed. I tried a few different ways, but on all of them, I received errors or the output was too long and NOT what I needed. I looked online to see if there was another way I could get all the information above. 

Like these websites:

[Get-DhcpServerv4Class](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4class?view=windowsserver2019-ps)



Anything line starting with two hashtags are personal notes to better remember things.