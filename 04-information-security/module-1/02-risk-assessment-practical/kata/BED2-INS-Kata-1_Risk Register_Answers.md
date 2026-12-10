# BED 2 Information Security - Kata 1 - Answers

> One worked entry for each scenario. Your ratings, owners and controls can differ from these and still be right, as long as you can explain them. What should match is how the pieces fit: the threat is what acts, the vulnerability is the weakness it uses, each control lowers the likelihood or the impact, and the residual risk is read off the matrix again.

## The entries

Every audit frequency follows the organisation's policy in the kata: every six months for a medium residual risk, and once a year for a low one.

### 1. The accounting firm's inbox

| Field | R1 |
|---|---|
| Asset | Staff email accounts, and the client financial data they give access to |
| Threat | Attackers sending emails that pretend to be from the bank, to steal staff login details (**phishing**) |
| Threat type | Intentional |
| Vulnerability | Staff have never been trained to recognise or report phishing emails |
| Vulnerability type | Human factor |
| Likelihood | High |
| Impact | High (attackers could log in as staff and reach client accounts) |
| Risk level | High |
| Owner | Office manager |
| Treatment | Reduce |
| Controls | Phishing awareness training with an easy way to report suspicious emails; anti-spoofing controls (SPF, DKIM and DMARC) on the firm's email domain |
| Residual risk | Medium (medium likelihood, high impact) |
| Decision | Within tolerance |
| Audit frequency | Every six months |
| References | NCSC, [Phishing attacks: defending your organisation](https://www.ncsc.gov.uk/guidance/phishing); CISA, [Recognize and Report Phishing](https://www.cisa.gov/secure-our-world/recognize-and-report-phishing) |

The likelihood is high because the emails are already arriving. Training doesn't bring it down to low, because the NCSC points out that defences put "too much emphasis on users being able to spot phishing emails". That's why the entry adds a technical control as well.

### 2. The webshop's repository

| Field | R2 |
|---|---|
| Asset | The shop's account with the payment provider |
| Threat | Anyone who reads the public repository using the key to act as the shop |
| Threat type | Intentional |
| Vulnerability | A secret API key is hard-coded in a configuration file in a public repository |
| Vulnerability type | Human factor |
| Likelihood | High |
| Impact | High (someone else can make payment requests as the shop) |
| Risk level | High |
| Owner | Lead developer |
| Treatment | Reduce |
| Controls | Revoke the key and create a new one; keep secrets out of the code, in environment variables or a secrets manager; turn on GitHub secret scanning |
| Residual risk | Medium (low likelihood, high impact) |
| Decision | Within tolerance |
| Audit frequency | Every six months |
| References | GitHub Docs, [Secret scanning](https://docs.github.com/en/code-security/secret-scanning/about-secret-scanning); OWASP, [Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) |

Deleting the key from the file isn't enough. It's still in the Git history, which is why GitHub says to "rotate the affected credential immediately".

### 3. The physiotherapy clinic's backups

| Field | R3 |
|---|---|
| Asset | The patient journals |
| Threat | A fire or water leak in the back room |
| Threat type | Natural |
| Vulnerability | The only backup sits next to the server, and nobody has ever tested restoring from it |
| Vulnerability type | Human factor |
| Likelihood | Low |
| Impact | High (the server and the backup would be lost together) |
| Risk level | Medium |
| Owner | Clinic manager |
| Treatment | Reduce |
| Controls | Keep a backup copy somewhere else, offsite or in the cloud, and not permanently connected; test a restore regularly |
| Residual risk | Low (low likelihood, medium impact) |
| Decision | Within tolerance |
| Audit frequency | Once a year |
| References | NCSC, [Small Business Guide](https://www.ncsc.gov.uk/files/NCSC_A5_Small_Business_Guide_v4_OCT20.pdf) (backing up your data); NCSC, [Offline backups in an online world](https://www.ncsc.gov.uk/blog-post/offline-backups-in-an-online-world) |

The risk starts at medium, which is already within tolerance, so accepting it would also be a valid answer. Reducing it is worth it here because the controls are cheap, and an untested backup might not work when it's needed.

### 4. The office door

| Field | R4 |
|---|---|
| Asset | The server cabinet and the data on it |
| Threat | An outsider walking in behind a member of staff (**tailgating**) |
| Threat type | Intentional |
| Vulnerability | Staff hold the door open, visitors aren't signed in, and the server room is unlocked |
| Vulnerability type | Human factor |
| Likelihood | Medium |
| Impact | High (someone could take or tamper with the servers) |
| Risk level | High |
| Owner | Office manager |
| Treatment | Reduce |
| Controls | Lock the server room, with access for IT staff only; sign visitors in and escort them; remind staff not to let people in behind them |
| Residual risk | Medium (low likelihood, high impact) |
| Decision | Within tolerance |
| Audit frequency | Every six months |
| References | CISA, [Physical Security Considerations for Healthcare and Public Health Facilities](https://www.cisa.gov/sites/default/files/2025-07/Physical-Security-Considerations-for-Healthcare-Facilities_508_20250722.pdf); NIST, [SP 800-171 Rev. 3](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-171r3.pdf) (physical access, visitor escort) |

### 5. The accounts nobody closed

| Field | R5 |
|---|---|
| Asset | The case files about residents on the shared drives |
| Threat | A former employee logging in and reading or copying case files |
| Threat type | Intentional |
| Vulnerability | There's no routine for removing accounts when someone leaves |
| Vulnerability type | Human factor |
| Likelihood | Medium |
| Impact | High (personal information about residents) |
| Risk level | High |
| Owner | IT manager |
| Treatment | Reduce |
| Controls | Disable the accounts of everyone who has already left; from now on, HR tells IT when someone is leaving, and IT disables their accounts on their last day; check the list of accounts against the staff list at every audit |
| Residual risk | Medium (low likelihood, high impact) |
| Decision | Within tolerance |
| Audit frequency | Every six months |
| References | NCSC, [Identity and access management](https://www.ncsc.gov.uk/collection/10-steps/identity-and-access-management) |

The NCSC calls the routine a **joiners, movers and leavers** process: accounts are created when someone starts, changed when they move to a new role, and removed when they leave.

### 6. The search box

| Field | R6 |
|---|---|
| Asset | The customer database: names, addresses and booking history |
| Threat | An attacker typing SQL into the search box to run their own queries (**SQL injection**) |
| Threat type | Intentional |
| Vulnerability | The user's input is joined straight into the SQL query string |
| Vulnerability type | Flaw |
| Likelihood | High |
| Impact | High (the whole customer database could be read or changed) |
| Risk level | High |
| Owner | Lead developer |
| Treatment | Reduce |
| Controls | Parameterised queries; give the search a database user that can only read the cabins table |
| Residual risk | Medium (low likelihood, high impact) |
| Decision | Within tolerance |
| Audit frequency | Every six months |
| References | OWASP, [SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection); OWASP, [SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) |

Escaping the input yourself is not a good control. The OWASP cheat sheet calls manual escaping "error-prone" and "strongly discouraged".

### 7. The ticket platform in one place

| Field | R7 |
|---|---|
| Asset | The ticket platform and its database |
| Threat | An outage in the datacentre, such as a power cut, a fire or a flood |
| Threat type | Natural |
| Vulnerability | Everything runs in one availability zone, and the database has no copy anywhere else |
| Vulnerability type | Flaw |
| Likelihood | Low |
| Impact | High (no sales during an outage, and the database could be lost) |
| Risk level | Medium |
| Owner | CTO |
| Treatment | Reduce |
| Controls | Run the web servers and database across several availability zones; keep geo-redundant backups of the database in a second region |
| Residual risk | Low (low likelihood, medium impact) |
| Decision | Within tolerance |
| Audit frequency | Once a year |
| References | Microsoft Learn, [What are Azure availability zones?](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview); Microsoft Learn, [Data redundancy - Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) |

The vulnerability is a flaw because it was built in through the design: nobody planned for a zone going down. The thousands of buyers aren't the threat. They're the reason an outage during a release would hurt so much.

### 8. The laptops on the move

| Field | R8 |
|---|---|
| Asset | The drawings and contracts on the laptops |
| Threat | A laptop being lost or left behind on a train or in a café |
| Threat type | Unintentional |
| Vulnerability | The laptops are protected only by a short PIN, and the disks are not encrypted |
| Vulnerability type | Human factor |
| Likelihood | Medium |
| Impact | High (whoever finds it can read client contracts and drawings) |
| Risk level | High |
| Owner | IT manager |
| Treatment | Reduce |
| Controls | Full disk encryption, such as BitLocker; a longer PIN or password |
| Residual risk | Low (medium likelihood, low impact) |
| Decision | Within tolerance |
| Audit frequency | Once a year |
| References | Microsoft Learn, [BitLocker device encryption](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/) |

Encryption doesn't make a laptop any less likely to be lost, so the likelihood stays at medium. What it changes is the impact, because whoever finds the laptop can't read the disk.

### 9. The school website

| Field | R9 |
|---|---|
| Asset | The school website and the parent portal on the same server |
| Threat | Attackers using the published weakness in the calendar plugin |
| Threat type | Intentional |
| Vulnerability | The plugin hasn't been updated for two years, and its weakness is publicly described |
| Vulnerability type | Flaw |
| Likelihood | High |
| Impact | High (the parent portal is on the same server) |
| Risk level | High |
| Owner | School IT coordinator |
| Treatment | Reduce |
| Controls | Update the plugin, or delete it if it isn't used; keep plugins updated from now on; move the parent portal to its own server |
| Residual risk | Low (low likelihood, medium impact) |
| Decision | Within tolerance |
| Audit frequency | Once a year |
| References | WordPress Developer Resources, [Hardening WordPress](https://developer.wordpress.org/advanced-administration/security/hardening/) |

Updating the plugin lowers the likelihood. Moving the parent portal lowers the impact, because a website break-in no longer reaches it.

### 10. Free tools from anywhere

| Field | R10 |
|---|---|
| Asset | The staff PCs and the delivery records on the shared drive |
| Threat | **Malware** hidden inside a free tool downloaded from an untrustworthy site |
| Threat type | Intentional |
| Vulnerability | Every employee has administrator rights and can install anything from anywhere |
| Vulnerability type | Human factor |
| Likelihood | High |
| Impact | High (malware with administrator rights can reach the shared drive) |
| Risk level | High |
| Owner | IT manager |
| Treatment | Reduce |
| Controls | Remove administrator rights from everyday accounts; allow only approved software to be installed |
| Residual risk | Medium (low likelihood, high impact) |
| Decision | Within tolerance |
| Audit frequency | Every six months |
| References | NCSC, [Small Business Guide](https://www.ncsc.gov.uk/files/NCSC_A5_Small_Business_Guide_v4_OCT20.pdf) (protecting your organisation from malware); NCSC, [Phishing attacks: defending your organisation](https://www.ncsc.gov.uk/guidance/phishing) |

## Reflection

**Which names did your research turn up?** Phishing (1), hard-coded or leaked secrets (2), tailgating, also called piggybacking (4), SQL injection (6) and malware (10). You may also have found ransomware for 3 or 10, and unpatched or known vulnerabilities for 9. You'll meet these properly in the lesson on attacks.

**Do most of the controls lower the likelihood, or the impact?** Most of them lower the likelihood: they close the vulnerability, or make it harder to use. The ones that lower the impact are the ones that limit what's lost if it happens anyway: encrypting the laptops (8), keeping a backup somewhere else (3), spreading across availability zones (7) and moving the parent portal (9).

**Is there one you'd want audited more often than the policy says?** Any answer with a reason is a good one. A common choice is an entry where the control depends on people keeping up a routine, such as removing leavers' accounts (5) or reporting phishing (1). A technical control like parameterised queries stays in place once it's written, but a routine can quietly stop being followed.
