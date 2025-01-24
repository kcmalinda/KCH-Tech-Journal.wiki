# Company - Lake Champlain Chocolates

**Related Information:**
**https://www.lakechamplainchocolates.com/ - [insert ip]**

***

1. (802) 864-1807
2. (802) 862-5185	
3. (802) 253-9591
[info@lakechamplainchocolates.com](mailto:info@lakechamplainchocolates.com)
The website uses Comcast based in [STATE]. This leads me to believe this website is hosted in [STATE]

***

Using the command: **traceroute www.lakechamplainchocolates.com**, we found more information on this medium business. 
Traceroute provides a map of how data on the internet travels from its source to its destination.
Source: https://www.fortinet.com/resources/cyberglossary/traceroutes#:~:text=A%20traceroute%20provides%20a%20map,along%20the%20way%2C%20particularly%20routers.

***

Use theHarvester of Kali, gather as much info as you can about your organization using passive techniques (no DNS options):
You can use theHarvester where -d defines your domain and -b defines the source.
You can try the options:

**-d <yourorganization> -b all
**
**Hint: '>' allows you to direct your output to a file**
----
Using the command “theHarvester -d [www.lakechamplainchocolates.com](http://www.lakechamplainchocolates.com/) -b all” multiple interesting pieces of information were found.

***
Metagoofil is a script that runs on Kali to find and download public documents (e.g. pdf, docx) for a given domain.  Then, the script Exiftool can be used to analyze the metadata for interesting information such as dates, authors, version #'s, e-mail addresses. As seen in the photo to the right -->
![{545F34CF-A038-40E6-8BDC-0E9106275668}](https://github.com/user-attachments/assets/7f48cd72-a378-4472-bf8b-74bfe8287909)

***
I used these websites for vulnerability detection (free version)
1. [http://www.powersearchingwithgoogle.com/course/aps/skills: ](http://www.powersearchingwithgoogle.com/course/aps/skills) meant to find information quickly and accurately using some of the most advanced tools available to find the right information when stakes are high.
2. Site: OWASP ZAP Online scan [this “free” one probably wanted us to pay for more of their services] https://hostedscan.com/owasp-vulnerability-scan
3. Site: Immuniweb https://www.immuniweb.com/websec/ goes into depth about the overall score of the website’s security to the cookies and what vulnerabilities they could have. 

***
## Vocabulary:

**Networks to scan:** I would need to travel to Lake Champlain Chocolates and get more intel on their infrastructure/internal network layout. Without being there/having the resources to infiltrate it would be hard to have access to this information.

**Systems to scan:** We scanned the URL of LCC on HostedScan and got the scans for 0 risks detected. (Kali would not use Metagoo properly, it wouldn't put the correct file in the right path once created).

**Data on applications:** This is the information related to how applications use and interact with data. Basically how applications handle and utilize data. 

**Data on security systems:** The purpose of security systems is to protect people, property, and information from threats and risks, prevent unauthorized access, and deter criminal activity. This information could be valuable to managing an organization
Individuals to target (social engineering): Individuals targeted by social engineering are people who have valuable information or access to resources that the attacker wants. Attackers choose targets through research, exploit human psychology (like fear), and pose as someone trustworthy, for example. 

**Attack examples:** email, phone calls, text messages, and websites. 





