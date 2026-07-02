# My Helpdesk Home Lab Setup

## Lab Overview
- **Environment:** VirtualBox on Ubuntu (Dell OptiPlex 3050, 16GB RAM, i3-7100)
- **Domain:** lab.local
- **VMs:**
  - Windows Server 2022 (Domain Controller) - 192.168.1.1
  - Windows 11 (Workstation) - 192.168.1.2
  - Ubuntu Server (osTicket - future)

## Phase 1: Active Directory Setup

### What I Did
1. Installed Windows Server 2022 on VirtualBox
2. Installed Active Directory Domain Services (AD DS)
3. Promoted server to Domain Controller
4. Created domain: `lab.local`

### Steps (with screenshots):
- Show Server Manager with AD DS role installed
- Show the domain promotion wizard
- Show Server Manager dashboard showing `lab.local` domain

## Phase 2: User Management

### Created Users:
- John HR (jhr) - HR Department
- Jane Finance (jfinance) - Finance Department  
- Bob IT (bit) - IT Department

### Created Organizational Units:
- HR
- Finance
- IT

### How to do it (with screenshots):
- Open Active Directory Users and Computers
- Right-click Users → New → User
- Fill in: First name, Last name, User logon name
- Set password
- Finish

[Add screenshots here]

## Phase 3: Group Policy Configuration

### Password Policy Set:
- Minimum password length: 8 characters
- Password must meet complexity requirements: Enabled
- Maximum password age: 90 days

### How to do it (with screenshots):
- Server Manager → Tools → Group Policy Management
- Edit Default Domain Policy
- Navigate to: Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy

[Add screenshots here]

## Phase 4: Domain Join

### Joined Windows 11 to lab.local domain

### Steps (with screenshots):
- Right-click Start → System
- Click "Advanced system settings"
- Click "Change" next to Computer name
- Select "Domain"
- Type: lab.local
- Enter Administrator credentials
- Restart and login as domain user (LAB\jhr)

[Add screenshots here]
