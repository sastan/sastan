![Sascha Tandel — Staff Software Engineer, Berlin](./header.svg)

I am a Staff Software Engineer based in Berlin, building software since 2001 and working as a long-term hands-on engineer at [Kenoxa](https://kenoxa.com) since 2008.

I build tools and platforms that make developers and AI agents more effective. My work spans developer tooling, enterprise identity platforms, and internal AI-native engineering infrastructure.

---

### Current focus

- **Developer experience & platform engineering:** Designing low-friction developer interfaces, typed SDK boundaries, reproducible container delivery (rootless Buildah, Kubernetes GitOps), and shared repository conventions across TypeScript, Rust, and Java.
- **AI-native engineering infrastructure:** Building internal workflows where people define intent, make decisions, and own outcomes while agents coordinate and execute work in isolated environments — backed by structured local context retrieval, MCP tool interfaces, independent cross-provider reviews, and clear human approval surfaces.
- **Enterprise identity systems:** Architectural ownership across long-lived IAM products in nine regulated industries, including Kenoxa's documented suite: [IdentityFlow](https://flow.identity-hub.io/) (durable TypeScript workflows on PostgreSQL with `@identity-flow/*` SDKs), [IdentityScribe](https://scribe.identity-hub.io/) (event-sourced identity history with time-travel queries across LDAP, REST, gRPC, GraphQL & MCP), [IdentityHub](https://docs.identity-hub.io/), Karma, and SELMA.

A guiding principle across these systems is **reducing the number of things engineers have to remember** by turning recurring constraints into mechanical platform guarantees rather than prose checklists.

---

### Selected open-source work

- **[Twind](https://github.com/tw-in-js/twind)** *(Creator & Lead Author, 2020–2023 — historical project, no longer actively maintained)*: Built a zero-build utility CSS compiler for browsers, Node.js, Deno, and edge runtimes (~3,940 GitHub stars), along with [framework integrations](https://github.com/tw-in-js/use-twind-with), a [TypeScript language-service plugin](https://github.com/tw-in-js/typescript-plugin), and [VS Code IntelliSense](https://github.com/tw-in-js/vscode-twind-intellisense).
- **Developer & testing tooling:** [distilt](https://github.com/sastan/distilt) (zero-config Rollup + SWC bundler), [rollup-plugin-define](https://github.com/sastan/rollup-plugin-define) (AST-based compile-time replacements), and Svelte testing helpers ([svelte-hyperscript](https://github.com/kenoxa/svelte-hyperscript), [svelte-fragment-component](https://github.com/kenoxa/svelte-fragment-component), [svelte-htm](https://github.com/kenoxa/svelte-htm)).
- **Upstream contributions (37 merged PRs):** Including build-time gzip/brotli precompression in [SvelteKit](https://github.com/sveltejs/kit/pull/1693) (`#1693`, `#3079`), `publishConfig` support in [pnpm](https://github.com/pnpm/pnpm/pull/2126) (`#2126`), stylesheet caching in [Happy DOM](https://github.com/capricorn86/happy-dom/pull/333) (`#333`, `#334`), preprocessor generics in [Houdini](https://github.com/HoudiniGraphql/houdini/pull/1271) (`#1271`), GraphQL GET extensions in [Mercurius](https://github.com/mercurius-js/mercurius/pull/307) (`#307`), and [Rollup](https://github.com/rollup/rollup/pull/3731) / [node-ldapjs](https://github.com/ldapjs/node-ldapjs/pull/110) fixes.

---

### Selected architecture writing

- [Designing an AI-Native Software Engineering Platform](https://sastan.dev/work/agentic-engineering) — multi-provider coordination, MCP interfaces, cross-provider reviews, and human decision surfaces
- [Architecture Lessons from Twind](https://sastan.dev/work/twind-and-oss) — compiler design, deterministic CSSOM precedence, editor tooling, and stepping back from public tooling
- [IdentityFlow — Durable TypeScript Workflows & Developer SDKs](https://sastan.dev/work/event-sourced-workflows) — replayable PostgreSQL workflow history, OIDC dialogs, and `@identity-flow/*` SDKs
- [IdentityScribe — Event-Sourced Identity History & Time-Travel Queries](https://sastan.dev/work/bitemporal-audit-architecture) — immutable audit log across LDAP, REST, gRPC, GraphQL, and MCP
- [Building Developer Tools Teams Actually Adopt](https://sastan.dev/work/dx-build-toolchains) — low-ceremony defaults, bundlers, and the cost of internal platform complexity

---

### Links & contact

- **Engineering portfolio:** [sastan.dev](https://sastan.dev)
- **Professional CV & qualification profile (DE / EN):** [sascha.tandel.work](https://sascha.tandel.work/en/cv)
- **Digital contact card & vCard:** [sascha.tandel.contact](https://sascha.tandel.contact)
- **X:** [@saschatandel](https://x.com/saschatandel)
