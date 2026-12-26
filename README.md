# Active Directory Lab

A Windows Server 2003 Active Directory environment built in Oracle VirtualBox for a Computer Maintenance course.

## Lab setup
| Machines | Role | OS |
|---|---|---|
| 1 server | Domain controller, DNS, file server | Windows Server 2003 |
| 2 clients | Workstations | Windows XP |
| 2 clients | Workstations | Alpine Linux |

The server and clients use an isolated internal network.

## What I configured
- **Organizational units** for Lecturers, Registrars and Students
- **13 user accounts**, organised into one security group per department
- **A disabled account template** for creating new student accounts
- **Password policy:** 12-character minimum, complexity enabled, last 5 passwords remembered,- **Password expiry:** 1 day, as required by the project (too short for real-world use)
- **Account lockout:** 15 minutes after 3 failed logon attempts

## Screenshots
### Server roles
![Server roles](06-server-roles.png)

### Organizational units and users
![Student OU](02-domain.png)
![Lecturer OU](03-ou-lecturer.png)
![Registrar OU](04-ou-registrar.png)
### Group membership
![StudentGroup members](05-studentgroup-members.png)

### Password policy
![Password policy](07-password-policy.png)

### Account lockout
![Account lockout](08-account-lockout.png)
