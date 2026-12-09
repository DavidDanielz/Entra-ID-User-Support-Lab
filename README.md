<p align="center">
  <img src="https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=for-the-badge" width="500" alt="Microsoft Entra ID"/>
</p>

<h1 align="center">Microsoft Entra ID User Support Lab</h1>
<h3 align="center">User Management, Multifactor Authentication, and Identity Support</h3>


<p align="center">
  <img src="https://img.shields.io/badge/IT_Support-Help_Desk-0078D4?style=flat-square&labelColor=003366" height="25"/>
  <img src="https://img.shields.io/badge/Identity_and_Access_Management-IAM-0078D4?style=flat-square&labelColor=003366" height="25"/>
  <img src="https://img.shields.io/badge/Environment-Cloud-0078D4?style=flat-square&labelColor=003366" height="25"/>
</p>

---

## 📋 Project Overview

I built this hands-on lab to practice common IT Help Desk and Identity and Access Management (IAM) responsibilities using Microsoft Entra ID.

The project takes place within **Westeros Enterprises**, a fictional organization inspired by Game of Thrones. The environment simulates employee onboarding, security group management, multifactor authentication (MFA), account recovery, and identity troubleshooting.

The primary support scenario involves an employee who replaced his mobile device and needs assistance restoring access to Microsoft Authenticator.

Throughout this project, I worked from both the administrator's and the end user's perspective to better understand the complete identity support process.

---

## 🏰 Organizational Environment

| Attribute | Details |
| :--- | :--- |
| Organization | Westeros Enterprises |
| Employee | Jon Snow |
| Department | Night's Watch |
| Security Group | Nights-Watch-Security |
| Account Type | Cloud-based member |
| Authentication Method | Microsoft Authenticator |
| Identity Platform | Microsoft Entra ID |

---

## ⏱️ At a Glance

| What This Project Demonstrates | Where to Look |
| :--- | :--- |
| Cloud user account creation | Step 1 |
| Security group management | Step 2 |
| Tenant security configuration | Step 3 |
| End-user MFA registration | Step 4 |
| Administrative MFA reset, session revocation and audit logs | Step 5 |
| MFA recovery | Step 6 |
| Successful account sign-in | Step 7 |
| Sign-in log investigation | Step 8 |
| Authentication failure analysis | Step 9 |
| Successful MFA log analysis | Step 10 |
| Administrator-side recovery verification | Step 11 |
| Help Desk incident documentation | Step 12 |

---

## 🖥️ Technologies and Environment

- Microsoft Entra ID
- Microsoft Entra admin center
- Microsoft Authenticator
- Microsoft My Account portal
- Microsoft My Apps portal
- Entra ID audit logs
- Entra ID sign-in logs
- Windows desktop environment
- iOS mobile device

---

## ⚙️ Lab Implementation

<h3>
  <img src="https://img.shields.io/badge/STEP_1-CREATE_A_CLOUD_USER_ACCOUNT-0078D4?style=for-the-badge&labelColor=003366" alt="Step 1: Create a Cloud User Account"/>
</h3>

**Goal:** Provision a new employee account within Westeros Enterprises.

**Procedure:**

1. Signed in to the [Microsoft Entra admin center](https://entra.microsoft.com) as an administrator.
2. Navigated to **Entra ID → Users → New user → Create new user**.
3. Created a cloud-based user account for Jon Snow.
4. Configured the user's sign-in credentials.
5. Securely retained the temporary password.
6. Reviewed the account configuration and created the user.

**Account configuration:**

![New user setup](01-new-user-setup.png)

**Result:** Jon Snow was successfully provisioned as a member of the Microsoft Entra ID tenant.

![Jon Snow user account](01-new-user.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_2-CREATE_AND_ASSIGN_A_SECURITY_GROUP-0078D4?style=for-the-badge&labelColor=003366" alt="Step 2: Create and Assign a Security Group"/>
</h3>

**Goal:** Organize employee access through security group membership.

**Procedure:**

1. Navigated to **Entra ID → Groups → New group**.
2. Configured the following group settings:

| Setting | Configuration |
| :--- | :--- |
| Group type | Security |
| Group name | Nights-Watch-Security |
| Membership type | Assigned |
| Member | Jon Snow |

3. Created the security group.
4. Opened the group's **Members** section.
5. Verified that Jon Snow was listed as a direct member.

**Group configuration:**

![Security group setup](02-group-setup.png)

**Result:** Jon Snow was successfully assigned to the Nights-Watch-Security group.

This demonstrates how organizations can organize identities by department and establish a foundation for group-based access management.

![Night's Watch security group membership](02-group-member.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_3-VERIFY_SECURITY_DEFAULTS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 3: Verify Security Defaults"/>
</h3>

**Goal:** Confirm that baseline identity security protections are enabled.

**Procedure:**

1. Navigated to **Entra ID → Overview → Properties**.
2. Selected **Manage security defaults**.
3. Reviewed the current tenant security configuration.
4. Confirmed that security defaults were enabled.

**Result:** Microsoft Entra security defaults were already enabled. No configuration changes were necessary.

Security defaults provide baseline identity protections, including MFA registration and additional authentication when required.

![Microsoft Entra security defaults enabled](03-security-defaults.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_4-REGISTER_MULTIFACTOR_AUTHENTICATION-0078D4?style=for-the-badge&labelColor=003366" alt="Step 4: Register Multifactor Authentication"/>
</h3>

**Goal:** Experience MFA registration from the end user's perspective.

**Procedure:**

1. Opened a private browser window to separate the employee session from the administrator session.
2. Signed in to [Microsoft My Account](https://myaccount.microsoft.com) as Jon Snow.
3. Completed the initial account sign-in process.
4. Navigated to **Security info → Add sign-in method**.
5. Selected Microsoft Authenticator.
6. Connected the account to the Microsoft Authenticator mobile application.
7. Completed the registration process.

**Before MFA registration:**

![Security information before MFA](04-before-mfa.png)

**Result:** Microsoft Authenticator was successfully registered as an authentication method for Jon Snow.

![Microsoft Authenticator successfully registered](04-mfa-registered.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_5-RESET_MFA_AND_REVOKE_SESSIONS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 5: Reset MFA and Revoke Sessions"/>
</h3>

**Goal:** Simulate a Help Desk incident involving an employee who replaced their mobile device.

**Simulated User Request:**

> Hi, I recently replaced my phone and can no longer approve my Microsoft Authenticator sign-in requests. Can someone help me restore access?
>
> — Jon Snow, Night's Watch

**Procedure:**

1. Identified the affected test account.
2. Returned to the Microsoft Entra administrator session.
3. Navigated to **Entra ID → Users → Jon Snow → Authentication methods**.
4. Reviewed the existing authentication methods.
5. Selected **Require re-register multifactor authentication**.
6. Confirmed the administrative action.
7. Verified that the previously registered Microsoft Authenticator method was removed.

**Result:** Jon Snow's existing Microsoft Authenticator registration was removed, allowing the authentication method to be registered again.

![Require MFA re-registration](05-reregister-mfa.png)

![MFA reset confirmed](05-mfa-reset-confirmed.png)

**Security consideration:** In a production environment, the technician must verify the employee's identity and follow organizational security procedures before resetting authentication methods. This project used a controlled test account.

#### Session Revocation and Audit Log Review

**Goal:** Invalidate existing sessions and verify administrative activity through audit logs.

**Procedure:**

1. Opened Jon Snow's **Authentication methods** page.
2. Selected **Revoke sessions**.
3. Confirmed the action.
4. Navigated to the user's **Audit logs**.
5. Reviewed the recorded administrative events.
6. Examined the activity, status, target account, and available status details.

**Observed Audit Events:**

| Activity | Status |
| :--- | :--- |
| Admin deleted security info | Success |
| Update StsRefreshTokenValidFrom Timestamp | Success |

**Result:** The audit logs recorded successful administrative changes, including removal of security information and updates associated with session revocation.

Session revocation invalidates refresh tokens and requires reauthentication as affected sessions expire or are reevaluated.

![Session revocation](05-revoke-sessions.png)

*Audit log findings are documented above; no separate audit log screenshot is included.*

---

<h3>
  <img src="https://img.shields.io/badge/STEP_6-RESTORE_MULTIFACTOR_AUTHENTICATION-0078D4?style=for-the-badge&labelColor=003366" alt="Step 6: Restore Multifactor Authentication"/>
</h3>

**Goal:** Restore the employee's authentication method and confirm account access.

**Procedure:**

1. Removed the old Jon Snow account registration from the Microsoft Authenticator mobile application.
2. Opened a new private browser session.
3. Signed in as Jon Snow.
4. Navigated to **Security info**.
5. Selected **Add sign-in method**.
6. Registered Microsoft Authenticator again.
7. Verified that Microsoft Authenticator appeared in the user's security information.

**Result:** Jon Snow successfully re-registered Microsoft Authenticator and regained access to the account.

![Microsoft Authenticator restored](06-mfa-restored.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_7-VERIFY_SUCCESSFUL_SIGN--IN-0078D4?style=for-the-badge&labelColor=003366" alt="Step 7: Verify Successful Sign-in"/>
</h3>

**Goal:** Confirm that the employee can access the account after recovery.

**Procedure:**

1. Signed in as Jon Snow using valid credentials.
2. Confirmed that the Microsoft account page loaded successfully.
3. Verified that account access was restored.

**Result:** Jon Snow successfully accessed the account. This confirms account access, not a fresh MFA challenge.

![Successful employee sign-in](07-successful-sign-in.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_8-INVESTIGATE_SIGN--IN_LOGS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 8: Investigate Sign-in Logs"/>
</h3>

**Goal:** Review authentication activity and identify successful, failed, and interrupted sign-in attempts.

**Procedure:**

1. Returned to the Microsoft Entra administrator session.
2. Navigated to **Entra ID → Users → Jon Snow → Sign-in logs**.
3. Reviewed interactive user sign-in activity.
4. Examined the application, authentication requirement, status, and sign-in error codes.
5. Compared successful and unsuccessful authentication events.

**Observed Sign-in Statuses:**

| Status | Meaning |
| :--- | :--- |
| Success | The sign-in completed successfully. |
| Failure | The sign-in attempt was unsuccessful. |
| Interrupted | The authentication flow required additional action or was interrupted. |

**Result:** Successfully located and reviewed authentication events associated with Jon Snow's account.

![Microsoft Entra sign-in logs](08-sign-in-logs.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_9-INVESTIGATE_A_FAILED_SIGN--IN-0078D4?style=for-the-badge&labelColor=003366" alt="Step 9: Investigate a Failed Sign-in"/>
</h3>

**Goal:** Identify the cause of an authentication failure using Microsoft Entra sign-in logs.

During the lab, I encountered an actual sign-in problem while attempting to access Jon Snow's account.

Microsoft displayed an error indicating that the account or password was incorrect.

**Procedure:**

1. Opened Jon Snow's **Sign-in logs**.
2. Located an unsuccessful authentication attempt.
3. Opened the corresponding activity details.
4. Reviewed the sign-in error code and failure reason.
5. Compared the failed attempt with subsequent successful sign-ins.

**Investigation Findings:**

| Field | Result |
| :--- | :--- |
| User | Jon Snow |
| Application | My Profile |
| Status | Failure |
| Error code | 50126 |
| Authentication requirement | Single-factor authentication |
| Failure reason | Invalid username or password |

**Resolution:** Successfully signed in using valid credentials and continued the MFA recovery process.

**Result:** Identified an invalid credentials error through sign-in log analysis and confirmed subsequent successful account access.

![Failed sign-in error investigation](09-failed-sign-in-details.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_10-ANALYZE_SUCCESSFUL_MFA_AUTHENTICATION-0078D4?style=for-the-badge&labelColor=003366" alt="Step 10: Analyze Successful MFA Authentication"/>
</h3>

**Goal:** Examine a successful multifactor authentication event.

**Procedure:**

1. Navigated to Jon Snow's **Sign-in logs**.
2. Located a successful sign-in requiring multifactor authentication.
3. Opened the activity details.
4. Selected the **Authentication Details** tab.
5. Reviewed the authentication policy, success indicators, and result details.

**Authentication Findings:**

| Field | Result |
| :--- | :--- |
| Authentication policy | App requires multifactor authentication |
| First factor | Previously satisfied |
| Authentication succeeded | True |
| MFA succeeded | True |
| Result detail | MFA completed in Azure AD |

**Result:** Verified that multifactor authentication had successfully completed before the administrative MFA reset.

This demonstrated how administrators can inspect authentication details rather than relying only on the overall sign-in status.

![Successful MFA authentication details](10-mfa-authentication-details.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_11-VERIFY_MFA_RECOVERY_AS_ADMINISTRATOR-0078D4?style=for-the-badge&labelColor=003366" alt="Step 11: Verify MFA Recovery as Administrator"/>
</h3>

**Goal:** Confirm that the employee's authentication method was successfully restored.

**Procedure:**

1. Tested account access through the Microsoft My Apps portal.
2. Confirmed that Jon Snow could successfully access the account.
3. Returned to the Microsoft Entra administrator session.
4. Navigated to **Users → Jon Snow → Authentication methods**.
5. Refreshed the authentication methods page.
6. Verified the restored Microsoft Authenticator registration.

**Verification Findings:**

| Setting | Result |
| :--- | :--- |
| User | Jon Snow |
| Default sign-in method | Microsoft Authenticator notification |
| Registered device | iPhone 11 Pro Max |
| Authentication method | Usable |
| System-preferred MFA | Enabled |
| Account access | Successful |

**Result:** Confirmed that Microsoft Authenticator was restored and listed as a usable authentication method.

![Administrator-side MFA recovery verification](11-mfa-recovery-verified.png)

**Testing limitation:** The subsequent sign-in did not trigger a new MFA challenge. Security defaults do not necessarily require MFA during every standard user sign-in. Successful account access and restored MFA registration were verified, but a fresh post-recovery MFA challenge was not observed.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_12-HELP_DESK_INCIDENT_DOCUMENTATION-0078D4?style=for-the-badge&labelColor=003366" alt="Step 12: Help Desk Incident Documentation"/>
</h3>

The following written, simulated support ticket (not an exported ticket from a ticketing system) documents the incident, investigation, corrective actions, and resolution.

### Incident Summary

| Ticket Information | Details |
| :--- | :--- |
| Ticket ID | WE-IAM-001 |
| Organization | Westeros Enterprises |
| Requested by | Jon Snow |
| Department | Night's Watch |
| Category | Identity and Access Management |
| Subcategory | MFA Recovery |
| Priority | Medium |
| Assigned to | IT Help Desk |
| Status | Resolved in lab — registration and access restored |

### Issue Description

The employee reported that he had replaced his mobile device and could no longer use his existing Microsoft Authenticator registration.

The employee required assistance restoring his authentication method and confirming access to his account.

### Identity Verification

This incident was performed using a controlled lab account.

In a production environment, identity verification would be completed according to the organization's approved procedures before any authentication methods were modified.

### Investigation

- Reviewed the employee's Microsoft Entra ID account.
- Examined existing authentication methods.
- Confirmed that Microsoft Authenticator was registered.
- Reviewed authentication failures and successful sign-in activity.
- Identified sign-in error code 50126, indicating invalid credentials.

### Corrective Actions

- Required MFA re-registration.
- Removed the previous Microsoft Authenticator registration.
- Revoked existing user sessions.
- Reviewed administrative audit logs.
- Assisted with Microsoft Authenticator re-registration.
- Confirmed successful account access.
- Verified the restored authentication method through the administrator portal.

### Resolution

The employee successfully regained account access and restored Microsoft Authenticator registration.

The administrator confirmed that Microsoft Authenticator was listed as a usable authentication method.

A fresh MFA challenge was not observed during the final sign-in test.

### End-User Communication

> Hi Jon,
>
> I've reset your previous Microsoft Authenticator registration and helped restore your account access.
>
> Your Microsoft Authenticator registration is now visible and usable in our system, and we've confirmed that you can successfully sign in.
>
> If you're prompted to verify your identity during a future sign-in, use Microsoft Authenticator on your phone.
>
> Please contact the IT Help Desk if you experience any additional issues.
>
> Thank you,
>
> IT Help Desk  
> Westeros Enterprises

---

## 🔄 Identity Support Workflow

```mermaid
flowchart TD
    A[Employee Reports MFA Issue] --> B[Verify Employee Identity]
    B --> C[Review Authentication Methods]
    C --> D[Require MFA Re-registration]
    D --> E[Revoke Existing Sessions]
    E --> F[Review Audit Logs]
    F --> G[Employee Registers Authenticator]
    G --> L[Confirm Account Access]
    L --> H[Review Sign-in Logs]
    H --> I[Verify Restored Authentication Method]
    I --> K[Document and Resolve Ticket]
```

---

## 🧠 Skills Demonstrated

### Identity and Access Management

- Cloud identity provisioning
- Microsoft Entra ID administration
- Security group creation and membership management
- Authentication method management
- Identity security configuration
- Group-based access management fundamentals

### Authentication and Security

- Multifactor authentication registration
- Administrative MFA reset
- Microsoft Authenticator recovery
- Session revocation
- Security defaults verification
- Identity verification requirements (simulated scenario)

### Troubleshooting and Investigation

- Microsoft Entra audit log analysis
- Interactive sign-in log analysis
- Authentication error code investigation
- Invalid credentials troubleshooting
- Authentication policy review
- Administrative change verification

### IT Help Desk Support

- Incident investigation
- Account access troubleshooting
- End-user support
- Technical documentation
- Support ticket documentation
- Plain-language communication
- Resolution verification

---

## 💡 What I Learned

This project helped me understand how identity management and authentication support work within a cloud-based environment.

One of the most valuable lessons was learning the difference between a password-related sign-in failure and an MFA-related issue. By reviewing the sign-in logs, I was able to identify error code 50126 and determine that the failed authentication attempt involved invalid credentials rather than a confirmed MFA failure.

I also learned that registering an authentication method does not necessarily mean MFA will be required during every sign-in. Administrators must review authentication details and security policies to understand how a particular sign-in was processed.

Working from both the administrator's and the employee's perspective gave me a better understanding of how authentication issues affect users and how IT support teams can investigate and resolve them.

Finally, this project reinforced the importance of verifying administrative changes, documenting troubleshooting steps, and confirming that account access has been restored before resolving a support incident.

---

## 🔐 Security and Best Practices

- Verify user identity before resetting authentication methods.
- Never include passwords or authentication QR codes in documentation.
- Review screenshots for personal information, IP addresses, and tenant identifiers before publishing.
- Apply the principle of least privilege.
- Review audit logs after administrative changes.
- Revoke sessions when appropriate during account recovery.
- Verify restored authentication methods and account access.
- Document observed results and testing limitations accurately.
- Communicate technical resolutions in language users can understand.

---

## 📚 References

- [Microsoft Entra ID Documentation](https://learn.microsoft.com/en-us/entra/identity/)
- [Microsoft Entra Security Defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- [Microsoft Entra Authentication Methods](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods)
- [Microsoft Entra Sign-in Logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)
- [Microsoft Entra Audit Logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs)
- [Microsoft Entra Authentication Error Codes](https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes)

---

## 👨‍💻 Author

**David Peralta**

Hands-on IT Support and Identity and Access Management portfolio project.

- [LinkedIn](https://www.linkedin.com/in/daviddperalta/)


---

<p align="center">
  <strong>Westeros Enterprises | Identity and Access Management Lab</strong>
</p>

<p align="center">
  <em>Protecting identities, one account at a time.</em>
</p>


