In order to gauge user feedback for our initial prototype of Legi-Bill, we engaged with teams that would be most likely to utilize our product. This includes smaller bootstrapped teams looking for an accessible legal tool, individuals scoping MVPs who might need legal advice but are unable to acquire formal legal resources, and legal teams looking to add AI to their workflow. 

We divided our target user segments into 3 different subsections. 
1. Smaller startups with limited funding, who are looking to build in a legally involved space. Think healthcare, veterinarian infrastructure, etc. 
2. Single person innovators who are scoping products, but might need some legal direction to guide product decisions and possible barriers to market entry. 
3. Existing legal teams at companies of all sizes, who are looking to expedite their research process using some AI augmentation to their existing workflow. 

## Rationale for Picking Target Audience
We determined these target markets by referring back to our objective with this product; we want to build AI software that bring resources that were previously inaccessible, to a broader audience. These 3 target markets highlight all possible phases of engagement with that market, being the single person startup, mid size startup with some funding, and larger more developed enterprise teams. Furthermore, all of these demographics align with our interest in an enterprise facing tool. 

## How we became an expert on this target audience

We developed our understanding of our target audience through a combination of target user conversations, independent research, and hands-on analysis of real-world workflows.

1. Focused Engagement with Accessible Customers
We concentrated our direct outreach on solo builders and smaller startups, as they were more accessible and more immediately aligned with our product's initial value proposition. While we were unable to directly engage compliance teams at Fortune 500 companies, this constraint reinforced our focus on users who face the most acute accessibility challenges around legal resources.

We conducted two in-depth interviews within this group, which provided strong directional insights into:

* How founders navigate legal uncertainty in early stages
* Trade-offs between speed, cost, and legal rigor
* Openness to AI-assisted legal guidance

These conversations informed our early assumptions and highlighted high-priority problem areas.

2. Indirect Insight into Larger Legal Teams
To account for limited access to enterprise compliance teams, we supplemented our understanding through:

* Public case studies and write-ups on large legal team workflows
* Documentation and marketing materials from legal-tech tools targeting enterprises
* Observations of how AI is currently being positioned within legal environments

This allowed us to approximate the needs of larger teams, particularly around efficiency, research acceleration, and workflow integration.

3. Community-Led Discovery
We analyzed discussions across founder and builder communities (e.g., forums, Slack groups, and online threads), where legal concerns frequently surface. Across these sources, we observed consistent patterns:

* Confusion around regulatory requirements in specific industries
* Heavy reliance on ad hoc research rather than structured legal support
* Delayed engagement with legal professionals due to cost

These recurring themes reinforced and expanded upon insights from our interviews.

4. Workflow and Pain Point Mapping
We broke down the legal decision-making journey across our segments:

* Solo builders validating whether an idea is legally viable
* Startups navigating compliance as they build and scale
* Legal teams optimizing internal research and review processes

This helped us identify key friction points where improved accessibility and automation could create value.

## Number of initial customers who interacted with our MVP

We had 2 initial potential customers interact with our MVP. This led to valuable insights that dictated improvements to our PRD, and the overall direction LegiBill was going to explore. 

## Prototype and customer response to MVP + data collection methods from initial customers for improving product

### Customer 1: YC Founder, current team size of 3. 
When interviewing our YC founder, we found his approach to be very tool oriented. His feedback was largely based implementation-level applications of LegiBill. 

His primary product is in the automation of healthcare and veterinarian workspace. His team is coming up with unique ways to leverage APIs, browser agents, and agentic workflow to help automate tasks that involve a very antique backend, and in a fractured market with many CRM providers. 

During his interview, most of his questions pertained to how such a tool could help him with: 
- How HIPAA is changing month to month
- HIPPA specific queries, like what can be added to models, etc. 
- Charts for how different services are integrated, and how HIPPA compliant it is
- Or just fix the bug if it is agentic

His ideal tool would most probably be a chat bot interface, but he also said it would be of great strategic value to have something that could view the state of the code base, flag possible security risks, and areas that were not compliant with current legislation, and potentially even make active changes to bring these aspects into compliance. 

Several aspects of this interview are directly applicable to us building LegiBill in the environmental space. Namely: 
1. Users want continuous monitoring. LegiBill's value is not a single compliance report but a monitor that detects when a regulation changes and reassesses the company's possible exposure against new laws.
2. The tool has to see the company, and company specific data. LegiBill should be given read access to the operational data that determines compliance (whatever that backend may look like) so it can map new legislation onto what the company does.
3. Chatbot is the default interface, but agentic remediation is where real value is. For LegiBill this means shipping a chat interface for exploratory queries is a good start, with the harder feature worth building toward being an agent that make live adjustments without human intervention, but also safely and responsibly. 


### Customer 2: Legal Student, insight into compliance in corporate businesses

When interviewing our customer with legal insight, we attempted to gain insights as to how our tool would aid and/or replace legal & compliance departments at mid to large-scale companies.

While our legal student does not have relevant work experience in administrative law nor compliance, he can speak to the potential use cases of our product in corporate legal applications and provide ethical and safety recommendations. 

In our interview, our questions pertained to:
- What would make this tool more valuable for legal information synthesis than a regular LLM (ChatGPT, Anthropic)?
- If a company had a compliance department, how could you see our tool aiding professionals?
- If a company did not have a legal and compliance department, how could you see this tool being used to aid operations?

Our interviewee noted the potential legal implications for using this tool. Legal professionals or companies that use this tool for legal purposes are held liable in litigation proceedings if found non-compliant with a policy. If an LLM falsely reports information or hallucinates and companies use this interpretation, they will be held responsible, thus risking financial and reputational damages. Such missteps are inherently a lack of compliance.

Aspects of this legal perspective are especially helpful as we continue to design Legi-Bill. Namely: 
1. Environmental compliance is not only dependent on federal, state, and local laws, but also administrative law. The Environmental Protection Agency (EPA) is responsible for a large majority of environmental bills and associated policies. Any releases or policy changes in this agency should also be reflected in Legi-Bill.
2. Not only is compliance dependent on what the law states in writing, but interpretation. Therefore, we should include relevant cases and context for interpretation of these laws to provide the best compliance suggestion.
3. If we are building for companies who do not have legal & compliance departments, it would be helpful to display the hierarchy of these laws (agency -> federal -> state -> local) to show the relative enforcement and consequences for noncompliance.

## Data
### Customer 1: 
- Customer Satisfaction Score 7/10, liked clean UI and easy to navigate search functionality, wish there were more enterprise centered applications like slack bot or code base agent
- Most Engaged Page: Bill-lookup, interacted alot on this page, unsure if it was more for exploration purposes or genuine risk assessment for legislation impact, might need to be studied over a longer time horizon.
- Would recommend to another YC company: Yes! 
- Clicks per page: many clicks on Bill Lookup page, clicked through most bills listed on primary list


### Customer 2: 
- Customer Satisfaction Score: 6/10 
     - Lack of substantive support for legal professionals, no citing of policies or linking to documents
     - Appreciated the dashboard of how government officials voted, but did not find relevance to business purposes
     - Liked the synopsis page and the associated UI
- Most Engaged Page: Bill-Lookup, looking for hallucinations and legal grounding within this page

 

## PRD Updates Made
### Feature 2
We will no longer be using Feature 2 to show how lobbyists are voting on environmental bills. From our insight gained from Customer 2, we will be displaying cases with these laws and relevant interpretations. Litigation procedures rely on precedent and these human interpretations, therefore we will display these in order for our clients to maintain compliance.
### Inclusion of Administrative Law
Because the EPA has a heavy stake in environmental laws and thus environmental compliance, we will also use Legi-Scan to include relevant EPA policies and amendments.
###Continuous monitoring of compliance
Instead of a one-time presentation of relevant environmental bills, Legi-Scan will perform a daily fetch of environmental bills and pertinent cases to display the most up-to-date information to clients.
### Exploration into Slack Bot Vertical
Possible huge value add for easy integration and prompting via a tool that already has capture with enterprise clients

