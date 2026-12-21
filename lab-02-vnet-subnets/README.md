# Lab 2: Network segmentation (VNet and subnets)

## Scenario
A team needs a private network for an app tier and a database tier before
vm exist.The network is built first so security controls are in place
before anything needs protecting. App and Database are seperated where
NSG will be used to limit lateral movement.


## What I built
- [vnet-lab-eus2] - 10.0.0.0/16 | Doesnt reserve IP | Subnet reserves 5 per subnet
- [snet-app] - 10.0.1.0/24 | Reserved .0-.3, .255 [10.0.1.0 - 10.0.1.255]
- [snet-data] - 10.0.2.0/24 | Reserved .0-.3, .255 [10.0.2.0 - 10.0.2.255]
- .0 - Network IP
- .1 - Default Gateway
- .2 & .3 - Azure DNS
- .255 - Broadcast IP

## Security decisions
1. /16 used for room to add subnets. Range is chosen not to overlap with 
networks ill peer.
2. /24 subnets with 251 usable IPs
3. Enable private network for subnets as security safeguards so resources dont get
uncontrolled outbound internet access.
4. Separated app and data creates security bounday where NSG will be enforced.


## Cleanup and cost
1. vnet is free and it will used for Lab 3
2. Lock will be removed and RG will be deleted on 23 Dec.

## Validation
![Vnet Config](01-address-space.png)
![Security Config](02-review-security.png)
![Review Config](03-review-subnets-tags.png)
![Deployment](04-deployment-complete.png)


## Lessons learned
- What went wrong: CIDR calculation where i counted reserved IPs from .1
- Cause:I didn't link the prefix to host bits
- Fix: Used https://mxtoolbox.com/SubnetCalculator.aspx to calculate the exact IP address and range.

- The security tabs has paid services on which was added to subnets. I 
disabled them and now check the review page before deploy.

- Private subnets removes all outbound internet access and NAT gateway adds back.

- Subnets in vnet route to each other by default.Segmentation becomes isolation
when NSG is enforced.


