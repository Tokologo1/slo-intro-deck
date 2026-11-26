# Reliability That Users Feel
### An introduction to our Service-Level Objectives (SLO) journey, for Service Owners

---

## The short version

We want to agree, **together with you**, on how reliable your service needs to be **for its users**, and then use that agreement to make better, calmer decisions about releases, incidents and priorities.

No big-bang change. No blame. We start small, learn together, and only switch on anything "serious" once you're comfortable with it.

---

## What is an SLO, in plain words?

Think of a **bus service**:

- Nobody expects every bus to be on time, 100% of the time. That's impossible and would cost a fortune.
- But passengers *do* expect, say, **"95 out of 100 buses arrive within 5 minutes of schedule."**
- That promise is the **Service-Level Objective**.
- The 5 buses that are allowed to be late? That's the **error budget**: room to deal with roadworks, maintenance, and the unexpected.

For your service, it's the same idea:

> *"99.5% of customers who try to check out, succeed."*

That's it. One simple sentence that describes what good looks like **from the user's side**.

---

## Why should I care? What's in it for me?

| Today, without SLOs | Tomorrow, with SLOs |
|---|---|
| "Is the service okay?" depends on who you ask | One shared, simple answer everyone trusts |
| Every alert feels urgent | Alerts only when users are *really* affected |
| Reliability vs. features is a debate of opinions | A clear, agreed rule decides |
| Hard to justify time for tech debt and stability | The error budget shows *when* stability work must come first |
| Releases are nerve-wracking | When the budget is healthy, **ship with confidence** |
| Leadership asks "why did this happen again?" | You show the trend and the plan |

**In one line:** SLOs give you **evidence and autonomy**. When things are healthy, you move fast. When they're not, you have the data to protect your team's time to fix them.

---

## The journey: six simple steps

```mermaid
flowchart LR
    A["1. Get to know<br/>each other"] --> B["2. Describe<br/>'good'"]
    B --> C["3. Agree the<br/>goal"]
    C --> D["4. Agree the<br/>rules"]
    D --> E["5. Practice<br/>run"]
    E --> F["6. Go live<br/>and improve"]
```

| Step | What happens | Your role |
|---|---|---|
| **1. Get to know each other** | We meet, understand your service, and pick the 1–2 user journeys that matter most (e.g. "log in", "pay"). | Tell us what your users care about. |
| **2. Describe "good"** | We write, in plain language, what a successful user experience looks like. The SRE team handles the measuring. | Check it makes sense. "Yes, that's what users notice." |
| **3. Agree the goal** | We look at how your service *actually* performs today and set a realistic goal, never higher than what you already deliver. | Agree the goal with your product owner. |
| **4. Agree the rules** | We agree together what happens when the error budget runs low (e.g. "pause new features, focus on stability"). | Help shape rules that are fair and workable. |
| **5. Practice run** | For a few weeks everything runs **in the background**. No one gets woken up, nothing is blocked. We check that it behaves sensibly. | Give feedback: "this alert was useful", "this one was noise". |
| **6. Go live and improve** | Once you're happy, it becomes part of normal work. A short check-in each week and a review every quarter. | Own your SLO; adjust it as your service changes. |

> **Nothing gets switched on without your agreement.** Steps 1–5 change nothing about how your team works today.

---

## What we ask of you

- **A named owner** for your service (you, or someone you choose).
- **About 3–4 short sessions** over the first two months (around an hour each).
- **Honest feedback** during the practice run.
- After go-live: **15 minutes a week** to glance at your SLO with the SRE team.

## What you get from us

- The SRE team does the **technical setup** (measuring, dashboards, alerts).
- A **simple one-page view** of your service's health that you can share upwards.
- **Fewer, better alerts.**
- A **fair, agreed rulebook** that protects your team's time for stability work.
- Support throughout, and a practice run before anything becomes "real".

---

## Common questions

**"Is this going to be used to judge my team?"**
No. An SLO is a shared goal between the service, product and SRE teams. Missing it starts a conversation about priorities, not a blame exercise.

**"What if we set the goal wrong?"**
That's expected. We start with a realistic goal based on how you perform today, and review it every quarter. Goals change as your service and users change.

**"Will this slow down our releases?"**
Usually the opposite. When the error budget is healthy, it's a green light to release. Releases only slow down when users are already feeling pain, which is exactly when stability should come first.

**"Do we have to aim for 100%?"**
Never. 100% is unrealistic and very expensive. The whole point is to agree on *good enough for users*, and spend the rest of your effort on new value.

**"Is this a lot of extra work?"**
The heavy lifting is on the SRE team. Your main contribution is knowledge of your users and your service, plus a little time each week once it's live.

**"What if my service is not user-facing?"**
That's fine. The "user" can be another team or system that depends on you. We describe "good" from their point of view.

---

## Next steps

1. **Book a 45-minute intro session** with the SRE team.
2. Bring: a short description of your service and who uses it.
3. Leave with: your 1–2 key user journeys picked and a date for step 2.

> *"We're not here to add bureaucracy. We're here to give you a clear, fair way to show how good your service is, and to protect your team's time when it needs attention."*

---

<sub>For the technical detail behind this journey (measurement, alerting, release gates), see the companion document: **SRE Foundation Playbook: SLOs with Google SRE + Dynatrace**.</sub>
