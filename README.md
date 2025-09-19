# -HTB-Optimum


### I start with nmap 

```
nmap -p- -sVC --min-rate 5000 -vv -oN nmap_scan 10.10.10.8 
```

<img width="1163" height="318" alt="image" src="https://github.com/user-attachments/assets/ec9d7890-e644-4e39-83a9-60ba20f5dea4" />



### I use Searchsploit on the version of HFS " 2.3 " . And we can see it s vulnerable


<img width="1453" height="241" alt="image" src="https://github.com/user-attachments/assets/33b78cd7-da85-411d-8a55-d95ae2f1fa3f" />

### I use the simplest one ... Metasploit 


<img width="1382" height="219" alt="image" src="https://github.com/user-attachments/assets/e78ac62b-8c81-4458-af2c-22495598e982" />


### I use the number 4 , and set the RHOST / LHOST and run it 

### When we are in , we can cat the user flag on 

```
C:\Users\kostas\Desktop
```


<img width="599" height="280" alt="image" src="https://github.com/user-attachments/assets/c26ad71c-6314-4d21-9ed6-ca907dd28066" />


### I use sysinfo and we can see we are a Windows Server 2012 R2

### After i use " ps " to see all the processes on the machine . I migrate to the explorer.exe on x64

```
migrate 1976
```

<img width="1249" height="689" alt="image" src="https://github.com/user-attachments/assets/f1ef366e-0438-4197-a7de-04afd56ecf5c" />


### We save the sessions and i use " exploit/windows/local/ms16_032_secondary_logon_handle_privesc "  


<img width="983" height="522" alt="image" src="https://github.com/user-attachments/assets/d8d71c93-d2ca-4cc5-9c16-19992c110a0a" />

<img width="280" height="55" alt="image" src="https://github.com/user-attachments/assets/717f29b9-654d-461b-9fcc-30d374d5efde" />


### And we are system32 . We run cmd and get the root flag in 

```
C:\Users\Administrator\Desktop
```

```
execute -f cmd.exe -i -H
```

<img width="482" height="207" alt="image" src="https://github.com/user-attachments/assets/bd1dc010-558f-4083-a2cb-287d7c77c99e" />






