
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

I decided to take a slightly different approach to this project and have a little fun with it. As a fan of Game of Thrones, I created **Westeros Enterprises**, a fictional organization inspired by the series. The environment simulates employee onboarding, security group management, multifactor authentication (MFA), account recovery, and identity troubleshooting.

The primary support scenario involves an employee who recently replaced his mobile device and needs assistance restoring access to Microsoft Authenticator.

Throughout this project, I worked from both the administrator's and the end user's perspective, from initial account provisioning to troubleshooting and incident resolution.

Now, let's get started before the White Walkers arrive.

---

## 🧠 Skills Demonstrated

- Cloud user account provisioning and management
- Security group creation and membership management
- Multifactor authentication registration, reset, and recovery
- Account access troubleshooting
- Session revocation and security configuration review
- Audit and sign-in log analysis
- Authentication error investigation
- Help Desk incident documentation and end-user communication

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

- Microsoft Entra ID (formerly Azure Active Directory)
- Microsoft Entra admin center
- Microsoft Authenticator
- Microsoft My Account and My Apps portals
- Entra ID audit and sign-in logs
- Windows and iOS

---

## ⚙️ Lab Implementation

<h3>
  <img src="https://img.shields.io/badge/STEP_1-CREATE_A_CLOUD_USER_ACCOUNT-0078D4?style=for-the-badge&labelColor=003366" alt="Step 1: Create a Cloud User Account"/>
</h3>

**Goal:** Provision a new employee account within Westeros Enterprises.

**Procedure:**

1. Signed in to the [Microsoft Entra admin center](https://entra.microsoft.com) as an administrator and navigated to **Entra ID → Users → New user → Create new user**.
2. Configured Jon Snow's cloud-based user account and sign-in credentials.
3. Securely retained the temporary password and created the account.

**Account configuration:**

![New user setup](01-new-user-setup.png)

**Result:** Verified that Jon Snow was successfully provisioned as a member of the Microsoft Entra ID tenant.

![Jon Snow user account](01-new-user.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_2-CREATE_AND_ASSIGN_A_SECURITY_GROUP-0078D4?style=for-the-badge&labelColor=003366" alt="Step 2: Create and Assign a Security Group"/>
</h3>

**Goal:** Organize employee identities through security group membership.

**Procedure:**

1. Navigated to **Entra ID → Groups → New group**.
2. Configured the security group using the following settings:

| Setting | Configuration |
| :--- | :--- |
| Group type | Security |
| Group name | Nights-Watch-Security |
| Membership type | Assigned |
| Member | Jon Snow |

3. Created the group and verified Jon Snow's membership.

**Group configuration:**

![Security group setup](02-group-setup.png)

**Result:** Jon Snow was successfully added as a direct member of the Nights-Watch-Security group, establishing a foundation for group-based access management.

![Night's Watch security group membership](02-group-member.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_3-VERIFY_SECURITY_DEFAULTS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 3: Verify Security Defaults"/>
</h3>

**Goal:** Confirm that baseline identity security protections are enabled.

**Procedure:**

1. Navigated to **Entra ID → Overview → Properties**.
2. Selected **Manage security defaults** and reviewed the tenant configuration.

**Result:** Security defaults were already enabled, providing baseline identity protections. No configuration changes were necessary.

![Microsoft Entra security defaults enabled](03-security-defaults.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_4-REGISTER_MULTIFACTOR_AUTHENTICATION-0078D4?style=for-the-badge&labelColor=003366" alt="Step 4: Register Multifactor Authentication"/>
</h3>

**Goal:** Experience MFA registration from the end user's perspective.

**Procedure:**

1. Opened a private browser window and signed in to [Microsoft My Account](https://myaccount.microsoft.com) as Jon Snow.
2. Navigated to **Security info → Add sign-in method**.
3. Selected Microsoft Authenticator and completed the mobile application registration.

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

1. Identified the affected test account and returned to the administrator session.
2. Navigated to **Entra ID → Users → Jon Snow → Authentication methods**.
3. Reviewed the existing authentication methods.
4. Selected **Require re-register multifactor authentication** and confirmed the action.
5. Verified that the previous Microsoft Authenticator registration was removed.

**Result:** The existing Microsoft Authenticator registration was removed, allowing the employee to register the authentication method again.

![Require MFA re-registration](05-reregister-mfa.png)

![MFA reset confirmed](05-mfa-reset-confirmed.png)

**Security consideration:** In a production environment, the technician must verify the employee's identity and follow organizational security procedures before resetting authentication methods. This project used a controlled test account.

#### Session Revocation and Audit Log Review

To invalidate existing refresh tokens and verify the administrative changes, I performed the following actions:

1. Opened Jon Snow's **Authentication methods** page.
2. Selected **Revoke sessions** and confirmed the action.
3. Navigated to the user's **Audit logs**.
4. Reviewed the activity, status, and target account associated with the administrative changes.

**Observed Audit Events:**

| Activity | Status |
| :--- | :--- |
| Admin deleted security info | Success |
| Update StsRefreshTokenValidFrom Timestamp | Success |

**Result:** The audit logs recorded successful administrative changes associated with the MFA reset and session revocation.

Session revocation invalidates refresh tokens but does not necessarily terminate every active session immediately.

![Session revocation](05-revoke-sessions.png)

*Audit log findings are documented above; no separate audit log screenshot is included.*

---

<h3>
  <img src="https://img.shields.io/badge/STEP_6-RESTORE_MULTIFACTOR_AUTHENTICATION-0078D4?style=for-the-badge&labelColor=003366" alt="Step 6: Restore Multifactor Authentication"/>
</h3>

**Goal:** Restore the employee's Microsoft Authenticator registration.

**Procedure:**

1. Removed the old Jon Snow account registration from the Microsoft Authenticator mobile application.
2. Opened a new private browser session and signed in as Jon Snow.
3. Navigated to **Security info → Add sign-in method**.
4. Registered Microsoft Authenticator again and verified that it appeared in the user's security information.

**Result:** Microsoft Authenticator was successfully re-registered.

![Microsoft Authenticator restored](06-mfa-restored.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_7-VERIFY_SUCCESSFUL_SIGN--IN-0078D4?style=for-the-badge&labelColor=003366" alt="Step 7: Verify Successful Sign-in"/>
</h3>

**Goal:** Confirm that the employee can access the account after recovery.

**Procedure:**

1. Signed in as Jon Snow using valid credentials.
2. Confirmed that the Microsoft account page loaded successfully.

**Result:** Account access was verified. This confirms successful sign-in, not a fresh MFA challenge.

![Successful employee sign-in](07-successful-sign-in.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_8-INVESTIGATE_SIGN--IN_LOGS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 8: Investigate Sign-in Logs"/>
</h3>

**Goal:** Review authentication activity and identify unsuccessful sign-in attempts.

**Procedure:**

1. Returned to the administrator session and navigated to **Entra ID → Users → Jon Snow → Sign-in logs**.
2. Reviewed successful, failed, and interrupted interactive sign-ins.
3. Compared the application, authentication requirement, status, and available error codes.

**Result:** Located and reviewed authentication events associated with Jon Snow's account.

![Microsoft Entra sign-in logs](08-sign-in-logs.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_9-INVESTIGATE_A_FAILED_SIGN--IN-0078D4?style=for-the-badge&labelColor=003366" alt="Step 9: Investigate a Failed Sign-in"/>
</h3>

**Goal:** Identify the cause of an authentication failure using Microsoft Entra sign-in logs.

While working through the lab, I encountered an actual sign-in problem. Microsoft displayed an error indicating that the account or password was incorrect.

Rather than assuming MFA was the issue, I investigated the failed authentication attempt.

**Procedure:**

1. Opened Jon Snow's **Sign-in logs**.
2. Located the failed authentication event and opened its activity details.
3. Reviewed the error code, authentication requirement, and failure reason.
4. Compared the failed attempt with subsequent successful sign-ins.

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

The investigation confirmed that the failed sign-in involved invalid credentials rather than an MFA failure.

![Failed sign-in error investigation](09-failed-sign-in-details.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_10-ANALYZE_SUCCESSFUL_MFA_AUTHENTICATION-0078D4?style=for-the-badge&labelColor=003366" alt="Step 10: Analyze Successful MFA Authentication"/>
</h3>

**Goal:** Examine a successful multifactor authentication event.

**Procedure:**

1. Located an earlier successful MFA sign-in within Jon Snow's **Sign-in logs**.
2. Opened the activity details and selected **Authentication Details**.
3. Reviewed the authentication policy, success indicators, and result details.

**Authentication Findings:**

| Field | Result |
| :--- | :--- |
| Authentication policy | App requires multifactor authentication |
| First factor | Previously satisfied |
| Authentication succeeded | True |
| MFA succeeded | True |
| Result detail | MFA completed in Azure AD |

**Result:** Verified that multifactor authentication had successfully completed before the administrative MFA reset.

This demonstrated the importance of reviewing authentication details rather than relying solely on the overall sign-in status.

![Successful MFA authentication details](10-mfa-authentication-details.png)

---

<h3>
  <img src="https://img.shields.io/badge/STEP_11-VERIFY_MFA_RECOVERY_AS_ADMINISTRATOR-0078D4?style=for-the-badge&labelColor=003366" alt="Step 11: Verify MFA Recovery as Administrator"/>
</h3>

**Goal:** Confirm that the employee's authentication method was successfully restored.

**Procedure:**

1. Tested account access through the [Microsoft My Apps portal](https://myapps.microsoft.com).
2. Returned to the administrator session and navigated to **Entra ID → Users → Jon Snow → Authentication methods**.
3. Refreshed the page and verified the restored Microsoft Authenticator registration.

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

**Testing limitation:** The subsequent sign-in did not trigger a new MFA challenge. Security defaults do not necessarily require MFA during every standard user sign-in. Account access and restored MFA registration were verified, but a fresh post-recovery MFA challenge was not observed.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_12-HELP_DESK_INCIDENT_DOCUMENTATION-0078D4?style=for-the-badge&labelColor=003366" alt="Step 12: Help Desk Incident Documentation"/>
</h3>

The following simulated support ticket demonstrates how I would document this incident in a Help Desk environment. It is a written example, not an exported ticket from a ticketing system.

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

The employee replaced his mobile device and required assistance restoring Microsoft Authenticator registration and confirming account access.

### Identity Verification

This incident used a controlled lab account. In a production environment, employee identity must be verified according to organizational procedures before resetting authentication methods.

### Investigation

- Reviewed the employee's account and existing authentication methods.
- Examined successful and unsuccessful sign-in activity.
- Identified error code 50126, indicating invalid credentials.

### Corrective Actions

- Required MFA re-registration and revoked existing sessions.
- Reviewed administrative audit logs to verify the changes.
- Assisted with Microsoft Authenticator re-registration.
- Confirmed successful account access and verified the restored authentication method.

### Resolution

Account access and Microsoft Authenticator registration were successfully restored. The authentication method was listed as usable in the administrator portal.

A fresh MFA challenge was not observed during the final sign-in test.

### End-User Communication

> Hi Jon,
>
> I've reset your previous Microsoft Authenticator registration and helped restore your account access.
>
> Your new registration is visible in our system, and we've confirmed that you can successfully sign in.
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

The following diagram illustrates the support workflow practiced in this lab, including the identity verification step required in a production environment.

```mermaid
flowchart TD
    A[Employee Reports MFA Issue] --> B[Verify Employee Identity]
    B --> C[Review Authentication Methods]
    C --> D[Require MFA Re-registration]
    D --> E[Revoke Existing Sessions]
    E --> F[Review Audit Logs]
    F --> G[Employee Registers Authenticator]
    G --> H[Confirm Account Access]
    H --> I[Review Sign-in Logs]
    I --> J[Verify Restored Authentication Method]
    J --> K[Document and Resolve Ticket]
```

---

## 💡 What I Learned

One of the most valuable lessons from this project was learning the difference between a password-related sign-in failure and an MFA-related issue. By reviewing the sign-in logs, I identified error code 50126 and determined that the issue involved invalid credentials rather than an MFA failure.

I also learned that registering an authentication method doesn't necessarily mean MFA will be required during every sign-in. Working from both the administrator's and the employee's perspective helped me understand the importance of investigating issues, verifying changes, and documenting resolutions.

### Personal Reflection

I have to say, I picked up the basics of Microsoft Entra ID a lot quicker than I expected. I found it pretty straightforward to navigate, although I can see how things could get complicated in a larger organization.

What I really enjoyed was learning as I went. The further I got into the project, the more excited I became. Even when I ran into a sign-in issue, I enjoyed digging through the logs and figuring out what went wrong.

I've always enjoyed figuring out how things work and fixing problems, and I could genuinely see myself doing this every day. I know there's still plenty to learn, and I'm looking forward to continuing to grow in IT and identity management.

If you've made it this far, thank you for taking the time to review my project. I'm happy to answer any questions and always welcome feedback.

---

## 📚 Microsoft Resources

- [Microsoft Entra ID Documentation](https://learn.microsoft.com/en-us/entra/identity/)
- [Authentication Methods](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods)
- [Sign-in Logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)
- [Authentication Error Codes](https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes)

---

## 👨‍💻 Author

**David Peralta**

Interested in IT Support, troubleshooting, and Identity and Access Management.

[LinkedIn](https://www.linkedin.com/in/daviddperalta/) | [GitHub](https://github.com/DavidDanielz)
