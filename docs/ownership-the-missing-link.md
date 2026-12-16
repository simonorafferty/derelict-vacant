# Ownership: the missing link in tackling dereliction

## The occupancy trap

Most policy proposals for tackling vacancy and dereliction in Ireland focus on *occupancy* — who lives in a building, or whether anyone does. The instinct is understandable: empty buildings are visible, countable and politically legible. But dereliction is not an occupancy problem. A derelict building is, by definition, unoccupied. Knowing that it is empty tells you nothing you couldn't determine by looking at it.

Dereliction is an **ownership problem**. Every enforcement mechanism available under Irish law — the Derelict Sites Act 1990, the proposed Derelict Property Tax, compulsory purchase — acts not on a building but on a *person*. To serve a notice, levy a charge or initiate a CPO, the State must identify the legal owner and deliver process to them. That step — find the owner, serve them — is where enforcement has always failed.

Councils have managed to register about **1,900 properties** on statutory Derelict Sites Registers in 2023 against about **19,100 derelict buildings** (GeoDirectory, June 2026). The gap is not, in the main, a failure of will or resources. It is a failure of **ownership data**.

---

## What Tailte Éireann holds — and where it runs out

The Land Register, maintained by Tailte Éireann and publicly searchable via Landdirect.ie, records State-guaranteed title for most land in Ireland. For registered land, the folio names the registered owner, lists burdens (charges, rights of way, mortgages) and maps the boundary of the parcel. This is the ownership payload a council needs.

But the roughly 300,000 titles, mostly in Dublin and Cork, that remain outside the Land Register — held in the older Registry of Deeds, which records documents rather than guaranteeing title — does not yield a registered owner. And that unregistered residue is not a random sample of the housing stock. It skews heavily toward **old, long-held, never-transacted property** — precisely the category that produces the most persistent dereliction.

Even within the registered 90%, the Land Register has a structural weakness: there is **no obligation to keep the register current between transactions**. A folio can sit naming a deceased owner for decades, with an address for service that is twenty years out of date, until a sale forces re-registration. For a neglected property that nobody is actively managing, that correction may never come.

---

## The hard cases — why open ownership data does not solve them

Proposals to open ownership data further — publishing folio details more accessibly, enabling community groups to query owners — rest on an assumption that the information exists and is merely hidden. For the easy cases (a recently-sold, registered property with a living, traceable owner) that is true. For the hard cases, which are the *actual* cases that fill council worklists, the information either does not exist in usable form or points to a legal complexity that open access cannot resolve.

### 1. Untraceable owners

The folio names an owner; the address is years out of date. The owner may have emigrated, entered long-term care, or simply moved without notifying the registry. No update obligation means no current address. A public database republishing the folio address does not make the owner traceable — it makes a stale address more widely visible. Council case officers already have access to the folio; the problem is not access, it is currency.

### 2. Unadministered estates

The registered owner is deceased. Until a Grant of Probate or Letters of Administration are extracted and the title is transmitted or assented, there is no legal owner to serve. The estate may be unadministered because:

- the property is the only asset and has negative value after remediation costs
- there is family dispute about the estate
- the deceased had no close relatives and no one has taken out administration
- solicitors' costs make formal administration uneconomic

Opening the folio data does not conjure an administrator. It names a dead person. The enforcement pathway requires either a willing personal representative or an application to court to have an administrator appointed — a slow, expensive process that councils have neither the budget nor the legal capacity to pursue at scale.

### 3. Unregistered title

No folio exists. The property appears in GeoDirectory as a derelict building; it appears in no land register. Title may rest in a chain of unregistered deeds going back decades, held by a solicitor who may be retired or deceased, or simply lost. Identifying the legal owner requires a title investigation that is, in effect, conveyancing work — skilled, time-consuming and expensive. Open data cannot surface what was never recorded.

This is the category where the binding constraint is not information policy but **compulsory first registration** — a legislative requirement that all remaining unregistered titles be brought onto the Land Register, with public subsidy for the cost where necessary. Until that happens, this cohort is invisible to any data architecture.

### 4. Corporate and trust structures

The folio names a company, a receiver, a trustee, or a nominee. The **beneficial owner** — the person who actually controls the asset and captures the economic value — sits behind one or more layers of corporate structure. Ireland's Register of Beneficial Ownership (RBO) records the ultimate beneficial owners of companies, but it is not joined to property records, and public access is limited following the 2022 CJEU ruling (*WM and Sovim SA v Luxembourg Business Registers*) which found that unconditional public access to beneficial ownership registers breached the Charter of Fundamental Rights. Journalists and civil-society researchers can access the RBO on a legitimate-interest basis; general public querying cannot.

Opening the Land Register more widely only surfaces the legal owner — the company. It does not reach the person. And for the category of long-term institutionally held dereliction (receivers managing loan portfolios, investment structures with no incentive to develop), the beneficial-ownership layer is exactly where accountability needs to reach.

### 5. Absentee inheritors

The property passed by will or intestacy to one or more heirs, possibly multiple generations ago, who may be dispersed across Ireland, the UK, the US or Australia, may be unaware of the inheritance, may be in dispute with co-heirs, or may have inherited a building worth less than the cost of bringing it to a habitable standard. The folio may correctly name them. They are still, in practice, unreachable or unmotivated.

This is not an information problem. Open data that publishes the heir's name does not provide a mechanism to compel action or fund remediation. The policy tools that might work — compulsory purchase at a realistic price, community land trusts acquiring at cost, vacant property refurbishment grants reaching the actual owner — require institutional capacity and resources that are not substituted by data transparency.

---

## What open ownership data actually delivers

Being clear about what open data *can and cannot* do is not an argument against openness — it is an argument for precision about what problem openness solves.

Open and accessible Land Register data — the folio, the boundary map, the burdens — is genuinely valuable for:

- **Accountability journalism**: identifying patterns of institutional holding, tracking whether corporate owners are repeat offenders, mapping the geography of the ownership gap
- **Community advocacy**: establishing who owns a problematic site when that owner is in fact traceable and the folio is current
- **Policy analysis**: quantifying the share of dereliction held by different owner categories (individuals, companies, estates, unregistered) to target legislative reform
- **Due diligence**: enabling community land trusts, housing bodies and councils to assess sites for acquisition more efficiently

What it does not deliver is a mechanism to serve enforcement notice on a dead person, identify the individual behind a receiver's appointment, or compel an absentee heir in Boston to repair a building in Roscommon.

---

## The reforms that would actually move the needle

The ownership gap is not primarily closed by open data. It is closed by:

1. **Compulsory first registration** of the unregistered residue, with public subsidy where titles are low-value — removing the category of property invisible to any register
2. **Triggered re-registration** on death, linked to probate events — keeping folios current without requiring a transaction to force the update
3. **Joining the RBO to property records** for enforcement purposes, under a statutory gateway, so that the beneficial owner behind a corporate folio is visible to councils and Revenue acting under named legal powers
4. **Adequate legal capacity in councils** to pursue the hard cases through court — appointment of administrators, title investigation, CPO — rather than abandoning them to the worklist backlog
5. **A charge-on-folio mechanism** that registers unpaid dereliction levies and tax as burdens surviving any future sale, so that evasion merely defers rather than extinguishes liability

None of these is a data-access reform. All of them require primary legislation, institutional capacity and, in some cases, public expenditure. The data model described in the Property Data Exchange concept can surface the hard cases, prioritise them, and route them to the right body — but it cannot resolve them. The resolution requires political will and resources that open ownership data, however well-designed, cannot substitute.

---

*Part of the Property Data Exchange concept series. Companion documents cover the federated data model, the rolling 12-month vacancy classifier, consumer needs (CPO, tax collection, planning, due process), and the risks of public access to occupancy data.*
