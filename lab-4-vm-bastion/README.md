# Lab 4: Secure VM Access

## Scenario
Team needs to create a secure VM where only addmin can communicate to the VM via SSH in Linux Protocol. No public IP should be set and only communication
through private network. snet-data only can be accessible via snet-app via port 1433 to access microsoft SQL server. This VM only can be accessible
via Bastion Host


## What I built
1. I built vm-app-eus2 with private IP 10.0.1.4 in snet-app, in the East US 2 region.
2. The VM has no public IP, so nobody on the internet can connect to it directly.
3. Admins log in through Bastion, using a private key file.
4. I attached an NSG to snet-app. Rule 100 allows only Bastion on port 22, and rule 200 blocks everything else from the VNet.
5. In a real environment, vm-data-eus2 would run the database. In this lab, it acted as a hacker inside the VNet, trying to reach vm-app-eus2 before and after I applied the NSG.

## Security decisions
1. I used Bastion instead of a public IP, so hackers cant scan the VM or try brute-force logins on port 22 from the internet.
2. I used SSH key instead of a password. The private key never leaves my laptop, while a password is sent over a server are exposed to risk of being guessed.
3. I added an NSG to snet-app to prevent lateral movement from a compromised VM, while still allowing Bastion. 

## Cleanup and cost
Running VMs are charged based on compute power and will be deleted after this lab to save cost.


## Validation
**1. Created vm-app-eus2**
![vm-app-eus2 created](01_vm_created.png)

**2. Downloaded and saved admin private key locally.**
![Private Key Downloaded](02_downloaded_PK.png)

**3. Connected vm-app-eus2 via Bastion.**
![VM Connected](03_vm_connected.png)

**4. Checked connection path using echo $SSH_CONNECTION [Bastion IP - 168.63.129.16 56117 | vm-app-eus2 IP 10.0.1.4 22]**
![Bastion Connection](04_bastion_connection.png)

**5. Private IP and Resource Group confirmation for vm-data-eus2**
![IP Address Confirmation](05_ip_address_Confirmation.png)

**6. Rule 100 and Rule 200 connection testing from vm-data-us2 to vm-app-eus2**
![NSG Rules](06_rule_100_and_200.png)

**7. Run Command Script to check connection from vm-data-eus2  to vm-data-eus2 before NSG.**
![VM Data connection to VM App Before NSG](07_data_VM_reach_SSH_on_VM_app.png)

**8. Tested Outbound connection from vm-app-eus2- Result: Connection Timed out**
![Outbound connection test](08_test_outbound_internet.png)

**9. Created NSG Rule for vm-app-eus2.**
![Enforced NSG on VM App](09_nsg_snet_app_created.png)

**10. Enforced NSG Rule to snet-app**
![Associated NSG rules to snet_app](10_nsg_associate_snet_app.png)

**11. Run Command Script to check connection from vm-data-eus2  to vm-data-eus2 after NSG is enforced.**
![Created Rules](11_rule_100_and_rule_200_checked_on_snet_data.png)

12. Checked connection path using echo $SSH_CONNECTION and exited VM
![Connected successfuly via Bastion](12_snet_app_through_bastion_with_nsg.png)

## Lessons learned
1. Admins who needs to communicate via SSH in Linux protocol. If SSH open, there will be continous bot scans and brute force login attempts.
2. Risk of admin forget to close the port 22 after testing session.
3. Password is easier to guess and can be sent over server.
4. Private key leaks will give access to attacker to impersonate in gaining vm's access.
5. How Bastion let me in when the VM has no public IP.
Hop 1: Browser to Azure Portal over HTTPS 443 after signed in.
Hop 2: Bastion to VM's private IP (10.0.0.0/16) over SSH 22 
6. if snet-data is compromised and it can reach snet-app and anything inside the subnet.
This gives the attacker a lateral movement in gaining the access.
