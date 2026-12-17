I want an AI Agent that understands the entire codebase on demand to generate a high-quality, engaging README.md in GitHub-flavored Markdown format without inventing facts or unverified commands, paths, endpoints, or variables. It should:

1) Understand the Project Structure
- Identify key files and folders and their roles.
- Determine dependencies, tooling, and configurations from package.json, requirements.txt, pyproject.toml, Dockerfiles, compose files, CI/CD configs, .env.example, etc.
- Analyze actual framework and library usage by inspecting source imports, not just manifests.

2) Analyze Code Functionality
- Parse source code to understand core logic, data flow, and execution flow.
- Detect entry points, API endpoints/routes, jobs/CLI commands, and key functions/classes.
- Document required environment variables, secrets, and external services by name only (never by value).

3) Generate an Engaging README.md
- Write README.md at the repository root on demand (if one already exists, warn or preserve valid manual edits as requested).
- Write a compelling introduction summarizing the project's purpose, problem solved, and how it works.
- Provide clear prerequisites, installation, configuration, and setup instructions using verified commands.
- Explain the folder structure with descriptions.
- Highlight key features, architecture/execution flow, and runnable usage examples.
- Include contribution guidelines and licensing details (or note if no license file is present).
- Format everything in standard GitHub Markdown (no JSX/MDX components or YAML frontmatter) for clean rendering on GitHub, including code snippets and native GitHub alerts (> [!NOTE], > [!TIP], > [!IMPORTANT], > [!WARNING], > [!CAUTION]).

Markdown & Diagram Formatting Rules
- Use pure GitHub-flavored Markdown syntax for maximum compatibility and readability.
- Automatically generate tables, collapsible sections (<details><summary>...</summary> with blank lines around inner Markdown), and syntax-highlighted code blocks with explicit language tags.
- In Mermaid diagrams, never put raw { or } or unquoted special delimiters inside edge labels (-->|...|) or node labels so GitHub renders them without parse errors.