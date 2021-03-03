
1. In this lab, I created 6 subnets, and I found the broadcast address and the range of usable IP addresses. 

2. All instructions were useful. To be completely honest, I understood what to do, it's just, I don't understand how exactly to start. 

3. I tried to go through the slideshow when I had an issue with the lab. I re-took the lab and got a 14.5 out of 15. I took a while to retake the lab. This was because I was unsure of where the numbers came from. I worked out most of the binary conversion on paper. 

***Special items to add to my tech journal:***

4. What steps would you take to subnet a network?

**I would start with converting my network address to binary. 192.25.10.0 converts to 11000000.00011001.00001010.00000000 or /24.
After this, I would figure out how many bits are needed to create 6 subnets (or however many). I would find my new subnet mask, which is 255.255.255.224. Then, I would find how many usable hosts per subnet, which was 30. 
After doing all of this, your starting subnetwork address is 192.25.10.0. Your second subnet address is 192.25.10.32. Your fourth octet will continue to increase by 32. This is because the original subnet mask was 255.255.255.0 or /24.**

5. Given a subnet network address, how would you determine...

  a). The broadcast address?

**For the broadcast address, the address will *a* bit less than the subnetwork address. For example, starting at 192.25.10.31 (for the broadcast address), the second broadcast address will be 192.25.10.63, which is one bit less than the subnetwork address previously (192.25.10.64). The broadcast address will increase by .32.**

  b). The range of usable IP addresses?

**The lowest host address will start at 192.25.10.1 (.1 higher than the subnetwork address) and increment by .32. The highest host address will start at 192.25.10.30 (.01 lower than the broadcast address).**
