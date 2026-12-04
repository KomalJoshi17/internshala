# First Assignment — Product Engineer

---

## 1. Candidate Details

| Field | Value |
|-------|-------|
| **Name** | Komal Joshi |
| **Phone** | +91 9814849868 |
| **Email** | moudgillkomal6@gmail.com |
| **LinkedIn Profile URL** | https://www.linkedin.com/in/komal-joshi10/ |
| **Github (or any public Git repositories showing your work) URL** | https://github.com/KomalJoshi17 |

---

## 2. Question: Code Change

**Change summary:** `multiplyByFive($arg): int` previously always returned `$arg * 5`. The updated version returns `-1` when `!is_int($arg)`, otherwise `$arg * 5`.

### Answer:

```
fix: guard multiplyByFive against non-integer arguments

Return -1 when $arg is not an int instead of relying on implicit
coercion during multiplication. Keeps the declared int return type while
avoiding unintended results for invalid input types.
```

**Bonus: Do you have any concerns about the final version? If so, what would you do differently?**

Yes:

1. **Magic sentinel `-1`:** Overloading the return value with `-1` as an error code is ambiguous for callers and is not documented in the function contract.
2. **Strict `is_int`:** Numeric strings (e.g. `"10"` from forms or JSON) are rejected even when the business intent is “any whole number.” Validation policy should be explicit at the call site or via casting with clear rules.
3. **Style:** An early guard (`if (!is_int($arg)) { ... }`) is easier to read and extend than a ternary embedded in `return`.
4. **Error handling:** Prefer throwing `\InvalidArgumentException` or using a nullable/`Result` type so invalid input is visible instead of silently becoming `-1`.
5. **Tests:** Add PHPUnit cases for valid ints, floats, strings, and `null` so the contract stays clear as the function evolves.

---

## 3. Question: Task Approach

**Scenario:** You are asked to create a “Newsletter Signup” page by the Sales team, with no other inputs.

### Answer:

1. **Clarify the business goal (async, lightweight).**  
   Send a short email (see Section 4) to Sales asking what success looks like: lead volume, segment (B2B vs donors), and which funnel the signup supports.

2. **Review existing assets.**  
   Check whether the company already has an ESP (Mailchimp, SendGrid, HubSpot, etc.), brand guidelines, privacy policy, cookie/consent language, and any signup embed or API we must reuse.

3. **Define MVP scope with stakeholders.**  
   Agree on MVP fields (e.g. email only vs name + company), single vs double opt-in, thank-you state, and whether signup is a standalone page or a section on an existing site.

4. **Non-functional requirements.**  
   Confirm GDPR/DPDP/consent copy, spam protection (CAPTCHA/honeypot), rate limiting, analytics events (page view, submit, success, error), and target locales if any.

5. **Technical design (brief).**  
   Choose integration pattern: client posts to our backend → ESP API (keeps API keys off the browser) or certified marketing form embed. Sketch data model: `newsletter_subscriber` or sync to CRM.

6. **UX/content.**  
   Draft wireframe: headline, value proposition (Sales input), form, privacy link, error states. Align CTA with Sales messaging.

7. **Implementation plan.**  
   Break into tasks: route/page, form component, validation, API endpoint, ESP integration, success/error UI, analytics, accessibility pass, responsive layout.

8. **Quality and launch.**  
   Test across devices; verify double opt-in email if required; staging review with Sales; production deploy with monitoring on submission errors and ESP webhooks.

9. **Post-launch.**  
   Share a simple dashboard or weekly export with Sales (signups, source if UTM tracked); iterate on copy based on conversion.

**Suggested sequence (first week):** Steps 1–4 in parallel where possible → 5–6 → 7 → 8 → 9.

---

## 4. Question: Communication For Requirement Gathering

### Answer:

**Subject:** Newsletter signup page — quick inputs needed to scope MVP

Hi [Sales Team Name / Contact],

Thanks for flagging the newsletter signup page. To build something that actually supports your pipeline (and avoid rework), I need a few details. A 20-minute call this week would work well; if easier, you can reply inline below.

**Goals & audience**

1. What is the primary goal of this page (e.g. capture leads for outbound, nurture existing contacts, event announcements)?
2. Who is the target audience (donors, brand partners, general public, geography)?

**Content & design**

3. Do you have preferred headline/subcopy, or should I draft from our brand guidelines?
4. Should this match an existing page layout, or is a simple standalone landing page fine for v1?

**Form & data**

5. Which fields are required for v1 (email only, or also name, phone, organization)?
6. Should subscribers receive a welcome email or double opt-in confirmation? (Legal/compliance may dictate this.)
7. Should signups flow into a specific CRM list or campaign name?

**Success & timeline**

8. How will we measure success in the first 30 days (signup count, conversion rate from traffic source)?
9. Is there a target launch date tied to a campaign or event?

If we align on items 1–7 by **[proposed date, e.g. Tuesday]**, I can share a wireframe for feedback by **[date]** and aim for a staging link by **[date]** for your review before go-live.

Thanks,  
[Your Name]  
[Your Role]

---

## 5. Exercise: UI/UX Assessment

**Site:** https://shareatdoorstep.com/donate/  
**Time box:** ~20 minutes (review based on live donate flow structure and content)

| # | Summary | Description | Type |
|---|---------|-------------|------|
| 1 | Clear mission alignment | The flow ties donations to social impact (NGO matching, campaigns like sports gear and e-waste), which reinforces why the user is paying a convenience fee rather than “disposal.” | Good |
| 2 | Structured pickup options | Multiple paths (light 2-wheeler, courier, heavy pickup, campaigns) with features, weight limits, and accepted items help users self-select the right service. | Good |
| 3 | Operational transparency | Notes on lift access, floor number, and society restrictions set expectations before pickup day and reduce failed pickups. | Good |
| 4 | Payment support | Visible helpline (8884784742) for payment difficulty reduces abandonment for users stuck at checkout. | Good |
| 5 | High cognitive load | Many donation categories, campaigns, and long accepted-item lists appear on one journey; first-time donors may struggle to choose without stronger guidance or a wizard. | Bad |
| 6 | Pricing clarity | “₹199 Onwards” and tiered fees are shown, but total cost before the end of the flow may still surprise users who expect free charity pickup; earlier fee summary would help. | Bad |
| 7 | Dense item taxonomy | Repetitive blocks (e.g. books, e-waste, groceries listed in similar patterns) make scanning hard on mobile and increase typo risk in labels (e.g. inconsistent capitalization). | Bad |
| 8 | Scheduling expectations | Copy explains date *range* and routing-based final time, which is honest but may feel uncertain compared to a fixed slot; could use a clearer timeline graphic. | Neutral |
| 9 | NGO email promise | Collecting donor details to email “verified NGO drop points” is a strong trust lever if delivery is reliable; confirmation on-screen after submit would strengthen closure. | Good |
| 10 | **Suggestion: guided chooser** | Add a 3-step wizard: location → “what are you donating?” (chips: clothes, furniture, e-waste, pet items) → recommended pickup type with estimated price and SLA. | Suggestion |
| 11 | **Suggestion: progress indicator** | Show steps (Location → Items → Address → Schedule → Pay) so users know how much is left. | Suggestion |
| 12 | **Suggestion: accessibility** | Ensure form fields, lift/floor controls, and campaign cards have consistent focus order and labels for screen readers given the long page. | Suggestion |

---

## 6. Exercise: Backend Design

**Site:** https://milaap.org/crowdfunding/fundraisers  
**Task:** Inferred database schema to power fundraiser listing cards (title, % funded, amount raised, creator display name, urgency labels, etc.)

### Answer:

Below is a **reasoned guess** at a normalized schema (table names illustrative). A page like this is usually backed by a `campaigns`/`fundraisers` entity joined to `users`, aggregates from `contributions`, and optional taxonomy/filters.

#### Core entities

**`users`** — organizers, donors, admins  
- `id` (PK)  
- `display_name`, `email`, `phone` (nullable)  
- `is_anonymous_allowed` (bool) — for “Created by Anonymous”  
- `country_code`, `created_at`, `updated_at`, `status`

**`fundraisers`** (or `campaigns`)  
- `id` (PK)  
- `slug`, `title`, `story` (text / HTML)  
- `organizer_user_id` (FK → `users.id`)  
- `beneficiary_name` (nullable)  
- `category_id` (FK)  
- `currency` (e.g. INR, USD)  
- `goal_amount` (decimal)  
- `status` (draft, active, paused, completed, suspended)  
- `is_urgent` (bool) or `urgency_label`  
- `start_at`, `end_at` (nullable)  
- `created_at`, `updated_at`  
- `cover_media_id` (FK → `media_assets.id`)

**`fundraiser_stats`** (materialized or updated on write — common for listing performance)  
- `fundraiser_id` (PK, FK)  
- `amount_raised` (decimal)  
- `donor_count` (int)  
- `percent_funded` (computed or stored)  
- `last_contribution_at`  
- `updated_at`

**`contributions`** (donations)  
- `id` (PK)  
- `fundraiser_id` (FK)  
- `donor_user_id` (FK, nullable for guest)  
- `amount`, `currency`  
- `payment_status` (pending, succeeded, refunded, failed)  
- `payment_provider`, `provider_payment_id`  
- `is_anonymous` (bool)  
- `created_at`

**`categories`**  
- `id`, `name`, `slug`, `sort_order`, `is_active`

**`media_assets`**  
- `id`, `url`, `type` (image, video), `created_at`

#### Listing page support

**`fundraiser_listings`** (optional config table)  
- Curated ordering for homepage/urgent rails, or computed purely from query:

Typical listing query filters: `status = active`, sort by `is_urgent DESC`, `percent_funded ASC` (needs help), `created_at DESC`, or editorial rank.

**`tags`** / **`fundraiser_tags`** — medical, education, emergency, etc.

**`locations`** (if geo shown)  
- `fundraiser_id`, `city`, `state`, `country`

#### Relationships (summary)

- One `user` → many `fundraisers` (as organizer)  
- One `fundraiser` → many `contributions`  
- `fundraiser_stats` is 1:1 with `fundraiser` for fast card render  
- Listing UI reads mostly from `fundraisers` + `fundraiser_stats` + organizer `display_name` (+ optional `media_assets`)

#### Notes on design choices

- **Percent raised** on cards ($27,750 with 30%) implies `goal_amount` is stored and `amount_raised` is aggregated from successful `contributions`.  
- **“Created by Anonymous”** is likely `users.display_name` hidden or a flag on the fundraiser.  
- **Multi-currency** (USD amounts on an India-based platform) suggests `currency` per fundraiser or FX-normalized display fields.  
- At scale, listing endpoints often use **read replicas**, **cached stats**, or **event-driven updates** when a payment succeeds rather than summing contributions on every page load.

---

*That’s all, folks!*
