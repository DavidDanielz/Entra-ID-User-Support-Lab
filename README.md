<p align="center">
  <img src="https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=for-the-badge" width="500" alt="Microsoft Entra ID"/>
</p>

<h1 align="center">Microsoft Entra ID User Support Lab</h1>
<h3 align="center">User Accounts, Multifactor Authentication, and Help Desk Support</h3>

---

## 📋 Project Overview

I built this lab to practice a common help desk request: a user gets a new phone and can no longer approve their sign-in. The lab covers creating a user and group in Microsoft Entra ID, setting up multifactor authentication (MFA), resetting it, and explaining the fix in plain language.

---

## ⏱️ At a Glance

| What this project shows | Where to look |
| :--- | :--- |
| Creating a cloud user and security group | Steps 1 and 2 |
| Requiring MFA with security defaults | Step 3 |
| Registering MFA as an end user | Step 4 |
| Resetting MFA for a user with a new phone | Step 5 |
| Writing a clear ticket note and user reply | Step 6 |

---

## 🖥️ Environment

- Microsoft Entra ID (Free)
- Microsoft Entra admin center
- Microsoft Authenticator app

---

## ⚙️ Lab Steps

### Step 1: Create a Test User

**Goal:** Create an account for a new employee.

**Procedure:**

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as an administrator.
2. Go to **Entra ID** → **Users** → **New user** → **Create new user**.
3. Enter a made-up username and display name.
4. Save the temporary password somewhere safe. Do not put it in a screenshot.
5. Click **Review + create** → **Create**.

**Result:** [Write what you saw]

<!-- ![New test user](images/01-new-user.png) -->

---

### Step 2: Create a Security Group

**Goal:** Organize users by team.

**Procedure:**

1. Go to **Entra ID** → **Groups** → **New group**.
2. Set **Group type** to **Security** and name it `Help-Desk-Test-Users`.
3. Add the test user as a member.
4. Click **Create**.

**Result:** [Write what you saw]

<!-- ![Group with test user](images/02-group-member.png) -->

---

### Step 3: Confirm MFA Is Required

**Goal:** Make sure users must set up a second sign-in step.

**Procedure:**

1. Go to **Entra ID** → **Overview** → **Properties**.
2. Select **Manage security defaults**.
3. Confirm **Security defaults** is **Enabled**. If it is not, enable it and save.

**Result:** [Write what you saw]

<!-- ![Security defaults enabled](images/03-security-defaults.png) -->

---

### Step 4: Register MFA as the User

**Goal:** See the setup process from the user's side.

**Procedure:**

1. Open a private browser window.
2. Sign in at `https://myaccount.microsoft.com` as the test user.
3. Change the temporary password when asked.
4. Follow the prompts to add the account to **Microsoft Authenticator**.
5. Approve the test sign-in.

**Result:** [Write what you saw]

<!-- ![MFA setup complete](images/04-mfa-registered.png) -->

---

### Step 5: Reset MFA for a New Phone

**Goal:** Help a user who replaced their phone.

**The request (simulated):** "I got a new phone and I can't approve my sign-in."

**Procedure:**

1. Confirm the user's identity. In this lab the user is a test account; at work, follow the company's verification rules.
2. Go to **Entra ID** → **Users** → select the user → **Authentication methods**.
3. Select **Require re-register multifactor authentication** and confirm.
4. Select **Revoke sessions** to sign the user out everywhere.
5. Remove the test account from Authenticator on your phone.
6. Sign in again as the test user and register MFA.

**Result:** [Write what you saw]

<!-- ![Require re-register MFA](images/05-reregister-mfa.png) -->
<!-- ![User registered again](images/06-mfa-restored.png) -->

---

### Step 6: Document the Ticket and Reply to the User

**Internal note:**

> **Issue:** User replaced their phone and could not approve sign-in.
> **Identity check:** [How you verified the user]
> **Fix:** Required MFA re-registration and revoked sessions.
> **Verification:** [What proved it worked]

**Reply to the user:**

> Hi [name], I reset the sign-in verification on your account. The next time you sign in, follow the prompts to add your new phone to Microsoft Authenticator. Please reply if you get stuck, and I'll walk through it with you.

---

## 🧠 Skills Demonstrated

- Microsoft Entra ID user and group management
- Multifactor authentication setup and reset
- Identity verification and account security
- Ticket documentation and plain-language communication

---

## 💡 What I Learned

- [One thing that surprised you]
- [One problem you ran into and how you solved it]
