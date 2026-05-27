<img width="774" height="420" alt="image" src="https://github.com/user-attachments/assets/1a28dc6c-75fd-48fb-a5e2-03f655b9e3f4" />

IP addresses used:

Subnet for Foster is 192.168.3.0/24 
Subnet for Skiff is 192.168.1.0/24

These are the following steps we applied for the Bootable Kali Thumbdrive:
Insert USB
Reboot
Spam f10
Select boot device

**Error we discovered: At first, we were not able to access our dhcp files due to the time not being correctly set. So we used this certain command to set it up: “timedatectl ntp -set true”.
**

**Error 2: 
<img width="759" height="672" alt="image" src="https://github.com/user-attachments/assets/6550636d-f41a-4eb7-9231-829ed3f625d9" />
**

Additional notes/commands used:

1. ip addr
2. (commands to configure DHCP server):
<img width="683" height="536" alt="image" src="https://github.com/user-attachments/assets/94379ecd-a455-42e3-b34f-7f127ef54e57" />

3. sudo systemctl start isc-dhcp-server

4. Update Cisco router with "ip helper-address" on the Foster interface using the ip address of the DHCP server (e.g. 192.168.1.100)

Google document:

https://docs.google.com/document/d/1zbML0kdlRYdwU8w5Kuq1FQ0WbT6OQMV7mOMzA-tLBUI/edit?usp=sharing

