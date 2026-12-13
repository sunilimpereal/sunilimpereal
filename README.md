<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Sunil. Forward Deployed Engineer. I ship agentic AI into real workflows." src="assets/banner-light.svg" width="100%">
</picture>

I work where the problem is. I sit with the people who will use the system, learn how their day actually runs, then build and ship the AI, the backend and the app they open every morning. Right now that means agentic AI for healthcare at **Tata MD**, where I lead a team of 15.

[LinkedIn](https://www.linkedin.com/in/sunil-h-431836190) &nbsp;/&nbsp; [Portfolio](https://sunilimpereal.github.io/portfolio/) &nbsp;/&nbsp; [sunilhari496@gmail.com](mailto:sunilhari496@gmail.com)

<br>

## JAS.AI

**A voice-first copilot for India's community health workers.** An ASHA's phone listens to a home visit, suggests the next question and sets a Green, Yellow or Red triage colour. A doctor edits and signs the plan. Every visit flows into connected digital twins, from patient to household, village, district and state, and a district reviewer's decision changes what the next visit asks.

<img alt="JAS.AI caseload knowledge graph: one health worker's pregnant women, their care contacts, risks, plans and facilities" src="assets/jasai-knowledge-graph.png" width="100%">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/jasai-flow-dark.svg">
  <img alt="How JAS.AI works: listen, extract, triage, sign, learn" src="assets/jasai-flow-light.svg" width="100%">
</picture>

<br>

**Built to be trusted in the field**

- Clinical rules live in versioned protocol files, so they change without a code change
- The AI review can raise a risk colour but never lower it, and a doctor edits and signs every plan
- Every graph node type maps to a FHIR R4 resource
- Kannada, Hindi and English speech, with a built-in matcher when no model key is set
- Backend tests, including live runs against the speech and LLM APIs

<table>
<tr>
<td width="26%" valign="top"><img alt="ASHA device: today's route of homes, ordered by what is due" src="assets/jasai-asha-device.png" width="100%"></td>
<td width="74%" valign="top"><img alt="Patient twin with a 14-day fever forecast and a what-if lever" src="assets/jasai-twin-forecast.png" width="100%"></td>
</tr>
</table>

`FastAPI` `WebSockets` `Sarvam AI` `NetworkX` `React` `TypeScript` `Cytoscape` `Flutter` &nbsp; [**View the repo**](https://github.com/sunilimpereal/jas-ai)

<sub>Hackathon build. Synthetic data, illustrative rules, not for clinical use.</sub>

<br>

## At Tata MD

Lead a 15-person team building agentic AI products for healthcare, and own architecture, code review and production releases.

| | |
|---|---|
| **Agents** | Multi-agent architecture, tool use over the Model Context Protocol, context engineering, an agentic development workflow across the team |
| **Models** | Local LLMs on Ollama, fine-tuning, GPU inference tuned for latency and cost; OpenAI, Gemini and Sarvam AI where they fit better |
| **Voice** | Real-time streaming speech to LLM to speech over WebSockets for live conversations |
| **Apps** | Python and Django services, React web, Flutter mobile |

## Before AI: shipping for clients

Years of building products end to end with the customer in the room.

- **Molex**: Android shop-floor app wired into the company's ERP, with network label printing
- **Mysore Zoo**: ticket-counter POS that issues and scans tickets and produces daily reports
- **Imageminds**: course app for students, with a [Django backend](https://github.com/sunilimpereal/imageminds_backend) on AWS EC2 and S3
- **Key4tours**: website and booking backend for a tour company, deployed with Docker

## Stack

**AI** &nbsp; Agents, MCP, Ollama, fine-tuning, OpenAI, Gemini, Sarvam AI, speech-to-text, text-to-speech<br>
**Backend** &nbsp; Python, FastAPI, Django, PostgreSQL, Redis, WebSockets<br>
**Apps** &nbsp; React, TypeScript, Flutter<br>
**Infra** &nbsp; Docker, AWS
