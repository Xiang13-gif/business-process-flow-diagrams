# Banking Business Process Flow Diagrams

A reference library of business process examples for walkthroughs, requirement analysis and UAT planning. Start with the handoffs, decisions and exceptions you want to clarify, then follow the Mermaid source.

**[Personal portfolio](https://xiang13-gif.github.io/Xiang13.github.io/)** · [CreditFlow interactive case](https://github.com/Xiang13-gif/business-credit-system-enhancement-case-study)

| Scenario | Start with | Questions to take into a walkthrough |
| --- | --- | --- |
| Loan origination | [Loan application](./loan%20Application%20.mmd) · [Application workflow](./Application%20Workflow.mmd) | Who owns each stage? What blocks progression? How are returns or missing items handled? |
| Retail credit | [Retail credit](./Retail%20Credit.mmd) · [Auto financing](./Auto%20Financing%20Process.mmd) | Where does eligibility or approval routing change the next step? |
| SME onboarding and due diligence | [SME process](./SME%20Process%20flow.mmd) · [KYC](./KYC%20-%20Know%20Your%20Customer.mmd) | Where is evidence verified, and when is an exception escalated? |
| Corporate payments | [Single payment](./transaction%20banking%20single%20payment.mmd) | Which steps separate preparation, authorisation and exception handling? |

## How to use the library

- Open an `.mmd` file for the source. If your viewer does not render it, use a Mermaid-compatible Markdown preview.
- Read the accompanying notes in the repository for context. Record workflow assumptions and confirm control ownership before turning a diagram into a formal requirement.
- For UAT, choose a happy path, a rejection or return, and one exception at an approval or handoff. Define the expected state and evidence for each.

These are personal, illustrative process notes, not approved operating procedures or current bank policy. Do not use them to make customer, credit or compliance decisions.
