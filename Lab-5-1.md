
1. In this lab I translated octets from an IP address into binary, used slash notation, and identified the host and network IDs. 

2. All instructions were useful. I just needed extra help with the lab. I think I need more practice, but I'll get the hang of it. 

3. I tried to go through the slideshow when I had an issue with the lab. I also went to get help, but I found another way to translate the IP address into binary. Other than that, all the special instructions or explanations are better explained below. 

4. Individual labs will also contain specific items to include or questions to answer within your tech journal.

**"Special items to add to my tech journal:"**

5. **How do you convert a single octet within an IP address to binary?**

To convert a single octet within an IP address to binary, let's start with a number, 82. First, we start with 2 and raise it to the power of 6, this equals 64, which is under 82. Then, subtract 64 from 82. 82-64 = 18. 2^4 is 16, which is under 18. 18-16 = 2. 2^1 = 2, 2-2 = 0. 

128 64 32 16 8 4 2 1
-----------------------------

0   1  0  1  0 0 1 0 -> _01010010_

84 cannot subtract 128, 
84 can subtract 64, 
18 cannot subtract 32, 
18 can subtract 16, 
2 cannot subtract 8 OR 4, 
2 can subtract 2, 
1 cannot subtract 2.

**6. How do you find the network and host ID within an IP address?**

For example, the IP address: 153.104.27.5 with a Subnet Mask: 255.255.255.0 or /24
the network ID is 153.104.27 because the first 24 bits are the network and the remainder is the host ID. The remainder is 5, so that is the host ID.

**7. How do you create a subnet ID within an IP address?**


To create a subnet ID within an IP address, start with an IP address. 

IP address: 129.170.64.0/20
Subnet Mask: 255.255.240.0

129.170.01000000 .0000

The 20 bits are the same and the remaining 12 bits are the Host ID and we can use them any way we want.