&nbsp;Objective  

Install and run \*\*Netdata\*\* to monitor and visualize system and application performance metrics in real-time.



---



&nbsp;Tools Used  

\- Netdata(lightweight, open-source monitoring tool)  

\- Docker  



---



&nbsp;Steps  



&nbsp;1. Run Netdata with Docker  



docker run -d --name=netdata \\

&nbsp; -p 19999:19999 \\

&nbsp; --cap-add SYS\_PTRACE \\

&nbsp; --security-opt apparmor=unconfined \\

&nbsp; netdata/netdata



2\. Access Dashboard



Open your browser and go to:

&nbsp;http://localhost:19999



You will see real-time charts for:



CPU Usage



Memory Consumption



Disk I/O



Network Traffic



Docker Containers





