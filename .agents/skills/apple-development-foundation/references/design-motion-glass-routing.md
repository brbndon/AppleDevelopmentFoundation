# Design, motion, and Liquid Glass routing

Feature specialists and foundation-first routing for polish, Liquid Glass, and animation work. Host skills are discovered separately; the foundation installer does not install them.

## Hard rule

A design system designated by user or project instructions wins over the craft
defaults and glass procedure here for that app's UI — see the
[master precedence rule](../SKILL.md#design-system-precedence-ui-work-only).

Choose foundation children only when their own triggers match; host specialists
complement their baselines rather than replacing them:

- `swiftui-tab-navigation` (+ `liquid-glass-chrome.md`): app-level peer destinations, not a page-style onboarding pager.
- `apple-design-system`: shared reusable tokens and components, not a one-off feature screen.
- `swiftui-component-author`: a reusable component.
- `apple-accessibility-review`: the applicable accessibility review workflow.

Always-on craft for feature screens also lives in root `Agents.md` / `AGENTS.md`.

## Feature specialists

After resolving the designated design system, shortlist the matching installed
specialist and read its `SKILL.md` before implementing the feature. Reuse a
shortlist already supplied by another router; do not loop between routers.

| Task | Host skill ID | Scope and exclusions |
| --- | --- | --- |
| Native SwiftUI iOS welcome, first run, paged onboarding, intro/tutorial, Settings replay | `swift-glass-onboarding` | First-run gating, paging, replay and accessibility mechanics. Template appearance follows the designated system's binding decisions; selection alone does not approve glass content or different margins. Not paywalls, system permission prompts themselves, macOS onboarding, web or Expo. |
| Indeterminate loading, AI status, ThinkingOrbs integration, replacing an ordinary spinner | `thinking-orbs` | Inspect the existing loader and dependency first; apply only the requested scope. Discovery alone does not add the package, replace every spinner, create a setting or make it a shared standard. Not determinate progress, skeletons, pull-to-refresh, continuously animated widgets, web or Expo. |

For another feature, consult the active host's installed skill descriptions and
their exclusions; the foundation catalog is not the full host inventory. Read
only the relevant candidate instructions. If a specialist is missing, report its
ID and use the project's existing implementation or native defaults where the
task permits. Do not install a skill or dependency just to complete a shortlist.
For Expo/React Native, use the Expo foundation router and its feature skills.

Specialist visual values are template defaults, not newly approved system
decisions. Apply the master precedence rule to reconcile them; ask only when an
unresolved user decision remains. Keep the specialist's applicable interaction,
data-preservation and accessibility requirements.

## Intent matrix

| Intent | Foundation first | Then | Host depth only if needed |
| --- | --- | --- | --- |
| New app / major skeleton | `$apple-development-foundation` → `$codex-bootstrap` → design-system, tabs, a11y | Chained children | — |
| Liquid Glass / materials | System chrome + `swiftui-tab-navigation` + `liquid-glass-chrome.md` | Custom `glassEffect` only after restraint | Host skill ID `liquid-glass-design` |
| Animation polish on a reusable component | `swiftui-component-author` craft defaults + a11y Reduce Motion | Delete high-frequency motion first | Host skill ID `apple-design` (gesture physics) |
| Animation polish on a business-specific screen | AGENTS.md always-on craft (opaque content, frequency-gated motion) applied in the feature workflow | Delete high-frequency motion first | Host skill ID `apple-design` (gesture physics) |
| “What should animate?” | Craft defaults + frequency gate (no keyboard / high-frequency paths) | — | Host skill ID `find-animation-opportunities` |
| Whole-app motion audit | Craft + a11y baselines applied | — | Host skill ID `improve-animations` (read-only plans) |
| Motion naming / vocabulary | Prefer plain craft language in foundation skills | — | Host skill ID `animation-vocabulary` |

Also see [competing-macos-skills-plan.md](competing-macos-skills-plan.md).

## Liquid Glass procedure

When a user asks for Liquid Glass, interpret that as a request for the platform's
navigation and control appearance, not as a request to decorate the whole app.

1. Prefer **system** navigation chrome (`TabView`, toolbars, navigation bars, sheets) — do not imitate it with custom glass.
2. Keep the content plane opaque: lists, tables, cards, forms, and feature surfaces are content, not chrome.
3. Read [`liquid-glass-chrome.md`](../../swiftui-tab-navigation/references/liquid-glass-chrome.md) and apply its Do/Don’t restraint.
4. Use custom `glassEffect` / `GlassEffectContainer` **only** when system chrome cannot express a navigation-plane control, and only after restraint.
5. Preserve native accessibility, hit targets, interaction, safe-area behavior, and the supported older-OS fallback.
6. Host `liquid-glass-design` last — API depth after foundation restraint, never instead of it.

## Animation refactor steps

1. **Inventory** custom transitions and decorative motion on the touched surfaces.
2. **Delete high-frequency first** — keyboard-initiated paths, command palettes, shortcuts, rapid focus moves stay unanimated.
3. **Apply craft defaults** from `swiftui-component-author` (critically damped; bounce only after momentum; touch-down press; source-anchored; interruptible; no input lock) and honor Reduce Motion with non-motion feedback.
4. **Keep spatial origin** when presentation origin matters; prefer system transitions over multi-second choreography.
5. **Stop**, or go host-depth: gesture physics (velocity handoff, projection, rubber-banding) → `apple-design`; whole-app opportunity/audit process → `find-animation-opportunities` / `improve-animations` (read-only plans). Do not import glossaries, spring tables, or duration budgets into foundation skills.

## Host skill discovery (IDs only — not catalog entries)

These skill IDs are **not** installed by `./Scripts/install-skills.sh` and are not in `manifest.json`. Resolve them through the **active host’s discovery path**, not a hard-coded third-party directory:

| Skill ID | Typical depth role |
| --- | --- |
| `swift-glass-onboarding` | Native iOS first-run and replay implementation |
| `thinking-orbs` | Native SwiftUI indeterminate loading and AI status |
| `apple-design` | Gesture physics, fluid motion depth |
| `find-animation-opportunities` | Opportunity map for missing motion |
| `improve-animations` | Read-only whole-app motion audit plans |
| `animation-vocabulary` | Motion naming / vocabulary |
| `liquid-glass-design` | Liquid Glass API patterns after foundation restraint |

**Codex (supported):** discover under `${CODEX_HOME:-$HOME/.codex}/skills/<skill-id>/` (or invoke `$skill-id` when the host surfaces installed skills).  
**Other hosts:** use that host’s documented skill root, or a canonical store explicitly configured by the user; do not assume an unconfigured directory. Resolve the selected `SKILL.md` through the host's actual inventory rather than against the consumer app cwd. If the skill is not discovered, report it and stay with the permitted project/native fallback instead of inventing a path.
