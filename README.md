# Tessera One — The Intent-First Operations Framework

![Tessera One Preview](./preview.jpeg)

> **Interactive Concept Showcase** — An explorable walkthrough of the framework behind **Tessera** and **Tessera One**.

---

## About This Repository

This repository hosts the **public interactive presentation** explaining the design philosophy and architecture behind **Tessera** (decision & governance) and **Tessera One** (automated orchestration).

The **full production codebase is already developed** and maintained in a **private repository**. This page exists purely to let engineers, architects, and leadership click through the core concepts firsthand instead of reading static slide decks.

---

## Core Concepts Covered

1. **Intent-First Front Door (ITIL Behind the Scenes)**
   * Users state what they want to accomplish (e.g., `firewall`) instead of guessing whether a request is an SR, Incident, or Change, or which resolver group owns it.
   * Structured dynamic payloads (`Source`, `Destination`, `Port`, etc.) with pre-flight validation replace Excel and Word attachments.

2. **Master Ownership, Parallel Child Tickets & Weightage**
   * Requesters retain visibility and ownership of the Master Ticket while work fans out into parallel or sequential child tickets (e.g., Network and Security assessments).
   * Shared-ownership weightage (e.g., `1.0` senior vs. `0.5 / 0.5` co-assignees) keeps effort, credit, and accountability transparent.

3. **CMDB Reference / Mapping Model**
   * Avoids both the "Everything is a CI" bloat model and flat spreadsheet sprawl.
   * Lightweight Instance CIs map to shared Product/Model catalogs (update an **EOSL** date once and it reflects everywhere), separate Contract records, and on-demand Build/Run config layers.

4. **5×5 Math-Based Risk Matrix**
   * Replaces gut-feel dropdowns with transparent arithmetic derived from CMDB blast radius and asset exposure (e.g., Production vs. UAT, Core DB vs. isolated Tenable scanner, nearing EOSL), adjusted by verified controls.
   * Manual risk overrides are allowed, but they are loudly logged with name, timestamp, and written justification.

5. **OGAL (Open Governance Automation Language)**
   * Human-readable, YAML-based policy rules that compliance and risk owners can read and edit directly—removing the translation gap between policy owners and tool administrators.
   * Doubles as an **offline-first ticket intent format**: draft requests locally when off the intranet and import them directly once connected.

6. **Tessera One Orchestration**
   * Connects approved, validated tickets to an orchestrator running pre-tested, Git-versioned playbooks—freezing the execution logic and only injecting validated parameters, then writing logs back to the Master Ticket.

7. **Ecosystem Roadmap**
   * Unifying ticketing with automated document review gates, learning readiness, **RAG** over institutional memory, and **anomaly hunting** to separate structural process friction from team habits.

---

## Interested in Seeing the Full Product?

Since the full **Tessera One** platform is currently private, feel free to reach out to me directly or leave a message on GitHub (`@Zen1988`) if you'd like to discuss the framework, compare notes on enterprise IT operations, or arrange a walkthrough.
