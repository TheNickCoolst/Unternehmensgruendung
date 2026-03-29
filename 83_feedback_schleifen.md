# Customer Feedback Loops System

## Overview

A customer feedback loop is a systematic process that collects, analyzes, and acts on customer input to improve products, services, and overall customer experience. This creates a continuous cycle: collect feedback → analyze → prioritize → implement → communicate changes → collect feedback again.

---

## 1. User Interviews

### Purpose
Qualitative deep-dive into customer needs, pain points, behaviors, and motivations.

### Types

| Type | Duration | Participants | Best For |
|------|----------|--------------|----------|
| **Discovery** | 30-45 min | 5-10 | Understanding problems, finding product-market fit |
| **Usability** | 30-60 min | 5-8 | Testing prototypes, identifying UX issues |
| **Exit Interviews** | 20-30 min | All churned | Understanding why customers leave |
| **Continuous** | 15-20 min | Rotating | Ongoing insights, relationship building |

### Interview Process

**Preparation**
- Define research objectives (1-2 questions max per session)
- Create discussion guide with open-ended questions
- Recruit participants matching target persona
- Obtain consent for recording

**During Interview**
- Start with rapport-building questions
- Use 5 Whys technique to dig deeper
- Avoid leading questions
- Take notes and record (with permission)
- Ask "Can you tell me more about that?" frequently

**Post-Interview**
- Transcribe recordings within 24 hours
- Code responses by theme
- Create affinity maps
- Share insights with team

### Interview Questions Framework

```
Opening: "Tell me about yourself and your role..."
Problem: "What challenges do you face when [task]?"
Current Solution: "How do you currently solve this?"
Pain Scale: "On a scale of 1-10, how frustrating is [issue]?"
Jobs to Be Done: "When you [action], what are you trying to achieve?"
Feature Validation: "If we built [feature], would you use it?"
Closing: "Is there anything else you'd like to share?"
```

### Tools
- **Scheduling**: Calendly, Chili Piper
- **Video Calls**: Zoom, Google Meet
- **Recording**: Otter.ai, Grain
- **Analysis**: Dovetail, Notion, Miro

---

## 2. NPS Surveys (Net Promoter Score)

### Purpose
Measure customer loyalty and predict business growth. Simple metric tracked over time.

### Implementation

**Survey Question**
> "How likely are you to recommend [product] to a friend or colleague?"
> Scale: 0 (Not at all likely) to 10 (Extremely likely)

**Classification**
- **Promoters** (9-10): Loyal enthusiasts who drive growth
- **Passives** (7-8): Satisfied but unenthusiastic, vulnerable to competitors
- **Detractors** (0-6): Unhappy customers who can damage brand

**Calculation**
```
NPS = % Promoters - % Detractors
Range: -100 to +100
```

### Survey Timing

| Touchpoint | When | Question Addition |
|------------|------|-------------------|
| Onboarding | Day 7 | + "Was onboarding easy?" |
| Post-Purchase | 24-48h after | + "Why did you choose us?" |
| Quarterly | Every 90 days | + "What should we improve?" |
| Annual | Yearly | Full relationship survey |
| Churn | At cancellation | + "What could we have done?" |

### Best Practices
- Keep it short (1-3 questions max)
- Follow up with open-ended "Why?" for extreme scores
- Close the loop with detractors (offer to solve their problem)
- Track NPS trends monthly, not daily
- Segment by customer type, industry, plan tier

### Tools
- **Embedded**: Delighted, Wootric, AskNicely
- **Email**: Typeform, SurveyMonkey
- **Integration**: Intercom, Zendesk, HubSpot

---

## 3. Feature Request Management

### Purpose
Systematically capture, organize, track, and prioritize product improvement ideas from customers.

### Request Capture Channels
- In-app feedback button
- Dedicated email (features@company.com)
- Public/private roadmap (Canny, ProductBoard)
- Support tickets flagged as feature request
- Interview notes
- Social media monitoring

### Feature Request Template

```
Title: [Clear, concise description]
Description: [What it is, why it matters]
Requested By: [Customer name/company]
Requested Count: [How many requested]
Revenue Signal: [Account tier, MRR]
Problem Statement: [What pain it solves]
Use Case: [Specific scenario]
Priority Score: [Calculated or assigned]
Status: [Under review, Planned, In progress, Shipped, Declined]
Last Updated: [Date]
```

### Status Workflow

```
Submitted → Under Review → Accepted → Planned → In Development → Shipped
                ↓
            Declined (with explanation)
```

### Communication
- Public roadmap so customers see their requests
- Upvote system for request prioritization
- Notify requesters when status changes
- Announce shipped features to all who requested

### Tools
- **Roadmap**: ProductBoard, Canny, UserVoice, Aha!
- **Helpdesk**: Zendesk, Freshdesk (with tags)
- **CRM**: HubSpot, Salesforce (log feature requests)

---

## 4. Bug Reporting

### Purpose
Capture, track, and resolve product issues efficiently while maintaining customer trust.

### Bug Report Template

```
Bug ID: [Auto-generated]
Title: [What + Where + When]
Severity: [P0-P4]
Priority: [Critical, High, Medium, Low]
Environment: [Browser, OS, App version]
Reported By: [Customer info]
Reported Date: [Date]
Description: [Detailed steps to reproduce]
Expected Behavior: [What should happen]
Actual Behavior: [What happens instead]
Screenshots/Video: [Attachments]
Frequency: [Always, Intermittent, Once]
Workaround: [If known]
Status: [New, Confirmed, In Progress, Fixed, Closed]
Fixed In Version: [Version number]
```

### Severity Levels

| Level | Definition | Response Time | Example |
|-------|------------|---------------|---------|
| **P0/Critical** | Service down, data loss | 1 hour | Login broken for all users |
| **P1/High** | Major feature broken | 4 hours | Checkout not working |
| **P2/Medium** | Feature partially working | 24 hours | Export to PDF broken |
| **P3/Low** | Minor issue, workaround exists | 72 hours | Button misaligned |
| **P4/Cosmetic** | UI issues, typos | Next sprint | Color off on mobile |

### Bug Reporting Channels
- In-app "Report Issue" button
- Dedicated email (bugs@company.com)
- Support ticketing system
- Community forum
- GitHub issues (for developer communities)

### Customer Communication
- Acknowledge receipt immediately
- Provide ticket number for tracking
- Set expectations on resolution timeline
- Notify when fixed and deployed
- Consider small credit/compensation for major bugs

### Tools
- **Issue Tracking**: Jira, Linear, GitHub Issues, Shortcut
- **Bug Tracking**: Bugsnag, Sentry, Instabug (mobile)
- **Support**: Zendesk, Freshdesk, Intercom

---

## 5. Feedback Prioritization

### Frameworks

#### RICE Score
```
Score = (Reach × Impact × Confidence) / Effort

Reach: How many users affected per quarter?
Impact: How much does it improve metrics? (0.25 = minimal, 1 = massive)
Confidence: How sure are you? (50% = low, 100% = high)
Effort: Person-weeks to implement
```

#### ICE Score (Simpler)
```
Score = Impact × Confidence × Ease

Impact: 1-10 scale
Confidence: 1-10 scale
Ease: 1-10 scale (higher = easier)
```

#### MoSCoW Method
- **Must Have**: Critical path, legal, security issues
- **Should Have**: Important but not critical
- **Could Have**: Nice to have, enhancement
- **Won't Have**: Explicitly deprioritized

#### Value vs Effort Matrix

```
        HIGH Value
           │
    ┌──────┴──────┐
    │   STRATEGY  │
    │  (Do First) │
LOW └──────────────┘ HIGH
    │   QUICK     │
    │   WINS      │
    │  (Do Next)  │
        LOW Value
```

### Prioritization Criteria

**Customer Impact**
- How many customers requested this?
- How severe is the pain?
- What's the revenue signal?
- Is it blocking adoption/retention?

**Strategic Fit**
- Aligns with current product vision?
- Enables entering new market?
- Competitive necessity?
- Technical debt reduction?

**Effort & Resources**
- Development time required
- Dependencies on other work
- Cross-team coordination needed
- Technical risk

**Business Outcomes**
- Revenue potential
- Cost savings
- Churn reduction
- NPS improvement

### Prioritization Meeting Cadence

| Frequency | Focus | Duration | Attendees |
|------------|-------|----------|-----------|
| Weekly | Bug triage | 15 min | Dev, PM, Support lead |
| Weekly | Feature requests | 30 min | PM, Dev, Design |
| Monthly | Roadmap planning | 2 hours | Leadership, PM, Dev leads |
| Quarterly | Strategic alignment | Half day | Executive team |

### Decision Framework Matrix

```
                    HIGH Priority                    LOW Priority
                ┌─────────────────────┐        ┌─────────────────────┐
HIGH Urgency    │  DO IMMEDIATELY     │        │  SCHEDULE           │
                │  (Same week)        │        │  (This month)        │
                └─────────────────────┘        └─────────────────────┘
                ┌─────────────────────┐        ┌─────────────────────┐
LOW Urgency     │  SCHEDULE           │        │  BACKLOG            │
                │  (This month)       │        │  (Deprioritize)      │
                └─────────────────────┘        └─────────────────────┘
```

### Feedback Triage Checklist

```
□ Is this a real problem customers face?
□ How many customers reported this?
□ What customer segment is affected?
□ What's the business impact (revenue, churn)?
□ Is there a workaround?
□ What's the severity if not fixed?
□ Does it align with product strategy?
□ What's the effort to fix?
□ What's the risk of not doing it?
□ What's the risk of doing it?
□ Can we ship a partial solution?
□ Is now the right time?
```

---

## 6. Closing the Loop

### Communication Templates

**Feedback Received**
> "Thank you for sharing this with us. We've received your feedback about [topic] and our product team is reviewing it. We read every submission and use it to shape our roadmap."

**Feedback Actioned**
> "You asked, we listened! [Feature/fix] is now live. [Brief explanation] [Screenshot if applicable] Thank you for helping make [product] better."

**Feedback Declined**
> "Thank you for your suggestion about [topic]. After careful consideration, we've decided not to pursue this at this time because [brief, honest reason]. We'll continue monitoring demand and revisit if patterns shift."

### Customer Feedback Metrics

| Metric | Formula | Target |
|--------|---------|--------|
| **Feedback Response Rate** | Responses / Surveys Sent | >15% |
| **NPS** | % Promoters - % Detractors | >50 |
| **CSAT** | % Satisfied customers | >85% |
| **CES** | Average effort score | <3 |
| **Time to Resolve** | From report to fix | <1 week (bugs) |
| **Feature Adoption** | % using new features | >40% |
| **Request to Ship** | Time from request to launch | <90 days |

---

## 7. Tool Stack Summary

| Category | Recommended Tools |
|----------|-------------------|
| **User Interviews** | Calendly, Zoom, Otter.ai, Dovetail |
| **NPS Surveys** | Delighted, AskNicely, Wootric |
| **Feature Requests** | ProductBoard, Canny, UserVoice |
| **Bug Tracking** | Linear, Jira, GitHub Issues, Sentry |
| **Support + Feedback** | Intercom, Zendesk, Freshdesk |
| **Product Analytics** | Amplitude, Mixpanel, PostHog |
| **All-in-One** | HubSpot, Productboard |

---

## 8. Implementation Checklist

### Phase 1: Foundation (Week 1-2)
- [ ] Define feedback collection touchpoints
- [ ] Set up feedback channels (in-app, email, form)
- [ ] Create standard templates (bug, feature request)
- [ ] Train support team on categorization
- [ ] Set up basic NPS survey

### Phase 2: Process (Week 3-4)
- [ ] Establish weekly triage meetings
- [ ] Define priority scoring criteria
- [ ] Create status workflow and SLAs
- [ ] Set up integrations between tools
- [ ] Document decision framework

### Phase 3: Culture (Week 5-6)
- [ ] Train team on feedback principles
- [ ] Establish feedback review cadence
- [ ] Create customer communication templates
- [ ] Set up dashboards and metrics tracking
- [ ] Begin public roadmap (optional)

### Phase 4: Optimize (Ongoing)
- [ ] Review and refine priority criteria
- [ ] Analyze feedback themes monthly
- [ ] Close loops with customers
- [ ] Share insights company-wide
- [ ] Iterate based on response rates

---

## Key Principles

1. **Listen to everything, act on priorities** - Every piece of feedback deserves acknowledgment, but you can't act on all of it. Focus on high-impact items.

2. **Close the loop** - Always communicate back to customers what happened with their feedback. This increases engagement and trust.

3. **Quantify the qualitative** - Track patterns across multiple feedback sources to identify systemic issues.

4. **Segment your feedback** - Not all customers are equal. Prioritize signals from high-value customers.

5. **Make it easy to give feedback** - Friction kills feedback. Put feedback mechanisms where customers already are.

6. **Act fast on bugs, deliberate on features** - Bug fixes should have quick turnaround. Feature decisions need more consideration.

7. **Tie feedback to outcomes** - Track whether changes made based on feedback actually improved metrics.
