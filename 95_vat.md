# VAT Handling for German SaaS Companies

## Table of Contents
1. [EU VAT Rules for Digital Products](#eu-vat-rules-for-digital-products)
2. [SaaS Classification under VAT](#saas-classification-under-vat)
3. [OSS Registration](#oss-registration)
4. [Reverse Charge Mechanism](#reverse-charge-mechanism)
5. [German VAT Specifics](#german-vat-specifics)
6. [Compliance Requirements](#compliance-requirements)
7. [Compliance Tools](#compliance-tools)

---

## EU VAT Rules for Digital Products

### Legal Framework
- **EU Directive 2006/112/EC**: Core VAT directive governing digital services
- **EU Directive 2011/61/EU**: MOSS (Mini One Stop Shop) predecessor
- **Regulation (EU) 2017/2459**: Extended MOSS to OSS from 2021

### Key Principles
- VAT is charged based on **customer location** (not supplier location)
- Digital services supplied to EU consumers are subject to VAT in the customer's country
- B2C (Business-to-Consumer) sales require VAT collection at customer's country rate
- B2B (Business-to-Business) sales often rely on reverse charge mechanism

---

## SaaS Classification under VAT

### What Constitutes a Digital Service
SaaS is classified as an **electronic service** under EU VAT rules, which includes:
- Software-as-a-Service (SaaS) applications
- Cloud computing services
- Online platforms and marketplaces
- Streaming services
- Digital content (e-books, music, video)
- Web hosting and domain services
- Online advertising

### Classification Criteria
Services are considered "electronic services" when:
1. Delivered automatically via the internet
2. Require minimal human intervention
3. Cannot be delivered without IT infrastructure

---

## OSS Registration

### One Stop Shop (OSS) Overview
The OSS is a free EU portal that allows businesses to:
- Register for VAT in **one EU country**
- Report and pay VAT for all EU sales
- Avoid registering in each country where customers are located

### When OSS is Required
A German SaaS company **must** use OSS (or register locally) when:
- Selling B2C digital services to EU customers
- Annual sales to EU B2C customers exceed **€10,000** threshold
- Below €10,000, may use simplified "Union Scheme" via OSS voluntarily

### Registration Process
1. Register via German Federal Central Tax Office (BZSt)
2. Obtain OSS VAT number (DE + 13 digits)
3. File quarterly OSS returns
4. Pay VAT to German tax authorities
5. Germany distributes VAT to respective EU countries

### OSS Schemes
| Scheme | Applies To | Threshold |
|--------|------------|-----------|
| Union Scheme | EU businesses selling to EU consumers | €10,000 |
| Non-Union Scheme | Non-EU businesses selling to EU consumers | None |
| Import Scheme | Low-value goods (under €150) | None |

### Deadlines
- **Quarterly returns**: Due 1 month after quarter end (April 30, July 31, Oct 31, Jan 31)
- **Annual declarations**: Due by January 31 for previous year
- **Payments**: Must accompany return

---

## Reverse Charge Mechanism

### How It Works
The **reverse charge** transfers VAT reporting obligation to the buyer:
- Supplier does NOT charge VAT
- Customer self-assesses VAT and claims input tax simultaneously
- Customer accounts for both output and input VAT (net zero effect)

### When Applied (B2B)
Reverse charge applies when:
1. Supplier is in EU, customer is VAT registered in another EU country
2. Customer provides valid VAT number
3. Service is not exempt under special provisions

### SaaS Specific Rules
- **B2B within Germany**: Reverse charge typically applies for VAT-registered businesses
- **B2B cross-border within EU**: Reverse charge applies
- **B2C**: Customer location determines VAT rate, no reverse charge
- **B2B outside EU**: Generally outside scope of EU VAT

### Verification
Always verify customer's VAT number via:
- **VIES (VAT Information Exchange System)**: https://ec.europa.eu/taxation_customs/vies/
- Keep records of verification date and VAT number provided

### Documentation Requirements
- Customer VAT number
- Evidence of business status
- VIES verification confirmation
- Contract details
- Invoice without VAT (注明: "Reverse charge applies")

---

## German VAT Specifics

### German VAT Rates (2024)
| Rate Type | Rate | Applied To |
|-----------|------|------------|
| Standard | 19% | Most digital services |
| Reduced | 7% | Rarely applicable to digital services |
| Zero | 0% | Specific exemptions |

### Registration Thresholds by Country
| Country | B2C Threshold |
|---------|---------------|
| Germany | N/A (OSS mandatory above €0 for EU-wide) |
| Austria | €10,000 |
| France | €10,000 |
| Italy | €10,000 |
| Spain | €10,000 |
| Netherlands | €10,000 |
| All EU | €10,000 (OSS triggers) |

### German Specific Requirements
1. **Invoices**: Must comply with German invoicing rules (§ 14 UStG)
2. **Record retention**: 10 years for business records
3. **Tax number format**: DE + 9 digits (Steuernummer) or VAT ID (USt-IdNr.)
4. **Financial accounting**: Must maintain proper books

### Input VAT Deduction
German SaaS companies can generally deduct input VAT on:
- Cloud infrastructure costs
- Software licenses for business use
- Professional services
- Office equipment and supplies

---

## Compliance Requirements

### Invoicing Requirements
For VAT-compliant invoices:
- Supplier name and address
- Supplier VAT number
- Customer name and address
- Sequential invoice number
- Date of supply (or invoice date)
- Description of services
- Net amount per rate
- VAT rate and amount (or "reverse charge")
- Gross amount
- Currency (EUR preferred)

### Record Keeping
Required records:
- All sales invoices (10 years in Germany)
- Purchase invoices with input VAT
- Contracts with customers
- Evidence of customer location
- VIES verification records
- Bank statements
- OSS returns and confirmations

### Customer Location Evidence
Document one of the following:
1. Billing address
2. Customer's IP address
3. Bank location
4. SIM card country
5. Business registration address
6. Country code in phone number

### Reporting Obligations
| Return Type | Frequency | Deadline |
|-------------|-----------|----------|
| OSS Return | Quarterly | 1 month after quarter |
| Annual OSS Summary | Yearly | January 31 |
| German VAT Return | Quarterly/Monthly | varies by size |
| Intrastat | Monthly | 10th of following month |

---

## Compliance Tools

### Tax Automation Platforms

#### 1. **Avalara**
- VAT calculation and compliance
- Global coverage
- Integrates with major ERP/CRM systems
- Website: avalara.com

#### 2. **Vertex**
- Enterprise VAT solutions
- Strong EU coverage
- SAP/Oracle integrations
- Website: vertexinc.com

#### 3. **TaxJar**
- US-focused with EU capabilities
- Automated filing
- API-first approach
- Website: taxjar.com

#### 4. **Quaderno**
- European-focused
- Real-time VAT calculation
- Automated receipts/invoices
- Website: quaderno.io

#### 5. **Moss (by Vertex/Soda)**
- Specialized for OSS
- Automated quarterly returns
- Website: mossoss.com

#### 6. **Numeral**
- EU VAT compliance
- Automated reporting
- Multi-country support
- Website: numeral.io

#### 7. **Sova Tax**
- German-focused
- Full-service VAT handling
- Website: sova.de

### Accounting Software with VAT Support

| Software | VAT Features | Best For |
|----------|--------------|----------|
| **DATEV** | Full German VAT compliance | German accountants |
| **Lexoffice** | Basic German VAT | Small German businesses |
| **SevDesk** | German VAT | Freelancers/SMEs |
| **FiBu** | Standard German VAT | SMEs |
| **SAP Business One** | Enterprise VAT | Large enterprises |
| **Microsoft Dynamics 365** | Global VAT | Enterprise |

### ERP Integrations
Most major ERPs have VAT compliance modules:
- **SAP**: Built-in VAT reporting, country-specific versions
- **Oracle NetSuite**: Global VAT management
- **Microsoft Dynamics**: VAT calculation engine
- **Odoo**: Community VAT apps available

### Government Portals

| Country | Portal | Purpose |
|---------|--------|---------|
| Germany | **BZStOnline** | OSS registration and returns |
| Germany | **Elster** | German VAT returns |
| EU | **VIES** | VAT number verification |
| EU | **OSS Portal** | One Stop Shop filing |

---

## Practical Checklist for German SaaS Companies

### Startup Phase
- [ ] Determine if OSS registration is required
- [ ] Register for OSS via BZSt (if selling B2C to EU)
- [ ] Set up VAT-compliant invoicing system
- [ ] Implement customer location verification
- [ ] Configure tax calculation in payment processing

### Ongoing Compliance
- [ ] Verify customer VAT numbers (VIES) for B2B
- [ ] Apply correct VAT rates based on customer country
- [ ] File OSS returns quarterly
- [ ] Maintain proper documentation
- [ ] Monitor €10,000 threshold for OSS scheme changes
- [ ] Update systems for EU VAT rate changes (January 1 each year)

### Annual Tasks
- [ ] Review OSS scheme eligibility
- [ ] Update customer documentation
- [ ] Verify all VAT numbers still valid
- [ ] Prepare for any regulatory changes
- [ ] Annual reconciliation of VAT accounts

---

## Penalties for Non-Compliance

| Violation | Potential Penalty |
|-----------|-------------------|
| Failure to register | Up to €5,000 fine per country |
| Late OSS return | Interest on unpaid VAT |
| Incorrect VAT rate | Back taxes + interest |
| Failure to collect VAT | Assessment + penalties |
| Missing invoices | Fines up to €5,000 |

---

## Key Resources

### Official EU Sources
- **EU VAT Portal**: https://taxation-customs.ec.europa.eu
- **OSS Information**: https://ec.europa.eu/taxation_customs/business/vat/one-stop-shop-oss_en
- **VIES System**: https://ec.europa.eu/taxation_customs/vies/

### German Authorities
- **Federal Central Tax Office (BZSt)**: https://www.bzst.de
- **Elster Portal**: https://www.elster.de
- **Federal Finance Ministry**: https://www.bundesfinanzministerium.de

### Legal References
- **Umsatzsteuergesetz (UStG)**: German VAT Act
- **EU Directive 2006/112/EC**: Principal VAT Directive
- **Regulation 282/2011**: Implementing provisions for electronic services

---

*Document compiled for informational purposes. Consult with a German tax advisor (Steuerberater) for specific advice.*
