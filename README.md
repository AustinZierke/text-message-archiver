# Text Message Archiver

**A cross-platform project to backup, securely archive, search, review, and export text messages (SMS, iMessage, RCS, MMS) from iPhone and Android devices.**

Local-first, privacy-focused design with support for threaded conversations, attachments, rich metadata, and multiple export formats. Ideal for personal archives, family history, legal preservation, veteran deployment logs, or anyone needing reliable message portability and searchability beyond native apps.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Table of Contents
- [Overview & Motivation](#overview--motivation)
- [Core Features](#core-features)
- [Platform Support & Challenges](#platform-support--challenges)
- [Architecture](#architecture)
- [Recommended Tech Stack](#recommended-tech-stack)
- [Project Roadmap & MVP](#project-roadmap--mvp)
- [Security, Privacy & Legal Considerations](#security-privacy--legal-considerations)
- [Getting Started](#getting-started)
- [Contributing](#contributing)
- [License](#license)

## Overview & Motivation

Native messaging apps (Messages on iOS, Google Messages/SMS apps on Android) excel at real-time use but fall short for long-term archival:

- Limited search across years of history
- No easy bulk export or cross-device portability
- Backups are often opaque or tied to specific ecosystems (iCloud vs Google)
- Attachments and rich features (reactions, edits, typing indicators) are hard to preserve faithfully
- Deleted or old messages can be difficult to recover

This project addresses those gaps with a **unified archiver and viewer**:

- Extract from device backups or directly (where permitted)
- Normalize data into a portable, queryable format
- Provide a beautiful, searchable desktop/mobile viewer mimicking native threading
- Enable secure local storage + optional encrypted cloud sync
- Support exports for legal, sentimental, or compliance needs (PDF with preserved formatting, HTML, JSON, CSV)

**Target Use Cases**:
- Personal/family message preservation (e.g., conversations with loved ones, milestone chats)
- Veteran and military families: deployment communications, deployment logs
- Legal/evidence archiving (with hash verification for authenticity)
- Transitioning phones or platforms without losing history
- Researchers or journalists needing searchable message corpora (with consent)

The project emphasizes **consent, privacy, and user control** — all processing happens locally by default.

## Core Features

### Backup & Extraction
- Android: Direct via ContentProvider (READ_SMS/MMS permissions, user-granted)
- iOS: Parse encrypted iTunes/Finder backups or Mac `~/Library/Messages/chat.db` (no jailbreak)
- Support for SMS, MMS, iMessage, RCS where data is available
- Handle attachments (photos, videos, audio, stickers, location shares)
- Incremental/differential backups with deduplication
- Scheduled or on-demand backups with progress notifications

### Review & Viewer
- Threaded conversation view (like native Messages app)
- Full-text search across all messages, contacts, dates, keywords
- Filters: sent/received, media-only, date range, specific contacts/groups
- Rich rendering: reactions, message edits, read receipts (where extractable), timestamps with timezone handling
- Media gallery per thread or global
- Jump to date / conversation timeline scrubber
- Dark mode, accessibility support, large-text friendly

### Storage & Security
- Local SQLite + JSON/Parquet for portability
- AES-256 encryption at rest with biometric/PIN unlock
- Optional E2EE cloud sync (e.g., via Supabase, custom S3, or your own ArmorArc-inspired secure backend)
- Deduplication and compression for large histories (10k–100k+ messages)
- Audit logging of access/export events

### Export & Portability
- PDF export preserving visual "bubble" formatting and attachments
- HTML single-file or folder export (self-contained, printable)
- JSON/CSV for analysis or import into other tools
- Selective export (single thread, date range, search results)
- Hash manifests for integrity verification (useful for legal holds)

### Cross-Platform & Extensibility
- Mobile app (Android + iOS) for on-device backup
- Desktop companion (Windows/Mac/Linux) for powerful iOS backup parsing and rich viewing
- Web viewer option (React/Vue or Flutter web)
- Plugin architecture for future parsers (e.g., WhatsApp, Signal, Telegram bridges — consent required)

## Platform Support & Challenges

### iOS (More Complex)
- No direct app sandbox access to `chat.db`
- Primary path: Parse iTunes/Finder encrypted backups (tools like iLEAPP, iBackup Viewer, or custom Rust/Python parsers)
- Alternative: Mac with iCloud Messages enabled → read `~/Library/Messages/chat.db` directly
- Challenges: Evolving SQLite schema per iOS version, attachment paths, deleted message recovery, group chat metadata, rich features (edits/reactions in newer iOS)
- Existing open-source inspiration: `imessage-exporter` (Rust CLI)

### Android (More Direct)
- Use `android.provider.Telephony` ContentProvider
- Libraries/patterns from open-source projects like "SMS Backup & Restore" (XML format)
- RCS support via Google Messages or carrier apps adds complexity (media, typing states)
- Easier permission model but still requires explicit user consent each time or via runtime permissions

### Edge Cases Handled
- Very large histories and media-heavy threads
- International numbers, short codes, group chats with many participants
- Corrupted or partial backups
- Timezone and daylight-saving edge cases in timestamps
- Deleted messages recoverable from some backup formats
- OS updates that change internal formats (version pinning + fallbacks)

## Architecture

**Hybrid Desktop + Mobile Design** (recommended for best iOS support + mobile convenience):

```
User Devices
  ├── Android Phone → Direct backup via mobile app (Flutter)
  └── iPhone → Create backup (iTunes/Finder or Mac) → Import to Desktop tool or mobile companion

Processing Layer
  ├── Parser/Normalizer (Rust or Python core for speed & reliability)
  │     ├── iOS: chat.db / SMS.db extraction + attachment copying
  │     └── Android: ContentResolver queries → standardized schema
  ├── Data Model: Unified JSON schema (message_id, thread_id, timestamp, sender, body, attachments[], metadata, hash)
  └── Storage: Encrypted SQLite (local) + optional remote

Viewer / UI Layer
  ├── Flutter Mobile App (Android/iOS) — on-device backup + lightweight viewer
  ├── Flutter Desktop or Tauri/Electron — full-featured rich viewer + parser
  └── Optional Web App (React + Vite or Flutter web) for browser access

Search & AI Layer (Future)
  ├── Full-text search (SQLite FTS5 or Meilisearch)
  └── Optional local LLM summarization / semantic search (e.g., via Ollama or on-device models)
```

**Data Flow**:
1. Extract → Parse → Normalize to canonical schema
2. Encrypt & store locally (deduped)
3. Index for fast search
4. Render in threaded UI with media previews
5. Export on demand with integrity proofs

## Recommended Tech Stack

### Primary (Cross-Platform)
- **Flutter (Dart)**: Single codebase for mobile (Android/iOS) + desktop. Excellent plugin ecosystem (`sqflite`, `permission_handler`, `file_picker`, `path_provider`, `share_plus`, `pdf` for exports).
- **State Management**: Riverpod or Bloc

### Parsing & Backend Core (Performance-Critical)
- **Rust**: For robust iOS backup parsers (inspired by `imessage-exporter`). Fast, safe, great for CLI + FFI to Flutter.
- **Python (Alternative/Prototyping)**: Rapid iteration with libraries like `sqlite3`, `pandas` for normalization. Good for desktop scripts initially.

### Storage & Search
- Local: SQLite + JSON files + optional Parquet for analytics
- Search: Built-in FTS + optional Typesense/Meilisearch self-hosted
- Encryption: `aes` crate (Rust) or platform crypto + Flutter secure storage

### Optional Cloud / Sync
- Supabase (Postgres + Auth + Storage) with client-side encryption
- Custom S3-compatible with E2EE (your ArmorArc ideas could extend here)
- Firebase (with caution on data sensitivity)

### UI/Export Extras
- PDF generation: `pdf` package or headless browser
- Theming: Material You or custom design system mimicking Messages

**Why Flutter?** Best balance of single-codebase reach, performance on mobile/desktop, and rich widget set for a Messages-like experience. Native Swift/Kotlin possible for deeper integration but higher maintenance.

## Project Roadmap & MVP

### Phase 1: MVP (2–6 weeks part-time)
- [ ] Desktop CLI/script: Parse sample iOS backup or Android XML → normalized JSON
- [ ] Simple web or Flutter viewer: List threads, open conversation, basic search
- [ ] Android permission + direct SMS read prototype
- [ ] Local encrypted storage + basic export (JSON/HTML)
- [ ] Documentation: Setup, data model, contribution guide

### Phase 2: Core Polish
- [ ] Full threaded UI with media, reactions, attachments
- [ ] iOS backup parser (Rust) integrated
- [ ] Incremental backups & deduplication
- [ ] PDF export with visual fidelity
- [ ] Settings: encryption toggle, backup schedule, storage location

### Phase 3: Advanced
- [ ] Cross-device sync (encrypted)
- [ ] AI-assisted search/summarization (local models)
- [ ] Multi-account / family sharing (consent flows)
- [ ] Legal-grade export (hashes, chain-of-custody metadata)
- [ ] Mobile app store release (with clear privacy policy)

### Stretch / Future
- Bridges to other messengers (with explicit consent)
- Integration with veteran tools / DefyDefeat-style non-profits
- Self-hosted server option for families

## Security, Privacy & Legal Considerations

**Privacy First**:
- All core processing is local by default. No telemetry or phoning home.
- User explicitly grants permissions; no background collection.
- Encrypted at rest; optional E2EE for any cloud component.
- Clear data deletion tools and export-your-data flows.

**Legal & Ethical**:
- **Your own device**: Fully legal and straightforward.
- **Messages involving others**: Obtain consent where required. One-party vs. two-party consent laws vary by jurisdiction (Florida is a two-party consent state for certain recordings).
- **Exporting for legal use**: Provide cryptographic hashes and metadata for authenticity verification.
- **Platform Policies**: App Store / Play Store review may scrutinize SMS access; document user-initiated flows clearly.
- **Data Sensitivity**: Treat message archives like medical or financial records — high sensitivity.

**Warnings in App**:
- Clear notices about consent and intended personal use only.
- Option to exclude specific threads or contacts.

This project does **not** encourage or support unauthorized access to others' messages.

## Getting Started

> **Note**: This is an early-stage open project. Active development is just beginning.

### Prerequisites (Future)
- Flutter SDK
- Rust toolchain (for parsers)
- Python 3 (for prototyping)
- Android Studio / Xcode for mobile testing

### Quick Prototype Ideas
1. Fork this repo
2. Start with a Python script to parse a sample `chat.db` from an iOS backup (tools like iLEAPP can help extract)
3. Or use Android emulator + `adb` to explore SMS ContentProvider
4. Build a simple HTML/JS viewer for the normalized JSON

See `docs/` (coming soon) for detailed data model and parser specs.

Contributions welcome even at this early stage — especially parser improvements, UI mocks, or documentation.

## Contributing

We welcome contributions of all kinds:
- Bug reports & feature requests via Issues
- Pull requests for parsers, UI components, documentation
- Testing on real devices (especially older iOS/Android versions)
- Design feedback on the viewer experience

Please read `CONTRIBUTING.md` (to be added) and follow the Code of Conduct.

When contributing parsers or exporters, prioritize:
- Accuracy and fidelity to original data
- Performance on large histories
- Clear handling of edge cases and deleted messages
- Strong test coverage with sample (anonymized) data

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

You are free to use, modify, and distribute for personal or commercial purposes, provided attribution is maintained.

---

**Built with care for privacy, preservation, and practical utility.**

*If you're a veteran, family member, or someone with important messages to protect — this tool is for you.*

For questions or collaboration ideas, open an issue or reach out.
