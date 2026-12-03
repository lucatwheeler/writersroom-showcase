# WritersRoom

**A professional screenplay editor with integrated AI designed to enhance writers rather than replace them.**

**Status:** private beta · **Role:** Founder & CEO, product and software engineering · **Source:** proprietary

WritersRoom combines the practical requirements of professional screenwriting with creative assistance inside the writing environment. It is an editor first: writers work on their own pages, collaborate, revise and exchange Final Draft files. AI works with the live draft rather than requiring a separate upload-and-chat workflow.

## Product

- Professional screenplay formatting and pagination, with Final Draft (FDX) import/export.
- Real-time collaborative editing and local persistence for offline recovery.
- An editor-integrated assistant with current screenplay context, conversation memory and in-place suggestions.
- Outline and review workspaces alongside the screenplay.

## Engineering

The application uses **Next.js / React / TypeScript**, a **FastAPI / Python** backend, PostgreSQL, script-level **Yjs CRDT** collaboration and **Redis pub/sub**.

The current local beta assistant works with a screenplay snapshot plus subsequent editor changes. Conversation history and prompt-cache management support continuity; a provider-neutral gateway handles model routing, usage metering and spending limits. In-place suggestions let the writer choose what to accept.

```mermaid
flowchart LR
    W[Writer] --> E[Screenplay editor]
    E <--> C[Collaborative document & persistence]
    E --> A[Assistant: live draft & conversation]
    A --> G[Model gateway: routing, caching & spend controls]
    A --> S[Suggestions inside the editor]
    S --> W
```

**Selected design decisions**

- Keep professional editing, collaboration and file interoperability central to the product.
- Give the assistant current editor context, including unsaved changes, rather than relying solely on previously uploaded text.
- Preserve conversation continuity while managing context size and inference costs.
- Keep model selection outside application business logic so providers can change without rebuilding the product.

## About this repository

This is a public product and architecture overview, **not** the product source or an open registration endpoint. It contains no studio screenplay material, private conversations, credentials or production data.

The description reflects the local beta reviewed on December 3, 2026. It does not imply that every beta capability has been publicly deployed.

[Portfolio](https://lucawheeler.com) · [Luca Wheeler](https://github.com/lucatwheeler)
