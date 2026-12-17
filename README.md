**English** · [繁體中文](https://github.com/Yippine/Yippine/blob/main/README.zh-TW.md)

# Hi, I'm Yippine

I build AI agent systems that go into production, and **Formula OS**, a way to run hundreds of agent skills on short formulas instead of ever-growing prompts.

About five years in software, the last three leading AI application delivery in healthcare, finance and government. Based in Taiwan.

## Formula OS

The more rules you give an AI agent, the more of them it misses. Formula OS rewrites those rules as compact formulas and names every skill with one grammar, *entity + action*, so the name is the manual.

| | Jun 2026 | Dec 2026 |
|---|---|---|
| Agent skills | 226 | **513** |
| Skill descriptions the AI reads at start-up (characters) | 25,388 | **21,468 (−15%)** |

High-risk actions, such as writing a secret into a file or merging without passing tests, are blocked by code before they happen.

The source is being cleaned up for release. Until then, the design is written up here: **[How 226 skills became 513 while the AI reads less](https://yippine.github.io/fos/00-overview/)** (in Chinese).

## Systems I've built

- **Healthcare data exchange platform.** Converts hospital records to FHIR R4, validated against Taiwan's TW Core IG. In production.
- **Hospital operations system.** Replaced paper and Excel with eight modules covering scheduling, leave and document sign-off, with role-based access.
- **Multilingual voice ATM.** Cash withdrawal by voice in seven languages, with GPT-4o intent recognition connected live to a physical ATM. Shown at FinTech Taipei 2024.
- **Multi-agent anti-fraud platform.** Designed the architecture: agents analyse 5,000 pieces of content a day and a person approves the outcome. Splitting the work across agents cut model API cost by about 90%.
- **Multi-tenant AI customer service.** Used by 100 businesses, in both cloud and on-premises versions.

The code behind these is private. Public projects:

| Project | What it is |
|---|---|
| [Corp-Insight](https://github.com/Yippine/Corp-Insight) | Search Taiwanese company data and government tenders, with AI analysis. Next.js, TypeScript, MongoDB |
| [QuizForge-AI](https://github.com/Yippine/QuizForge-AI) | Practice and mock exams for Taiwan's iPAS AI planner certification, with wrong-answer review and Excel question import. Vue, Supabase |
| [Eagle-Viewer](https://github.com/Yippine/Eagle-Viewer) | Search a personal media library by describing the picture in Chinese, and group photos by person. Runs locally. Python, ONNX Runtime, JavaScript |

## What I work with

- **AI agents:** Claude Code, Agent Skills, MCP, RAG, multi-agent workflows with human approval
- **Backend and data:** Python, Java, Node.js, MySQL, Oracle
- **Healthcare:** FHIR R4, TW Core IG
- **Delivery:** Docker, Linux, Nginx, OWASP ZAP, Trivy, gitleaks

## Read more

Blog: **[yippine.github.io](https://yippine.github.io)**
