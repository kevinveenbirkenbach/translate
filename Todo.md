## Scope and Product Goal

* Build a **website-agnostic JavaScript snippet** that can be embedded into any website and provides **production-grade end-user translation**.
* Provide a **central service** (API + UI) that:

  * manages **domain onboarding and ownership**
  * stores and serves **translation memory**
  * supports **provider plugins** (Argos/LibreTranslate, ChatGPT, Ollama, others)
  * supports **manual overrides** with highest priority
  * enables **fine-grained targeting and exclusion** via regex filters (domain + selector)
  * supports **manual URL rewrites** for links and embeds (anchors + iframes)
* UX requirements:

  * A **bottom-right translation icon** injected into every page where the script is embedded.
  * Default target language auto-detected from **browser language preferences**.
  * User selection persisted via **cookie at highest possible domain** so it works across subdomains.
  * Translation update effect should feel like **“typing”**: new text overtypes old, remaining chars are deleted smoothly, with animation.

---

## Non-Functional Requirements

* **Maximum scalability**: designed for many domains, many languages, many visitors.
* **Cost efficiency** for first-pass translations: prefer Argos/LibreTranslate class providers by default.
* **Better quality runs**: optional batch runs via higher-quality providers (e.g., ChatGPT) initiated via UI.
* **High configurability**: domain + selector rules, regex support, language targeting, auto-approval policies.
* Standards:

  * Language selection and storage must support **BCP 47** (including private use like `de-DE-x-saarland`).
  * UI language codes should support **639-3** reference and mapping (store what user chooses; validate formats).

---

## Core Concepts to Implement

* Domain ownership: a domain can be claimed by **exactly one** user.
* Translation priority order:

  1. **Manual** (always wins)
  2. **High-quality provider** (e.g., ChatGPT)
  3. **Base provider** (Argos/LibreTranslate)
  4. Fallback: **original text**
* Two types of translations:

  * **General translations** (global or per-domain defaults)
  * **Specialized translations** scoped by **regex domain filter + regex selector filter**
* Exclusion system:

  * **Blacklist rules** by **domain + selector**, elements matching these are **never translated** and **no tokens are generated**.
* Versioning:

  * Track changes via **hash/version of original text** and mark stale translations.
* URL rewriting (manual-only):

  * URL rewrites are **never generated automatically** by any provider.
  * URL rewrites are **always manual** and always win when configured.
  * URL rewrites must support **full absolute URLs** and **relative URLs**.
  * URL rewrites apply at least to:

    * `<a href="...">`
    * `<iframe src="...">`

---

## Milestone 0 — Project Skeleton and Decisions

* [ ] Define product name, module name, and repository structure
* [ ] Define initial API + UI technology stack
* [ ] Define provider plugin interface (capabilities, config fields)
* [ ] Define selector extraction strategy:

  * how elements become “translatable units”
  * how to avoid translating scripts, inputs, hidden elements, code blocks
* [ ] Define security model and authentication flows (tokens, UI logins)
* [ ] Define domain matching rules and “highest possible domain cookie” approach
* [ ] Define performance model:

  * batch size limits
  * request throttling / debouncing
  * caching approach (browser + Redis + DB)
* [ ] Define URL rewrite model (manual-only):

  * which attributes are eligible (`href`, `src`)
  * how rewrite rules are matched (domain regex + selector regex + URL regex)
  * whether rewrites can be language-specific (recommended) or global

Deliverables:

* [ ] Architecture outline document
* [ ] Initial DB schema draft
* [ ] Provider interface spec
* [ ] UX spec for widget + typing animation
* [ ] URL rewrite spec (manual-only)

---

## Milestone 1 — Domain Onboarding, Ownership, and Tokens

### Domain registry and ownership

* [ ] Implement domain claim workflow:

  * user adds domain (e.g., `example.com`)
  * domain can only belong to one user
* [ ] Implement domain verification + activation (“freischaltung”) options:

  * [ ] Token-based verification via DNS TXT or file path (recommended)
  * [ ] Alternative: signed token injected into website config snippet
* [ ] Implement domain status lifecycle:

  * `pending_verification` → `active` → `suspended` / `revoked`

### Token and API access

* [ ] Implement token issuance per domain (and per environment if needed)
* [ ] Implement token rotation and revocation
* [ ] Implement API auth middleware

### User registration toggle

* [ ] Implement environment-controlled switch:

  * registration enabled/disabled
  * when disabled: admin-only user provisioning or invite-only

Deliverables:

* [ ] Domain onboarding UI
* [ ] Domain verification UI + API endpoints
* [ ] Token management UI

---

## Milestone 2 — Translation Storage Model and Versioning

### Data model

* [ ] Design DB tables for:

  * users
  * domains
  * tokens/keys
  * translation units (originals)
  * translations (by language, provider, version)
  * rulesets (include/exclude/specialize)
  * approvals/review status
  * URL rewrite rules (manual-only)
* [ ] Add Redis caching layer design:

  * cache key strategy includes domain + lang + unit hash + rule scope
  * TTL policy
  * invalidation triggers (manual edit, rule change, provider rerun)
* [ ] Add Redis caching for URL rewrite resolution (optional):

  * cache key includes domain + language (if applicable) + original URL + rule scope
  * invalidation triggers (manual rewrite rule changes)

### Versioning and staleness

* [ ] Implement source text hashing/versioning per unit
* [ ] On changed source:

  * mark previous translations as `stale/deprecated`
  * optionally auto-generate new draft translations

### Approval policies

* [ ] Support per-domain (and per rule scope) auto-approval settings:

  * auto-approve base-provider output?
  * auto-approve high-quality provider output?
  * never auto-approve, always manual?

Deliverables:

* [ ] DB migrations
* [ ] Redis cache integration plan + initial implementation
* [ ] Staleness logic + status transitions

---

## Milestone 3 — Provider Plugin System

### Provider abstraction

* [ ] Define provider plugin interface:

  * translate(text, source_lang?, target_lang, context?)
  * batch translate
  * supported language discovery (optional)
  * cost/latency metadata (optional)
* [ ] Implement base providers:

  * [ ] Argos/LibreTranslate provider (self-host friendly)
  * [ ] ChatGPT provider (enabled in production, per your requirement)
* [ ] Implement optional providers:

  * [ ] Ollama provider (selectable; supports local models)
  * [ ] “Bring your own provider” plugin template

### Provider routing and policy

* [ ] Implement resolver logic enforcing priority:

  * Manual > ChatGPT > LibreTranslate
* [ ] Implement provider selection rules:

  * per domain defaults
  * per language overrides
  * per selector/domain specialization overrides

Deliverables:

* [ ] Provider interface + registry
* [ ] Providers: LibreTranslate/Argos + ChatGPT + Ollama (optional)
* [ ] Policy config UI for provider selection

---

## Milestone 4 — Rule Engine: Targeting, Specialization, Blacklists

### Rule types

* [ ] Implement rule entities:

  * General rule sets (default)
  * Specialized rules via regex:

    * domain regex
    * selector regex
  * Blacklist rules via regex:

    * domain regex
    * selector regex
* [ ] Implement rule evaluation order and precedence:

  * blacklist must short-circuit token creation and translation
  * specialized rules should override general
  * manual overrides always win regardless of rule origin

### URL rewrite rules (manual-only)

* [ ] Implement manual-only URL rewrite rule entities:

  * domain regex
  * selector regex
  * URL match (exact or regex)
  * replacement URL (full absolute or relative)
  * optional language scope (BCP 47)
  * allowed targets:

    * `a[href]`
    * `iframe[src]`
* [ ] Implement URL rewrite evaluation precedence:

  * blacklist rules must be able to prevent URL rewrites as well (optional but recommended)
  * most specific rule wins (selector + URL match specificity)
  * manual URL rewrites override any other behavior and do not involve providers

### UI for configuration

* [ ] UI to create and test rules:

  * input domain and selector sample
  * preview whether it matches
  * show which rule would apply
* [ ] UI to manage blacklist with clear warnings
* [ ] UI to manage URL rewrite rules:

  * create/edit/delete rules
  * test tool: original URL → rewritten URL
  * warnings for external redirects and mixed-origin behavior

Deliverables:

* [ ] Rule evaluation engine
* [ ] Rule management UI
* [ ] “Test against URL + selector” tool
* [ ] URL rewrite UI + test tool (manual-only)

---

## Milestone 5 — JS Snippet: Scanning, Tokenization, Lazy Fetch, Rendering

### Embeddable snippet

* [ ] Build a single script include that:

  * injects translation widget (bottom-right)
  * scans DOM for translatable elements
  * observes mutations (new content)
  * batches extracted units and calls API
  * replaces text with typing animation
  * applies manual-only URL rewrite rules for `a[href]` and `iframe[src]`

### DOM scanning strategy

* [ ] Define what counts as “translatable element”
* [ ] Define what must be excluded by default:

  * script/style/code/pre
  * inputs/textarea placeholders? (optional)
  * elements with `data-no-translate` (recommended)
* [ ] Ensure selectors can be derived consistently for scoping rules

### Tokenization and identifiers

* [ ] Define “translation unit” identity:

  * unit key based on DOM path + selector + original text hash (or stable attribute strategy)
* [ ] Ensure blacklist prevents token generation for blocked nodes

### Language selection behavior

* [ ] Determine default language:

  * auto from browser (language preferences)
  * if user previously selected: load from cookie
* [ ] Cookie strategy:

  * set to highest possible domain (subdomain-wide)
  * robust fallback if not possible due to public suffix rules

### Widget behavior

* [ ] Widget lists languages:

  * support BCP 47 input
  * allow any language code plus `-x-*` private use tags
  * search/filter UI for languages
* [ ] “Loading” indicator while translations fetch
* [ ] Allow user to disable translation / reset to original

### Typing animation

* [ ] Implement “tip-feeling” animation spec:

  * overtype existing text
  * then delete leftover characters slowly
  * avoid layout thrash and jank
  * accessibility: respect reduced motion preferences

### URL rewrite behavior (manual-only)

* [ ] Rewrite eligible attributes:

  * `a[href]` (including full absolute URLs and relative URLs)
  * `iframe[src]` (including full absolute URLs and relative URLs)
* [ ] Apply rewrites based on server-provided ruleset:

  * no provider involvement
  * no automatic generation
* [ ] Support dynamic content:

  * apply rewrites to newly added nodes via MutationObserver
* [ ] Ensure blacklist rules can exclude elements from URL rewriting if configured

Deliverables:

* [ ] Snippet v1 with scanning + batching + rendering
* [ ] Widget v1 with language selection + cookie persistence
* [ ] Animation v1
* [ ] URL rewrite patching for anchors and iframes (manual-only)

---

## Milestone 6 — API Endpoints for Runtime Translation

### Runtime translation endpoints

* [ ] Endpoint to submit batches of extracted units:

  * domain token auth
  * payload includes units + detected language
  * server responds with translated snippets for those units
* [ ] Endpoint to fetch existing translations without generating new ones
* [ ] Endpoint to generate missing translations (lazy generation path)
* [ ] Rate limiting and abuse protection:

  * per domain token
  * per IP / per session

### URL rewrite endpoints (manual-only)

* [ ] Endpoint to fetch URL rewrite ruleset for a domain:

  * includes domain/selector/url match rules
  * optionally scoped by selected language
  * returns only manual rules (no auto generation)
* [ ] Endpoint to test a URL rewrite (UI helper):

  * input: element selector + original URL + language
  * output: resolved rewritten URL + matched rule info

### Caching

* [ ] Enable server-side caching:

  * Redis cache before DB
  * DB fallback
  * provider call only if not found and allowed by policy
* [ ] Cache URL rewrite rulesets (optional but recommended):

  * Redis cache of per-domain rulesets
  * invalidate on rule change

Deliverables:

* [ ] Runtime API v1
* [ ] Rate limiting + metrics
* [ ] Cache implementation
* [ ] URL rewrite API (manual-only)

---

## Milestone 7 — Admin UI: Review, Overrides, Bulk Runs

### Translation table UI (your requested workflow)

* [ ] Provide a table/grid that shows for each unit:

  * original
  * LibreTranslate suggestion
  * ChatGPT suggestion
  * manual final text
  * status + version/stale indicator
* [ ] Manual field always wins
* [ ] Select dropdown for “active value” (manual/chatgpt/libretranslate) but enforce priority when manual exists
* [ ] Bulk operations:

  * trigger “ChatGPT improvement run” for selected units
  * trigger “base translation run” for selected languages
  * set auto-approve policies for scopes

### URL rewrite management UI (manual-only)

* [ ] Provide UI to manage URL rewrite rules:

  * add/edit/delete rules
  * allow full absolute URLs and relative URLs
  * support matching by exact URL or regex
  * allow per-language overrides
* [ ] Provide a preview/test view:

  * show current page URL + selected language
  * list all matching rewrite rules for `a[href]` and `iframe[src]`
  * allow dry-run testing without publishing changes
* [ ] Ensure URL rewrites are always manual:

  * no provider suggestions
  * no auto-generation
  * no bulk “AI run” for URLs

### Scoping and filtering

* [ ] Filter by:

  * domain
  * language
  * status (draft/approved/stale)
  * rule scope (general/specialized)
  * selector regex match
  * domain regex match

### Blacklist management

* [ ] UI to add blacklist entries
* [ ] “Preview what will be excluded” view

Deliverables:

* [ ] Admin UI v1 with translation table
* [ ] Bulk run actions
* [ ] Rule + blacklist management screens
* [ ] URL rewrite management UI + test view (manual-only)

---

## Milestone 8 — Multi-Tenancy, Security, and Abuse Controls

* [ ] Ensure hard tenant isolation:

  * user can only manage domains they own
* [ ] Prevent domain hijacking:

  * strict verification requirements
  * domain transfer policy (admin-only)
* [ ] Abuse prevention:

  * request quotas
  * provider usage budgets per domain
  * suspicious traffic detection
* [ ] Audit logging:

  * who changed manual overrides
  * who triggered provider runs
  * domain verification events
  * who changed URL rewrite rules (manual-only)

Deliverables:

* [ ] Tenant isolation tests
* [ ] Audit log viewer (basic)
* [ ] Usage dashboard

---

## Milestone 9 — Observability and Scaling Readiness

* [ ] Metrics:

  * translation requests
  * cache hit ratio
  * provider latency
  * provider costs (if available)
  * error rates
  * URL rewrite rule matches (optional)
* [ ] Tracing for provider calls
* [ ] Horizontal scaling plan:

  * stateless API nodes
  * Redis shared cache
  * DB indexes for lookup patterns
* [ ] CDN strategy for static snippet distribution

Deliverables:

* [ ] Metrics dashboard
* [ ] Scaling notes + recommended deployment topology

---

## Milestone 10 — Infinito.Nexus App Store Integration

* [ ] Package the service as an **Infinito.Nexus app**
* [ ] Provide configuration via Infinito deployment patterns:

  * environment toggles (registration on/off)
  * provider selection (LibreTranslate / ChatGPT / Ollama)
  * Redis optional
  * DB required
* [ ] Provide docs:

  * how to embed JS snippet
  * how to verify domain
  * how to configure providers and rules
  * how to run manual review
  * how to configure manual URL rewrites for links and iframes

Deliverables:

* [ ] Infinito.Nexus role/app definition
* [ ] Documentation + quickstart flow
* [ ] Default safe configuration presets

---

## Open Decisions Checklist

* [ ] Domain verification method(s) to support first (DNS TXT vs file vs snippet token)
* [ ] How translation units get stable identifiers across UI changes (selector strategy)
* [ ] How to handle dynamic content and SPAs without over-scanning
* [ ] How to handle HTML-rich content safely (plain text only vs structured)
* [ ] Default element inclusion/exclusion policy
* [ ] Default auto-approval policy for base-provider results
* [ ] Provider cost governance per domain (budgets, throttles)
* [ ] Cookie domain strategy for complex TLDs and public suffix constraints
* [ ] Accessibility behavior (reduced motion, screen readers)
* [ ] URL rewrite rule precedence when multiple rules match
* [ ] Whether URL rewrites should be excluded by blacklist rules (recommended)

---

## Minimum Viable Product Definition

* [ ] Domain claim + verification + token
* [ ] JS snippet injects widget + scans + batches + replaces text
* [ ] API resolves translations and lazily generates missing ones
* [ ] Providers: base (Argos/LibreTranslate) + optional ChatGPT
* [ ] Admin UI: translations table with manual override (wins), basic filtering
* [ ] Basic rule engine: blacklist + specialized overrides
* [ ] Manual-only URL rewrite rules for `a[href]` and `iframe[src]` (full and relative URLs)
* [ ] DB persistence + Redis caching optional

---

## Post-MVP Enhancements

* [ ] Full bulk run controls and queueing
* [ ] Glossary / terminology enforcement
* [ ] Per-language style guides
* [ ] A/B comparison view (Libre vs ChatGPT) with accept buttons
* [ ] Collaboration features (reviewers, roles)
* [ ] Export/import formats
* [ ] Advanced SPA integration and performance profiling

---
