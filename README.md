# WritersRoom

WritersRoom is a professional screenplay editor with an integrated AI assistant that helps writers develop and revise their own work. It brings drafting, collaboration, and revision into one workspace, with screenplay-native formatting and Final Draft file exchange.

**Private beta** · **Luca Wheeler, Co-founder & CEO** · Product and software engineering

## Writing and revising

- **Work in screenplay pages.** Format scene headings, action, and dialogue as you type. Pagination handles side-by-side dialogue and adds continuation cues when dialogue crosses a page. Import and export Final Draft (FDX) or Fountain files, and export paginated PDFs.
- **Revise with collaborators.** Edit the same draft in real time, leave comments on specific passages, and mark changes with colored revision sets. Compare a saved version with the current draft and restore an individual edit or an entire version.
- **Plan on a visual outline board.** Arrange story beats on cards. Writers can start with their draft, preview a proposed outline, and explicitly apply a new scene order when ready.

## Scripty

Scripty can discuss a scene or a selected passage using the draft open in the editor, including changes that have yet to sync. It can offer alternative lines at the relevant passage for the writer to accept or dismiss. Writers can also ask it to leave a signed margin note or make an edit directly. Conversations can resume with prior discussion and changes to the draft in context.

## Engineering

The editor uses **Next.js, React, TypeScript, and TipTap**. The same screenplay pagination decisions inform the editable page view and the PDF render plan, so continuation cues and page breaks carry through to export.

A **FastAPI** backend persists script-level **Yjs** updates in **PostgreSQL**. Edits sync over WebSockets, with **Redis pub/sub** relaying changes. On-device persistence helps recover recent work and sync it when the connection returns.

Scripty starts from a screenplay snapshot and incorporates changes from the editor as the conversation progresses. Its conversation service manages context and prompt reuse. A provider-neutral AI gateway handles model routing, usage metering, and spending controls.

## About this repository

This repository contains a public overview of WritersRoom. The product source is proprietary. The features described here reflect the local private beta reviewed in December 2026. Availability varies by beta environment.

[Portfolio](https://lucawheeler.com) · [GitHub profile](https://github.com/lucatwheeler)
