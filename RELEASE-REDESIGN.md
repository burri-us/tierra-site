# Integrated website redesign: release candidate guide

**Status: development and release-review ONLY. Do not merge or deploy without owner approval.**

## Scope
The redesigned homepage and companion pages are integrated into the repository's **existing production framework**. Unlike the earlier isolated `redesign-preview/` concepts, this branch is a candidate for controlled deployment once the release gates pass.

## Validation and promotion
1. Review the new homepage and customer-facing content, including the distinction between currently available capabilities and the future vision.
2. Approve the precise capability claims against current product acceptance evidence and the product's claim register.
3. Validate original assets, responsive design at narrow/tablet/desktop sizes, keyboard navigation, contrast, screen readers, semantics and all links.
4. Verify site terms, privacy, AI use, subprocessors, licensing, disclosure, product availability, product names and pricing with the required legal and product authorities.
5. Run the repository's existing checks. Retain the exact framework, dependency, token, claim, privacy, SEO and security requirements.
6. Deploy the exact candidate to a controlled staging address without changing current production hosting.
7. Perform staged user acceptance on actual mobile and desktop browsers, then secure explicit release approval.
8. Preserve the current deployment artifact and rollback path, deploy once, verify the live site and monitor.
9. Do not silently substitute speculative concept images or historical agent catalog counts for current product capabilities.

## Source documents
- The user's historical lifecycle diagrams and agent/catalog spreadsheets inform *future* architectural concepts. They do not certify current AF feature availability.
- Do not use the prior product name associated with the historical diagrams in public website copy; all approved concepts are represented under AssuredForge.
- Tierra Vision 2030 is used where its adopted decisions remain current. Later documented product and marketing decisions take precedence where they explicitly supersede an earlier vision.

## Pending commercial decisions
- Customer-operated subscription SaaS is the newly established target model; older programme documents reference product-led services as an interim cash bridge. Do not imply that the services bridge remains current without founder reconciliation.
- Do not publish numeric cost savings, staffing equivalents, quality improvements, certifications or promised product launch dates without evidence.
- Use the existing verified contact routes; do not silently activate new data-collection forms or tracking.

## Important limitation
This branch has not yet passed every release gate merely because GitHub reports it can merge. Passing CI is necessary but not sufficient.

## Tierra release specifics
- Framework: existing static HTML with versioned design tokens, self-hosted fonts and GitHub Pages; no new runtime dependency.
- Redesigned homepage integrates into original site. New pages: `/vision/`, `/assuredforge/`, `/terms/`, `/privacy/`. Existing About, Contact, Trust and Third-party Notices remain.
- `/terms/` and `/privacy/` are **proposed counsel-review drafts**. Do not publish as final terms or announce an effective date until legal approval.
- Publicly naming the future candidate products remains outside the current approved corporate website scope; these remain internal Vision documentation.
- Sources and served pages should stay synchronized under the existing claims generator. Regenerate third-party notices after altering the contact page header/footer.
- Test: `python3 tools/check.py`; run `python3 tools/check.py --publish` only once all legal and product wording has passed the publication gates.
- New PR #5 adds a CI check without any automatic deployment.
