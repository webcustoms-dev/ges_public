# AI accountability

Ray Guthrie · Guthrie E Services, LLC · [All GES topics](https://github.com/webcustoms-dev/ges_public#topics) · [Share this discussion](https://webcustoms-dev.github.io/ges_public/ai-accountability/) · [Plain text](https://webcustoms-dev.github.io/ges_public/ai-accountability.txt)

If I give an AI access to send email, how does the company running it prove that I authorized **this** email?

In [his article](https://www.linkedin.com/pulse/your-ai-made-mistake-who-answers-tim-matula-q3nqc/), Tim Matula argues that a business should name the person responsible for AI mistakes, limit access, keep records and review important actions. I agree that I owe my customer an answer. When the provider controls the step that failed, I think it owes me one too.

## Two days, one account

| Day | My instruction | What the service did |
| --- | --- | --- |
| Monday | Send the customer the $5,000 quote. | Sent it. |
| Tuesday | Draft the $5,000 quote and wait for my approval. | Sent it before I approved. |

The example is hypothetical. The technical distinction is real. Under [Gmail’s access rules](https://developers.google.com/workspace/gmail/api/auth/scopes), one permission called `gmail.compose` covers both drafting and sending. A credential can show that an app had access. A specific instruction or a standing rule can show what I authorized the app to do.

**My proposed principle is that responsibility should be proportionate to authority, control and the ability to prevent the failure.** I control what I delegate. In a hosted system, the provider may control how the agent interprets my request, checks for approval and executes it. How much of the loss should each side bear if those controls fail?

## Articles

### [I’ll answer to my customer. Who answers to me?](https://github.com/webcustoms-dev/ges_public/blob/main/articles/ai-access-and-authorization.md)

*Ray Guthrie · December 26, 2026 · A response to [Tim Matula](https://www.linkedin.com/pulse/your-ai-made-mistake-who-answers-tim-matula-q3nqc/)*

Four versions of the same $5,000 quote illustrate where responsibility can shift between a user, a hosted AI provider and an email integration. The article also explores how an independent audit could reconstruct the decision.

[Read the full discussion](https://webcustoms-dev.github.io/ges_public/ai-accountability/) · [Read in the public wiki](https://webcustomsworkspace.getoutline.com/s/guthrie-e-services/doc/ill-answer-to-my-customer-who-answers-to-me-djcsnts7FP) · [Article source](https://github.com/webcustoms-dev/ges_public/blob/main/articles/ai-access-and-authorization.md)

## Discuss this topic

Paste [this public article link](https://webcustoms-dev.github.io/ges_public/ai-accountability/) into a chat with web access. It includes the complete response, sources and questions in a single HTML page. If the chat cannot open links, choose **Copy article for AI** on the public article and paste the text into your chat. You can also attach [the plain-text file](https://webcustoms-dev.github.io/ges_public/ai-accountability.txt) with the same material.

> What did the business authorize on Monday and Tuesday? Give the strongest case for the business and the strongest case for the provider. Which records would settle the disagreement? How would your answer change if the user had enabled automatic sending, or if the provider had promised to require approval? Separate what the cited law says from what you think would be fair.

## Evidence worth comparing

- **Intent and authority.** The [1999 UETA commentary](https://esignrecords.org/wp-content/uploads/2016/11/ueta_final_99.pdf#page=13) anticipated autonomous software. [Proskauer](https://www.proskauer.com/blog/contract-law-in-the-age-of-agentic-ai-whos-really-clicking-accept) examines what happens when the programmer and the user have different intentions.
- **Legal attribution.** [E-SIGN § 7001(h)](https://www.law.cornell.edu/uscode/text/15/7001#h) and [California Civil Code § 1633.9](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1633.9.) address attributing an act to a person. [California § 1633.14](https://codes.findlaw.com/ca/civil-code/civ-sect-1633-14/) allows automated agreements without individual review of each exchange.
- **Payment authority.** [Federal Reserve Governor Christopher Waller](https://www.federalreserve.gov/newsevents/speech/waller20260928a.htm) asked how to establish what a buyer authorized an agent to purchase.
- **Proposed safeguards.** [S. 5051, § 3(g)](https://www.govinfo.gov/content/pkg/BILLS-119s5051is/xhtml/BILLS-119s5051is.html) would impose duties on covered agents and providers. The article discusses the bill as a proposal as of December 26, 2026.
- **Independent evidence.** One possible role for PeopleBot would be to compare instructions, approvals, execution records and receipts from the receiving service across AI providers. A gap in those records should remain visible. A missing record alone can’t establish whether approval was given.
