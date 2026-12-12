# AloZen — Digital Office Employee for Businesses

**AloZen** is a cross-industry B2B digital office employee for small and medium-sized businesses (SMEs / KMU). It handles customer service across your existing communication channels and executes internal office tasks in the software your business already uses — within your own business rules, permissions, and approval gates.

- **Website:** [https://alozen.de](https://alozen.de/)
- **Pricing:** [https://alozen.de/preise/](https://alozen.de/preise/)
- **Integrations:** [https://alozen.de/integrationen/](https://alozen.de/integrationen/)
- **14-Day Free Trial (no credit card):** [https://alozen.de/14-tage-test/](https://alozen.de/14-tage-test/)
- **Security & Privacy (GDPR):** [https://alozen.de/sicherheit-daten/](https://alozen.de/sicherheit-daten/)

---

## What AloZen Does

AloZen operates with **two functional roles on one shared, tenant-isolated system**:

1. **Customer Service:** Handles inbound and outbound inquiries across **Phone**, **WhatsApp Business** (official Meta Cloud API), **Email**, **Webchat**, and **Social Media** using your business's rules, knowledge, and connected tools.
2. **Personal Assistant:** Supports business owners and authorized team members via **WhatsApp**, the **AloZen Dashboard**, and connected **AI platforms (Remote MCP)** — managing internal office workflows, research, scheduling, documents, and connected business applications.

All channels share a persistent tenant-scoped context so an inquiry started by phone can be continued via WhatsApp or email without losing history or duplicating work.

---

## AI Platform & MCP Ecosystem

Connect your existing AloZen account to your preferred AI client via **Remote MCP** (`Streamable HTTP` + `OAuth 2.1 + PKCE`, RFC 9728 / RFC 7591):

| Integration | Status | Details |
|---|---|---|
| **Remote MCP Endpoint** | Live | `https://dashboard.alozen.de/mcp` |
| **Anthropic Claude** | Live | Available in the **Claude Connectors Directory** |
| **Google Gemini CLI** | Public (`v1.0.0`) | [alozen1/alozen-gemini-extension](https://github.com/alozen1/alozen-gemini-extension) — `gemini extensions install https://github.com/alozen1/alozen-gemini-extension` |
| **OpenAI ChatGPT** | In review | ChatGPT App / Plugin submission in progress |
| **MCP Examples & Registry Manifest** | Public (`v1.0.0`) | [alozen1/alozen-mcp-examples](https://github.com/alozen1/alozen-mcp-examples) |

Every task delegated through an AI platform runs under the exact same server-side tenant isolation, role permissions, and approval rules as WhatsApp and the AloZen Dashboard.

---

## Plans & Pricing (EUR Net)

All features are included in every plan. Plans differ by monthly usage quotas, not by feature gates.

| Plan | Monthly (net) | Annual (net) | Included Quotas / Month |
|---|---:|---:|---|
| **AloZen S** | 199 € | 1,990 € | 200 cases · 500 phone min · 5 Deep Research · 50 SMS · 1 user |
| **AloZen M** | 499 € | 4,990 € | 600 cases · 1,500 phone min · 15 Deep Research · 150 SMS · 3 users |
| **AloZen L** | 1,199 € | 11,990 € | 1,600 cases · 4,000 phone min · 40 Deep Research · 400 SMS · 10 users |

- **14-day free trial:** Start without a credit card, contract lock-in, or automatic paid renewal ([start trial](https://alozen.de/14-tage-test/)).
- Full pricing and overage details: [https://alozen.de/preise/](https://alozen.de/preise/).

---

## Kurzprofil (Deutsch / DACH)

**AloZen** ist der branchenübergreifende digitale Büromitarbeiter für kleine und mittlere Unternehmen im deutschsprachigen Raum und international. AloZen betreut Kunden über **Telefon**, **WhatsApp Business** (offizielle Meta Cloud API), **E-Mail**, **Webchat** und **Social Media** und erledigt interne Büroarbeit direkt in den vorhandenen Programmen des Betriebs.

- **Sprachen:** Website, Dashboard, Onboarding und Systembenachrichtigungen auf Deutsch, Englisch, Französisch, Türkisch und Arabisch; mehrsprachige Kunden- und Assistentenkommunikation.
- **Datenschutz & Sicherheit:** DSGVO-konforme Verarbeitung, serverseitige Mandanten- und Rollentrennung, konfigurierbare Aufbewahrungsfristen und ausdrückliche Einwilligung vor jeder Gesprächsaufzeichnung ([Sicherheit & Daten](https://alozen.de/sicherheit-daten/)).
- **14 Tage kostenlos testen:** Ohne Kreditkarte und ohne automatische Verlängerung unter [alozen.de/14-tage-test](https://alozen.de/14-tage-test/).

---

## Public Repositories

- **[alozen1/alozen-gemini-extension](https://github.com/alozen1/alozen-gemini-extension)** — Official AloZen extension for Google Gemini CLI (Remote MCP + OAuth 2.1).
- **[alozen1/alozen-mcp-examples](https://github.com/alozen1/alozen-mcp-examples)** — Integration guides, client configurations, and official MCP Registry manifest (`server.json`) for the AloZen Remote MCP Server.

## Legal & Support

- Help & Documentation: [https://alozen.de/hilfe/](https://alozen.de/hilfe/)
- Privacy Policy: [https://alozen.de/datenschutz/](https://alozen.de/datenschutz/)
- Terms of Service: [https://alozen.de/agb/](https://alozen.de/agb/)
- Imprint: [https://alozen.de/impressum/](https://alozen.de/impressum/)
- Contact: [https://alozen.de/kontakt/](https://alozen.de/kontakt/) (`support@alozen.de`)
