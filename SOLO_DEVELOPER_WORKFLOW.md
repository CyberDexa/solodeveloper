# The Solo Developer's Agent-Driven Workflow
*Building SaaS & Apps from Scratch with 95% AI Assistance*

## 1. Philosophy: The "Agent-First" Mindset
As a solo developer leveraging AI for 95% of the work, your role shifts from **writer** to **architect and reviewer**. You are the Product Manager and the Lead Engineer; the Agent is your dedicated development team.

**The Golden Rule:** Never write code manually if you can describe it clearly.

---

## 2. Phase 1: Blueprinting (The Human 5%)
*Before writing a single line of code, you must define the constraints.*

### Step 1.1: The "PRD" (Product Requirements Document)
Create a file named `spec.md` or `PRD.md` in your root folder. This is the source of truth for the agent.
*   **Project Name & Goal**: One sentence summary.
*   **Core Features**: Bulleted list of MVP features.
*   **Tech Stack**: Explicitly state languages and frameworks (e.g., Next.js, Tailwind, Supabase, Python, FastAPI).
*   **User Flow**: Step-by-step walkthrough of how a user interacts with the app.

### Step 1.2: Data Modeling
Ask the agent to design your schema based on the PRD.
*   *Prompt:* "Read `PRD.md`. Propose a database schema (SQL or NoSQL) that supports these features. Output as a Mermaid diagram or SQL definitions."

---

## 3. Phase 2: Setup & Scaffolding
*Let the agent handle the boilerplate.*

### Step 2.1: Project Initialization
*   *Prompt:* "Initialize a new [Tech Stack] project in the current directory. Set up the folder structure, install dependencies [List], and configure [Linter/Formatter]."

### Step 2.2: Environment Configuration
*   *Prompt:* "Create a `.env.example` file based on the services we need. Create a `README.md` explaining how to start the project locally."

---

## 4. Phase 3: The Iterative Build Loop (The 95%)
*Build feature by feature. Do not try to build everything at once.*

**The Loop:**
1.  **Context**: "Read `PRD.md` and `src/components/Header.tsx`."
2.  **Task**: "Implement the Login feature using [Auth Provider]. Create a login form component and connect it to the backend."
3.  **Review**: Run the code. If it fails, paste the error.
    *   *Prompt:* "I got this error: [Error Log]. Fix it."
4.  **Refine**: "Make the button blue and round the corners."
5.  **Commit**: "Generate a git commit message for these changes."

### Best Practices for this Phase:
*   **One File/Feature at a Time**: Don't ask for "The whole dashboard". Ask for "The Sidebar component".
*   **Pseudo-code First**: For complex logic, ask the agent to write comments/pseudo-code first, then implement it.
*   **Self-Correction**: If the agent gets stuck, ask it to "Analyze the file structure and suggest why the import is failing."

---

## 5. Phase 4: Testing & Quality Assurance
*Agents are excellent at writing tests.*

### Step 5.1: Unit Tests
*   *Prompt:* "Read `src/utils/calculator.ts`. Write comprehensive unit tests using Jest covering edge cases."

### Step 5.2: Integration Tests
*   *Prompt:* "Write a Playwright test that simulates a user logging in and visiting the dashboard."

---

## 6. Phase 5: Deployment & DevOps
*Automate the delivery.*

### Step 6.1: Docker & Infrastructure
*   *Prompt:* "Create a `Dockerfile` optimized for production for this app. Create a `docker-compose.yml` for local development with the database."

### Step 6.2: CI/CD
*   *Prompt:* "Create a GitHub Action workflow that runs tests on every push to main."

---

## 7. Example Prompt Templates

**New Feature:**
> "I need to add [Feature Name].
> Reference files: [File A], [File B].
> Requirements:
> 1. [Requirement 1]
> 2. [Requirement 2]
> Please implement this by creating [New File] and modifying [Existing File]."

**Debugging:**
> "The application is crashing when I click [Button].
> Here is the stack trace: [Paste Error].
> Analyze `src/components/Button.tsx` and fix the issue."

**Refactoring:**
> "Read `src/api/routes.ts`. The code is getting messy. Refactor it to separate controller logic from route definitions. Ensure functionality remains the same."
