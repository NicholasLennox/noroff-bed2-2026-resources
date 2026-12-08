# Risk Assessment

> In this lesson you will identify the threats and vulnerabilities that put an organisation's assets at risk, and rate each risk by how likely it is and how much harm it would do. You will then decide how each risk should be treated, and take a single risk through the whole risk management process, from identifying it to deciding what to do with what's left over.
>
> New terms get a plain-English version in brackets.

**By the end of this lesson you should be able to:**

1. **Distinguish** information security from cybersecurity.
2. **Classify** a threat as natural, unintentional or intentional.
3. **Classify** a vulnerability as a flaw, a feature or a human factor.
4. **Explain** how a threat, a vulnerability and an asset combine to produce a risk.
5. **Use** a risk assessment matrix to rate a risk from its likelihood and impact.
6. **Describe** the four ways a risk can be treated.
7. **Identify** who in an organisation is responsible for deciding how much risk is acceptable.
8. **Apply** the risk management process to a single risk, from identifying it to its residual risk.

## Contents

1. [Information security](#1-information-security)
2. [Threats, vulnerabilities and attacks](#2-threats-vulnerabilities-and-attacks)
   - [2.1 Threats](#21-threats)
   - [2.2 Vulnerabilities](#22-vulnerabilities)
   - [2.3 Attacks](#23-attacks)
3. [Risk](#3-risk)
   - [3.1 Assets and risk](#31-assets-and-risk)
   - [3.2 The risk assessment matrix](#32-the-risk-assessment-matrix)
   - [3.3 Who decides what is acceptable](#33-who-decides-what-is-acceptable)
4. [Managing risk](#4-managing-risk)
   - [4.1 The risk management process](#41-the-risk-management-process)
   - [4.2 Four ways to treat a risk](#42-four-ways-to-treat-a-risk)
   - [4.3 Residual risk](#43-residual-risk)
5. [How the pieces connect](#5-how-the-pieces-connect)
6. [Assessing a risk: a rented web server](#6-assessing-a-risk-a-rented-web-server)
   - [6.1 The server](#61-the-server)
   - [6.2 Identifying and assessing the risk](#62-identifying-and-assessing-the-risk)
   - [6.3 Treating the risk](#63-treating-the-risk)
7. [What you learned](#7-what-you-learned)
8. [Sources](#8-sources)

## 1. Information security

Every organisation holds information it would be hurt by losing: customer records, passwords, source code, contracts, payroll. Protecting it is the job of **information security**.

According to NIST, [information security](https://csrc.nist.gov/glossary/term/information_security) means protecting information and information systems "from unauthorized access, use, disclosure, disruption, modification, or destruction".

That protection comes from two places. **Tools** are things like software, locks and backups. **Security procedures** are what people are expected to do, such as who gets a key to the server room and how passwords are chosen. A strong lock does nothing if the procedure lets anyone borrow the key, so you need both.

The information itself can be **digital**, like a row in a database, or **physical**, like a printed contract in a filing cabinet. Information security protects it in every form.

**Cybersecurity** is narrower. NIST describes [cybersecurity](https://csrc.nist.gov/glossary/term/cybersecurity) in terms of computers and electronic communications systems, so it covers only the digital side. A filing cabinet left unlocked is an information security problem, but not a cybersecurity one.

![Board defining information security as tools and security procedures designed to protect information, in all forms, from unauthorized access, modification, disruption, or destruction. Beside it, all forms is split into physical and digital, and digital leads to cyber security](boards/01-information-security.jpeg)

[Back to contents](#contents)

## 2. Threats, vulnerabilities and attacks

### 2.1 Threats

> A **threat** is an incident or malicious attack that has the potential to cause harm.

Threats are sorted by where they come from:

- **Natural** threats are things like earthquakes, fires and floods.
- **Unintentional** threats come from people who mean no harm, such as a user who accidentally exposes sensitive information.
- **Intentional** threats come from **bad actors** *[people who set out to cause harm]*, such as hackers and disgruntled employees.

You can't stop a natural threat, so the defence against one is to make sure a single event can't destroy everything. Azure does this with **availability zones**. Recall, an [availability zone](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview) is "a logical grouping of one or more physically separate datacenters within a region", so a power cut or a network failure in one zone leaves the others running.

Backups can go further. Azure's [geo-redundant storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) keeps copies of your data in the primary region and then copies it again to a secondary region, so even a disaster that takes out a whole region leaves a copy somewhere else.

![Board defining a threat as an incident or malicious attack that has the potential to cause harm. Three kinds are listed: natural, such as earthquake, fire and flood, leading to Azure redundancy, geo-backup and availability zones; unintentional, a user accidentally exposes sensitive information; and intentional, bad actors such as hackers and disgruntled employees](boards/02-threats.jpeg)

[Back to contents](#contents)

### 2.2 Vulnerabilities

A threat needs a way in.

> A **vulnerability** is a weakness that a threat can **exploit** *[take advantage of to cause harm]*.

Software bugs, weak passwords and unlocked rooms are all vulnerabilities. They come in three kinds:

1. A **flaw** is an unintended weakness, built in through poor design or bad coding. It can go unnoticed for a long time.
2. A **feature** vulnerability is a feature that works exactly as designed but can be misused by an attacker. A login form that answers "no account with that email" is working as designed, and it also tells an attacker which email addresses are registered.
3. A **human factor** is a weakness in how people use or manage a system: weak passwords, wrong permissions, an unattended device, or a lack of **information security awareness** *[knowing what the risks are and how your own behaviour affects them]*.

![Board defining vulnerabilities as weakness that a threat can exploit, with software bugs, weak passwords marked human error, and an unlocked room marked physical. An attack, or incident, is a threat actively exploiting a vulnerability. Three kinds follow: flaw, an unintended weakness through poor design or bad coding; feature, a feature that works as designed that can be misused by an attacker; human factors, weak passwords, wrong permissions, unattended device, or lack of information security awareness](boards/03-vulnerabilities-and-attacks.jpeg)

[Back to contents](#contents)

### 2.3 Attacks

A vulnerability never does anything on its own. A weak password just sits there. A threat is what can act, like a hacker trying passwords against your login page. As long as the hacker never guesses that password, nothing has happened.

Once the hacker guesses it and logs in, the threat has exploited the vulnerability, and the harm is no longer just possible.

> That's called an **attack**. When the threat is natural or unintentional, nobody is attacking, so it's called an **incident** instead.

[Back to contents](#contents)

## 3. Risk

### 3.1 Assets and risk

Threats and vulnerabilities only matter because there is something they could harm.

> An **asset** is something you want to protect.

Sensitive information, a web server and a filing cabinet are all assets.

> **Risk** is the chance that a threat will exploit a vulnerability and cause harm to an asset.

A risk is measured by two things:

- **Likelihood**: how probable it is that the threat actually exploits the vulnerability.
- **Impact**: how much harm it would do if it did. ISO/IEC 27005 calls this the **consequence**; NIST calls it the impact.

[Back to contents](#contents)

### 3.2 The risk assessment matrix

To compare risks, you rate each one's likelihood and impact on a scale, and then read its risk level off a grid.

Many organisations use five or even seven levels on each scale. Three levels, low, medium and high, are enough to show how it works, so that's what this lesson uses. The rows are likelihood and the columns are impact:

| Likelihood | Low impact | Medium impact | High impact |
|---|---|---|---|
| **High** | Medium | High | High |
| **Medium** | Low | Medium | High |
| **Low** | Low | Low | Medium |

For example, if a risk has medium likelihood and high impact, you find the Medium row, go across to the High impact column, and read off a High risk.

> That grid is called a **risk assessment matrix**.

Both [ISO/IEC 27005](https://www.iso.org/standard/80585.html) and NIST's [Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) (SP 800-30) rate risks this way.

![Board defining risk as the chance a threat will exploit a vulnerability and cause harm to an asset, where an asset is something we want to protect, such as sensitive information, a web server or a file cabinet. Risk is measured by how likely it is to occur and how much impact it will have, also called consequence. Below is a three by three risk assessment matrix, likelihood against impact, credited to ISO 27005 and NIST. A diagonal line runs through the medium cells: the low cells below it are marked acceptable risk and the high cells above it are marked control. Acceptable risk points to the board, which is responsible and accountable, from the King 3 report from South Africa, and appoints a risk committee and an audit committee](boards/04-risk-and-the-assessment-matrix.jpeg)

[Back to contents](#contents)

### 3.3 Who decides what is acceptable

The matrix rates a risk, but it doesn't say what to do about it. For that, a line is drawn across it.

The low cells below the line are **acceptable risk** *[risk the organisation is prepared to live with]*. The high cells above it need a **control** *[a safeguard you add to reduce a risk]*. The medium cells sit on the line, and that's where the judgement is.

Where the line goes is a decision for the **board** *[the board of directors, the group that governs the company on behalf of its owners]*.

This lesson uses [King III](https://www.ecgi.global/sites/default/files/codes/documents/king3.pdf), South Africa's code of corporate governance, to show who is responsible for what. It was written in South Africa, but its chapter on risk describes how any board should govern risk, with nothing specific to one country. That makes it just as useful for a company in Norway.

King III says "the board should be responsible for the governance of risk" (4.1) and "should determine the levels of risk tolerance" (4.2). **Risk tolerance** *[how much risk the organisation is willing to accept]* is where the line on the matrix goes.

The board appoints two committees to help it:

- The **risk committee** monitors the risk management process (4.3.2).
- The **audit committee** oversees **internal audit** *[the company's own team of independent reviewers]*, which reports to the board in writing on whether the controls and risk management actually work (4.9.2).

[Back to contents](#contents)

## 4. Managing risk

### 4.1 The risk management process

ISO/IEC 27005 and NIST both place the matrix inside a larger process. Simplified, it has four steps:

1. **Identify** the assets, the threats to them, and the vulnerabilities those threats can exploit.
2. **Assess** each risk for likelihood and impact, using the matrix.
3. **Treat** each risk.
4. **Monitor and review**, because threats, systems and the value of assets all change over time.

Together, identifying and assessing make up the **risk assessment**, which NIST calls "a systematic examination of risk using disciplined processes, methods, and tools" ([risk assessment](https://csrc.nist.gov/glossary/term/risk_assessment)).

[ISO/IEC 27001](https://www.iso.org/standard/27001) is the standard an organisation can be certified against for managing information security, and it requires the assessment and treatment of information security risks. ISO/IEC 27005 is the guidance on how to carry that out.

Because of the fourth step, the process never finishes. King III says the board "should ensure that risk assessments are performed on a continual basis" (4.5).

![Board titled risk management process, ISO 27005 and NIST. One, identify assets, the threats to them, and the vulnerabilities those threats can exploit. Two, assess each risk for likelihood and impact using the matrix. Three, treat each risk in one of four ways: reduce with controls, where security patches lower likelihood and backups lower impact; avoid it by stopping the risky behaviour; transfer it, through outsourcing or insurance, with Azure taking infrastructure and backups; accept it. Four, monitor and review. No treatment brings a risk to zero, which leads to residual risk](boards/05-risk-management-process.jpeg)

[Back to contents](#contents)

### 4.2 Four ways to treat a risk

Once a risk has a level, there are four things you can do with it.

**Reduce** it with controls. A control can lower the likelihood or the impact. Security patches lower the likelihood, because they close the vulnerability a threat would use. Backups lower the impact, because losing the original no longer means losing the data.

**Avoid** it by stopping the risky behaviour. A company that doesn't store card numbers at all can't have them stolen.

**Transfer** it to someone else, through outsourcing or insurance. Running on Azure transfers the risk of the physical infrastructure, and of the backups you buy from it, to Microsoft.

**Accept** it. If a risk falls within the risk tolerance the board has set, the organisation can decide to live with it.

[Back to contents](#contents)

### 4.3 Residual risk

A security patch closes one known hole, but there may be another nobody has found yet. A backup protects the data up to the moment it was taken, and anything changed since then is still lost.

So no treatment brings a risk to zero.

> What's left over is called **residual risk**, which NIST defines as the "portion of risk remaining after security measures have been applied" ([residual risk](https://csrc.nist.gov/glossary/term/residual_risk)).

The residual risk is what gets placed back on the matrix, checked against the risk tolerance, and watched in the monitor-and-review step.

[Back to contents](#contents)

## 5. How the pieces connect

![Board diagram. Threat, could cause harm, exploits vulnerability, exploitable weakness, which exists in asset, what has value. Threat and vulnerability both point to likelihood, how probable. The asset's value determines impact, how much harm. Likelihood and impact both point to risk, likelihood times impact. Control, a safeguard you add, reduces likelihood and reduces impact](boards/06-risk-framework.jpeg)

A threat exploits a vulnerability, and the vulnerability exists in an asset. The threat and the vulnerability together decide the likelihood: a common threat and an easy weakness make an attack probable. The value of the asset decides the impact, because the more it's worth, the more harm losing it does.

Likelihood and impact together give the risk. The matrix is a way of multiplying them using words instead of numbers.

A control is the one piece you add yourself. It never touches the risk directly; it works on the likelihood or the impact, and the risk falls with them.

[Back to contents](#contents)

## 6. Assessing a risk: a rented web server

### 6.1 The server

Suppose you rent a virtual machine from a provider such as Azure, AWS or Hetzner, to run a web server.

You manage the server over **SSH** *[Secure Shell, an encrypted way to log in to a remote machine's command line]*, which listens on port 22. It has been set up the quick way:

- Logging in with a **password** is allowed, rather than only **key-based** login *[logging in with a cryptographic key file instead of something you type]*.
- The **root** user *[the all-powerful administrator account on Linux]* can log in directly.
- The password is a basic one, like `password` or `admin`.

Within minutes of the server going online, bots start trying to log in to it. They try `root@<your-ip>` with lists of common passwords, one after another.

> That's called a **brute-force attack** *[trying many guesses in a row until one works]*.

The bots find a brand-new server that quickly because scanning the whole internet is fast. According to the [ZMap](https://zmap.io/) project, on a computer with a gigabit connection "ZMap can scan the entire public IPv4 address space on a single port in under 45 minutes".

If one guess is right, the attacker takes over the machine. A common next step is to add it to a **botnet** *[a network of hijacked machines controlled together]* or use it to mine cryptocurrency. Either way, you no longer control your own server, which is severe.

[Back to contents](#contents)

### 6.2 Identifying and assessing the risk

**Identify.** The asset is the new VM running the web server. The threat is an automated bot guessing passwords for root over SSH, which is intentional. The vulnerability is the combination of password login, a root user that can log in, and a weak password. Password login is a feature working exactly as designed; the weak password is a human factor.

**Assess.** The likelihood is high, since the bots arrive within minutes. The impact is high, because a successful guess gives the attacker full control. High likelihood and high impact read off the matrix as a high risk.

[Back to contents](#contents)

### 6.3 Treating the risk

A high risk is above the line, so it needs a control. The treatment is to reduce it, with two controls:

- **Key-based login only.** With password login turned off, a bot guessing passwords has nothing to guess at.
- **Root login removed.** Even an attacker with a way in can't log straight in as the all-powerful account.

Both controls work on the likelihood. The bots will keep knocking, but their method no longer works, so the likelihood drops to low.

The impact doesn't change. If someone did get in by another route, they would still be able to take the machine over, so the impact stays high.

Low likelihood and high impact read off the matrix as medium. That medium is the residual risk.

![Board titled scenario: rent VM from provider, such as Azure, AWS or Hetzner, and create a web server, with SSH on port 22 and a basic password such as password or admin, not key-based. Within minutes bots start trying to log in to root at the IP with common passwords, a brute force attack; ZMap walks through every IP that exists in 45 minutes. The bots take over the machine and add it to a botnet or mine crypto, which is severe. On the left, the risk entry R1: asset, new VM for web server; threat, automated bot guessing passwords for root over SSH; vulnerability, password login, root user, weak password; likelihood high; impact high, full control; risk level high; owner sys admin; treatment reduce. Controls: key login, remove root. Residual risk: medium, low likelihood and high impact. A small matrix shows the risk moving from initial high to medium](boards/07-ssh-server-scenario.jpeg)

A medium risk sits on the line, so it has to be checked against the risk tolerance the board has set. Here the residual risk falls within that tolerance, so the risk owner approves the assessment and no further controls are needed for now.

The treatment is still to reduce. Approving the assessment only confirms that the reduction went far enough, and the entry is reviewed regularly in case that changes.

The finished entry looks like this. **R1** is just its identifier, the first risk on the list:

| Field | R1 |
|---|---|
| Asset | New VM for the web server |
| Threat | Automated bot guessing passwords for root over SSH |
| Vulnerability | Password login, root user, weak password |
| Likelihood | High |
| Impact | High (full control) |
| Risk level | High |
| Owner | System administrator |
| Treatment | Reduce |
| Controls | Key-based login only, root login removed |
| Residual risk | Medium (low likelihood, high impact) |
| Decision | Residual risk within tolerance, review regularly |

The **risk owner** *[the person responsible for managing this particular risk]* is the system administrator, because they run the server.

An organisation keeps entries like this one in a **risk register**, which NIST defines as "a central record of current risks, and related information, for a given scope or organization" ([risk register](https://csrc.nist.gov/glossary/term/risk_register)).

Each of the roles in King III has a part in it:

- **Management** records the risk and the decision in the register (4.7.1). Here that's the system administrator.
- **The risk committee** monitors the process that produced the entry.
- **Internal audit**, overseen by the audit committee, checks that the controls are really in place, for example that password login is actually turned off.
- **The board** regularly reviews the key risks on the register (4.5.6).

[Back to contents](#contents)

## 7. What you learned

You can now describe what could go wrong with a system, rate how much it matters, and decide what to do about it.

**Information security is bigger than computers.** It protects information in every form, and a filing cabinet counts as much as a database. Cybersecurity is the digital part of it.

**A vulnerability can't do anything without a threat.** A vulnerability is a way in, and a threat is what could use it. Nothing happens until a threat actually uses a vulnerability, and that's an attack.

**Weaknesses aren't only bugs.** A feature working exactly as designed can be one, and so can a person with a weak password. The SSH server had both: password login doing what it was built to do, and a password anyone could guess.

**Risk has two measures.** How likely something is and how much harm it would do are separate questions, and the matrix combines them into a level you can compare.

**Someone has to decide how much risk is too much.** The board owns that line, and everything below it can be accepted on purpose rather than by accident.

**Treatment lowers risk, but never to zero.** Turning off password login took a high risk down to medium. The medium that's left is within the board's tolerance, so it's written in the register and reviewed.

[Back to contents](#contents)

## 8. Sources

1. NIST Computer Security Resource Center, Glossary: [information security](https://csrc.nist.gov/glossary/term/information_security), [cybersecurity](https://csrc.nist.gov/glossary/term/cybersecurity), [risk assessment](https://csrc.nist.gov/glossary/term/risk_assessment), [residual risk](https://csrc.nist.gov/glossary/term/residual_risk), [risk register](https://csrc.nist.gov/glossary/term/risk_register)
2. NIST, [SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) (2012)
3. ISO, [ISO/IEC 27005:2022, Information security, cybersecurity and privacy protection - Guidance on managing information security risks](https://www.iso.org/standard/80585.html)
4. ISO, [ISO/IEC 27001:2022, Information security, cybersecurity and privacy protection - Information security management systems - Requirements](https://www.iso.org/standard/27001)
5. Institute of Directors in Southern Africa, [King Code of Governance for South Africa 2009](https://www.ecgi.global/sites/default/files/codes/documents/king3.pdf) (King III), chapter 4, "The governance of risk"
6. Microsoft Learn, [What are Azure availability zones?](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
7. Microsoft Learn, [Data redundancy - Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
8. ZMap Project, [ZMap](https://zmap.io/)

[Back to contents](#contents)
