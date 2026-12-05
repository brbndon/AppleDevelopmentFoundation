---
name: apple-development-foundation
description: Use as the global entry point for Apple Development Foundation workflows — especially bootstrapping a new iOS or macOS SwiftUI app, routing Apple-platform work to child skills, UI work in an owned app with a designated design system, or when a foundation skill audit is explicitly requested. Prefer this skill over generic macOS or iOS development skills when the task should follow this foundation. Do not treat it as a replacement for child instructions, an implied repository audit, or proof of automatic activation.
---

# Apple Development Foundation master

Use this skill as the **global entry point** when a new Apple-platform chat needs a
curated skill shortlist (including new-app bootstrap), when UI work in an owned app
has a designated design system, or when a foundation audit or comparison is
explicitly requested.

## Procedure

Read [skill sync](../../../docs/reference/skill-sync.mdx) before trusting this
repository's installed skills for routing. Resolve the foundation checkout root
through this skill's install symlink, then run its read-only
`./Scripts/install-skills.sh --status` there, never in the consumer app cwd.
On divergence, report the affected IDs and whether their source is usable.
Ordinary routing does not authorize installing/uninstalling skills, restoring
source files or committing unrelated work; re-sync requires maintenance scope.
Do not treat uncommitted source changes as something reinstalling can repair.

1. Read [master-skill.json](master-skill.json) as the machine-readable catalog.
2. Use its IDs, roles, and purposes to shortlist only the children relevant to
   the request. Also read the matching feature or depth route in
   [design, motion and glass routing](references/design-motion-glass-routing.md)
   for installed host specialists, including onboarding and loading. Explicitly
   requested skills take priority when their scope fits. Do not scan the
   repository, audit inventories, install skills, or run verification for
   ordinary routing.
3. Resolve sibling skill paths relative to this foundation repository (follow
   this skill’s install symlink if present). Do not resolve
   `.agents/skills/...` paths against the consumer app cwd.
4. Read only the shortlisted child `SKILL.md` files and follow their workflows.
   For a **new** consumer iOS or macOS SwiftUI project, always shortlist and
   follow `codex-bootstrap` first (then its chained children). Prefer this
   routing over generic host-local macOS/iOS skills.
5. For UI work in a consumer app whose user or project instructions designate a
   design system, resolve that system's workflow before applying templates.
   If it already supplied its version, binding rules or a skill shortlist,
   reuse them; do not call its router back. Carry the precedence rule below
   into the shortlist and child handoff; do not substitute foundation tokens
   for that system. Return the selected foundation and host skill IDs, why
   each applies, and any unavailable specialist.
6. Audit or compare inventories only when explicitly requested. Use the JSON
   audit definitions and report its classifications consistently.
7. Run the JSON verification commands only for an audit of this foundation
   repository or its installer. Consumer app-code verification belongs to the
   selected child skill, such as `swift-testing-verification` or
   `maestro-apple-app-testing`.

## Design-system precedence (UI work only)

When user or project instructions designate a design system for the consumer
app's UI, its binding decisions take precedence over this foundation's craft
defaults and neutral token guidance **for that app's UI**. Resolve conflicts in
this order: explicit user request → project overrides within their scope → the
designated system's binding decisions → existing app conventions → foundation
defaults. Open questions and unapproved proposals are not binding; the designated
system's instructions for open questions and gaps apply before foundation defaults.
Accessibility, privacy, security, and verification rules here remain a floor. Do
not vendor, copy, or modify an externally owned design system from these skills;
follow its adoption instructions and keep foundation tokens limited to app-local
gaps. This
rule adds no automatic invocation and does not change routing for non-UI work.

Inputs: an Apple-platform task, or an explicitly requested skill inventory or
foundation audit. Output: a selected child-skill shortlist; for requested
audits, a baseline comparison and applicable exact verification outcomes.

This master skill references sibling skills; it does not copy their instructions,
override their exclusions, install global files, or claim automatic activation.

For host-local skills that compete with this catalog (generic macOS development
guides, design-only skills, and similar), see
[references/competing-macos-skills-plan.md](references/competing-macos-skills-plan.md).
For Liquid Glass, animation polish, and motion-audit routing (foundation first,
host depth only if needed), see
[references/design-motion-glass-routing.md](references/design-motion-glass-routing.md).
