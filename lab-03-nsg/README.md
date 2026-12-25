# Lab 3: Traffic Filtering (NSG)

## Scenario
Team wants to enforce NSG to snet-data to apply rules in controlling the traffics entering subnets.
If the app server is compromised the attacker shouldnt able to reach
the database on any port except SQL. This limits lateral movement from
the app tier to the data tier.


## What I built
1. nsg-snet-data in rg-lab01-eus2 tagged with env,owner,project and deleteAfter.
2. Associated with snet-data(10.0.2.0/24) only. 
3. snet-app has no NSG in this Lab.

| Priority | Name | Source | Destination | Port/Protocol | Action |
|---|---|---|---|---|---|
| 100 | Allow-App-To-Data-SQL | 10.0.1.0/24 (snet-app) | 10.0.2.0/24 | TCP 1433 | Allow |
| 200 | Deny-VNet-Inbound | VirtualNetwork | 10.0.2.0/24 | Any/Any | Deny |

Default inbound rules:
| Priority | Name | Meaning |
|---|---|---|
| 65000 | AllowVnetInBound | Anything in the VNet can reach anything in the VNet |
| 65001 | AllowAzureLoadBalancerInBound | Azure health probes can reach the VMs |
| 65500 | DenyAllInBound | Everything else, including the internet, is denied |


## Security decisions
1. Only allow traffic from snet-app to the database on TCP 1433
2. Rule 200 denies everything from inside the VNet to snet-data.Rule 100 is excpetion. 
3. Source is from VirtualNetwork, not any because it will shadow load balancer rule of 65001.
4. NSG only on subnets and not on NIC, so new VMs are covered automatically.

## Cleanup and cost
Cleanup in NSG is free and it gets deleted when RG is deleted on 23rd December

## Validation
![snet-data created](01-nsg-snet-data.png)
![NSG Default Rules](02-nsg-default-rules.png)
![NSG Custom Rules](03-nsg-net-data-custom-rules.png)
![NSG Associated](04-nsg-associated.png)
![NSG Subnet View](05-subnet-nsg-view.png)

## Lessons learned
1. Allow rules with low numbers and broad deny after.
2. A broad rules placed to early will shadow every rule below it.
3. In productaion snet=app gets own NSG and Web application firewall to block web attacks.
4. Swapping rule 100 and 200 would block SQL too and will cause outage.
5. The warning texts shows the rule stops machines in my VNet from reaching snet-data.
6. Without rule 200, an attacker on a hacked VM inside the VNet could reach snet-data through SSH on Port 22.
7. Rule 200 blocks all ports from the VNet to snet-data and rule 100 allows only snet-app to connect MS SQL Server on port 1433
   
