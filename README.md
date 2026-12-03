# Bant-Lead-Scorer-and-Router
This is a no code Zapier workflow that scores inbound leads with BANT, labels them Hot, Warm, or Cold, and routes each to the right follow-up.

# BANT Lead Scorer and Router
A no-code Zapier workflow that scores every inbound lead using the BANT framework, labels it Hot, Warm, or Cold, logs it, and sends it down the right follow-up path automatically.

## The problem
Businesses get form submissions from people at very different stages. Reading each one by hand is slow and inconsistent, so the best leads wait while time goes to weak ones. This workflow scores every lead the same way and decides who gets human attention.

## What is BANT?
A classic sales qualification framework:
- **Budget:** can they pay?
- **Authority:** can they make the decision?
- **Need:** how strongly do they need a solution?
- **Timeline:** when do they plan to buy?

## Workflow overview
1. **Webhooks by Zapier (Catch Hook):** receives the form data
2. **Filter:** requires an email and blocks disposable domains
3. **Formatter (Lookup Table) x4:** converts each BANT answer into points
4. **Formatter (Numbers):** adds the points into a total out of 100
5. **Formatter (Date/Time):** adds a formatted timestamp
6. **Code by Zapier:** assigns the tier
7. **Google Sheets:** logs the lead in the Lead Log
8. **Paths:** routes by tier

## Scoring
| Factor | Answer | Points |
|---|---|---|
| Budget (max 30) | Under $500 / $500 to $2,000 / $2,000 to $10,000 / Over $10,000 | 5 / 15 / 25 / 30 |
| Authority (max 20) | Decision-maker / Influencer / Researching | 20 / 10 / 3 |
| Need (max 25) | Urgent / Comparing / Curious | 25 / 15 / 5 |
| Timeline (max 25) | Within 1 month / 1 to 3 months / 3 to 6 months / No timeline | 25 / 15 / 8 / 2 |

| Tier | Score |
|---|---|
| Hot | 70 and above |
| Warm | 40 to 69 |
| Cold | Below 40 |

## Tier logic (Code by Zapier)
```javascript
const total = Number(inputData.total);
let tier = "Cold";
if (total >= 70) tier = "Hot";
else if (total >= 40) tier = "Warm";
return { tier: tier };
```

## Routing paths
- **Hot:** email to sales, Slack alert, HubSpot contact, booking email to the lead
- **Warm:** friendly email, HubSpot contact and follow-up task, Nurture List row, 3-day delay, follow-up email
- **Cold:** polite reply and HubSpot contact

## Tools used
Zapier (Webhooks, Filter, Formatter, Code, Paths, Delay), Google Sheets, Gmail, Slack, HubSpot

## Testing
Test leads are sent by adding form values to the webhook URL:

`?name=Ada Obi&email=ada@acme.com&company=Acme&budget=$2,000 to $10,000&authority=Decision-maker&need=Urgent&timeline=Within 1 month`

Expected result: score 95, tier Hot.

**Status:** Completed



