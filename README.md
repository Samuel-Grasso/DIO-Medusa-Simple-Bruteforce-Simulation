# DIO-Medusa-Simple-Bruteforce-Simulation
Tools used in this simulation:
- Kali Linux (Virtual Machine)
- Metasploitable2 (Virtual Machine)
- Hydra
- nmap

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
![alt text](/images/ftp.png)