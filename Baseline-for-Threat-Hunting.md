## Native Windows Commands

1. List the currently authenticated user

whoami > %COMPUTERNAME%_enumerate-whoami.txt

2. Enumerate the privileges of the authenticated user

whoami /priv > %COMPUTERNAME%_enumerate-privileges.txt

3. Enumerate the hostname

hostname > %COMPUTERNAME%_enumerate-hostname.txt

4. List all open network sockets

netstat -an > %COMPUTERNAME%_enumerate-sockets.txt

5. List the network statistics for protocols used

netstat -s > %COMPUTERNAME%_enumerate-netstats.txt

6. List the full path to executables listening on each network socket

netstat -anb > %COMPUTERNAME%_enumerate-socketpaths.txt

7. List all running processes (powershell, cmd)

tasklist > %COMPUTERNAME%_enumerate-processes.txt

8. List all running processes and the full path they are running from

wmic process get processid,parentprocessid,name,executablepath > %COMPUTERNAME%_enumerate-processespath.txt

9. Enumerate the user that owns the process

Get-WmiObject -Class Win32_Process | Select-Object Name,ProcessId,@{Name="Owner";Expression={$_.GetOwner().User}} | Format-Table -AutoSize > 
%COMPUTERNAME%_enumerate-processowners.txt

10. List all loaded modules with running processes

tasklist /m > %COMPUTERNAME%_enumerate-modules.txt

11. List all Services associated with running processes

tasklist /svc > %COMPUTERNAME%_enumerate-processservices.txt

12. Enumerate the password policies

net accounts > %COMPUTERNAME%_enumerate-passwordpolicy.txt

13. Enumerate all users

net user > %COMPUTERNAME%_enumerate-users.txt

14. Enumerate all groups

net localgroup > %COMPUTERNAME%_enumerate-groups.txt

15. Enumerate all users in each group

FOR /F "tokens=*" %i in ('net localgroup ^| findstr /v "command completed"') do @echo --- %i --- & net localgroup "%i" >> %COMPUTERNAME%_enumerate-
groupmembers.txt 2>nul

16. Enumerate all registered services

sc query type= service state= all > %COMPUTERNAME%_enumerate-allservices.txt

17. Enumerate all running services

sc query type= service state= active > %COMPUTERNAME%_enumerate-runningservices.txt

18. Enumerate all stopped services

sc query type= service state= inactive > %COMPUTERNAME%_enumerate-stoppedservices.txt

19. Enumerate the full path of the executable for all registered services (running or stopped)

wmic service get name,pathname,state > %COMPUTERNAME%_enumerate-servicepaths.txt

20. Enumerate the permissions for each folder under Program Files

Get-ChildItem "C:\Program Files" -Directory | ForEach-Object { Write-Output "=== $($_.FullName) ==="; Get-Acl $_.FullName | Format-List } > 
%COMPUTERNAME%_enumerate-programfilespermissions.txt

21. Enumerate the permissions for the folder C:\Users\Public

icacls "C:\Users\Public" > %COMPUTERNAME%_enumerate-publicpermissions.txt

22. Enumerate the permissions for the folder C:\ProgramData

icacls "C:\ProgramData" > %COMPUTERNAME%_enumerate-programdatapermissions.txt

23. Enumerate all scheduled tasks

schtasks /query /fo LIST /v > %COMPUTERNAME%_enumerate-scheduledtasks.txt

24. Enumerate system information about the Windows host (this command will list a lot of details about the host)

systeminfo > %COMPUTERNAME%_enumerate-systeminfo.txt

25. Generate a tree outline of the c:\ drive. (Hint: The command is on this line.)

tree c:\ /f > %COMPUTERNAME%_enumerate-drivetree.txt

26. After compressing with the makecab command, show that you can decompress it and show the decompressed file.

FOR %i in (%COMPUTERNAME%_enumerate-*.txt) do makecab "%i" "%i.cab"

REM Example decompressing the whoami file

expand %COMPUTERNAME%_enumerate-whoami.txt.cab %COMPUTERNAME%_enumerate-whoami-decompressed.txt

REM Show the decompressed content

type %COMPUTERNAME%_enumerate-whoami-decompressed.txt
