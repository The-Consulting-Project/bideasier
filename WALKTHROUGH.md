# BidEasier: discovery to a capture decision

**For a small business or consultant organizing federal opportunities.**

This short walkthrough combines public showcase screenshots with pipeline navigation observed on November 28, 2026. The example pursuit below is fictional.

1. **Discover:** open the opportunity workspace and search by relevant terms. Narrow the results with filters such as agency, set-aside, NAICS, or PSC.
2. **Qualify:** read the source notice and assess fit, eligibility, timing, and delivery capacity. Example: a fictional small team reviewing a facilities-support opportunity.
3. **Track:** use the pipeline to organize pursuit decisions. Observed stages include Interested, Preparing, Submitted, Won, Lost, and No Bid.
4. **Organize the work:** contacts and opportunity documents are part of the first-release scope. Keep the people and supporting materials connected to the pursuit.
5. **Decide:** choose a pursuit outcome and retain the reasoning. This is the intended working process; this review did not submit a bid or exercise saved state changes.

![Opportunity search and qualification filters](screenshots/bideasier-opportunities.jpg)

```mermaid
flowchart LR
    Search[Discover and qualify] --> Interested[Interested]
    Interested --> Preparing[Preparing]
    Interested --> NoBid[No Bid]
    Preparing --> Submitted[Submitted]
    Submitted --> Won[Won]
    Submitted --> Lost[Lost]
```

The diagram illustrates a possible process, not enforced transition rules. No private pipeline records are included. Navigation and available stages were observed; persistence, permissions, document upload, and contact editing were not tested here.

BidEasier is preparing for launch. AI and proposal assistance are planned for later.

[Join the waitlist](https://bideasier.com) · [Founder case study](CASE-STUDY.md) · [Architecture](ARCHITECTURE.md)
