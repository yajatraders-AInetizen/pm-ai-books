# AI feature cost estimate: a worked example

Every AI planning meeting asks: what will this cost to run? Work it out before you commit. The numbers below are **illustrative**. Replace them with your provider's current prices (converted to rupees) and your own volumes.

## Step 1: Write down your assumptions

| Assumption | Example value | Your value |
|---|---|---|
| Requests per month | 50,000 | |
| Input tokens per request (question + context) | 1,500 | |
| Output tokens per request (answer) | 400 | |
| Price per 1M input tokens (₹) | ₹250 | |
| Price per 1M output tokens (₹) | ₹1,250 | |

## Step 2: Cost of one request

- Input cost = 1,500 / 1,000,000 x ₹250 = **₹0.375**
- Output cost = 400 / 1,000,000 x ₹1,250 = **₹0.50**
- Cost per request = **₹0.875**

## Step 3: Scale it

- Per 1,000 requests: ₹0.875 x 1,000 = **₹875**
- Per month: ₹0.875 x 50,000 = **₹43,750**

## Step 4: Ask the PM questions

1. What is each request worth to the business or the user? Is that more than the cost?
2. What happens to the bill if usage doubles? If the context gets twice as long?
3. What if the provider raises prices by 30 percent? Can you switch model or provider?
4. Can a cheaper model, shorter prompts or caching cut the cost without hurting quality? Test it on your evaluation set.
5. What are the costs outside the model: retrieval, hosting, monitoring, human review?

## Step 5: Record it

Keep the assumptions next to the estimate and date it. Prices change, so re-check before every planning cycle.

*The AI Product Cost Calculator in Book 2 and Book 3 covers cost per request, per user, margin and vendor price shock.*
