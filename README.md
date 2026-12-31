<a href="https://yurev.uk"><img src="assets/banner.png" width="1200" alt="Yura Yurev, Senior Full-Stack Engineer in London. The banner links to yurev.uk"></a>

# Yura Yurev, Senior Full-Stack Engineer in London

I’ve spent more than 10 years building business software in PHP and JavaScript. At Currency Solutions in London, I work on a Symfony platform and its AWS infrastructure. I also built CS Phone, the desktop app that took over all calling features from our CRM.

I build my own products in Laravel, from a search engine for European legislation to a service that connects Garmin data to AI assistants. Before moving into software engineering, I worked on business systems implementation. I hold an MBA.

**[CV 2027 (PDF)](https://yurev.uk/cv_yura_yurev_2027.pdf)** · [Full work history](https://yurev.uk/cv/) · [Portfolio](https://yurev.uk) · [LinkedIn](https://www.linkedin.com/in/yura-yurev-67a685182/) · [mail@yurev.uk](mailto:mail@yurev.uk)

## Products I built

<a href="https://sportadviser.co.uk/"><img src="assets/sport-adviser.jpg" width="32%" alt="Sport Adviser home page: connect ChatGPT and Claude to your Garmin data"></a>
<a href="https://novella.observer/"><img src="assets/novella.jpg" width="32%" alt="Novella home page: know about a change before it affects you"></a>
<a href="https://specchietto.store/"><img src="assets/specchietto-store.jpg" width="32%" alt="Specchietto.store home page in Italian: find a car mirror by plate number on WhatsApp"></a>

### [Sport Adviser](https://sportadviser.co.uk/) · Garmin data for AI assistants

Ask ChatGPT, Claude or Gemini about your training, sleep and recovery, then send a workout to your watch. I built the Laravel MCP server with around 70 tools, access controls, spending limits and automatic failover between providers. The test suite has about 16,000 automated tests. [Connection guide](https://github.com/yurievyuri/garmin-mcp-server)

### [Novella](https://novella.observer/) · Tracking changes to European legislation

Novella shows what changed between editions of a law and how EU directives become national law. I built a multilingual retrieval-augmented generation (RAG) pipeline that combines keyword and vector search in PostgreSQL with pgvector. A language model checks links between documents against quoted passages.

### [Specchietto.store](https://specchietto.store/) · Car mirrors over WhatsApp

I built a trilingual shop for Tutto Per Quattro in Turin using Laravel, Stripe and Twilio. Customers send a number plate or registration document over WhatsApp. The assistant matches the car to a mirror, creates an order and sends a payment link. I used language models to extract vehicle compatibility data for around 7,700 parts. The results went through human review.

## Selected work for companies

- **CS Phone at Currency Solutions.** I redesigned the interface from scratch and built the app with Electron and WebRTC for Windows, macOS and Linux. I also rebuilt the Asterisk phone system and linked call routing to customer records.
- **Test servers on AWS.** Provisioning a server for a new feature used to take over an hour by hand. I automated it with AWS Step Functions, bringing setup time down to about 10 minutes.
- **Symfony and operations.** I mentored two developers at Currency Solutions and introduced distributed tracing with OpenTelemetry and Grafana. I set up blue/green releases without downtime at both Currency Solutions and Provident Estate.
- **Team lead at Provident Estate.** In this part-time role, I led a team of four developers and designers and built a live KPI dashboard with React, Next.js and TypeScript for a company of 500 people.

## Open source

- **[claude-starter](https://github.com/yurievyuri/claude-starter)** provides engineering rules for Claude Code projects. The rules explain which failures they prevent. Rules under CC BY 4.0, scripts under MIT.
- **[website-editorial-rules](https://github.com/yurievyuri/website-editorial-rules)** covers writing, fact-checking and preparing website content for search and AI assistants. Rules under CC BY 4.0, tools under MIT.
- **[php-address-parser](https://github.com/yurievyuri/php-address-parser)** splits free-form postal addresses into street, city, postcode and country in PHP 8.2+. MIT.
- **[macproxy](https://github.com/yurievyuri/macproxy)** gives apps and AI agents individual keys to access Calendar and Reminders on a Mac. MIT.

## Yura Yurev: key facts

| | |
|---|---|
| **Current job** | Senior Developer at [Currency Solutions](https://currencysolutions.com), London, since July 2023 |
| **Specialism** | Legacy modernisation, CRM integrations, telephony and cloud infrastructure |
| **Core stack** | PHP, Symfony, Laravel, JavaScript, TypeScript, React, Next.js, AWS, Go for services and tooling |
| **AI work** | MCP servers, RAG, hybrid search, PostgreSQL with pgvector, model routing |
| **Open to** | Senior full-stack, senior backend and hands-on tech lead roles |
| **Languages** | English (full working proficiency), Russian (native) |
| **Name** | Also spelled Yuri Yuriev; in Russian, Юрий Юрьев |

Every role with its dates is in the [CV](https://yurev.uk/cv/). A plain-text version for AI assistants is at [yurev.uk/llms-full.txt](https://yurev.uk/llms-full.txt).
