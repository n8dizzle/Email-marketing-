# ServiceTitan + Email Marketing Integration Guide

## Your Advantage
ServiceTitan is the best field management software for HVAC/plumbing, and it gives you a **massive** email marketing advantage: you already have structured customer data — service history, equipment age, membership status, location, and spending.

---

## Option A: Use ServiceTitan's Built-In Marketing Pro (Simplest)

ServiceTitan Marketing Pro includes:
- **Email campaigns** built from your customer data
- **Automated postcards and emails** triggered by service history
- **Audience segmentation** by job type, revenue, recency, location, membership status
- **ROI tracking** tied directly back to booked jobs

### Pros
- Zero integration work — your data is already there
- Campaigns tie directly to booked revenue
- Audiences auto-update based on real service data
- The team can manage it without learning a new tool

### Cons
- Less design flexibility than dedicated ESPs
- Fewer automation triggers than Mailchimp/Klaviyo
- Email template options are more limited

### Best for: Getting started fast with data-driven campaigns.

---

## Option B: ServiceTitan + Mailchimp (Recommended for Newsletters)

If you want more design control and the 1-3-1 newsletter format we've built, connect ServiceTitan to Mailchimp.

### Integration Options
1. **Zapier** — Connect ServiceTitan triggers to Mailchimp actions
   - New customer created → Add to Mailchimp "New Customer" tag
   - Job completed → Tag with service type (AC, heating, plumbing)
   - Membership created → Add "Christmas List Member" tag

2. **ServiceTitan Open API** — For custom integration (developer needed)

3. **Manual CSV export** — Monthly export from ServiceTitan → import to Mailchimp
   - Simplest to start. Upgrade to Zapier when list exceeds 500.

### Recommended Mailchimp Tags (synced from ServiceTitan)
| Tag | Source | Use |
|---|---|---|
| `customer` | ServiceTitan customer record | Separate customers from leads |
| `ac-service` | Job type | Target AC-related content |
| `heating-service` | Job type | Target heating content |
| `plumbing-service` | Job type | Target plumbing content |
| `christmas-list-member` | Membership status | Exclude from membership pitches |
| `new-customer-2026` | Customer created date | Welcome series trigger |
| `vip` | Revenue > $2,000 lifetime | VIP treatment / referral asks |
| `flower-mound` | Service address | Location-based content |
| `lewisville` | Service address | Location-based content |
| `argyle-lantana` | Service address | Location-based content |

### Recommended Mailchimp Segments
| Segment | Rule | Purpose |
|---|---|---|
| Engaged | Clicked any email last 60 days | Primary send audience |
| New Subscribers | Added last 30 days | Welcome series |
| AC Customers | Tagged `ac-service` | Summer prep campaigns |
| Heating Customers | Tagged `heating-service` | Fall/winter campaigns |
| Members | Tagged `christmas-list-member` | Exclude from membership CTAs |
| Non-Members | NOT tagged `christmas-list-member` | Membership upsell |
| VIP | Tagged `vip` | Referral campaigns, exclusive offers |
| Needs Re-engagement | No click in 90+ days | Win-back flow |

---

## Option C: ServiceTitan Marketing Pro + Mailchimp (Best of Both)

Use **both** — they serve different purposes:
- **ServiceTitan Marketing Pro** → Automated, service-triggered emails (post-service follow-ups, maintenance reminders, equipment age alerts)
- **Mailchimp** → Monthly newsletter, welcome series, seasonal campaigns, referral programs

This avoids duplicating what ServiceTitan already does well while giving you full creative control over your newsletter.

---

## Leveraging ServiceTitan Data for Email Content

### Automated Triggers (set up in ServiceTitan Marketing Pro)
| Trigger | Email | Timing |
|---|---|---|
| AC install completed | "Your new system care guide" | Day 1 |
| Any job completed | "How'd we do?" + review request | Day 1 |
| No service in 6 months | "Time for a checkup?" | 6 months post-service |
| Equipment age > 10 years | "Is it time to replace?" | Annual check |
| Membership expiring | Renewal reminder | 30 days before |
| Estimate sent, not booked | Follow-up | 3 days after |

### Data-Driven Newsletter Personalization
Use ServiceTitan data to personalize your Mailchimp newsletters:
- **AC customers** see AC tips in the seasonal section
- **Plumbing customers** see plumbing tips
- **Members** see "member exclusive" content instead of membership CTAs
- **Flower Mound residents** see hyper-local references

---

## Getting Started Checklist

### Week 1: Foundation
- [ ] Decide: Option A, B, or C above
- [ ] If using Mailchimp: Create free account, verify christmasair.com domain
- [ ] Set up SPF, DKIM, DMARC for christmasair.com (ask your web/IT person)
- [ ] Export current customer emails from ServiceTitan (CSV)
- [ ] Import to Mailchimp with appropriate tags

### Week 2: First Emails
- [ ] Upload newsletter template to Mailchimp
- [ ] Set up welcome series automation (4 emails)
- [ ] Send test emails to the team for review
- [ ] Warm your domain: send to 50-100 best customers first

### Week 3: Go Live
- [ ] Send first newsletter to full engaged list
- [ ] Set up Zapier connection (if using Option B/C)
- [ ] Add signup form to christmasair.com
- [ ] Brief technicians on collecting emails after service calls

### Week 4: Optimize
- [ ] Review open rates, click rates, unsubscribes
- [ ] Set up ServiceTitan Marketing Pro triggers (if using Option A/C)
- [ ] Plan next month's newsletter content
- [ ] Celebrate your first month of email marketing
