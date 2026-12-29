# Active Directory Group Policy Lab

Three Group Policies built on a Windows Server 2022 domain controller and tested on a Windows 10 PC. The lab ends with a common help desk task: a user gets locked out, and I unlock the account in Active Directory.

This lab uses the domain from my [SOC Automation Home Lab](https://github.com/luisrdiaz1594/SOC-Automation-Home-Lab).

**Skills:** Group Policy · Active Directory · Windows Server 2022 · organizational units · account lockout · help desk troubleshooting

---

## Environment

| Machine | Role |
|---|---|
| ADDC01 | Windows Server 2022 domain controller for `mydfir.local` |
| Demo1 | Windows 10 PC joined to the domain |
| Terry Smith (`tsmith`) | Test user in the HR organizational unit (OU) |

Both machines run in Oracle VirtualBox.

---

## The three policies

| Policy | Linked to | Applies to | What it does |
|---|---|---|---|
| HR - Block Control Panel | HR OU | Users in HR | Blocks Control Panel and PC settings |
| Domain - Logon Banner | `mydfir.local` | Computers in the domain | Shows a warning before anyone signs in |
| Default Domain Policy (account lockout) | `mydfir.local` | Domain user accounts | Locks an account after 5 bad passwords |

---

## How it works

A Group Policy Object (GPO) is a set of rules for users or computers. Instead of changing settings on each PC by hand, I create the rule once on the domain controller and link it to the group that needs it.

**Where a policy is linked decides who gets it.** Terry is in the HR OU, so a policy linked to HR reaches him. A policy linked to the whole domain can reach everyone.

**A policy can have two kinds of settings:**

- **User Configuration** follows the user. Terry is blocked from Control Panel on any domain PC he signs in to.
- **Computer Configuration** follows the PC. The logon banner appears no matter who signs in.

---

## Build

### 1. Block Control Panel for HR

In **Group Policy Management**, I right-clicked the HR OU, chose **Create a GPO in this domain, and Link it here**, and named it `HR - Block Control Panel`.

I then edited it and enabled this setting:

```
User Configuration > Policies > Administrative Templates > Control Panel
    Prohibit access to Control Panel and PC settings: Enabled
```

![Control Panel policy enabled](01-block-control-panel.png)

### 2. Add a logon banner

I linked a new GPO named `Domain - Logon Banner` to the whole domain and set the title and message:

```
Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options
    Interactive logon: Message title for users attempting to log on: Authorized Use Only
    Interactive logon: Message text for users attempting to log on:
        This system is for authorized MYDFIR users only. Activity may be monitored.
```

### 3. Set the account lockout policy

I edited the **Default Domain Policy**, because lockout rules for domain accounts have to be set at the domain level:

```
Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy
    Account lockout threshold: 5 invalid logon attempts
    Account lockout duration: 30 minutes
    Reset account lockout counter after: 30 minutes
```

![Account lockout settings](02-account-lockout.png)

---

## Test

### Update the policies on the PC

Signed in to Demo1 as Terry, I opened Command Prompt and ran:

```
gpupdate /force
```

This applies new policies right away instead of waiting for the next automatic refresh.

![gpupdate completed](03-gpupdate.png)

### Control Panel is blocked

Still signed in as Terry, I pressed **Windows + R** to open the Run box, typed `control`, and pressed Enter. This normally opens Control Panel. Windows blocked it instead, which shows the HR policy reached Terry.

![Control Panel blocked](04-control-panel-blocked.png)

### The banner appears before sign-in

I signed out and pressed Ctrl+Alt+Del. The warning appeared before the password screen.

![Logon banner](05-logon-banner.png)

### The account locks after five bad passwords

I entered the wrong password for Terry five times. Windows then reported that the account was locked out.

![Account locked out](06-account-locked.png)

---

## Unlocking the account

Locked accounts are a common help desk call. This is how I fixed it:

1. On ADDC01, I opened **Active Directory Users and Computers**.
2. I went to the **HR** OU and opened Terry Smith's properties.
3. On the **Account** tab, I checked **Unlock account** and clicked **OK**.
4. I signed in to Demo1 as Terry with the correct password to confirm it worked.

![Unlocking the account](07-unlock-account.png)

---

## Troubleshooting

**Terry was still locked out after I checked the box**
My first sign-in test failed because I had checked **Unlock account** but hadn't clicked OK, so the change was never saved. I clicked OK, tried again, and Terry signed in. Testing the sign-in is what caught it.

---

## What I learned

- Linking a policy to an OU limits it to that group. Linking it to the domain covers everyone.
- User settings follow the person, and computer settings follow the PC.
- `gpupdate /force` applies changes right away, which makes testing faster.
- A ticket isn't finished when the setting is changed. It's finished when the user can sign in.

On a real network, I would also confirm who the caller is before unlocking an account, and look into where the bad passwords came from in case it was an attack.

---

## Next steps

- Add a password policy and a mapped network drive
- Use `gpresult /r` to list which policies applied to a user and PC
