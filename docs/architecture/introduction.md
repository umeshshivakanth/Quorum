# 1. Introduction
This document defines Quorum's full architecture: the engine, backend, frontend, data and deployment. It is the single source of truth for AI-driven development (BMAD Dev and SM agents). Stories should cite sections of this document and FR/NFR ids from the PRD.

**Starter template:** none. It is a greenfield monorepo. The legacy repo `OptionsTrendDesk` is a **read-only reference**: pure functions and test scenarios get ported, by deliberate choice, story by story.

## 1.1 Change log

| Date | Version | Description | Author |
|---|---|---|---|
| 2026-12-11 | 0.1 | Initial architecture | Claude |
| 2026-12-11 | 0.2 | Owner decision: host on local Docker now; cloud provider (Azure or other) later | Claude |
