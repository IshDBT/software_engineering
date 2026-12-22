# Software Engineering Learning Hub

A personal learning repository and engineering handbook for recording notes, architecture playbooks, and weekly tech news across **systems engineering**, **AI & agentic development**, and **core software engineering**.

> 🌐 **Read as an interactive site:** [https://ishdbt.github.io/software_engineering/](https://ishdbt.github.io/software_engineering/) *(full-text search, interactive animations, Mermaid diagrams, and external links automatically open in a new tab)*

---

## Navigation

| Section | Focus Area | Browse |
| :--- | :--- | :--- |
| **About Me** | Background, architecture leadership, career history & contact | [about.md](./about.md) |
| **Systems Engineering** | Distributed systems, databases, networking, OS, cloud & SRE | [systems-engineering/](./systems-engineering/README.md) |
| **AI & Agentic Development** | Multi-agent workflows, LLMs, context engineering, MCP, evals | [ai-and-agentic-dev/](./ai-and-agentic-dev/README.md) |
| **Software Engineering** | Architecture, design patterns, testing, CI/CD, security, DevEx | [software-engineering/](./software-engineering/README.md) |
| **Leadership & Teams** | Engineering management, Agile delivery, coaching, org design | [leadership-and-teams/](./leadership-and-teams/README.md) |
| **Weekly Tech News** | Curated weekly roundups of notable news, releases & papers | [weekly-tech-news/](./weekly-tech-news/README.md) |
| **Resources** | Books, foundational papers, talks, blogs & tools | [resources/](./resources/README.md) |
| **Templates** | Ready-to-use templates for notes, deep dives & weekly news | [templates/](./templates/) |

---

## Featured Notes & Playbooks

- **[Building an Agentic Software Factory: End-to-End Spec-to-Production Delivery](./ai-and-agentic-dev/agentic-software-factory.md)** — Multi-agent spec-driven development with approval gates, separation of duties, a 3-attempt circuit breaker, automated STRIDE security reviews, trunk-based CI/CD, and DORA metrics.

## Latest Weekly Tech News

- **[2026-12-20 (Week 51)](./weekly-tech-news/2026/2026-12-20.md)** — Kubernetes v1.38, Cloudflare's \$8.6B AI CPU deal, Codex & Claude multi-agent oversight studies, and Linux "Dirty Wrap" (`CVE-2026-145930`). *(Browse all issues in [weekly-tech-news/](./weekly-tech-news/README.md))*

---

## Repository Structure

```text
.
├── systems-engineering/       # Distributed systems, storage, networking, reliability
│   └── README.md
├── ai-and-agentic-dev/        # AI engineering, LLM workflows, multi-agent systems
│   ├── README.md
│   └── agentic-software-factory.md
├── software-engineering/      # Architecture, testing, CI/CD, security, DevEx
│   └── README.md
├── leadership-and-teams/      # Engineering management, Agile, coaching, org design
│   ├── README.md
│   └── one-on-ones-coaching-career-growth.md
├── weekly-tech-news/          # Chronological weekly tech digests by year
│   ├── README.md
│   └── 2026/
│       └── YYYY-MM-DD.md
├── resources/                 # Books, papers, talks, and reference links
│   └── README.md
├── templates/                 # Reusable Markdown templates
│   ├── topic-note.md
│   ├── deep-dive.md
│   └── weekly-tech-news.md
└── README.md                  # Central index (this file)
```

---

## Conventions for Easy Discovery

1. **Kebab-case filenames:** Name topic files clearly in lowercase with hyphens (e.g., `consistent-hashing.md`, `mcp-tool-design.md`).
2. **Dated weekly news:** Save weekly digests under `weekly-tech-news/YYYY/YYYY-MM-DD.md`.
3. **Keep folders flat until needed:** Add files directly inside a domain folder; only create a subfolder (e.g., `systems-engineering/databases/`) once a subtopic grows to 4+ notes.
4. **Use frontmatter metadata:** Copy a file from [`templates/`](./templates/) so every note has consistent `date`, `category`, `tags`, and `status` (`seed` -> `growing` -> `evergreen`) for fast search.
5. **Update the section `README.md`:** Add a one-line link to the folder's `README.md` whenever you publish a new note or weekly issue.
