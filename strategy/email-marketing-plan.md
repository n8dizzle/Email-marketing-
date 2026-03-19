# Christmas Air & Plumbing — Email Marketing Plan

## Company Profile
- **Business:** Residential HVAC & Plumbing
- **Location:** Lewisville, TX (serving DFW metroplex)
- **Brand:** Veteran-owned, neighbor-run since 2010
- **Founders:** Ryan Smith, Nathan Lenahan, John Chasse, Scott Titensor
- **Mission:** "Change lives through the trades. Create smiles. Do it every day."
- **Awards:** Living Magazine Reader's Choice (4 years), NextDoor Neighborhood Faves 2023
- **Existing Program:** "Christmas List Membership" — maintenance plan with priority service & discounts

---

## Email Marketing Goals
1. Stay top-of-mind with existing customers between service calls
2. Drive seasonal service bookings (AC tune-ups, heater prep, plumbing checks)
3. Grow the Christmas List Membership program
4. Generate referrals from happy customers
5. Build trust as the neighborhood HVAC & plumbing experts

---

## Recommended Platform: Mailchimp
**Why Mailchimp for Christmas Air:**
- Free tier covers up to 500 contacts (perfect to start)
- Easy drag-and-drop email builder — no developer needed
- Built-in signup forms you can embed on christmasair.com
- Automation (welcome series, birthday emails) included
- Scales affordably as your list grows
- Simple for the team to manage day-to-day

**Alternative:** Brevo (Sendintel) if you want SMS + email in one platform later.

---

## Authentication Setup (Do This First)
Before sending a single email, configure these DNS records for christmasair.com:
1. **SPF** — Authorize Mailchimp's sending IPs
2. **DKIM** — Sign emails with your domain key
3. **DMARC** — Start with `p=none`, advance to `p=quarantine` after 30 days

This is required by Gmail/Yahoo since Feb 2024. Without it, your emails land in spam.

---

## List Building Strategy

### Where to Collect Emails
1. **Website popup** (exit-intent) — "Get seasonal HVAC tips + exclusive deals" → target 3-5% conversion
2. **Service completion** — Technicians collect email on-site after every job
3. **Christmas List Membership** sign-up flow — auto-add to email list
4. **Google reviews follow-up** — after leaving a review, invite to join newsletter
5. **Social media** — Link to signup in Facebook/Instagram bio
6. **Community events** — tablet signup at local sponsorships, little league games

### Opt-in Incentive Ideas
- "10 Signs Your AC Is About to Die" (seasonal checklist PDF)
- "$25 off your next service call" for new subscribers
- "DFW Homeowner's Seasonal Maintenance Calendar" (printable)

### Opt-in Settings
- **Single opt-in for existing customers** (they already trust you)
- **Double opt-in for website/social signups** (cleaner list, fewer spam traps)

---

## Sending Frequency
- **Monthly newsletter** — 1x/month, same week each month (e.g., first Tuesday)
- **Seasonal promotions** — 1-2 extra emails during peak seasons (summer AC, winter heating)
- **Total:** 1-2 emails/month to start. Never more than 4/month.

This is conservative and right for home services. Customers don't want daily emails from their HVAC company — but they DO want to hear from you before it's 105° outside.

---

## Newsletter Content Formula: The 1-3-1 Framework

Each newsletter follows this structure:

### 1 Big Story (top of email)
The main feature — seasonal tip, behind-the-scenes story, or helpful guide.
Examples: "5 Ways to Cut Your Summer Electric Bill in Half" or "Meet John: From Army Combat Vet to Your Neighborhood HVAC Tech"

### 3 Short Sections (middle)
Quick-hit content blocks:
- **Seasonal Tip** — actionable homeowner advice
- **Special Offer** — membership deal, seasonal discount, or referral bonus
- **Community Spotlight** — local event, team update, or customer story

### 1 Call-to-Action (bottom)
One clear next step. "Schedule your AC tune-up" or "Join the Christmas List" or "Refer a neighbor, get $50."

---

## Content Mix (3:1 Rule)
For every 1 promotional email, send 3 that are primarily helpful/educational.

| Content Type | % of Content | Examples |
|---|---|---|
| Educational/Tips | 40% | "When to replace vs repair your AC", filter change reminders |
| Seasonal/Timely | 25% | Pre-summer AC prep, winter pipe freeze prevention |
| Promotional | 20% | Membership deals, seasonal specials, referral bonuses |
| Community/Brand | 15% | Team stories, veteran spotlight, local event recaps |

---

## Key Automation Flows (Set Up After Newsletter)

### Priority 1: Welcome Series (4 emails over 2 weeks)
Triggers when someone joins your list. See `templates/welcome-series/` for full templates.

### Priority 2: Post-Service Follow-Up (3 emails)
Triggers after a service call is completed.
1. Day 1: "How'd we do?" + review request
2. Day 7: Related maintenance tips
3. Day 30: "Everything still running smooth?" + referral ask

### Priority 3: Seasonal Reminders
- March: "Schedule your AC tune-up before summer"
- September: "Get your heater ready for winter"
- November: "Protect your pipes from freezing"

### Priority 4: Membership Renewal / Upsell
Targets non-members 60 days after service with Christmas List Membership pitch.

---

## Metrics to Track

| Metric | Target | Red Flag |
|---|---|---|
| Open rate | 25-35% | Below 15% |
| Click rate | 3-5% | Below 1% |
| Unsubscribe rate | Under 0.3% | Above 0.5% |
| List growth | 3-5%/month | Negative |
| Bookings from email | Track monthly | Zero after 3 months |

---

## Domain Warming Schedule
Since you're starting fresh, ramp up slowly:
- **Week 1-2:** Send to 50-100 most engaged customers only
- **Week 3:** Expand to 200-500
- **Week 4:** Expand to 1,000
- **Week 5+:** Full list

Always start with your best customers — people who've left reviews, repeat customers, membership holders.

---

## CAN-SPAM Compliance Checklist
- [ ] Physical address in every email footer (1865 McGee Ln, Ste N, Lewisville, TX 75077)
- [ ] Clear unsubscribe link in every email
- [ ] Accurate "From" name and email address
- [ ] Honor opt-outs within 10 business days
- [ ] No deceptive subject lines
