# Configuring a Windows Development Environment

## Downloads
* https://git-for-windows.github.io/
* https://desktop.github.com/
* https://sourceforge.net/projects/cntlm/ (Optional, when connecting over NTLM Proxy)

## Configure CNTLM
1. Install CNTLM and modify "C:\Program Files (x86)\Cntlm\cntlm.ini"
2. Comment out "Password	password" by adding a # at the beginning. 
3. Execute command, replacing username and password with your login details:  
```"C:\Program Files (x86)\Cntlm\cntlm.exe" -H -u username -d domain ```  
4. Copy and replace the PassNTLMv2 line in "C:\Program Files (x86)\Cntlm\cntlm.ini", with the command output:  
EXAMPLE:  ```PassNTLMv2      1234567890ABCDEF1234567890ABCDEF```  
5. Update the line "Proxy 10.0.0.41:8080" in "C:\Program Files (x86)\Cntlm\cntlm.ini", with the internet proxy details.  
6. Execute command  ```net start cntlm```

After changing your NT password, redo steps 3 and 4, then restart the service.