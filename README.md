# DIO-Medusa-Simple-Bruteforce-Simulation
Tools used in this simulation:
- Kali Linux (Virtual Machine)
- Metasploitable2 (Virtual Machine)
- Hydra
- Medusa
- nmap
- enum4linux

# Identify our Target
By using the command 
```bash
nmap -sn [LOCAL IP ADDRESS HERE]
```
we scan through every active IP address in the network and pick our target, which in this case we see it is 192.168.56.101(the address to Metasploitable). 
![alt text](/images/nmap.png)


After identifying our target, we use the command
```bash
nmap -sS -sV -O --open [TARGET IP ADDRESS HERE]
```
where:
- -sS : runs a TCP SYN scan (half-open scan) to check port states quickly, typically requiring root / sudo privileges.
- -sV : probes open ports to identify the running service and its version.

- -O : attempts to detect the target's operating system.

- --open : shows only ports that are open (helpful when there are many closed or filtered ports).

![alt text](/images/ports.png)

Now we have information on the target and where we can attack.

# FTP Attack
Now we start the brute force attack using a combination of usernames and password that we previously set up in separate files with 10 options each. The Hydra tool tries every combination of username and password from the lists provided in order to crack the login credentials.
```bash
hydra -L users.txt -P pass.txt -t 6 [TARGET IP ADDRESS HERE]
```


![alt text](/images/ftp.png)

# WEB Attack
When we type the IP address on the browser we see the web interface for the http protocol of Metasploitable.

![alt text](/images/ip.png)

By going to the webapp and seing the login page, we can use the inspection tool to see if we can find any information on how it is running its protocols. We can see that the POST has exposed information on the variable names of the username, password, Login and fail information, so now we have enough to try a brute force attack on it. 

![alt text](/images/webapp.png)

By using this command here we can send out attacks using multiple combinations of password and username at a time and identifying when it fails.
```bash
hydra -L users.txt -P pass.txt [TARGET IP ADDRESS HERE] http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:FLogin failed" -t 6
```
![alt text](/images/webpass.png)

# SMB Attack with Password Spraying
Now we can use the tool enum4linux to extract in SAMBA systems informations such as workgroup/domain names, users, groups, shares, and OS/NetBIOS details and put in a readable txt file

```bash
enum4linux -a [TARGET IP ADDRESS HERE] | tee enum4_output.txt
```

![alt text](/images/smb.png)

By using this command which allows us to test a small number of passwords in a large array of users we can attack the smb with very little chance of the system detecting the multiple tries.

```bash
medusa -h [TARGET IP ADDRESS HERE] -U smb_user.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

![alt text](/images/smbaccounts.png)