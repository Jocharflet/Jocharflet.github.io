# John Fletcher: Data and AI Governance Portfolio

A static portfolio site for John Fletcher, data, privacy, and AI governance practitioner. It presents practical data governance and AI governance work as inspectable artifacts: case studies, reusable templates, and a checklist.

Every case study is labeled at the top as either **hypothetical** or **anonymized**.

## Contents

| Path | Description |
|---|---|
| `index.html` | Home page: short bio and links to case studies, templates, resume, and LinkedIn |
| `case-studies.html` | Index of all case studies, with a note on how to read them |
| `lab.html` | Hands-on lab index: real work built in John's own Azure and Microsoft 365 lab tenant (sanitized placeholders) |
| `lab/*.html` | Lab pages: secure-RAG trimming, unstructured-to-AI-ready, Purview label audit, AI gateway design, architecture blueprint, data element lifecycle, onboarding runbook |
| `templates.html` | Index of all templates and checklists |
| `publications.html` | The AI Governance Playbook: description, contents, excerpt, and free PDF download |
| `downloads/AI_Governance_Playbook_Fletcher_2026-12.pdf` | The AI Governance Playbook, free edition (CC BY-NC 4.0) |
| `about.html` | Professional bio, selected experience (employer names omitted), and contact details |
| `projects/ai-assistant-governance-review.html` | Hypothetical case study: governance review of a generative AI assistant for a 250-person firm |
| `projects/vendor-ai-due-diligence.html` | Hypothetical case study: due diligence on AI features in an HR platform before contract renewal |
| `projects/hr-agent-governance-review.html` | Hypothetical case study: governing an AI agent that reads and writes HR records |
| `projects/policy-to-configuration.html` | Illustrative walkthrough: one control from policy to Purview/Entra configuration to audit evidence |
| `projects/enterprise-identity-platform.html` | Anonymized case study: greenfield Microsoft Active Directory build and consolidation of six legacy domains (2012 to 2016) |
| `projects/ai-ready-hr-data-foundation.html` | Anonymized case study: HR data governance standards, Purview classification, and governed Fabric target state (2023 to 2026) |
| `projects/non-human-identity-controls.html` | Anonymized case study: Entra ID controls and audit logging for AI agent identities (2023 to 2026) |
| `projects/privacy-by-design-integration.html` | Anonymized case study: privacy-by-design HR integration architecture and centralized HR data store (2016 to 2026) |
| `templates/risk-tiering-tool.html` | Interactive AI risk tiering tool (plain JavaScript, runs in the browser) |
| `templates/ai-system-inventory.html` | Blank AI system inventory and intake template |
| `templates/risk-register.html` | Blank AI risk register with scoring guide |
| `templates/ai-ready-data-checklist.html` | Checklist for deciding whether data is ready for AI use |
| `templates/data-classification-outline.html` | Data classification levels, sensitivity labels, DLP, and AI-use rules |
| `templates/non-human-identity-checklist.html` | Controls for service identities and AI agent identities |
| `templates/integration-data-handling-checklist.html` | Design-time review of how an integration handles personal and confidential data |
| `resume/John-Fletcher-Resume.pdf` | Standard resume (not anonymized; includes employer names) |
| `templates/ai-incident-response-playbook.html` | Playbook for detecting, containing, and learning from AI incidents |
| `templates/ai-use-policy-template.html` | Adaptable AI acceptable use policy for staff |
| `templates/vendor-ai-questionnaire.html` | Scored questionnaire for vendors using AI on your data |
| `templates/system-card.html` | System card for a deployed AI system |
| `templates/dpia-outline.html` | Data protection impact assessment outline for AI systems |
| `templates/maturity-assessment.html` | AI governance maturity scoring sheet |
| `templates/board-reporting-template.html` | One-page quarterly board and executive report |
| `css/style.css` | Shared stylesheet for all pages |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |
| `favicon.svg`, `apple-touch-icon.png` | Site icon (JF monogram) |
| `images/share-card.png` | 1200x630 link preview image used by Open Graph and Twitter tags |
| `sitemap.xml`, `robots.txt` | Search engine sitemap (regenerated on each publish) |

No build step, frameworks, or external dependencies. Templates print cleanly (navigation is hidden in print view), so they can be saved as PDF from the browser.

## Page head and footer

Every page carries a canonical link, icon links, Open Graph and Twitter card tags between `<!-- meta:start -->` and `<!-- meta:end -->`, and a contact line in the footer. These are added by a small script before each publish; if you edit by hand, copy the block from another page and change the URL, title and description.

## Lab pages

Lab pages describe real work in a single-user lab tenant with synthetic data. Replace tenant domain, resource names, IDs, script names, and region with placeholders such as `<function-app>`. Do not state EU AI Act dates; point to the HIAG AI Rules Tracker instead.

## Anonymization rule

Case studies drawn from real work are anonymized: major platform names are used, but employer names, client names, and company-specific figures are not. Keep to that rule when adding new ones. The resume PDF is the exception: it is a standard resume and keeps employer names.

## View locally

Open `index.html` in a browser. All links are relative, so this works without a server.

To serve it over HTTP instead (closer to how it behaves when hosted):

```bash
cd portfolio
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a GitHub repository and push the contents of this folder to the root of the `main` branch.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. The site will be published at `https://<username>.github.io/<repository>/` after a short delay.

To publish at `https://<username>.github.io/` instead, name the repository `<username>.github.io`.

## Deploy to Azure Static Web Apps

1. Push this folder to a GitHub repository (as above).
2. In the Azure portal, create a **Static Web App** and connect it to the repository and branch.
3. In the build details, choose the **Custom** preset (or **HTML**, if offered), set **App location** to `/`, and leave **Api location** and **Output location** empty.
4. Azure adds a GitHub Actions workflow to the repository and deploys on each push to the branch.

Azure's portal options change from time to time; check the current Azure Static Web Apps documentation if the screens differ from the steps above.
