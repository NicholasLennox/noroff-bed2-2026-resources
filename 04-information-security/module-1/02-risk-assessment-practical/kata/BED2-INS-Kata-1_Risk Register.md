# BED 2 Information Security - Kata 1

## Intro

This kata is about writing entries for a risk register. You pick scenarios from a pool of ten, and for each one you identify the risk, rate it on the risk assessment matrix, research how to treat it, and record the result as a risk register entry.

The scenarios are short on purpose. Each one describes a situation, but not what the threat is called or how to fix it, so you'll have to research that part. Use Google, an AI or anything else that helps you understand the problem. Every entry still needs at least one real source in its **References** field: a page you have opened yourself, such as official documentation, a standard, or a security organisation's guidance. If an AI gives you an answer, follow the source it cites and list that page, not the AI.

Use the [Risk Assessment lecture](../../01-risk-assessment/lecture.md) for the terms and the matrix.

You do **at least five** of the ten scenarios. If you have time, do all ten.

First you write one complete entry. Then you write the rest the same way.

## The risk register entry

Each entry has these fields. An empty copy of the entry is at the bottom of this page.

| Field | What goes in it |
|---|---|
| ID | `R1`, `R2` and so on, in the order you write them |
| Asset | What you want to protect |
| Threat | What could cause harm |
| Threat type | Natural, unintentional or intentional |
| Vulnerability | The weakness the threat can exploit |
| Vulnerability type | Flaw, feature or human factor |
| Likelihood | Low, medium or high |
| Impact | Low, medium or high, with a few words on what the harm would be |
| Risk level | Read off the matrix below |
| Owner | The role responsible for managing this risk |
| Treatment | Reduce, avoid, transfer or accept |
| Controls | What you would put in place, if anything |
| Residual risk | The risk level after the controls, with its likelihood and impact |
| Decision | Whether the residual risk is within tolerance |
| Audit frequency | How often internal audit should check that the controls are still in place and the ratings still hold |
| References | The title and link of every source you used |

The risk level comes from this matrix, with likelihood in the rows and impact in the columns:

| Likelihood | Low impact | Medium impact | High impact |
|---|---|---|---|
| **High** | Medium | High | High |
| **Medium** | Low | Medium | High |
| **Low** | Low | Low | Medium |

For this kata, assume the board has set its risk tolerance so that a residual risk of **medium or lower** is acceptable.

Neither NIST nor the UK's National Cyber Security Centre (NCSC) gives a fixed number for how often to audit. NIST's [Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) (SP 800-30, Task 4-2) leaves the frequency to the organisation, based on "the current level of risk". The NCSC's [Risk management](https://www.ncsc.gov.uk/collection/10-steps/risk-management) guidance says to "regularly review your risks" and to "revisit your risk assessments when something significant changes".

For this kata, the organisation audits each entry according to its residual risk:

| Residual risk | Audit frequency |
|---|---|
| High | Every three months |
| Medium | Every six months |
| Low | Once a year |

Every entry is also audited again after any significant change. A high residual risk is above the board's tolerance, so it can only stay on the register if the board signs it off explicitly.

## The scenarios

### 1. The accounting firm's inbox

Berg Regnskap is an accounting firm with twelve staff. Over the last month, several of them have received emails that look like they come from the firm's bank. The emails say there's a problem with the account and ask them to log in through a link. Staff have never had any training on emails like this.

### 2. The webshop's repository

A small webshop takes payments through an online payment provider, using a secret API key. One of the developers keeps the shop's code in a public GitHub repository, and the API key is written directly in one of the configuration files.

### 3. The physiotherapy clinic's backups

A physiotherapy clinic runs its patient journal system on a server in a back room. Every night, a backup is copied to an external disk that sits on the shelf next to the server. Nobody has ever tried restoring from the backup.

### 4. The office door

An engineering company's office is on the third floor of a shared building. The door needs a key card, but staff routinely hold it open for whoever is walking in behind them, and visitors are not signed in. The company's server cabinet is in an unlocked room on the same floor.

### 5. The accounts nobody closed

A municipality's IT department creates accounts for new employees, but there's no routine for removing them. Several people who left over the last year can still log in to the shared drives, which hold case files about residents.

### 6. The search box

A booking site for holiday cabins has a search box for cabin names. The developer builds the SQL query by joining whatever the user types straight into the query string, and the query runs against the same database that stores customers' names, addresses and booking history.

### 7. The ticket platform in one place

A start-up sells concert tickets online. Its web servers and database all run in a single Azure region, in a single availability zone, and the database has no copy anywhere else. Ticket releases for big concerts bring thousands of buyers at once.

### 8. The laptops on the move

The staff at an architecture firm often work from cafés, trains and clients' offices. Their laptops hold drawings and contracts for current projects. The laptops are protected only by a short PIN, and the disks are not encrypted.

### 9. The school website

A secondary school runs its website on WordPress, with a calendar plugin that hasn't been updated in two years. The plugin's developer has since published a security update, and a description of the problem it fixes is public. The website and the school's parent portal share the same server.

### 10. Free tools from anywhere

At a logistics company, every employee has administrator rights on their own PC, so they can install anything they want. Staff regularly download free PDF converters and screen recorders from whichever site comes up first in a search. The PCs are connected to a shared drive with all the company's delivery records.

## Stage 1: Your first entry

**Goal:** one complete risk register entry, with references.

1. Pick one scenario.
2. Fill in the asset, the threat and the vulnerability, with the type of each. If what happens in the scenario has a name of its own, research it and use it.
3. Rate the likelihood and the impact, and read the risk level off the matrix.
4. Choose an owner. Think about which role in an organisation like this would actually be responsible for it.
5. Research how this kind of risk is usually treated. Choose a treatment, and list the controls you would put in place.
6. Rate the likelihood and the impact again with your controls in place, and read the residual risk off the matrix.
7. **Check:** compare your residual risk with the board's tolerance, and fill in the decision. If it is above medium, go back to step 5 and find another control or a different treatment.
8. Fill in the audit frequency for your residual risk.
9. Fill in the references, with every source you used for this entry.

## Stage 2: The rest of the register

**Goal:** at least five entries in total, each with its own references.

1. Write entries for at least four more scenarios, the same way as your first.
2. **Check:** go through every entry and confirm the references field has at least one source you opened yourself.
3. If you have time, do the remaining scenarios too.

### Reflection

- Several scenarios describe something that has its own name, even though the scenario never says what it is. Which names did your research turn up?
- Look at the controls across all your entries. Do most of them lower the likelihood, or the impact?
- The audit frequency comes from the residual risk alone. Is there one entry you would want audited more often than that?

## Entry template

Copy this block once for each entry.

| Field | R |
|---|---|
| Asset | |
| Threat | |
| Threat type | |
| Vulnerability | |
| Vulnerability type | |
| Likelihood | |
| Impact | |
| Risk level | |
| Owner | |
| Treatment | |
| Controls | |
| Residual risk | |
| Decision | |
| Audit frequency | |
| References | |
