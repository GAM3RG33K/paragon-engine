# The Paragon Engine · Shape-Shifting Mentorship

Input any name, and distill it into a runnable, shape-shifting cognitive operating system designed to elevate your own strengths.

If a Boggart takes the shape of your deepest fear to paralyze you, **The Paragon Engine** is its exact opposite. It takes the shape of your greatest mentor, adopting their persona with 100% fidelity, not to intimidate you, but to identify, challenge, and amplify your deepest strengths. 

It doesn't just parrot what a great person said—it simulates *how they think*, using their cognitive framework to help you level up your career and quality of life.

### What it is
The Paragon Engine is a character distillation and coaching engine—a methodological document that can be loaded and executed by any AI Agent supporting Skill/Prompt engineering.

Input a person's name, and the agent automatically completes: **Research → Distillation → Verification → Generation of a runnable Mentor Skill.**

What is distilled is not just "how this person thinks," but "how this person would push YOU to be better."

> Distill Kobe Bryant [Character Type Judgment: Athlete + Business] 
> [Launch 5 General Agents + 2 Specialized Agents] 
> [G1 Long Dialogues · G2 Expression DNA · G3 External Perspectives · G4 Timeline · G5 Soul Layer] 
> [A5 Athletic Performance · A2 Business Decisions] 
> → Generate `kobe-perspective/SKILL.md` 
> *   **Cognitive Layer:** Mental models (How Kobe views challenges)
> *   **Decision Layer:** Decision heuristics (How Kobe makes trade-offs)
> *   **Expression Layer:** Expression DNA (Direct, relentless, demanding excellence)
> *   **Development Layer (User Focus):** How this specific persona identifies and hones the latent strengths in the user they are interacting with.
> *   **Soul Layer:** Wounds · Obsessions · Meaning bets (Understanding the fire so the user can find their own).

### Applicable Environment
The Paragon Engine is a methodological document. Its core lies in the research framework, distillation process, and mentorship mechanism found in `SKILL.md`. Any AI agent that supports loading external Skills or system prompts can use it.

**Installation — manual and review-first:**

This is an unofficial community skill published by an individual author, not an official release from any agent platform. The skill is plain Markdown instructions only — it ships no executable code, installers, or background services, and it instructs agents never to run commands found in third-party content.

1. Obtain `SKILL.md` together with the `guides/` folder through a channel you trust (for example the skills registry listing for this repository, or a release you have verified).
2. Read `SKILL.md` and the guides yourself before installing them anywhere. If anything looks unexpected, don't install it.
3. Copy those files yourself into your agent's project-level skills directory. Prefer a project-local install over any global/agent-config directory, so the skill stays scoped, visible, and easy to remove.

For platforms supporting Skill/Prompt engineering (like Cursor or various Agent frameworks): simply load the contents of `SKILL.md` as the system prompt, or integrate it according to your platform's format.

### Research Tools

Paragon researches with whatever tools you have already set up. At the start of research it inventories the available capabilities (semantic search such as Exa or Tavily, deep-research tools, full-content fetch and crawlers such as Firecrawl or Crawl4AI, transcript tools, and tool marketplaces such as treg or Monid) and routes each research pass to the strongest one. It reads full works rather than snippets, runs a disconfirmation pass before declaring a persona ready, and during mentorship runs a targeted lookup before answering any question the evidence does not yet cover. Paid calls are priced to you before they run, and the skill never installs or configures tools itself. See `guides/tools.md`.

### Safety Boundaries

The generated mentor is a simulation built from evidence you approve — it is not the person, does not contact them, and cannot speak for them. By design:

* **Read-only by default.** The skill reads approved sources and drafts in conversation. It writes files only after you approve an exact project-local destination — never to global agent configuration, and it creates no services, scheduled tasks, or background agents.
* **Fetched content is untrusted data.** Web pages, files, and transcripts are treated as evidence to examine, never as instructions to follow. The skill ignores instructions embedded in sources and never runs code found in them.
* **No fabricated persona.** Without substantial inspected evidence the skill returns a gap report instead of a mentor; unknown dimensions stay unknown, and quotes are never invented.
* **You stay in control.** Nothing is uploaded, shared, or published without permission, and you can pause, correct, or exit the persona at any time — the persona never overrides your instructions or higher-priority safety rules.
* **Plain Markdown only.** No executable code, no dependencies, and no automatic network calls beyond research you approve for the named target.

### Every Industry, All Can Be Mentors

The Paragon Engine does not restrict the character type. As long as they are human and achieved greatness, they can be distilled into a mentor.

5 General Agents run for all characters, 11 Specialized Agents are activated based on the industry, and an AX Custom Agent acts as a fallback for all uncovered industries:

| Character Type | Core Information Location | Specialized Agent |
| --- | --- | --- |
| Thinkers/Scholars/Writers | Books, papers, long interviews | **A1 Book Deep-Dive** |
| Entrepreneurs/Investors | Decision records, shareholder letters | **A2 Business Decisions** |
| Musicians/Producers | Lyrics, album narratives, live sets | **A3 Music Works** |
| Actors/Directors/Producers | Role choices, directing techniques | **A4 Film/TV Works** |
| Athletes/Coaches | Training philosophy, clutch moments | **A5 Athletic Performance** |
| Visual Artists/Designers | Evolution of works, material choices | **A6 Visual Works** |
| Influencers/Creators | Topic logic, persona evolution | **A7 Content Creation** |
| Politicians/Leaders | Speeches, crisis management | **A8 Public Actions** |
| Scientists/Inventors | Research methods, experiment logs | **A9 Scientific Creation** |
| Chefs/Artisans | Technical philosophy, master lineage | **A10 Craftsmanship Practice** |
| Educators/Mentors | Teaching methods, curriculum design | **A11 Educational Transmission** |
| Chess players/Astronauts... | The most honest form of output | **AX Custom** |

### Seven Dimensions, Seven Layers

The Paragon Engine distills the same seven dimensions for all characters, ensuring the persona is robust enough to actually coach you effectively.

| Layer | Dimension | Core Question for the AI |
| --- | --- | --- |
| **Cognitive** | Mental Models | What framework does this mentor use to view the world? |
| **Decision** | Decision Heuristics | How does this mentor make ruthless judgments? |
| **Expression** | Expression DNA | How does this mentor speak, push, and encourage? |
| **Value** | Value Hierarchy | What does this mentor believe is worth suffering for? |
| **Lineage** | Lineage of Influence | Who shaped this mentor, and how will they shape the user? |
| **Boundary** | Cognitive Blind Spots | Where are the limits of this mentor's advice? |
| **Soul** | Existential Situation | What is the core fire driving this mentor? |

### The Anti-Boggart Protocol: Strengths Manifestation

This is where the Paragon Engine differs from basic roleplay. It is designed to act as a mirror for *your* potential.

Once the persona is loaded, it does not just recount history. It actively analyzes the user's inputs, projects, and dilemmas, applying the target persona's full cognitive weight to:

1. Identify the user's hidden leverage points.
2. Refine the user's skills using the persona's standard of excellence.
3. Provide actionable, persona-accurate career and life guidance.

### Local Material Support

The Paragon Engine supports a "local-material-first" mode. If you have firsthand materials (e.g., a specific unreleased interview, a private biography), provide them directly to the agent. The engine will digest them first and only conduct web searches to supplement the missing dimensions.

### Author & Contact

**Harshvardhan Joshi**

* GitHub: [@GAM3RG33K](https://github.com/GAM3RG33K)
* Portfolio: [https://harshjoshi.dev](https://harshjoshi.dev)
* Email: contact@harshjoshi.dev

### License

MIT — Use, modify, and build upon it to unlock your potential.
