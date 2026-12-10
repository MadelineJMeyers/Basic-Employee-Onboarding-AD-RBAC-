# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
Prior to my involvement the Active Directory was disorganized due to a lack of usage of organizational units (OU) to keep the users organized properly. The access management was also inconsistent due to the previous involvement of a MSP that was not well equipped to work with a growing company like NMG. The inconsistent access management allowed for some people to have more access than they were supposed to which could easily allow for HIPAA violations if it were not managed quickly due to NMG being a medical group.

## Solution Overview
[Provide 4 to 6 sentences describing what you built and how it solved the problem. Cover the new domain creation, the structural OU design, the security groups, the flat RBAC model, and how user provisioning was secured.]
I built NMG.com using Windows Server 2022 and its Active Directory management software. I created the OUs that were needed for each department of the organization to keep the users organized properly which aided with diagnosing an issue later in the project. I created the security groups for the users to help managed their levels of access to ensure cohesion between coworkers in the same department. Using these security groups I made sure that the users were given the least amount of privilege needed to perform their roles correctly and to avoid any users gaining access to information that they should not be able to access.

## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Added users and assigned them to their proper security groups
* Diagnosed and fixed an issue from a user on the network while building NMG.com and assigning users to their OUs and security groups. \[See Ticket# NMG-0047 in Incident Reports folder]
