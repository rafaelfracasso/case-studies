# Data access governance at Grupo Locks: SSO federation and Lake Formation

Access to the Grupo Locks data lake moved from IAM users created one by one to single sign-on with the company's Active Directory: AD groups map, through Keycloak and SAML, to AWS roles per business area, and AWS Lake Formation decides what each role can read using sensitivity and domain tags. I designed and built it as the data engineer (consultant) at Grupo Locks.

> Personal case study by the author. The code and configuration belong to the company and are private; this page has text and diagrams only.

## At a glance

- **Role:** data engineer (consultant). Federation design, access model, grant scripts, audit reports and a Windows helper tool
- **Period:** Grupo Locks, since Aug 2025
- **Stack:** Active Directory, Keycloak (SAML 2.0 identity provider), AWS IAM, AWS Lake Formation, Amazon Athena, Python, PyInstaller
- **Status:** in use at the company

Key numbers (details and dates in [Results](#results)):

- **83** of the **105** people with data lake access sign in through AD single sign-on
- **22** people still use direct IAM users (the main open item)
- Access decided by **tags** for sensitivity and domain, granted by versioned scripts

## Context and problem

Grupo Locks is an agribusiness group with a data lake on AWS, read mostly through Amazon Athena, including from Excel over ODBC. Access depended on IAM users created one at a time. That had the usual consequences:

- **No single answer to "who can see what?".** Permissions lived on individual users and had to be read user by user.
- **Joiners and leavers were manual.** Each IAM user had to be created and removed by hand, separately from the AD.
- **Credentials outside the corporate identity.** Each IAM user was one more set of credentials managed outside the AD.

At the same time, the platform was moving to a new lakehouse on Apache Iceberg (see the [data platform case study](../locks-data-platform/)), which raised the stakes: more data, more people and more sensitive tables (HR, costs, finance) in one place.

## What I built

### Federation: AD to Keycloak to AWS roles

```mermaid
flowchart LR
    AD["Corporate<br/>Active Directory<br/>(users and groups)"] -- "sync" --> KC["Keycloak<br/>SAML 2.0 identity provider"]
    U["Person"] -- "signs in with AD<br/>credentials" --> KC
    KC -- "SAML assertion:<br/>roles from AD groups" --> AWS["AWS sign-in<br/>(temporary credentials)"]
    AWS --> R1["Role: area A"]
    AWS --> R2["Role: area B"]
    AWS --> R3["Role: area C"]
    R1 --> ATH["Amazon Athena<br/>(console, ODBC, tools)"]
    R2 --> ATH
    R3 --> ATH
```

- **AD stays the source of truth.** Users and groups are synced from the corporate AD into Keycloak, which acts as the SAML 2.0 identity provider for AWS.
- **Roles per area, not per person.** Each business area gets an AWS role. Membership in an AD group decides which roles a person can assume. Adding or removing someone is an AD group change.
- **Temporary credentials only.** People who sign in through SSO have no long-lived AWS keys.
- **Modular policies per database.** In the first phase, permissions were IAM policies split by database, so an area's role is a combination of small, reusable policies instead of one large custom policy.

### Governance: Lake Formation with tags

When the lakehouse arrived, access control moved from IAM policies to AWS Lake Formation.

```mermaid
flowchart TD
    T["Table or database<br/>in the lakehouse"] --> TAG["Tags:<br/>sensitivity level + domain"]
    ROLE["Area role<br/>(federated via SAML)"] --> GR["Grant on tag values<br/>(versioned scripts)"]
    GR --> LF{"Lake Formation:<br/>do the role's grants<br/>match the table's tags?"}
    TAG --> LF
    LF -- "yes" --> OK["Query allowed in Athena"]
    LF -- "no" --> NO["Access denied"]
```

- **Tags instead of table lists.** Each table carries two kinds of tags: a sensitivity level and a business domain. A role is granted tag values, not table names, so a new table tagged correctly is covered by the existing grants.
- **Grants as code.** Grants are written as versioned scripts. The transition to the lakehouse alone took more than 50 grant files, which would have been hard to review and repeat as console clicks.
- **The same rules everywhere.** Tools on top of the lakehouse use the person's own permissions. For example, the company's natural-language query tool (an MCP server) runs SQL under the user's own AWS role, so it cannot show anyone more than they could query themselves.

### Audit reports

I wrote reports that cross IAM with AD groups to answer "who has access to what": which people reach the data lake through SSO, which through direct IAM users, and which roles and permissions each group gets. These reports are where the numbers in [Results](#results) come from.

### A Windows tool for the Athena ODBC sign-in loop

Business users read Athena from Excel through the ODBC driver. With SAML federation, the driver could fall into a loop asking people to authenticate again. I built a small Windows tool (Python, packaged with PyInstaller) that handles the SAML re-authentication for the ODBC connection, so Excel users could keep working with SSO instead of asking to go back to an IAM user.

## Key decisions and trade-offs

**Federate through SAML instead of creating IAM users.** The cleaner AWS option for workforce SSO, IAM Identity Center, was not available in this environment, and creating more IAM users was what we were trying to stop. SAML federation through Keycloak gave SSO with the AD as the source of truth. The trade-off is owning the federation setup: role mappings, assertion attributes and client quirks such as the ODBC loop are ours to maintain.

**Small, modular policies because of the per-role quota.** AWS limits how many managed policies can be attached to a role. Writing one policy per database and combining them per area kept every role within that quota while still allowing fine-grained combinations. The trade-off was more policy files to manage.

**Lake Formation tags over IAM policies for the lakehouse.** IAM policies grant by resource name, so every new database or table means editing policies. Lake Formation tags grant by classification. The trade-off is that the model is only as good as the tagging: an untagged or mis-tagged table is either invisible or exposed, so tagging has to be part of creating a table.

**Grants in versioned scripts.** Slower than clicking in the console for a single change, but reviewable, repeatable and auditable when there are dozens of grants.

**Fix the client problem instead of giving up on SSO.** The ODBC loop could have pushed Excel users back to IAM users. A small local tool kept them on SSO instead of creating an exception.

## Results

| Metric | Value | Source and date |
| --- | --- | --- |
| People with data lake access | 105 | Audit reports, Dec 2026 (counts only) |
| Through AD single sign-on | 83 | Audit reports, Dec 2026 |
| Through direct IAM users | 22 | Audit reports, Dec 2026 |
| Grant files in the lakehouse transition | More than 50 | Grant scripts for the lakehouse transition |

The counts come from audit reports that cross IAM with AD groups. I treat them as medium confidence: they are counts from reports, not from a continuous inventory.

Beyond the numbers: permissions are assigned by group, new people get access through the AD, and "who can see what" has an answer that does not require reading every IAM user.

## What didn't work, limitations and next steps

**22 people still use direct IAM users.** About a fifth of the people with access still sign in with IAM users instead of SSO. Until they move, the original problems (manual offboarding, long-lived credentials, permissions per person) still apply to them. Moving them to SSO, and removing those IAM users, is the main next step.

**The ODBC fix is a workaround.** The Windows tool solves a client-side problem with the SAML flow. It has to be installed and kept working on each user's machine, which is a maintenance cost that a native fix in the driver or a different sign-in flow would remove.

**Not everything is in version control.** Part of the federation and access work was done outside git, so the history of some changes lives only in the AWS and Keycloak configuration itself. Bringing the remaining setup into versioned scripts would make it easier to review and rebuild.

**Tagging discipline.** Tag-based access is only correct if every table is tagged correctly when it is created. Checking tags automatically, the same way the data platform checks DAG conventions in CI, is a natural next step.

## Stack

- **Identity:** Active Directory, Keycloak as SAML 2.0 identity provider
- **AWS access:** AWS IAM (SAML federation, roles per area, modular policies), AWS Lake Formation (tag-based access by sensitivity and domain)
- **Query:** Amazon Athena (console, ODBC from Excel, tools on the lakehouse)
- **Tooling:** Python (grant scripts, audit reports), PyInstaller (Windows helper for the ODBC SAML loop)

## Note

The configuration and code belong to Grupo Locks and are private; this repository does not contain any of it. This is a personal account by the author, Rafael Fracasso, and not an official Grupo Locks document. Numbers are as measured on the dates above.
