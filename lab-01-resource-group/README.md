# Lab 01: Resource Organisation

## Scenario
The team is creating a resource group to apply policies, to track
spending cost and prevent accidental deletion. We are setting up this
to ensure we can apply policies on group level and track the spendings
more efficiently while keeping the resource group safe from accidental
deletion.

## What I built
1. I have created a resource group under Azure Lab Subscription 1.
- Resource group name: rg-lab01-eus2
- Region: East US 2
2. I have added 4 tags 
- deleteAfter: 2026-12-23
- env: lab
- owner: puven
- project: azure-security-labs

## Security decisions
1. Tags: keep the resource group organised and gives an overview and attributes
of what is the resource group about.
- deleteAfter: cleanup and no left out resources.
- env: seperates lab from production
- owner: accountability
- project: cost reporting

2. Region: Choose East US 2 to use Bastion Developer in Lab 4 due to its availibilty in some 
regions only while keeping all the labs under one region.
3. Malaysia West is a right choice when it comes to real situation where
BNM Risk Management in Technology, latency and data residency for Malaysian users.
4. Lock: Applied nodelete lock to prevent accidental deletion by anyone
- NoDelete - allowed to read and modify only. Deletion not allowed
- ReadOnly - allowed to read only and no modification or deletion.
- Additional: RBAC control who can perform an action. A lock guards against
mistakes and not against unauthorised people.

## Validation

![Resource Group Reviewed](01-review-create_.png)
![Resource Group Created](02-created-resource-group.png)
![Lock Added](03-added-rg-lock.png)
![RG Deletion Error](04-deletion-prevented.png)

## Cleanup and cost
Resource group is free for now. The locks stays till 23rd December because it will be used for Lab 2.

## Lessons learned
1. 2 resource group was left unused.
- Fix: Deleted the resource group to prevent cost leak.
2. Lock is under Settings to activate it
3. Tags are not inherited by resource inside the group.

