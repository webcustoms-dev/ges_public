# I’ll answer to my customer. Who answers to me?

*Ray Guthrie · Guthrie E Services, LLC · December 26, 2026*

A response to Tim Matula’s [“Your AI made a mistake. Who answers for it?”](https://www.linkedin.com/pulse/your-ai-made-mistake-who-answers-tim-matula-q3nqc/)

**[More context on GitHub](https://github.com/webcustoms-dev/ges_public/blob/main/topics/ai-accountability/README.md)** — Compare the two instructions side by side, review the sources and explore the discussion questions.

Tim, if a customer calls about a quote that came from my company, I’ll take the call. I agree with you that a business should decide in advance who handles that conversation. I have a second question for the company running the AI. **If your service acted against my instructions, what part of that mistake do you own?**

Suppose I connect a hosted AI service to my email. Some days I want it to send quotes for me.

On Monday I say, “Send the customer the $5,000 quote.”

On Tuesday I say, “Draft the $5,000 quote and wait for my approval.”

The service sends both. The price, recipient and wording could be right down to the last character. **On Tuesday, the mistake was pressing Send.**

## What did I actually authorize?

Google’s [Gmail permissions](https://developers.google.com/workspace/gmail/api/auth/scopes) illustrate the problem. A single permission called `gmail.compose` lets an application [create a draft](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.drafts/create) and [send it](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.drafts/send). Those are separate operations. The same credential can work for both.

That leaves three different questions for anyone investigating Tuesday’s email.

- **Authentication.** Which account and application did the mail service recognize?
- **Access.** Which operations did the account holder enable for that application?
- **Authorization for this action.** What instruction, approval or standing rule allowed the application to send this version of this quote to this customer at this time?

The mail service could check the credential, accept the request and do exactly what it was designed to do. I’d still want to know why the AI service asked it to send anything. **The credential was the same on both days. My instructions changed.**

## Who owns the execution?

I use “execution” to mean the steps that turn my request into a real action. Who controls the software that interprets my words, chooses an operation, checks for approval and submits the request?

I control which accounts I connect and what authority I delegate. In a hosted system, I generally don’t own the software that carries out those steps. I can choose among the controls the provider offers, but I can’t open up the service and change how it handles approval. The company that built the model, the company operating the agent and the company connecting it to my email may even be three different businesses.

Consider one provider’s terms. [OpenAI’s individual terms](https://openai.com/policies/terms-of-use/) distinguish my rights in the output from OpenAI’s rights in the service. [Section 14 of its service terms](https://openai.com/policies/service-terms/) assigns users oversight duties and responsibility for actions its agentic features take on their behalf. What does “on your behalf” mean when the service does the one thing you explicitly told it to hold off on? I can own every word of a draft and still withhold permission to deliver it.

## What happens when execution exceeds authorization?

**Responsibility should be proportionate to authority, control and the ability to prevent the failure.** That’s my proposed standard for sharing a loss. The legal outcome depends on the facts, the contract and applicable law.

When the provider controls the only point where the software can stop an unauthorized action, I think the provider should share responsibility if that control fails. The size of that share depends on what each of us did.

- **I approved the wrong price.** If I told the service to send $5,000 when I meant $50,000, and it followed my instruction, I own that mistake.
- **I left automatic sending enabled.** If I knowingly set a rule that sends routine quotes, I should answer for that choice. If Tuesday’s instruction conflicts with the rule, I’d expect the service to pause and ask which instruction governs.
- **The provider skipped a required approval.** If I enabled a setting that promises to block sending until I approve, the company operating that control should explain why it failed, fix it and bear its share of the resulting loss.
- **The approved quote changed.** If I approved $5,000 and an integration transmitted $50,000, compare the approved document with the request the mail service received. Find where the amount changed before assigning blame.

When I troubleshoot a control system, I look for the point where it could have stopped the action. Telling an AI to wait is an instruction. Making the sending function unavailable until approval is recorded is a control. The business can’t review a quote if the service sends it before anyone gets to see it.

## What the original laws anticipated

The [commentary to the 1999 Uniform Electronic Transactions Act](https://esignrecords.org/wp-content/uploads/2016/11/ueta_final_99.pdf#page=13) describes an automaker whose computer orders parts from a supplier under preset conditions. The drafters also anticipated that AI might one day allow software to “act autonomously, and not just automatically.”

The drafters’ [comment on Section 14](https://esignrecords.org/wp-content/uploads/2016/11/ueta_final_99.pdf#page=47) connects intent to the programming and use of the machine. In the parts example, the business can point to the reorder rule it adopted. With hosted AI, I might specify a goal while a provider’s software decides how to reach it.

[Proskauer’s analysis](https://www.proskauer.com/blog/contract-law-in-the-age-of-agentic-ai-whos-really-clicking-accept) points out the assumption behind that older example. The programmer and the user may have different intentions. Imagine asking an agent to find the best price while its developer has given a preferred supplier priority. Whose decision does the resulting order represent?

## Can the business dispute the action?

If a customer says my company agreed to a price, I’d want to know both what the customer received and what authority existed to send it. Three provisions help explain why.

- [The federal E-SIGN Act, § 7001(h)](https://www.law.cornell.edu/uscode/text/15/7001#h), says that using an electronic agent alone can’t invalidate a covered agreement if the agent’s action is legally attributable to the person being bound. It leaves open how to establish that attribution.
- [California Civil Code § 1633.9](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1633.9.) asks whether an electronic record or signature was the person’s act. Its legal effect depends on the circumstances, the parties’ agreement and other applicable law. That makes the original instructions and approval history relevant when someone disputes an action.
- [California Civil Code § 1633.14](https://codes.findlaw.com/ca/civil-code/civ-sect-1633-14/) allows electronic agents to form contracts without a person reviewing the particular exchange. A standing authorization can matter even when nobody clicked Approve that day.

There’s also a limit to what the error rules cover. [California Civil Code § 1633.10](https://codes.findlaw.com/ca/civil-code/civ-sect-1633-10/) offers relief in specific circumstances, including certain mistakes a person makes when dealing with another party’s electronic agent. Tuesday’s problem was different. I gave the right instruction and the service took the wrong action. That section gives users no blanket right to undo an agent’s actions.

Whether my business is bound to the customer and whether the provider owes my business compensation are separate questions.

## Why the Federal Reserve is asking about authorization

In his [September 2026 speech on AI payments](https://www.federalreserve.gov/newsevents/speech/waller20260928a.htm), Federal Reserve Governor Christopher Waller distinguished verifying a buyer’s identity from establishing an agent’s authority to pay. He also discussed how better records of intent and execution could help resolve disputes. How to divide the loss remains an open policy question.

Suppose I authorize a pump purchase of up to $500 from a particular supplier. An agent buys a $480 pump from someone else. The payment clears, and the agent stayed under budget. How would the bank know that I restricted the supplier? The service that received my instructions may have the only record of that condition.

## What Congress has proposed

The [AI AGENT Act of 2026, S. 5051](https://www.govinfo.gov/app/details/BILLS-119s5051is) remains a proposal as of December 26, 2026. It would cover a defined class of agents that users expressly authorize to interact with large online platforms.

[Section 3(g)](https://www.govinfo.gov/content/pkg/BILLS-119s5051is/xhtml/BILLS-119s5051is.html) would prohibit covered agents from acting inconsistently with users’ directions or reasonable expectations. It would require real-time action records available to the user on request, with an exception for records the user directed the agent to delete. It would also restrict passing authority to another operator’s agent without specific, revocable permission.

**The bill would put a duty on providers themselves.** They would have to take reasonable measures to ensure their agents comply. They couldn’t waive those duties in their terms of service. The proposal stops short of guaranteeing reimbursement for every mistake.

## What an independent audit could show

**PeopleBot could give businesses an independent way to audit autonomous AI agents across providers.** I’d like a business to be able to change AI providers tomorrow and still explain a decision made yesterday.

For Tuesday’s quote, I’d want to see four records.

1. **Instruction.** Preserve the request to draft and wait, along with any standing rules in effect at the time.
2. **Approval.** Match any approval to the actual recipient, amount, attachments and document version. Record who gave it, when and for how long.
3. **Execution.** Identify which service requested the send, what it submitted and whether the approval check allowed or blocked it.
4. **Result.** Compare the request with the mail provider’s own timestamp and message ID to establish whether it accepted the message.

On Monday, the auditor could match my instruction to the message the mail service accepted. On Tuesday, the auditor would find a request to wait alongside a record of a send. The next question is whether anyone can produce a later approval.

In this proposed design, the business would keep its own copy of the evidence, outside the sole control of the service under review. It could retain a reference to the approved quote in its own records without copying the customer’s entire mailbox. If a provider doesn’t expose an event, the audit should say what it couldn’t verify. A missing record alone can’t prove that nobody ever gave approval.

Tim, I’ll explain to my customer what happened and work to put it right. I’ll also explain why I gave the service access. **If the provider says I authorized Tuesday’s email, it should be able to show me where I said yes.**

---

## Discuss the two quotes with an AI assistant

[Share the complete discussion](https://webcustoms-dev.github.io/ges_public/ai-accountability/) · [Plain text](https://webcustoms-dev.github.io/ges_public/ai-accountability.txt) · [All GES topics on GitHub](https://github.com/webcustoms-dev/ges_public#topics) · [Public wiki](https://webcustomsworkspace.getoutline.com/s/guthrie-e-services/doc/ill-answer-to-my-customer-who-answers-to-me-djcsnts7FP) · [Tim Matula’s original article](https://www.linkedin.com/pulse/your-ai-made-mistake-who-answers-tim-matula-q3nqc/)

Choose **Copy article for AI** on the public page and paste the result into your chat. It includes the full article and asks the assistant to check every public link, search the GES GitHub repository and wiki, find independent sources and flag anything it couldn’t verify. The plain-text version includes the same request.

**The point of agreement.** Tim Matula argues that businesses should decide who answers to customers, limit access, keep records and review consequential actions. Ray Guthrie agrees the business should answer the customer. He asks who answers to the business when the system acts beyond the authority granted.

**The strongest challenge to Ray’s position.** A business chose the service and gave it permission to send mail. If it could have required a person to click Send or disconnected the sending feature, how much responsibility should it retain? Consider whether the business actually had those options and whether the provider honored the controls it offered.

### A starting question

> What did the business authorize on Monday and Tuesday? Give the strongest case for the business and the strongest case for the provider. Which records would settle the disagreement? How would your answer change if the user had enabled automatic sending, or if the provider had promised to require approval? Separate what the cited law says from what you think would be fair.

### A follow-up for anyone designing an audit

> Assume the provider’s log says “sent,” the user’s instruction says “wait,” and there’s no approval record. What does that evidence establish? What’s still unknown? What could an independent system such as the proposed PeopleBot audit capture or prevent, and what would remain outside its view?

The quotes and purchase scenarios are hypothetical. The proportionality principle is Ray’s argument. The legal discussion reflects the sources as of December 26, 2026. The linked bill and the proposed PeopleBot audit are distinct proposals.
