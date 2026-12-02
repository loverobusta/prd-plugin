# PRD template

Use these sections in this order. For a solo + AI build, keep sections short and skip team staffing and milestones. For a team build, fill every section in full.

```markdown
# PRD: <Product / Feature name>
_Last updated: <date> · Status: Draft · Version: 0.1_
_Built from: product/goal.md · audience.md · context.md · instructions.md (if present)_

## 1. Objective
One sentence: build <feature> for <user> so they can <action>, leading to <user outcome>.

## 2. Why (problem & evidence)
- The problem today, who feels it, and the evidence (with links)
- Value to the user; value to the business (as a by-product)

## 3. Users & Roles
| Role | Can do | In MVP? |
Personas / ICP (short). User stories: "As a <role>, I want <action> so that <benefit>."

## 4. MVP Scope
**In v1:** …
**Out of scope / later:** …

## 5. High-Level Solution
3–6 big steps of the main flow, plus the Mermaid user-journey flowchart.

## 6. Features & Functional Requirements
For each feature:
- Step-by-step behaviour (every click, state, timing)
- Edge cases & error states
- Acceptance criteria (Given / When / Then)

## 7. Design & UX
Visual style (colours, fonts, tone), key screens, links to mock-ups if any.

## 8. Tech Stack
| Layer | Choice | Why |
framework · back end/DB · auth · styling · hosting

## 9. Data Model / Database Schema
Tables, fields, types, relationships (incl. junction tables), plus a Mermaid erDiagram.

## 10. Architecture & Data Flow
Mermaid diagram(s): how front end, back end and third-party services connect.

## 11. Non-Functional Requirements
Performance / page speed, security & privacy, accessibility, SEO (sitemap, robots, meta, schema markup) if relevant.

## 12. Analytics Events
| Event | Fired when | Properties |

## 13. Success Metrics
| Metric | Type (primary / secondary / guardrail) | Baseline | Target | Time frame |

## 14. Integrations & Deployment
Third-party services, host, build command, output dir, base dir, env var names (never values), backups. Servers and DB endpoints as `{{PLACEHOLDERS}}` only.

## 15. Task Breakdown
Ordered, small build steps (each one testable), starting with the MVP.

## 16. Open Questions
| Question | Asked by | Answer | Status |

## 17. Changelog
| Date | Change | Source (e.g. F-003, review) |
```
