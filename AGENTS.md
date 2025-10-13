# Jules Agent Authoring Guide — Fumadocs

This document provides **Jules** with clear, structured guidance on how to author documentation inside the `apps/dev-doc/content/docs` directory using **Fumadocs**. It integrates modern writing patterns inspired by *Google DeepMind’s agent documentation approach* — focusing on clarity, modularity, and reasoning transparency for maintainable technical docs.

---

## 🎯 Purpose

This guide teaches how to write, structure, and maintain documentation in **Fumadocs** for the monorepo project — covering MDX syntax, JSON routing configuration, linking, Mermaid diagrams, and TypeScript Twoslash code examples. The emphasis is on readable, consistent, and reproducible developer documentation.

---

## 🧭 Core Principles (DeepMind-style authoring)

When writing docs as an intelligent agent (like Jules):

1. **Be modular** — each MDX file should explain one concept or workflow.
2. **Be factual** — use real examples from the repo; avoid filler or theory.
3. **Be link-aware** — use internal linking for context and external links for references.
4. **Be visual** — use Mermaid for flowcharts, and Files/Code components for structure.
5. **Be type-safe** — demonstrate features with `twoslash` TypeScript examples.

---

## 📂 Recommended Folder Structure

Example directory layout under `apps/dev-doc/content/docs`:

```
index.mdx                   # Root landing page for docs
getting-started.mdx         # /docs/getting-started
architecture.mdx            # /docs/architecture
modules/
  index.mdx                 # /docs/modules
  ecommerce.mdx             # /docs/modules/ecommerce
  auth.mdx                  # /docs/modules/auth
  payments.mdx              # /docs/modules/payments
agent.md                    # This file (authoring guide)
```

Each folder’s `index.mdx` serves as the landing route for that section. Fumadocs automatically maps structure → routing.

---

## 🪶 Frontmatter Rules

All MDX files begin with YAML frontmatter. Example:

```md
---
title: "Ecommerce Overview"
description: "Structure, logic, and components of the ecommerce module."
sidebarPosition: 1
---
```

Frontmatter defines metadata, sidebar order, and auto-generates H1 titles.

---

## 🧩 Linking Between Docs

Use **Fumadocs Link** for all internal navigation:

```mdx
import Link from 'fumadocs-core/link';

<Link href="/docs/modules/ecommerce">Go to Ecommerce</Link>
```

Avoid raw `<a>` tags — they won’t prefetch or maintain internal routing consistency.

For relative links in Markdown:

```md
[Next Step](./architecture.mdx)
```

---

## 🧱 Using Fumadocs UI Components

Fumadocs provides styled UI components for consistent documentation visuals.

Example:

```mdx
import { Cards, Card } from 'fumadocs-ui/components/cards';
import { Files, Folder, File } from 'fumadocs-ui/components/files';

<Cards>
  <Card title="Setup Guide" href="/docs/getting-started">Begin here</Card>
  <Card title="API Reference" href="/docs/api">API</Card>
</Cards>

<Files>
  <Folder name="apps" defaultOpen>
    <File name="dev-doc/layout.tsx" />
  </Folder>
</Files>
```

Use these to visualize repo structure, workflows, and navigation.

---

## 🧮 Mermaid Diagrams

Use Mermaid for visual diagrams or flowcharts. Either fenced code blocks or a client-side component.

Example:

```mermaid
flowchart LR
  A[User] --> B{Login}
  B -->|Success| C[Dashboard]
  B -->|Fail| D[Error]
```

If you prefer runtime rendering:

```mdx
import { Mermaid } from '@/components/mdx/Mermaid';
<Mermaid chart={`flowchart TD\nA-->B`} />
```

---

## 🧠 Code Samples with Twoslash

Enable rich code examples using **Twoslash** with TypeScript or TSX.

```ts twoslash
const title: string = 'Fumadocs'
title.toUppercase() // ❌ Type error: 'toUppercase' does not exist
```

Ensure `fumadocs-twoslash` and `typescript` are installed and properly externalized in your Next.js config.

---

## 🧾 Writing in JSON (Optional)

Fumadocs allows certain metadata and sidebar configuration via JSON.

Example: `sidebar.json`

```json
[
  { "title": "Getting Started", "path": "/docs/getting-started" },
  { "title": "Architecture", "path": "/docs/architecture" }
]
```

This file can be imported to build a dynamic sidebar or nav component.

---

## 🧰 Developer Notes

* Use **MDX for content**, **JSON for routes**, **Mermaid for visuals**, **Twoslash for code clarity**.
* Keep topics scoped and interlinked.
* Commit changes with descriptive messages (e.g. `docs(agent): add Twoslash example for payments module`).

---

## ✅ Authoring Checklist

* [ ] Create or update MDX in `apps/dev-doc/content/docs`
* [ ] Add proper frontmatter with title and description
* [ ] Use `Link` for navigation
* [ ] Include examples or visuals (Mermaid or Files)
* [ ] Test Twoslash code output
* [ ] Run `pnpm dev` to preview the rendered docs

---

## 🧩 Reference Resources

* [Fumadocs Documentation](https://fumadocs.vercel.app)
* [Twoslash Playground](https://www.typescriptlang.org/dev/twoslash)
* [Mermaid Live Editor](https://mermaid.live)

---

**Maintainer:** Jules
**Path:** `apps/dev-doc/content/docs/agent.md`
**Last Updated:** $(new Date().toISOString().split('T')[0])
