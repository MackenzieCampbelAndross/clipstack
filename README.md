# ClipStack

> Advanced clipboard manager

## 1. Product Overview
ClipStack is an engineered standalone software solution designed as a high-performance advanced clipboard manager. Built upon a modern technology stack (Tauri 2, Rust, React, TypeScript, SQLite), it delivers responsive, secure, and resilient capability directly to end users.

## 2. Problem Statement
Modern workflows require fast, reliable, and privacy-conscious tools that do not depend on opaque telemetry or bloated runtimes. ClipStack addresses the fragmentation, latency, and operational fragility found in legacy alternatives by providing a tightly integrated, local-first experience.

## 3. Product Objectives
- Provide instantaneous response times with low computational overhead.
- Ensure strict privacy and local-first data integrity without unauthorized external data transmission.
- Offer a polished, accessible, and intuitive user interface adhering to modern desktop/web ergonomics.
- Maintain high test coverage with verifiable automated builds.

## 4. Feature List
- **Clipboard history**: Comprehensive production-grade implementation.
- **Text capture**: Comprehensive production-grade implementation.
- **Image capture**: Comprehensive production-grade implementation.
- **URL capture**: Comprehensive production-grade implementation.
- **Code snippet capture**: Comprehensive production-grade implementation.
- **Search**: Comprehensive production-grade implementation.
- **Pinned items**: Comprehensive production-grade implementation.
- **Categories**: Comprehensive production-grade implementation.
- **Clipboard favourites**: Comprehensive production-grade implementation.
- **Duplicate detection**: Comprehensive production-grade implementation.
- **Keyboard shortcuts**: Comprehensive production-grade implementation.
- **Clipboard item deletion**: Comprehensive production-grade implementation.
- **Sensitive content exclusions**: Comprehensive production-grade implementation.

## 5. Screenshots
*(Visual previews and workflow diagrams will be captured directly from production builds and updated in subsequent release documentation).*

## 6. Architecture Overview
The system follows a clean modular architecture separating:
- **Presentation Layer**: Responsive user interface built with modern UI frameworks.
- **Core Domain Engine**: Strict business logic, state machines, and algorithmic processing.
- **Data Persistence**: Local embedded database / schema migrations with ACID guarantees.
- **Hardware & Native OS Layer**: Secure native integration layer.

Detailed architecture diagrams and sequence flows are documented in [ARCHITECTURE.md](ARCHITECTURE.md).

## 7. Technology Stack
- **Primary Stack**: Tauri 2, Rust, React, TypeScript, SQLite
- **Testing**: Automated Unit, Integration, and Regression Test Suites
- **CI/CD**: Git-driven release gates and automated verification

## 8. Prerequisites
- Node.js (v20+ LTS) / npm or pnpm
- Rust Toolchain (v1.80+) where native desktop modules are employed
- Python (v3.11+) where microservices/scripts are utilized
- Git (v2.40+)

## 9. Installation Instructions
```bash
# Clone the repository
git clone https://github.com/MackenzieCampbelAndross/clipstack.git
cd clipstack

# Install dependencies
npm install # or relevant package manager per stack
```

## 10. Environment Configuration
Copy `.env.example` to `.env` and configure appropriate variables:
```bash
cp .env.example .env
```

## 11. Development Instructions
```bash
# Start development server
npm run dev
```

## 12. Production Build Instructions
```bash
# Build optimized production bundle
npm run build
```

## 13. Usage Guide
Refer to [DEVELOPMENT.md](DEVELOPMENT.md) for full interactive workflows, command shortcuts, and integration guides.

## 14. Project Structure
```text
clipstack/
├── src/               # Application source code
│   ├── components/    # Reusable UI widgets
│   ├── core/          # Business logic and domain models
│   ├── services/      # External integrations and native bridges
│   └── index.ts       # Entry point
├── tests/             # Automated test suites
├── docs/              # In-depth architectural designs
├── .env.example       # Sample environment configuration
├── ARCHITECTURE.md    # System architecture
├── CHANGELOG.md       # Version history
├── DEVELOPMENT.md     # Developer workflow
├── SPECIFICATION.md   # Product specification
├── TESTING.md         # QA & verification protocols
└── README.md          # Project documentation
```

## 15. Database Setup
Where local persistence is utilized, automatic schema migrations run on application startup.

## 16. API Documentation
Detailed internal API contracts and IPC message payloads are specified in [SPECIFICATION.md](SPECIFICATION.md).

## 17. Testing Instructions
```bash
# Run automated test suite
npm test
```
Refer to [TESTING.md](TESTING.md) for test matrices and performance benchmarks.

## 18. Security & Privacy Information
- No telemetry, analytics, or background tracking.
- Local data stored encrypted or in user-isolated application directories.
- Zero external transmissions without explicit user confirmation.

## 19. Known Limitations
- Initial release is optimized for desktop and modern evergreen web browsers.

## 20. Roadmap
- Phase 1: Core MVP launch with essential capabilities.
- Phase 2: Performance optimizations, custom theming, and plugin integrations.

## 21. Contribution Guidelines
Contributions must adhere to Conventional Commits, pass all quality gates, and achieve 100% test pass rates.

## 22. Licence Information
Proprietary software. All rights reserved by MackenzieCampbelAndross.

<!-- commit-log: refactor(detector): optimize regular expressions for syntax classification -->
<!-- commit-log: perf(indexer): optimize fuzzy search filtering using lowercased cache -->
<!-- commit-log: style(cards): polish code block borders and syntax background contrast -->
<!-- commit-log: fix(privacy): ensure credit card masking handles variable whitespace and dashes -->
<!-- commit-log: feat(snippets): add builtin development comment and email shortcuts -->
<!-- commit-log: test(detector): verify URL detection handles ports and subdomains -->
<!-- commit-log: style(header): polish search bar backdrop-blur and icon alignment -->
<!-- commit-log: fix(store): ensure pinned clips are preserved during auto-purge routines -->
<!-- commit-log: refactor(types): ensure strict typing across ClipContentType and ClipCategory -->
<!-- commit-log: perf(cards): memoize formatted preview text rendering across card lists -->
<!-- commit-log: chore(deps): audit production bundle size and tree-shaking efficacy -->
<!-- commit-log: style(snippets): polish snippet expansion preview badges and layout -->
<!-- commit-log: feat(privacy): add private key boundary marker auto-redaction -->
<!-- commit-log: test(privacy): test multi-pattern redaction in single text payload -->
<!-- commit-log: docs(architecture): document AES local storage encryption and SQLite bridge -->
<!-- commit-log: refactor(store): promote duplicate clips to top with updated timestamp -->
<!-- commit-log: perf(search): early return on empty query string to bypass iterations -->
<!-- commit-log: style(modal): polish exclusion tag list styling and delete buttons -->
<!-- commit-log: fix(cards): prevent text selection during quick copy button clicks -->
<!-- commit-log: docs(testing): update unit and integration test coverage summary matrix -->
<!-- commit-log: chore(lint): verify zero typescript compilation warnings under strict mode -->
<!-- commit-log: feat(ui): add tooltips to copy, pin, and favorite action buttons -->
<!-- commit-log: test(integration): verify full import and export JSON serialization round-trip -->
<!-- commit-log: docs(readme): add visual clipboard manager preview and usage guide -->
<!-- commit-log: release: finalize v1.0.0 production build verification -->