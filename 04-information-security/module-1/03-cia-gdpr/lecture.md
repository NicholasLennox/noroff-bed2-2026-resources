# The CIA Triad, Personal Data and GDPR

> In this lesson you will use the CIA triad to describe what information security protects, classify personal information by how much harm it could do, and work through what GDPR requires of an application that collects it. Finally, you will see how HTTPS and TLS protect data as it travels between a browser and a server.
>
> New terms get a plain-English version in brackets.

**By the end of this lesson you should be able to:**

1. **Use** a published vulnerability report to write a risk register entry.
2. **Describe** confidentiality, integrity and availability, the three properties of the CIA triad.
3. **Explain** how role-based access control applies the principle of least privilege.
4. **Classify** personally identifiable information as sensitive or non-sensitive.
5. **Explain** what each GDPR principle requires of an application that handles personal data.
6. **Describe** the rights GDPR gives individuals over their personal data.
7. **Explain** how HTTPS uses a TLS certificate to protect data in transit.

## Contents

1. [A vulnerability in the news](#1-a-vulnerability-in-the-news)
   - [1.1 NemesIIS](#11-nemesiis)
   - [1.2 The Known Exploited Vulnerabilities catalog](#12-the-known-exploited-vulnerabilities-catalog)
   - [1.3 Assessing the risk](#13-assessing-the-risk)
2. [The CIA triad](#2-the-cia-triad)
   - [2.1 Confidentiality](#21-confidentiality)
   - [2.2 Integrity](#22-integrity)
   - [2.3 Availability](#23-availability)
3. [Sensitive and private data](#3-sensitive-and-private-data)
   - [3.1 Personally identifiable information](#31-personally-identifiable-information)
   - [3.2 Sensitive and non-sensitive](#32-sensitive-and-non-sensitive)
4. [GDPR](#4-gdpr)
   - [4.1 Protection through regulation](#41-protection-through-regulation)
   - [4.2 Your rights over your data](#42-your-rights-over-your-data)
   - [4.3 GDPR for developers](#43-gdpr-for-developers)
5. [HTTPS and TLS](#5-https-and-tls)
   - [5.1 From HTTP to HTTPS](#51-from-http-to-https)
   - [5.2 Certificates and certificate authorities](#52-certificates-and-certificate-authorities)
6. [What you learned](#6-what-you-learned)
7. [Sources](#7-sources)

## 1. A vulnerability in the news

### 1.1 NemesIIS

In December 2026, a serious vulnerability was found in ASP.NET, the web framework that many Windows servers run their websites on. Microsoft released a fix on 8 December, and the next morning attackers started exploiting the vulnerability on servers that hadn't installed the fix yet.

Acronis's article [Critical NemesIIS vulnerability in IIS and ASP.NET: What you need to know](https://www.acronis.com/en/blog/posts/critical-nemesiis-vulnerability-in-iis-and-aspnet-what-you-need-to-know/) describes it. The vulnerability has the ID **CVE-2026-142748** *[a CVE ID is the public reference number a known vulnerability is given, so everyone can talk about the same one]*. It is rated 9.8 on **CVSS** *[the Common Vulnerability Scoring System, which rates how severe a vulnerability is from 0 to 10]* and nicknamed "NemesIIS".

It affects every Windows Server from 2012 to 2025 that runs **IIS** *[Internet Information Services, Microsoft's web server]* with ASP.NET on .NET Framework 3.5 or 4.x. Applications built on the newer ASP.NET Core are not affected.

According to Acronis, "the flaw is in the way ASP.NET on .NET Framework compiles code at runtime". A single crafted web request, with no login, makes the server compile and run the attacker's code. An out-of-the-box default website is enough.

Once attackers were in, Acronis saw them create hidden administrator accounts, install remote-access tools and cryptocurrency miners, and steal ASP.NET machine keys, database connection strings, cloud access keys and certificates.

ASP.NET pages send some of their data to the browser in a hidden field and get it back with the next request, which is called **ViewState**. The server signs that data with its **machine key** *[a secret only the server is supposed to know]*, so it can trust that what comes back hasn't been tampered with.

An attacker who steals the machine key can sign their own ViewState, and the server will trust it. According to Acronis, "an attacker can regain code execution through ViewState even after the server is patched".

[Back to contents](#contents)

### 1.2 The Known Exploited Vulnerabilities catalog

Thousands of vulnerabilities are published every year, and nobody can patch all of them at once, so the ones attackers are already exploiting get patched first.

The US Cybersecurity and Infrastructure Security Agency (CISA) keeps a list of them. According to CISA, its [Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) is "the authoritative source of vulnerabilities that have been exploited in the wild", and organisations "should use the KEV catalog as an input to their vulnerability management prioritization framework".

Each entry names the CVE, the vendor and product, a short description, the date it was added, a due date, and the action to take. CVE-2026-142748 was added on 9 December 2026, with a due date three days later.

So a vulnerability in the catalog has a high likelihood on the risk assessment matrix, because attackers are already exploiting it.

[Back to contents](#contents)

### 1.3 Assessing the risk

Suppose your organisation runs a client portal on an internet-facing Windows server, using IIS and ASP.NET on .NET Framework 4.8. You can take NemesIIS through the same steps as any other risk: identify, assess, treat.

**Identify.** The asset is the server and everything it holds. The threat is attacker groups sending crafted requests to exploit CVE-2026-142748, which is intentional. The vulnerability is a flaw in how ASP.NET compiles code at runtime, an unintended weakness built in by the vendor.

**Assess.** The likelihood is high, because the vulnerability is being exploited right now, needs no login, and works against a default site. The impact is high, because the attacker runs their own code on the server and can take its keys and credentials with them. High likelihood and high impact read off the matrix as a high risk.

**Treat.** The treatment is to reduce the risk. Acronis's advice is to install both the December 2026 .NET Framework security update and the December 2026 Windows cumulative update, and restart the server, because "an installed update without a restart leaves the server vulnerable".

With the patches in place, the likelihood drops to low. The impact stays high, because anyone who did get in some other way could still do the same damage. Low likelihood and high impact read off the matrix as a medium residual risk.

| Field | R1 |
|---|---|
| Asset | Internet-facing Windows server running the client portal on IIS and ASP.NET (.NET Framework 4.8) |
| Threat | Attacker groups exploiting CVE-2026-142748 with crafted web requests |
| Threat type | Intentional |
| Vulnerability | Flaw in how ASP.NET on .NET Framework compiles code at runtime |
| Vulnerability type | Flaw |
| Likelihood | High (exploited in the wild, no login needed) |
| Impact | High (attacker runs code on the server, steals keys and credentials) |
| Risk level | High |
| Owner | System administrator |
| Treatment | Reduce |
| Controls | December 2026 .NET Framework update and Windows cumulative update installed, server restarted |
| Residual risk | Medium (low likelihood, high impact) |
| Decision | Residual risk within tolerance, review regularly |
| References | Acronis, Critical NemesIIS vulnerability in IIS and ASP.NET; CISA, Known Exploited Vulnerabilities Catalog |

If the server was online between 8 December and the patch, its machine key may already have been stolen. Patching then doesn't lower the likelihood, because the attacker has another way back in. Acronis's advice is to rotate the machine keys, connection-string passwords, API keys and certificates as well.

Windows Server 2012 and 2012 R2 get no update for this flaw at all. Without a patch you can't reduce the risk, so you avoid it instead: Acronis says to "take them off the internet permanently or move their sites to a supported version".

[Back to contents](#contents)

## 2. The CIA triad

NemesIIS let attackers read secrets they had no right to see, and change a server that wasn't theirs. Keeping data from the wrong people and keeping it from being changed are two of the three things information security protects. The third is making sure the right people can get to it.

Together, **confidentiality**, **integrity** and **availability** make up the **CIA triad**, the fundamental principle of information security.

![Board titled fundamental info sec principle, with a triangle split into C, A and I around info sec in the middle. Confidentiality, only authorized users, leads to rights and permissions, the principle of least privilege, and RBAC, role-based access control with admin, user and guest. Integrity, accuracy of data, for example an employee shouldn't be able to remove a formal complaint against them, and everything is recorded so it can be tracked and undone. Availability, data is available when authorized users need it, for example an office flood with damaged hardware, so data is backed up and accessible, leading to cloud storage](boards/01-cia-triad.jpeg)

[Back to contents](#contents)

### 2.1 Confidentiality

[Confidentiality](https://csrc.nist.gov/glossary/term/confidentiality) means that sensitive data is only accessible to users who are authorised to access it. For example, an ordinary employee shouldn't be able to see the company's financial records.

Who is authorised for what is set with **rights** or **permissions** *[the actions a user is allowed to take on a piece of data, such as reading it or changing it]*.

According to NIST, the [principle of least privilege](https://csrc.nist.gov/glossary/term/least_privilege) is "a security principle that a system should restrict the access privileges of users (or processes acting on behalf of users) to the minimum necessary to accomplish assigned tasks". Someone who only needs to read the customer list gets read access, and nothing more.

Setting permissions person by person quickly becomes unmanageable, so most systems group them into roles instead. Roles such as admin, user and guest each come with a set of permissions, and every person is given a role.

> That's called **role-based access control** (**RBAC**).

RBAC is how least privilege is put into practice: you decide once what each role needs, and everyone with that role gets exactly that.

[Back to contents](#contents)

### 2.2 Integrity

[Integrity](https://csrc.nist.gov/glossary/term/integrity) is about the accuracy of data. No unauthorised user should be able to change it, and if someone does, the change should be tracked and the authorised users notified.

For example, an employee shouldn't be able to delete a formal complaint made against them, even though they might have access to the system it's stored in.

Changes made by authorised users are recorded too. When everything is recorded, any change can be tracked back to who made it, and undone if it was wrong.

[Back to contents](#contents)

### 2.3 Availability

[Availability](https://csrc.nist.gov/glossary/term/availability) means that data is available to authorised users when they need it.

Suppose an office floods and the hardware in it is damaged. The system should still be available, because the data is backed up and accessible somewhere else, for example on backup servers or in cloud storage. Recall that this is what availability zones are for: one zone can fail while the others keep running.

Acronis's advice for a server that can't be patched against NemesIIS is to take it off the internet. That protects confidentiality and integrity by giving up availability, and whether that trade is acceptable is a decision for the risk owner.

[Back to contents](#contents)

## 3. Sensitive and private data

### 3.1 Personally identifiable information

Information security protects sensitive and private data. The most common example in the systems you will build is information about people.

According to NIST, [personally identifiable information](https://csrc.nist.gov/glossary/term/personally_identifiable_information) (**PII**) is "information that can be used to distinguish or trace an individual's identity". Once data contains PII, the people in it are no longer anonymous.

Names, dates of birth, home addresses, email addresses, ID numbers, passport numbers, biometric data and credit card details are all PII.

![Board: infosec protects sensitive and private data, for example personally identifiable information, PII, information that can uniquely identify an individual, such as name, date of birth, residential address, email, ID number, passport number, biometric data and credit card information. PII is sensitive or non-sensitive. Sensitive, such as passwords and tax information, asks can it cause harm, and leads to store it encrypted, at rest and in transit. Non-sensitive is generally publicly available and transmitted unencrypted. Vulnerability is written beside it](boards/02-personally-identifiable-information.jpeg)

[Back to contents](#contents)

### 3.2 Sensitive and non-sensitive

Not all PII does the same damage if it leaks, so it is split by one question: can it cause harm on its own?

**Sensitive** PII is information that, by itself, could result in harm. Passwords, bank account details and tax records are all sensitive, because anyone who gets hold of them can do something to you with them.

Because of that, sensitive data is stored and transmitted encrypted. Encrypting it where it is stored, on a disk or in a database, is called **encryption at rest**. Encrypting it as it travels across a network is called **encryption in transit**.

**Non-sensitive** PII is generally publicly available already, such as what people share about themselves on social media. It does less harm if it leaks, so it is often transmitted unencrypted.

Anything sent unencrypted can be read by whoever is on the network in between, though, and that is a vulnerability. HTTPS is how most of that traffic gets encrypted today.

[Back to contents](#contents)

## 4. GDPR

### 4.1 Protection through regulation

In 2018, the EU's **General Data Protection Regulation** (**GDPR**) came into force. It is a set of privacy laws regulating how organisations collect, store and process user data. GDPR doesn't use the term PII; it calls the same thing **personal data**, which [Article 4](https://gdpr-info.eu/art-4-gdpr/) defines as "any information relating to an identified or identifiable natural person".

[Article 3](https://gdpr-info.eu/art-3-gdpr/) makes GDPR apply to any organisation established in the EU, and also to organisations outside the EU that offer goods or services to people in the EU, or monitor their behaviour there. Norway isn't in the EU, but GDPR applies here too through the EEA agreement.

The cookie banner you click through on almost every website is GDPR in action. The site is asking for your consent before it collects data about you.

Under [Article 83](https://gdpr-info.eu/art-83-gdpr/), the most serious infringements can be fined up to 20 million euros or 4% of the company's total worldwide turnover for the previous year, whichever is higher.

Among Acronis's steps for a server compromised through NemesIIS is checking the organisation's GDPR notification duties, because a stolen connection string can mean a stolen customer database.

![Board titled protection through regulations. General data protection regulation, GDPR, EU, 2018, a set of privacy laws regulating how organizations collect, store and process user data. It covers EU citizens outside the EU, and any PII collected. Fine: 20 million euros or 4% of last year's turnover, whichever is bigger](boards/03-protection-through-regulations.jpeg)

[Back to contents](#contents)

### 4.2 Your rights over your data

GDPR gives individuals greater control over their personal information. Its [rights of the data subject](https://gdpr-info.eu/chapter-3/) *[the data subject is the person the data is about]* mean that you can:

- know what is stored about you and how it is used
- give consent for specific uses of your data, and withdraw that consent later
- request access to the data stored about you
- ask for it to be corrected
- request that your personal data is deleted

Every one of these is something an application has to be built to support. If a user asks for their data to be deleted, someone has to know where all of it is.

[Back to contents](#contents)

### 4.3 GDPR for developers

For a developer, GDPR means the applications you build must handle personal data responsibly and securely.

[Article 5](https://gdpr-info.eu/art-5-gdpr/) sets out the principles that personal data must be handled by. Each principle becomes a question you can ask about any feature that touches personal data:

| Principle | Question to ask |
|---|---|
| Lawfulness and transparency | Are we allowed to collect and use this data, and have we explained how it will be used? |
| Purpose limitation | Why are we collecting this data, and are we only using it for that purpose? |
| Data minimisation | Are we collecting only what we need? |
| Accuracy | Is the information correct and up to date? |
| Storage limitation | Are we keeping the information only for as long as necessary? |
| Integrity and confidentiality (security) | Are we protecting the information against loss, misuse and unauthorised access? |

Storage limitation is put into practice as **data retention** *[a rule for how long each kind of data is kept before it is deleted]*.

The last principle is the CIA triad written into law. Article 5 also makes the organisation responsible for being able to show that it follows all of these, which is called **accountability**.

![Board titled GDPR for developers, with a principle and a question to ask. One, lawfulness and transparency: are we allowed to collect it, and do we explain how we use it? Two, purpose limits: why are we collecting, and is it used for that purpose? Three, data minimalization: are we collecting what we need?](boards/04-gdpr-for-developers-1.jpeg)

![Board titled GDPR for developers, continued. Four, accuracy: is the information up to date and correct? Five, storage limitation: are we keeping information for as long as necessary, leading to data retention. Six, integrity and confidentiality, security: are we protecting the information against loss, misuse, unauthorized access?](boards/05-gdpr-for-developers-2.jpeg)

[Back to contents](#contents)

## 5. HTTPS and TLS

### 5.1 From HTTP to HTTPS

When your browser talks to a website, it uses **HTTP** *[Hypertext Transfer Protocol, the rules for how browsers and web servers send requests and responses]*. Plain HTTP is unencrypted, so anything sent over it, a password included, can be read by anyone on the network along the way.

**HTTPS** *[Hypertext Transfer Protocol Secure]* is HTTP encrypted with **TLS**. According to NIST, [Transport Layer Security](https://csrc.nist.gov/glossary/term/transport_layer_security) is "a security protocol providing privacy and data integrity between two communicating applications". Privacy here means confidentiality, so TLS protects the confidentiality and integrity of data in transit.

TLS replaced an older protocol called **SSL** *[Secure Sockets Layer]*, which is why you will still hear people say "SSL certificate".

![Board: HTTPS, hypertext transfer protocol secure, implements CIA. HTTP is unencrypted; encrypt with TLS. TLS, transport layer security, before that SSL, secure socket layer. Certificate authority, CA, leading to Certbot, does verification of domain, such as https://www.google.com. A certificate contains name, organization, issue and expiry dates, public key, and fingerprint, signature](boards/06-https-and-tls.jpeg)

[Back to contents](#contents)

### 5.2 Certificates and certificate authorities

An encrypted connection to the wrong server still sends your password to the wrong people, so the browser also needs to know that the site really is who it claims to be.

That's the job of a **certificate authority** (**CA**), which NIST defines as "a trusted entity that issues and revokes public key certificates" ([certificate authority](https://csrc.nist.gov/glossary/term/certificate_authority)). Before issuing a certificate, the CA verifies that whoever is asking for it actually controls the domain.

A TLS certificate contains:

- the domain name it was issued for, the **subject**
- the organisation it belongs to
- the date it was issued and the date it expires
- the site's **public key** *[the half of a key pair that can be shared openly, used to set up the encrypted connection]*
- the name and **digital signature** of the CA that issued it *[proof that the CA, and no one else, vouched for the certificate]*

Your browser checks the certificate every time you open an HTTPS site such as `https://www.google.com`. If the signature, the domain or the dates don't check out, it warns you before sending anything.

[Let's Encrypt](https://letsencrypt.org/how-it-works/) is "a free, automated, and open Certificate Authority", and **Certbot**, from the Electronic Frontier Foundation, is the tool most people use to get a Let's Encrypt certificate and switch an existing HTTP site to HTTPS ([Certbot](https://certbot.eff.org/)).

How a public key can be shared openly and still keep a connection secret is **asymmetric cryptography**, explained in Computerphile's [Public Key Cryptography](https://www.youtube.com/watch?v=GSIDS_lvRv4). How the browser and server use the certificate to agree on an encrypted connection is the **TLS handshake**, explained in Computerphile's [TLS Handshake Explained](https://www.youtube.com/watch?v=86cQJ0MMses).

[Back to contents](#contents)

## 6. What you learned

You can now take a vulnerability from the news, say what it puts at risk, and say what protects the data it would expose.

**A newly published vulnerability is rated on the same risk matrix.** The Acronis article and the KEV catalog gave you everything the matrix needed: what the asset is, what the flaw is, and the fact that attackers are already using it.

**Patching doesn't undo what was taken.** A stolen machine key kept the likelihood of NemesIIS high even after the update, so the keys had to be rotated too.

**Security protects three things.** Confidentiality is who can see the data, integrity is who can change it, and availability is whether it's there when it's needed. Taking an unpatchable server offline trades one for the other two.

**Least privilege is a rule; RBAC is how you follow it.** Give each role only what it needs, and give each person a role.

**Not all personal data is equal.** A password does harm on its own and a public social media profile mostly doesn't, so sensitive data is encrypted at rest and in transit.

**GDPR turns good practice into law.** Its principles are questions you can ask about every feature you build, and the last of them is the CIA triad again.

**HTTPS proves who you're talking to as well as hiding what you say.** TLS encrypts the connection, and the certificate signed by a CA is what lets the browser trust it.

[Back to contents](#contents)

## 7. Sources

1. Acronis, [Critical NemesIIS vulnerability in IIS and ASP.NET: What you need to know](https://www.acronis.com/en/blog/posts/critical-nemesiis-vulnerability-in-iis-and-aspnet-what-you-need-to-know/) (December 2026)
2. CISA, [Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
3. NIST Computer Security Resource Center, Glossary: [confidentiality](https://csrc.nist.gov/glossary/term/confidentiality), [integrity](https://csrc.nist.gov/glossary/term/integrity), [availability](https://csrc.nist.gov/glossary/term/availability), [least privilege](https://csrc.nist.gov/glossary/term/least_privilege), [role-based access control](https://csrc.nist.gov/glossary/term/role_based_access_control), [personally identifiable information](https://csrc.nist.gov/glossary/term/personally_identifiable_information), [certificate authority](https://csrc.nist.gov/glossary/term/certificate_authority), [transport layer security](https://csrc.nist.gov/glossary/term/transport_layer_security)
4. Regulation (EU) 2016/679, the General Data Protection Regulation, via gdpr-info.eu: [Article 3](https://gdpr-info.eu/art-3-gdpr/), [Article 4](https://gdpr-info.eu/art-4-gdpr/), [Article 5](https://gdpr-info.eu/art-5-gdpr/), [Chapter 3, Rights of the data subject](https://gdpr-info.eu/chapter-3/), [Article 83](https://gdpr-info.eu/art-83-gdpr/)
5. Let's Encrypt, [How It Works](https://letsencrypt.org/how-it-works/)
6. Electronic Frontier Foundation, [Certbot](https://certbot.eff.org/)
7. Computerphile, [Public Key Cryptography](https://www.youtube.com/watch?v=GSIDS_lvRv4) (YouTube)
8. Computerphile, [TLS Handshake Explained](https://www.youtube.com/watch?v=86cQJ0MMses) (YouTube)

[Back to contents](#contents)
