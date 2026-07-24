# Active Directory Home Lab

## Overview

This project shows the configuration and administration of a Windows Server 2025 Active Directory environment using Oracle VirtualBox. The purpose of this lab was to simulate common tasks performed by Help Desk and desktop support IT professionals.

The environment includes a Windows Server 2025 Domain Controller as well as a Windows 11 client that was added to the domain. I configured Active Directory Domain Services (AD DS), created and managed users and groups, configured Group Policy, and implemented shared network resources.

I also simulated several real-world Help Desk scenarios that include password resets, account lockouts, user account management, and security group configuration. 

---

## Technologies Used

- Windows Server 2025
- Windows 11
- Oracle VirtualBox
- Active Directory Domain Services
- DNS
- SMB File Sharing
- Group Policy Management

---

## Lab Environment

| Component | Configuration |
|----------|---------------|
| Hypervisor| Oracle VirtualBox |
| Domain Controller | Windows Server 2025 |
| Client | Windows 11 |
| Domain Name| LAB.local | 
| Number of Virtual Machines | 2 |
| Primary Service | Active Directory Domain Service |

### Virtual Environment
![VirtualBox Lab Homescreen](Screenshots/1-VirtualBox-Lab-Homescreen.png)

---

## Project Objectives

The objectives set for this lab were to:

- Deploy a Windows Server 2025 Domain Controller.
- Configure Active Directory.
- Join a Windows 11 workstation to the domain.
- Create and manage users and security groups.
- Configure Group Policy settings.
- Simulate common Help Desk and Desktop Support tasks.
- Configure shared folders.

## Active Directory Deployment
A Windows Server 2025 virtual machine was created in VirtualBox to act as the Domain Controller for the lab. Active Directory was installed and the server was promoted to Domain Controller for the LAB.local domain.

After the Domain Controller was configured, a Windows 11 virtual machine was added to the domain to simulate a workstation in an organization. 

### Installing Active Directory Domain Service

The Active Directory role was installed on a Windows Server 2025 virtual machine. This role provides the services needed to centrally manage users, computers, groups, and security policies.
![Install Active Directory](Screenshots/2-Install-Active-Directory.png)

### Promoting the server to a Domain Controller

After installing the AD DS role, the server was promoted and a new Active Directory forest was created using the domain name of LAB.local.

![Promote to Domain Controller](Screenshots/3-Promote-To-Domain-Controller.png)

After this, the installation was verified to make sure that the server was operating as the Domain Controller.

![Domain Controller Installed](Screenshots/4-Domain-Controller-Installed.png)

### Joining the Windows 11 Client to the Domain

The Windows 11 client was connected to the Domain Controller and was joined to the LAB.local domain using domain credentials.

![Domain Join Credentials](Screenshots/5-Domain-Join-Credentials.png)

The successful domain-join popup confirmed that the workstation had been added to the domain.

![Domain Join Successful](Screenshots/6-Domain-Success.png)

The computer was also verified in Active Directory Users and Computers, confirming that the Windows 11 workstation had joined the domain.

![Computer Joined Domain](Screenshots/7-Computer-Joined-Domain.png)

---

## Creating and Managing Domain Users

After configuring the domain, user accounts were created in Active Directory to simulate a real organization. These accounts were used during the lab to perform common tasks such as account management, password resets, account lockouts, and shared folder access.

### Creating a New Domain User

A new user account was created using Active Directory Users and Computers. The accounts were configured with a username and basic information.

![Create New User](Screenshots/8-Create-New-User.png)

### Configuring the User Password

An initial password was assigned to the user during the account creation process. This password was then used to log in for the first time which then required the user to change the password to a personal one.

![Configure User Password](Screenshots/9-User-Created-Password.png)

### Verifying User Account

The user successfully logged into their account using their own credentials and custom password that they created earlier. This confirmed that the account was created correctly.

![User First Login](Screenshots/10-User-First-Login.png)

---

## Help Desk Scenarios

## Scenario 1- Resetting a User Password

### Objective

A user forgot their password and was unable to sign into their workstation. The objective was to restore access to their account by resetting the user's password by using Active Directory.

### Resolution

The user's password was reset using Active Directory Users and Computers. A temporary password was provided which allowed the user to successfully change their password.

![Reset User Password](Screenshots/27-Reset-User-Password.png)

### Verification

The user successfully signed in using the new password, confirming that the password reset was completed.

![Password Reset Successful](Screenshots/28-Password-Reset-Successful.png)


### Scenario 2- Disabling and Enabling a User Account

### Objective

A user's account needed to be temporarily disabled to prevent access to domain resources. After the issue was resolved, the user was then re-enabled and given access again. 

### Resolution

The user account was disabled using AD. While the account was disabled, the user was unable to sign into their account. 

![User Account Disabled](Screenshots/11-User-Account-Disabled.png)

The disabled account was tested by trying to log in from the windows 11 machine. 

![Disabled Account Login Attempt](Screenshots/12-Disabled-Account-Login-Attempt.png)

After verifying that the account couldn't be accessed, the account was re-enabled using AD.

![User Account Enabled](Screenshots/13-User-Account-Enabled.png)

### Verification

The user was able to log back into their account after it was re-enabled, confirming that access had been restored to the account. 

![Successful Login After Re-enable](Screenshots/14-Successful-Login-After-Enable.png)


### Scenario 3- Configuring an Account Lockout Policy

### Objective

To improve account security, an account lockout policy was created using Group Policy. This policy locks a user's account after 3 failed password attempts. This protects against unauthorized access and brute force attacks.

### Resolution

The default lockout policy was reviewed before any changes were made.

![Default Account Lockout Policy](Screenshots/15-Default-Account-Lockout-Policy.png)

The policy was configured to lock a user's account after 3 failed login attempts.

![Configured Account Lockout Policy](Screenshots/16-Configured-Account-Policy.png)

After the policy was updated, it was tested by purposefully providing the wrong password multiple times to show that it works.

![Account Lockout Message](Screenshots/17-Account-Lockout-Message.png)

Once the account was locked, the user account was unlocked using Active Directory Users and Computers.

![User Account Unlocked](Screenshots/18-User-Account-Unlocked.png)

### Verification

The user succesfully entered the account after it was unlocked, confirming that the policy as well as the account recovery process worked.

![Successful Login After Unlock](Screenshots/19-Successful-Login-After-Unlock.png)


### Scenario 4- Assigning a User to a Security Group

### Objective

A user needed additional permissions to perform department specific responsibilities. The objective was to assign a user to the needed security group so that permissions could be managed through groups rather than individual assignments.

### Resolution

The user's account was reviewed before any changes were made to ensure that they were not yet a member of that security group.

![User Before Group Assignment](Screenshots/20-User-Before-Group-Assignment.png)

The user was then added to the appropriate security group using Active Directory Users and Computers.

![Add User to Group](Screenshots/21-Add-User-To-Group.png)

The user's new group membership was verified to ensure that the account had been successfully added to the group.

![User Added to Group](Screenshots/22-User-Added-To-Group.png)

### Verification

The user was successfully added to the security group, allowing permissions to be managed for the entire group instead of assigning permissions to individual user accounts.

### Scenario 5- Configuring a Shared Folder and Mapping a Network Drive

### Objective

A shared folder was created on the Domain Controller to provide shared file access to all authorized users. The objective was to configure share and NTFS permissions, then ensure that the shared folder could be accessed from the Windows 11 virtual machine.

### Resolution

A shared folder was created on the Domain Controller to simulate a centralized resource that everyone in the group can use. 

![Create Shared Folder](Screenshots/23-Create-Shared-Folder.png)

NTFS permissions were configured to control which groups could access the shared folder.

![Configure NTFS Permissions](Screenshots/24-Configure-NTFS-Permissions.png)

The shared folder was then mapped as a network drive on the Windows 11 client on the user account, allowing users to access the shared folder and the resources in them.

![Map Network Drive](Screenshots/25-Map-Network-Drive.png)

### Verification

The mapped network drive was successfully opened from the user account, confirming that the shared folder work correctly and can be accessed by anyone in the group.

![Access Shared Network Drive](Screenshots/26-Access-Shared-Network-Drive.png)


## Skills Demonstrated

Throughout this project, I demonstrated experience with Windows Server administration and common Active Directory tasks performed by IT professionals.

### System Administration
- Installed and configured Windows Server 2025.
- Deployed Active Directory Domain Services.
- Promoted the server to a Domain Controller.
- Had a Windows 11 client join the Active Directory domain.

### Active Directory Administration
- Created and managed user accounts.
- Reset user passwords.
- Disabled and enabled accounts.
- Configured account lockout policies.
- Assigned users to security groups.

### Network Administration
- Configured shared folders.
- Managed NTFS permissions.
- Configured SMB file sharing.

### Troubleshooting
- Verified domain connectivity.
- Tested user authentication.
- Validated Group Policy changes.
- Confirmed access to shared network resources.


## Future Improvements

This project establishes a foundation in Windows Server and Active Directory. Future additions to this lab include: 
- Deploying multiple Domain Controllers for redundancy.
- Integrating Microsoft Entra ID.
- Building a hybrid Active Directory and Microsoft 365 environment.
- Automating administrative tasks using PowerShell.



