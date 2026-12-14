# AI Project Maker

> Turn an idea or business documentation into an interactive project blueprint that clients and developers can understand, review, and refine.

AI Project Maker is evolving from a prompt-based UI generator into an **AI-powered project planning, visualization, and prototyping platform**. The goal is to help people explain what they want to build and see how the proposed product could work before committing to full software development.

A user should be able to start with a simple idea or provide detailed requirements and documentation. The platform should interpret that input, organize it into a structured project model, and progressively create the project's pages, sections, features, rules, actions, and user flows.

The result is more than a collection of generated screens: it is an interactive, structured representation of how a proposed product is intended to work.

---

## 1. Product vision

We want to serve two closely related audiences:

- **Clients and product owners** who have an idea or requirements but need a clear way to communicate what they expect.
- **Developers and agencies** who want to present a proposed solution, explain its functionality, validate requirements, and align with clients before development.

The platform should make project ideas visible and understandable. A client should be able to explore a proposed product, understand what each page does, inspect the behavior of individual sections, and discuss or refine the requirements with a developer.

### The two ways to create a project

#### A. Start with a normal prompt

A user can describe an idea in everyday language, for example:

> Build a personal finance platform where users can track income and expenses, create monthly budgets, view reports, and manage savings goals.

The AI should help turn this initial idea into a structured project plan, identify the likely pages and features, and generate an initial interactive blueprint.

#### B. Start with documentation

A user can provide requirements documents, business specifications, process documents, or other project material.

The AI should:

1. Read and understand the supplied material.
2. Extract requirements, features, user roles, business rules, and dependencies.
3. Organize the requirements into logical modules and implementation or generation steps.
4. Work through those steps in a controlled sequence.
5. Generate the relevant pages, sections, UI, rules, actions, and flows.
6. Keep the generated result traceable to the requirements it came from, so users can review and correct the interpretation.

The user should remain in control: AI-generated requirements and project changes must be reviewable rather than silently treated as final decisions.

---

## 2. What a generated project should contain

The central product decision is to represent a project as structured information, not just generated UI.

A project blueprint should describe the following hierarchy:

```text
Project
  ├── Project overview and purpose
  ├── User roles and permissions
  ├── Pages
  │    ├── Page purpose and summary
  │    ├── Sections
  │    │    ├── Section purpose and detailed description
  │    │    ├── UI components
  │    │    ├── Rules and validations
  │    │    ├── Actions and interactions
  │    │    └── Related flows
  │    └── Page-level summary of its sections
  ├── User journeys and workflows
  └── Requirements and dependencies
```

### Project-level information

Every project should have a meaningful overview explaining:

- What the product is for.
- Which problem it solves.
- Who its intended users are.
- Its major modules and capabilities.
- Its main user roles and high-level workflows.

### Page-level information

A page should have a clear purpose and a concise, meaningful summary of the sections it contains.

Page-level rules should describe the page as a whole. They should not duplicate every detailed behavior that belongs to an individual section.

For example, a Dashboard page summary might explain that it gives users an overview of their financial activity through balance cards, spending charts, recent transactions, and budget status.

### Section-level information

Sections are where the detailed behavior belongs. Each section should have a descriptive specification covering, where relevant:

- Purpose and expected behavior.
- UI components and displayed information.
- Business rules and conditions.
- Field validations and constraints.
- User actions and their outcomes.
- Loading, empty, success, and error states.
- Dependencies on other sections, pages, or workflows.

For example, a Recent Transactions section should explain which transactions appear, how they are sorted, which filters are available, what happens when a user selects a transaction, and how empty or loading states behave.

**Important distinction:** Page descriptions provide a meaningful summary of the page and its sections. Section descriptions provide the detailed rules and behavior needed to understand or implement that section.

### UI and interactions

The generated project should let users explore:

- Pages and their sections.
- Layouts and UI components.
- Buttons, forms, tables, cards, navigation, and other interface elements.
- Actions triggered by user interactions.
- Conditions, validations, and business rules.
- Relationships between actions and the resulting flows.

The goal is to show not only what the interface looks like, but also what each part is expected to do.

---

## 3. Editing and collaboration experience

Generated output should be editable. Users should not need to regenerate an entire page just to make a small change.

We want users to be able to:

- Edit a page or section's description.
- Add, update, or remove section-level rules.
- Change UI components and their properties.
- Add or modify actions and interactions.
- Refine conditions, validations, and workflows.
- Ask AI to update a selected page, section, or component without unnecessarily changing unrelated parts.
- Review AI-proposed changes before accepting them.

The editing experience should preserve the relationship between the UI and its specification. If a section's rules change, the user should be able to understand which part of the blueprint is affected.

Collaboration is also an important direction: clients and developers should eventually be able to share a project, review it together, and use it as a common reference.

---

## 4. Future capability: ask questions about a project

This is a valuable extension, but it is not required for the first usable version.

We eventually want every project to have a searchable knowledge base containing its purpose, pages, sections, features, rules, actions, and workflows.

A user could then ask questions such as:

- What is this project intended to solve?
- Which page contains the subscription settings?
- What happens when a user submits this form?
- Which roles can approve a transaction?
- Where is the rule for calculating the monthly budget defined?

The AI assistant should answer using the saved project information and point users to the relevant page or section.

This capability will require reliable project knowledge storage and retrieval. We can explore embeddings and RAG when the core project structure is stable.

---

## 5. Product principles

These principles should guide our technical and product decisions:

1. **Structure before generation:** Understand and organize requirements before generating a large amount of UI.
2. **Useful output over impressive output:** Every generated page, section, rule, or action should have a clear purpose.
3. **Detailed behavior belongs close to the UI:** Section-level specifications should be more descriptive than page-level summaries.
4. **User control:** Users can review, edit, and approve AI-generated information.
5. **Traceability:** We should be able to understand which requirement led to a feature or behavior.
6. **Incremental changes:** Editing one section should not unexpectedly rewrite an entire project.
7. **Reliable AI, not just AI calls:** Validate outputs, handle failures, measure quality, and make generation repeatable.
8. **A useful project artifact:** The result should help clients communicate and developers plan, even before the project is implemented as production software.

---

## 6. Development roadmap

We will evolve the existing application in phases. We should complete and validate each foundation before adding more advanced AI capabilities.

### Phase 0 — Understand and stabilize the current application

- Trace the existing prompt-to-project generation flow.
- Understand the current component tree, project data model, and renderer.
- Document the current API contracts and AI prompts.
- Identify gaps in validation, error handling, and persistence.
- Add or improve tests around the existing generation behavior.

**Outcome:** A clear understanding of what already works and a reliable baseline to build on.

### Phase 1 — Define the project blueprint data model

- Define a consistent project, page, section, component, rule, action, and workflow structure.
- Separate project overview, page summaries, and detailed section specifications.
- Define relationships between requirements and generated project elements.
- Support user roles and permissions in the blueprint.
- Plan schema evolution so future capabilities do not require a complete redesign.

**Outcome:** A structured project representation that can support both UI rendering and project documentation.

### Phase 2 — Build the AI requirement analyst

- Convert a normal user prompt into structured requirements.
- Identify the product purpose, target users, roles, modules, pages, and features.
- Identify business rules, dependencies, assumptions, and missing information.
- Ask clarifying questions when requirements are ambiguous.
- Allow users to review and refine the proposed requirements before generation.

**Outcome:** A reviewed project plan becomes the input to UI and workflow generation.

### Phase 3 — Reliable project and UI generation

- Generate pages and sections from the approved project plan.
- Generate meaningful page summaries and detailed section specifications.
- Generate components, rules, actions, conditions, and interactions.
- Validate AI output against schemas and application-level rules.
- Handle malformed, incomplete, or inconsistent AI responses safely.
- Add controlled retries or repair steps where appropriate.
- Save generated output incrementally and avoid losing completed work.

**Outcome:** Users can turn an approved project plan into a navigable, interactive project blueprint.

### Phase 4 — Documentation ingestion and sequential processing

- Support uploading project documentation.
- Extract and normalize text from supported document formats.
- Break large documents into manageable, meaningful pieces.
- Identify requirements, roles, features, business rules, and dependencies.
- Track source documents and references for extracted requirements.
- Create a reviewable generation plan.
- Process the plan in logical steps, preserving progress and allowing users to resume or approve steps.

**Outcome:** Users can start from detailed documentation instead of manually rewriting it as prompts.

### Phase 5 — Rich editing and collaboration

- Improve page, section, and component editing.
- Allow users to add and edit rules, validations, and actions directly.
- Support targeted AI edits to selected parts of a project.
- Show the impact of proposed changes.
- Add sharing, invitations, and collaboration workflows.
- Preserve version history or change tracking as the editing model matures.

**Outcome:** The project blueprint becomes a practical collaboration and communication tool.

### Phase 6 — Project knowledge assistant (optional extension)

- Store structured project knowledge for retrieval.
- Create embeddings for relevant project descriptions and documentation.
- Introduce semantic search using a vector store such as Qdrant or pgvector.
- Add retrieval-augmented generation (RAG).
- Answer project questions using retrieved project context.
- Link answers back to the relevant pages, sections, and source requirements.
- Evaluate answer accuracy and prevent unsupported answers.

**Outcome:** Users can ask questions about their own projects and quickly find the information they need.

### Phase 7 — Production readiness and quality

- Build automated tests for generation and editing workflows.
- Create evaluation datasets for representative project prompts and documents.
- Measure requirement coverage, structural validity, and generation quality.
- Track latency, token usage, and AI costs.
- Add observability, secure file handling, access control, and robust error recovery.
- Optimize performance and deployment.
- Document architecture and operational decisions.

**Outcome:** A dependable platform that can be used and demonstrated with real project scenarios.

---

## 7. AI engineering topics we will learn through this project

This project will be our practical learning environment. We will learn concepts when they become useful to a real feature rather than adding technology without a reason.

| Concept | Where we will use it |
|---|---|
| LLM fundamentals, tokens, and context windows | Understanding prompt and document limits |
| Prompt engineering | Requirement analysis and project generation |
| Structured outputs and JSON Schema | Reliable project and component generation |
| Tool/function calling | Controlled AI workflows and application actions |
| Streaming | Showing generation progress |
| Embeddings and semantic search | Finding relevant project knowledge |
| Vector databases | Storing and retrieving semantic representations |
| RAG and chunking | Answering questions from project documentation |
| Evaluation and testing | Measuring the quality of AI-generated blueprints |
| AI observability and cost tracking | Operating the platform reliably |

We will primarily build on the existing TypeScript, React, NestJS, and MySQL stack. Additional technologies such as a vector database will be introduced when the product actually needs them.

---

## 8. How we will measure success

We should judge progress by whether users can accomplish meaningful tasks, not by the number of AI features we add.

A successful first version should allow a user to:

- Describe a product idea in normal language.
- Receive a coherent project overview and proposed page structure.
- Explore pages and understand the purpose of each section.
- Inspect detailed section rules, validations, and actions.
- Understand important user flows and interactions.
- Edit a section or its rules without regenerating the entire project.
- Share the resulting blueprint with a client or developer.

As the platform matures, we should also measure:

- How accurately generated requirements reflect the user's input.
- Whether important requirements are represented in the blueprint.
- Whether generated structures pass validation.
- How often users need to manually correct generated output.
- Generation time, failure rate, and cost per project.

---

## 9. Scope and implementation approach

The initial goal is **an interactive project blueprint and prototype**, not an automatic replacement for software developers or a system that immediately deploys a complete production application.

The platform should explain and visualize what a product is intended to do. Actual production implementation, integrations, deployment, and runtime business operations can be considered separate future capabilities.

We will:

- Improve the existing AI Project Maker instead of starting over.
- Keep changes incremental and reviewable.
- Understand the current implementation before replacing it.
- Prefer validated structured data over loosely formatted AI text.
- Build with realistic example projects and documentation.
- Keep the core product useful even before the optional project Q&A assistant exists.

## 10. Repositories

- **Frontend:** [AI Project Maker — Frontend](https://github.com/yashVSawant/AI_project_maker-FE)
- **Backend:** [AI Project Maker — Backend](https://github.com/yashVSawant/AI_project_manager-BE)

---

**Our target:** A user brings an idea or documentation. AI helps turn it into a structured, understandable, editable, and interactive representation of the product—so clients and developers can see what should be built, how it should behave, and how its parts fit together.
