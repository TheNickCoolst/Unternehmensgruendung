# Open Source Business Models

## Overview

Open source software has evolved from a development philosophy into a viable business model. Companies that successfully navigate open source have developed various strategies to monetize their contributions while maintaining community trust.

---

## 1. GitHub Sponsors & Crowdfunding

### Description
GitHub Sponsors allows developers to receive funding from individuals and organizations who appreciate their open source work. This model relies on community support and patronage.

### How It Works
- Developers create sponsor profiles on GitHub Sponsors
- Companies or individuals sponsor projects monthly or per-issue
- Sponsors may receive benefits like early access, badges, or swag

### Examples
- **Redis**: Redis Labs (now Redis Inc.) has utilized community sponsorship alongside other models
- **Node.js**: Core contributors receive funding through the OpenJS Foundation
- **Vue.js**: Evan You receives sponsorship through GitHub Sponsors and Patreon
- **Python Software Foundation**: Receives corporate sponsorship and individual donations

### Pros
- Low barrier to entry
- Aligns developer incentives with community needs
- Transparent and community-driven

### Cons
- Unpredictable revenue
- Requires significant community visibility
- Competition for limited sponsor dollars

---

## 2. Open Core (Freemium)

### Description
The open core model provides the core functionality as open source while offering commercial extensions, additional features, or enterprise capabilities as proprietary add-ons.

### How It Works
- Community edition: Free, open source core product
- Enterprise edition: Paid proprietary extensions
- Typical add-ons: Advanced security, clustering, monitoring, support

### Examples

#### Redis
- **Open Source**: Redis core is AGPL licensed, free to use
- **Commercial**: Redis Enterprise adds:
  - Linear scaling
  - Active-active geo-distribution
  - Advanced backup/restore
  - Enterprise-grade security
  - 24/7 support

#### MongoDB
- **Open Source**: MongoDB Community Server (SSPL license)
- **Commercial**: MongoDB Enterprise Advanced includes:
  - Ops Manager (backup, monitoring)
  - BI Connector
  - Advanced security features
  - Support and training

#### Elastic (Elasticsearch/Kibana)
- **Open Source**: Apache 2.0 licensed core
- **Commercial**: Elastic Cloud and Enterprise subscriptions add:
  - Security (Shield)
  - Monitoring (Watcher)
  - Authentication integrations
  - Active clusters for high availability

#### Other Notable Examples
- **HashiCorp**: Terraform open source, Terraform Enterprise paid
- **GitLab**: Core open source, Ultimate paid tier
- **Zendesk**: Sunshine (open source), commercial extensions
- **Confluent**: Apache Kafka open source, Confluent Platform commercial

### Pros
- Community builds and tests core product
- Clear value proposition for enterprise features
- Generates revenue without fully proprietary lock-in

### Cons
- Tension between open source community and commercial interests
- Feature creep can complicate codebase
- "Open core" criticism: some argue it defeats open source purpose

---

## 3. Dual Licensing

### Description
Software is released under two different licenses: an open source license (like GPL) for open use, and a commercial/proprietary license for companies that want to embed it without complying with the open source terms.

### How It Works
- Open source license: Available under GPL/MPL/etc.
- Commercial license: Allows proprietary use and integration
- Companies pay for the right to use without GPL copyleft obligations

### Examples

#### Redis (Historical)
- Originally AGPL for open source use
- Commercial license available for embedded use cases
- Many cloud providers (AWS, Google, Oracle) paid Redis for commercial licensing

#### MongoDB
- Server Side Public License (SSPL) for open source
- Commercial license for cloud service providers
- AWS, Atlas, and others require commercial agreements

#### MySQL
- GPL for open source
- Commercial license for proprietary/embedded use
- Sold by Oracle to companies needing proprietary usage

#### Qt (Digia/The Qt Company)
- GPL/LGPL for open source desktop/embedded use
- Commercial license for proprietary application development
- Required for mobile or closed-source embedded systems

#### Other Examples
- **PostgreSQL**: Some extensions have dual licensing (e.g., BDR)
- **SQLite**: Public domain with commercial licensing options
- **Qt**: As described above

### Pros
- Captures value from commercial users
- Maintains open source availability
- Generates revenue without full proprietary lock

### Cons
- License complexity can deter adoption
- Community fork risk (MySQL → MariaDB)
- Legal complexity in enforcement
- Cloud providers may create compatibility concerns

---

## 4. Support Contracts & Services

### Description
The software is genuinely open source (permissive license), and the company generates revenue through support contracts, consulting, training, and professional services.

### How It Works
- Core product: Fully open source, permissive license (MIT, Apache 2.0, BSD)
- Revenue: Paid support tiers, consulting, training
- Often combined with cloud hosting (managed services)

### Examples

#### Red Hat (IBM)
- **Products**: RHEL, OpenShift built on open source
- **Model**: Subscriptions for enterprise Linux and container platform
- **Includes**: Support, updates, certification, documentation
- **Value**: Enterprise-grade reliability and support

#### MongoDB (Atlas + Enterprise)
- **Open Source**: Community server available
- **MongoDB Atlas**: Fully managed cloud database (SaaS)
- **Enterprise**: On-prem subscription with support
- **Revenue**: ~75%+ from cloud subscriptions

#### Elastic
- **Open Source**: Elasticsearch and Kibana free
- **Elastic Cloud**: Hosted service (AWS, Azure, GCP marketplaces)
- **Support Contracts**: Gold, Platinum, Enterprise tiers
- **Training**: Certified training programs

#### Other Examples
- **Canonical (Ubuntu)**: Support contracts for Ubuntu LTS
- **HashiCorp**: Support and Terraform Cloud subscriptions
- **Datadog**: Open source agents, hosted monitoring SaaS
- **Sentry**: Open source error tracking, cloud tiers

### Pros
- True open source commitment
- Predictable recurring revenue (subscriptions)
- Can scale through cloud services

### Cons
- Low margins on pure services
- Competition from cloud provider managed services
- Requires significant support infrastructure

---

## 5. Additional Hybrid Models

### Foundation-Based
Open source projects under foundations (Apache, Linux, OpenJS) that rely on member dues and corporate sponsorship:
- **Apache Software Foundation**: Member companies (Google, Microsoft, Amazon, etc.)
- **Linux Foundation**: Tizen, CloudFoundry, Kubernetes projects

### Marketplace/Platform
Software is free, revenue comes from marketplace commissions:
- **WordPress.com (Automattic)**: Hosting marketplace
- **Docker Hub**: Premium images and repositories

### Combined SaaS + Open Source
- **GitLab**: Open source CE, but GitLab.com SaaS is primary revenue
- **Mattermost**: Open source chat, Mattermost Cloud paid

---

## Revenue Comparison

| Model | Revenue Potential | Open Source Purity | Scalability |
|-------|------------------|-------------------|-------------|
| GitHub Sponsors | Low-Medium | High | Limited |
| Open Core | High | Medium | High |
| Dual Licensing | High | Medium | Medium |
| Support/Services | Medium | High | Medium |
| SaaS + Open Source | Very High | Medium-High | Very High |

---

## Key Considerations

### License Selection
- **Permissive** (MIT, Apache 2.0, BSD): Easier commercial adoption, harder to monetize
- **Copyleft** (GPL, AGPL, SSPL): Stronger monetization potential, adoption friction
- **Proprietary with open core**: Best revenue potential, community tension risk

### Cloud Provider Dynamics
Major cloud providers (AWS, Azure, GCP) increasingly offer managed open source services, creating both competition and distribution channels for open source companies.

### The "Redis Problem"
Redis changed its license in 2024 to prohibit cloud providers from offering Redis as a service without a commercial agreement, illustrating the tension between open source and cloud economics.

---

## References & Further Reading

1. GitHub Sponsors: https://github.com/sponsors
2. Redis Open Source Model: https://redis.com/redis-enterprise/
3. MongoDB Licensing: https://www.mongodb.com/community/licensing
4. Elastic License: https://www.elastic.co/licensing/
5. Red Hat Subscription Model: https://www.redhat.com/en/subscription
