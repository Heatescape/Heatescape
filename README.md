### Tony Huang

Internal AI and Automation Lead at a Sydney property investment group. I find where a manual process is costing people time, decide whether automation, an integration or an LLM is the right answer, build it, and support it in production. Master of Information Technology (Data Analytics), UTS.

Most of my strongest work lives in private company repositories, so this profile is the short public version of it. Portfolio with fuller write-ups: **[heatescape.github.io](https://heatescape.github.io)**

---

#### What I have built in production

**Portal update automation platform** *(Python, FastAPI, Azure SQL, Azure Blob Storage)*
A five stage pipeline (collect, extract, match, publish, notify) that ingests developer price lists and floor plans across roughly 30 source formats and publishes to a live public property portal. Runs unattended on a schedule with a web dashboard for manual control and human review. Every write to live data is audit logged; low risk publishes automatically and high risk routes to a human review queue; a concurrency guard re-validates the source immediately before writing. Hybrid extraction: rules first, an LLM fallback only where rules cannot read the page.

**Auto Tenant Check** *(Python, Playwright, vision OCR, GraphQL)*
A multi stage tenant screening tool over email intake, browser automation, document extraction and credit bureau data. The first version read documents with a vision model; on the gate fields it reached about 95 percent overall, but the email field sat around 80 percent, and email is the field where one wrong character makes the record useless. Rather than tune the brittle path I reverse engineered the portal's underlying GraphQL API and moved those fields onto structured data, removing the transcription error by construction.

**Agentic voice assistant inside our CRM** *(ASP.NET Core, .NET MAUI, Gemini, Azure SQL)* — feature complete, pending compliance sign off
A tool calling agent (not vector retrieval) that turns spoken or typed English/Chinese into typed queries over roughly a dozen deterministic tools against SQL. The agent loop is bounded, every tool call is traced with its arguments and a result summary, and the query identity comes from the authenticated session so the model can never act as another user.

---

#### Working languages
Python, C#/.NET, SQL, TypeScript. I ship most of my code with AI coding assistants (Claude Code, Copilot, Cursor) and review every generated change before it reaches production.

Sydney, NSW · full Australian working rights (subclass 485 to 2028), no sponsorship required.
