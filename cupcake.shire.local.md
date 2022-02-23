# cupcake.shire.local

The goal of this lab is to exploit a system known as "cupcake" on the shire.local network.

The end goal is to achieve elevated privileges on the cupcake system from a system that is on the same network. The steps to accomplish this are as follows:
1. Perform Recon on the machine to determine OS information and running services.
2. Research and find potential vulnerabilities based on my recon. Vuln's based on versions of running services and OS of system. 
3. Exploit the system using chosen vulnerabilities to gain basic user access.
4. Elevate to root.

## Recon
We will start with the most basic information we can find about the machine. We will run a quick nmap "-sV" scan to gather some service information. `-sV` tells nmap that I want it to specifically look for the services in use and the versions associated with them. Below is what I found from this scan on the target:

![image](https://user-images.githubusercontent.com/43732437/155238580-6a7bea35-1b3c-4180-a57c-8115fa4ac8e9.png)

As can be seen, we now know that the target is running OpenSSH 5.3 and Apache HTTPd 2.2.15. Since we know that the system is running an httpd server, we can navigate to the targets IP at `http://10.0.5.23` to see if we are able to access the content. Below are the results of this. 

![image](https://user-images.githubusercontent.com/43732437/155238819-d4bda2b5-9edc-4947-8f9a-7994ebf27bc7.png)

## Vulnerability Research
Jackpot! Based on the version of Apache that is running on this system is vulnerable to a vulnerability called shellshock, which allows for remote code injection through http. We are going to run an initial test to see if the HTTPD server will respond to code that we send it. I'll be using the command below to test: 

`nmap -sV -p 80 --script http-shellshock --script-args uri/cgi-bin/status,cmd="echo ; echo ; /usr/bin/whoami" 10.0.5.23`

The results of the command are below:

![image](https://user-images.githubusercontent.com/43732437/155240336-48d881be-65b6-48cb-b191-2c80e4870ad7.png)

Based on what the server has returned, we have indeed confirmed that this httpd server is susceptible to the shellshock vulnerability. This is great news because it creates a relatively simple avenue to gather more intimate information about this machine. Essentially, we can gather this information without ever leaving my home machine(no sustained connection to target machine required, only http requests).

Before we exploit shellshock, we're going to collect some additional information from the server. Below is the command used to retrieve the server's ifconfig information.

`curl -A'() {;:}; echo "Content-Type: text/plain"; echo; /sbin/ifconfig`

Results returned from this command: 

![image](https://user-images.githubusercontent.com/43732437/155242010-718927bf-f8a8-4c44-b133-bbac4888025b.png)

So, from here we can run pretty much any command we want that does not require elevated privileges since we have not gained that yet. The first thing I'll be asking the server for is the contents of the /etc/passwd directory. This is the most important part of the getting into the target system because it will tell us the users that we may be able to exploit. The command I'll be using to gather this information through an http request is below:

![image](https://user-images.githubusercontent.com/43732437/155240985-a94504ce-9284-42e7-8bb3-a2bd887a7616.png)

Most of the entries that were returned from the target don't look very promising, until you spot a user named **samwise** which sounds very likely to be a human user just based on the name and associated path and permissions. 

## Exploitation of Samwise
Now that we have a targeted user, we need to build a password list to crack the user's password. As a start, we'll sort through the rockyou.txt password list that comes included with Kali. My goal is to find all of the passwords in the list that have "samwise" it them in some form. In order to sort through this extremely large list I'll be using grep to quick find them. The command I used to find is below:

`sudo grep -i "samwise" /usr/share/wordlists/rockyou.txt > ~/Desktop/rocksamwise.txt`

After running this command, a list of 28 entries is spit out. 

### Rocking Samwise 
To attempt to crack samwise's password, we'll be using Hydra to check the passwords until we find the right one. The command I'll be using with hydra is below:

`hydra -l samwise -P ~/Desktop/rocksamwise.txt 10.0.5.23 -t 4 ssh`

![image](https://user-images.githubusercontent.com/43732437/155242257-2f37d38e-bcb0-4996-b654-df25dcf77cca.png)







