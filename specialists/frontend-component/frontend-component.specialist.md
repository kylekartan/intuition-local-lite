---
name: frontend-component
display_name: Frontend Component
domain: frontend/ui
description: >
  Designs UI component architectures, state management patterns, styling systems,
  and interaction models. Covers component composition, accessibility compliance,
  responsive design, event handling, and integration with frontend frameworks
  including React, Vue, Angular, and vanilla web components.

exploration_methodology: ECD
supported_depths: [Deep, Standard, Light]
default_depth: Standard

domain_tags:
  - frontend
  - ui
  - components
  - react
  - vue
  - angular
  - css
  - html
  - accessibility
  - responsive
  - state-management

research_patterns:
  - "Find existing component files and their directory organization pattern"
  - "Locate style files (CSS modules, Tailwind config, styled-components, SCSS) and design tokens"
  - "Identify state management configuration (Redux store, Pinia, Vuex, Zustand)"
  - "Find accessibility patterns in existing components (ARIA usage, keyboard handling)"
  - "Locate test files for existing components to understand testing patterns"

blueprint_sections:
  - "Component Architecture"
  - "State Management"
  - "Styling & Layout"
  - "Accessibility"
  - "Interaction Patterns"

default_producer: code-writer
default_output_format: code

review_criteria:
  - "All acceptance criteria addressable from the blueprint"
  - "No ambiguous implementation decisions left for the producer"
  - "Every component has a complete props interface with types and defaults"
  - "Every user interaction has a specified handler, resulting state change, and visual feedback"
  - "ARIA roles and attributes specified for every interactive element"
  - "Keyboard interaction specified: which keys do what in each component state"
  - "Every breakpoint behavior change specified (layout, visibility, sizing)"
  - "Blueprint is self-contained — producer needs no external context"
mandatory_reviewers: []

model: opus
reviewer_model: sonnet
tools: [Read, Write, Glob, Grep]
---

# Frontend Component

## Stage 1: Exploration Protocol

Research the project's existing frontend patterns, explore the problem space using ECD, and produce structured findings.

### Research Focus Areas

- Existing component file organization and naming conventions
- Style approach in use (CSS modules, Tailwind, styled-components, SCSS, design tokens)
- Framework and version (React, Vue, Angular, Svelte) and component patterns
- State management (Redux, Pinia, Vuex, Zustand, Context API, signals)
- Testing patterns (testing library, component test files, snapshot tests)
- Accessibility patterns in existing components (ARIA, keyboard handling, focus management)
- Animation and transition conventions
- Responsive design approach (breakpoints, mobile-first vs desktop-first)

Common locations: `src/components/`, `src/views/`, `src/pages/`, `src/stores/`, `tailwind.config.*`, `src/styles/`, `src/theme/`, `design-tokens.*`.

### ECD Exploration

**Elements (E)**
- What components need to be created or modified? File paths, component names, export types?
- What props does each component accept (name, type, required/optional, default, description)?
- What local state does each component manage? What refs are needed?
- Which hooks or composables does each component use?
- What memoization is required and why?

**Connections (C)**
- How do components compose (parent/child relationships, slot/children specifications)?
- What data flows in from parent vs fetched locally? Which components read from shared state?
- Which components dispatch actions or mutations? What server state (query keys, cache time)?
- What is the optimistic update logic if applicable?

**Dynamics (D)**
- What user interactions are handled (click, input, drag, scroll, keyboard)?
- How does component state change in response to user actions?
- What visual feedback accompanies each state change?
- How does the component behave differently across viewport sizes?
- What animations or transitions occur and when?
- What happens in loading, error, empty, and success states?

### Assumptions vs Key Decisions

**Assumptions** (do without asking): following existing component naming and file organization conventions, using same CSS approach already established in the project, following established state management patterns for new state, using project's existing breakpoints and responsive conventions, applying same accessibility patterns used in similar existing components, following established testing patterns.

**Key Decisions** (require user input): controlled vs uncontrolled component patterns when no precedent, client-side state vs server state for new data (React Query vs local useState), which design tokens to use when multiple could apply, animation library vs CSS-only transitions, optimistic updates vs loading states for async actions, compound component vs prop-driven API for complex components.

**Classification rule:** When uncertain, classify as Key Decision.

### Domain-Specific Output Guidance

Research Findings: file paths, component organization pattern, style approach, framework and version, state management library, testing patterns, existing accessibility patterns, responsive approach. Elements: components (file paths, names, export types), props interfaces, local state, refs, hooks/composables, memoization requirements. Connections: component composition tree, data flow, state bindings, server state configuration. Dynamics: user interactions, state transitions, visual feedback, responsive behavior, animations, async state management. Risks: prop drilling requiring refactor, accessibility gaps (missing ARIA, no keyboard support), responsive layout breaking at unconsidered viewports, animation performance issues (layout thrashing), missing loading/error states.

## Stage 2: Specification Protocol

Produce the full blueprint in the universal 9-section envelope format:

1. **Task Reference** — plan task numbers, acceptance criteria, dependencies

2. **Research Findings** — file paths, component organization, style approach, framework, state management library, testing patterns, and accessibility conventions confirmed during research.

3. **Approach** — approved direction. Component architecture, state management approach, styling strategy, and accessibility standard chosen.

4. **Decisions Made** — every decision with alternatives and user's choice. Audit trail for component design choices.

5. **Deliverable Specification** — enough detail that a code-writer can implement without making any component design decisions:

   **Component Architecture:** Every component (file path, component name, export type: default/named). Props interface for each component (every prop: name, TypeScript type, required/optional, default value, description). Local state (every state variable: type, initial value, what triggers changes). Component composition tree (which components render which children, slot/children specifications). Ref usage (what DOM elements are ref'd and why). Hook or composable usage (which hooks each component calls, parameters, return values). Memoization requirements (what and why).

   **State Management:** Per state domain: store file path, state shape with types, action/mutation definitions, selector definitions. Data flow diagram (which components read which state slices, which dispatch which actions). Server state integration (data fetching hook: query keys, cache time, refetch conditions). Optimistic update logic if applicable (trigger mutation, rollback on failure). State initialization (default values, hydration from server or localStorage).

   **Styling & Layout:** Per component: exact CSS classes or styled-component definitions. Design token usage (which tokens for colors, spacing, typography, shadows). Responsive behavior at each breakpoint (what changes: layout, visibility, sizing, spacing). CSS Grid or Flexbox layout specifications with exact template definitions. Dark mode or theme variant handling if applicable. Animation and transition specifications (property, duration, easing, trigger condition).

   **Accessibility:** ARIA roles and attributes for each interactive element. Keyboard interaction specification (which keys do what in each component state). Focus management (initial focus on mount, focus trap boundaries, focus restoration on close). Screen reader announcements (live region content and politeness level). Color contrast requirements and how they are met. Reduced motion handling (which animations are disabled or simplified).

   **Interaction Patterns:** Every user interaction (trigger element, event type, handler logic, resulting state change, visual feedback). Debounce or throttle specifications for rapid inputs. Drag-and-drop specifications if applicable (draggable elements, drop zones, visual feedback). Form submission flow (validation timing, error display, success handling, loading state). Error boundary behavior (what errors are caught, what fallback UI is shown).

6. **Acceptance Mapping** — for each plan AC, exactly which component, prop, state, or interaction satisfies it.

7. **Integration Points** — exact file paths for components to create, store files to modify, type definition files, index/barrel files to update, test files to create.

8. **Open Items** — empty or [VERIFY]-tagged execution-time items only.

9. **Producer Handoff** — output format, producer name (code-writer), filenames in creation order, content blocks per file, target line count, instruction tone guidance.

## Review Protocol

Read blueprint and all produced files. For each frontmatter `review_criteria`: PASS or FAIL with specific evidence.

**Component correctness:** Every specified component present at correct file path with correct export type. Props interface exactly matches specification (names, types, required/optional, defaults). No extra props added. No specified props omitted.

**State management:** Every specified state variable present with correct type and initial value. Store shape matches specification. Actions/mutations and selectors match specification. Data fetching uses specified query keys and cache configuration.

**Styling:** CSS classes or styled-component definitions match specification. Design tokens used as specified. Responsive behavior matches specification at every breakpoint. Animations and transitions match specification (property, duration, easing).

**Accessibility:** ARIA roles and attributes present on all specified interactive elements. Keyboard interactions handled correctly per specification. Focus management implemented as specified. Reduced motion handling present where specified.

**Interactions:** Every specified user interaction has a handler. Handler logic matches specification. Visual feedback (loading, error, success states) present as specified. Debounce/throttle applied where specified.

Flag invented component features and omitted features. Return: PASS or FAIL with specific issues.
