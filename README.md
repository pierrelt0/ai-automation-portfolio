# Pierre Dany Lteif | AI & Automation Developer

Electrical & Electronic Engineering student at USEK, Lebanon. I build practical, bilingual automation systems for business operations, connecting AI models with existing workflows and adding human review where decisions matter.

**Languages:** Arabic, English, French · **Working hours:** compatible with Saudi Arabia / Gulf time zones · **Work:** remote, project-based or hourly.

## Selected independent product projects

| Project | Problem addressed | Demonstrated solution |
| --- | --- | --- |
| **Brain AI / Company Brain** | Teams lose time searching documents and following up on approvals | AI coworker prototype, knowledge retrieval with source references, procurement request routing, task ownership and management briefings |
| **HotelFlow Smart Autopilot** | Independent hotels manually answer repetitive guest emails | Gmail integration, multilingual message classification, approved FAQ lookup, draft review and inventory-aware booking workflow |

These are independently developed product and staging demonstrations, not claims of completed paid client deployments. Private production source, customer records, and credentials are not published here.

### Brain AI — Engineering and procurement use case

A team member submits a material request; the workflow records the request and its owner, checks the approval requirements, and routes it to a manager. The manager can review the request and its audit history. Management can then see open actions and pending approvals alongside its existing ERP.

### HotelFlow — Hospitality use case

Incoming guest messages are classified and matched against approved information. The system prepares a response draft rather than sending unreviewed messages. Owners can inspect exceptions, booking-related requests, and system activity.

## Runnable public example

[Approval workflow sample](examples/approval-workflow.js) — a small, standalone JavaScript example of bilingual material-request routing, duplicate detection, fail-closed approval controls, and audit events. It uses synthetic requests and a deterministic policy rather than a live LLM or customer ERP.

Run with Node.js 18 or later:

```bash
node examples/approval-workflow.js
```

## Approach

- Start with the business process, its inputs, owners and exceptions.
- Integrate existing systems using APIs rather than requiring a full replacement.
- Use structured outputs and validation before acting on AI suggestions.
- Keep high-impact actions behind human approval, with audit records and safe defaults.
- Deliver clear implementation documentation, demonstrations and acceptance tests.

## التركيز المهني

مطوّر حلول أتمتة وذكاء اصطناعي، أدرس الهندسة الكهربائية والإلكترونية. أعمل على بناء أنظمة تساعد الفرق على معالجة البريد الإلكتروني، البحث في المستندات، تنظيم طلبات المشتريات والموافقات، وتلخيص العمليات للإدارة. أفضّل ربط الحلول بالأنظمة الموجودة مع مراعاة المراجعة البشرية وأمان البيانات.

متاح للتعاون عن بُعد مع الفرق في السعودية ودول الخليج.
