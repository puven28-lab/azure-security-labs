# Lab 4: Secure VM Access

## Scenario
Team needs to create a secure VM where only admin can communicate to the VM via SSH in Linux Protocol. No public IP should be set and only communication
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
2. I used SSH key instead of a password. The private key never send to the VM, while a password is sent over a server are exposed to risk of being guessed.
3. I added an NSG to snet-app to prevent lateral movement from a compromised VM, while still allowing Bastion. 

## Cleanup and cost
1. Running VMs are charged based on compute power and will be deleted after this lab to save cost.
2. I deleted vm-data-eus2 and vm-app-eus2 with their disks, because a deallocated VM still pays for its disk.
4. I checked that no disks were left.
5. I put the lock back to protect the VNet and NSGs, which I kept because its free.


## Validation
**1. Created `vm-app-eus2`**

![vm-app-eus2 created](01_vm_created.png)

**2. Downloaded the admin private key and saved it locally**

![Private key downloaded](02_downloaded_PK.png)

**3. Connected to `vm-app-eus2` through Bastion**

![Connected to the VM through Bastion](03_vm_connected.png)

**4. Checked the connection path with `echo $SSH_CONNECTION`: Bastion (`168.63.129.16`) to `vm-app-eus2` (`10.0.1.4`) on port 22**

![Bastion connection path](04_bastion_connection.png)

**5. Confirmed the private IP and resource group of `vm-data-eus2`**

![vm-data-eus2 private IP and resource group](05_ip_address_Confirmation.png)

### Tests before the NSG on snet-app

**6. Lab 3 NSG test, from `vm-app-eus2` to `vm-data-eus2`: port 1433 refused (allowed by the NSG, but no database is running), port 22 timed out (blocked)**

![Lab 3 NSG test on ports 1433 and 22](06_rule_100_and_200.png)

**7. SSH test from `vm-data-eus2` to `vm-app-eus2`: succeeded**

![SSH reachable before the NSG](07_data_VM_reach_SSH_on_VM_app.png)

**8. Outbound internet test from `vm-app-eus2`: timed out**

![Outbound internet test](08_test_outbound_internet.png)

### Applying the NSG

**9. Created `nsg-snet-app`**

![nsg-snet-app created](09_nsg_snet_app_created.png)

**10. Associated `nsg-snet-app` with `snet-app**

![Inbound rules 100 and 200](10_nsg_associate_snet_app.png)

### Tests after the NSG on snet-app

**11. SSH test from `vm-data-eus2` to `vm-app-eus2`: timed out**

![SSH blocked after the NSG](11_rule_100_and_rule_200_checked_on_snet_data.png)

**12. New Bastion login to `vm-app-eus2`: still works**

![Bastion login after the NSG](12_snet_app_through_bastion_with_nsg.png)


## Lessons learned
1. Admins who needs to communicate via SSH in Linux protocol. If SSH open, there will be continous bot scans and brute force login attempts.
2. Risk of admin forget to close the port 22 after testing session.
3. Password is easier to guess and can be sent over server.
4. Private key leaks will give access to attacker to impersonate in gaining vm's access.
5. How Bastion let me in when the VM has no public IP.
Hop 1: Browser to Azure Portal over HTTPS 443 after signed in.
Hop 2: Bastion to VM's private IP (10.0.1.4) over SSH 22.
6. if snet-data is compromised and it can reach snet-app and anything inside the subnet.
This gives the attacker a lateral movement in gaining the access.
7. I wanted B1s a small and cheap size but Azure doesnt offer the size for my subscription in the region i choose. I didn't  changed the region because a VM must be in the same region as its VNet. So moving region will cost me time in rebuilding it. I chose Standard_D2als_v6 at about $0.08 an hour. I controlled the cost with auto-shutdown and by deallocating. Moving forward to check the sizes before choosing a region.
