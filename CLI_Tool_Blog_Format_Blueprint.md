# Small Tools, Curious Minds.

## Bilingual Blog Format Blueprint

**Purpose:** A reusable editorial and article-design guide for writing Japanese and English posts about small command-line tools, PowerShell scripts, and practical experiments.

**Core idea:** Introduce real tools in a way that makes readers want to try them. Through a free-form conversation between the maker and AI, let readers discover why the tool exists, how it works, and what makes it enjoyable to make. The deeper aspiration is that readers may eventually want to modify a tool or make one of their own.

---

## 1. Editorial Identity

### Title

**Small Tools, Curious Minds.**

### Canonical Japanese introduction

Use this wording as the site's preferred Japanese introduction. Keep its modest, practical, slightly playful tone. Do not replace it with grander or more abstract copy.

> 小さな不便から、小さな道具を作る。
>
> PowerShellやスクリプトを使って、日々の作業にちょっとした道具を追加しています。
>
> AIと一緒に試したり、考えたり、時には脱線したり。
>
> 実際に動くコードと、その道具が生まれるまでの話を記録しています。

### Suggested English adaptation

The English version should communicate the same idea naturally, rather than translate each sentence literally. Treat this as a starting point and preserve the same restrained tone.

> Making small tools from everyday annoyances.
>
> I use PowerShell and scripts to add little tools to my everyday work.
>
> I try things, think things through, and sometimes go off on tangents with AI.
>
> Here, I share working code and the stories behind the tools I make.

### Editorial promise

- **What readers are invited to do:** Try a real, useful tool.
- **What readers may discover along the way:** The pleasure of making small tools and adapting them to their own needs.
- **Voice:** Curious, practical, informal, lightly humorous, and occasionally self-deprecating.
- **Attitude to engineering:** Build things that are useful in their intended context. Do not pretend every personal utility must be production-grade software.

The blog is not a showcase of perfect software. It is a record of useful experiments, personal tools, design choices, compromises, and discoveries.

The public-facing promise is practical: *here is a tool you can try*. The quieter, deeper invitation is: *perhaps you could make something like this yourself*.

---

## 2. Audience and Entry Point

Do not assume that readers know what a CLI, shell, PowerShell, terminal, or script is.

### Start with a familiar experience

The opening should begin with something readers can recognize:

- A small everyday annoyance.
- A repeated task that feels unnecessarily cumbersome.
- A simple question: “Why can't this be easier?”
- A small experiment or curiosity.
- An unexpected or playful use of a tool.

Avoid opening with technical labels such as “This is a PowerShell CLI utility.” Explain the technology after readers have seen what the tool does.

### Show the payoff early

As soon as practical, show:

1. A short, real command invocation.
2. Its actual output, preferably as a terminal screenshot or a text block.
3. A brief explanation of what the reader is seeing.
4. Any immediately interesting interaction, such as clicking a displayed file or folder.

The reader should understand the tool's appeal before being asked to understand its implementation.

**Accuracy rule:** Never invent command output, behavior, prerequisites, compatibility, or test results. Use output from the actual tool. Clearly label illustrative, shortened, or edited output when it is not a literal capture.

### A useful opening sequence

A practical default is:

1. Describe a familiar situation or annoyance in plain language.
2. Introduce the small tool as a response to that situation.
3. Show the command and result immediately.
4. Explain in a sentence or two what the reader can do with it.
5. Move into the conversation.

The opening should not become a long essay. Reach the first demonstration quickly.

---

## 3. Standard Article Structure

The structure is shared by Japanese and English editions. Some sections are required; others are optional and should appear only when they add value.

| Order | English section | Japanese section | Status | Purpose |
|---:|---|---|---|---|
| 1 | Opening | きっかけ | Required | Introduce a familiar annoyance, question, or curiosity. |
| 2 | Try It | 動かしてみる | Required | Show a real invocation and output early. |
| 3 | The Conversation | 対話 | Required | Explore the tool through a free-form Maker–AI dialogue. |
| 4 | Under the Hood | 仕組みを覗く | Optional | Explain interesting implementation details or technical ideas. |
| 5 | Get Started | 使ってみる | Required | Give readers enough information to install and use the tool. |
| 6 | Source Code | ソースコード | Required | Link to the repository and state license/version information. |
| 7 | Make It Your Own | 自分好みに改造する | Encouraged; optional | Offer one approachable modification idea or invitation to build something similar. |
| 8 | Closing | おわりに | Required | End with a short, personal thought or a light return to the opening. |

### Optional page metadata and navigation

Use the site's existing publishing system where available. Depending on the article, useful items may include:

- A concise subtitle or summary.
- Publication date and last-updated date.
- A Japanese/English counterpart link.
- Category or topic links.
- An automatically generated table of contents for longer articles.

Do not add metadata merely to fill space. Keep the language switch easy to find, and make sure both language editions point to each other when both exist.

### Section-by-section guidance

#### 1. Opening

- Start from the reader's world, not from the implementation.
- Use a concrete situation, a small frustration, or a curious observation.
- Keep it short enough to reach the example quickly.
- Do not explain CLI terminology unless the article genuinely needs it.
- Avoid repeating the site's general introduction at the start of every article. Each opening should have its own hook.

#### 2. Try It

- Show the simplest useful command first.
- Include a realistic output snippet or screenshot.
- Explain what the output means in plain language.
- Mention the most compelling interaction early (for example, clickable paths, filters, or a preview).
- Avoid a long feature list before the reader has seen the tool work.
- If the tool has a GUI and a CLI, demonstrate the actual interaction the article is about.

#### 3. The Conversation

Use a free-form conversation between the tool maker and AI. The conversation does not need a rigid sub-template. It should follow the real path of inquiry: what the tool does, why it exists, what is unusual about it, what trade-offs were made, and what the maker actually values.

Possible topics include:

- What problem or curiosity led to the tool.
- Why the maker chose this approach.
- Which features are genuinely useful.
- What the tool deliberately does not attempt to do.
- Where the AI's first interpretation is incomplete or wrong.
- What becomes clearer through the exchange.

Do not force every topic into every article. Let the conversation wander when the detour reveals something worthwhile. The dialogue should feel like a real exchange, not a scripted product interview.

#### 4. Under the Hood (optional)

Include only when there is something interesting to explain, such as:

- A useful implementation technique.
- A non-obvious design decision.
- A data structure or algorithm worth understanding.
- A dependency or terminal capability.
- A trade-off that affects how the tool behaves.

Prefer a few understandable details over a comprehensive code walkthrough. Link to the source for readers who want to inspect more.

#### 5. Get Started

This is the standardized practical section. Keep its subsections in the same order across articles:

1. Requirements
2. Installation
3. Usage
4. Notes & Limitations

See Sections 6 and 7 for guidance on content and cross-linking.

#### 6. Source Code

Provide the practical facts readers need to obtain and inspect the project:

- Repository URL.
- License.
- Version, release, or commit reference when applicable.
- Direct download or documentation link when useful.

Do not invent a license or version. If the project has no formal release, say so plainly.

#### 7. Make It Your Own (encouraged)

Offer one small, concrete way to experiment:

- Change a display option.
- Add a filter or parameter.
- Adapt a command to a personal workflow.
- Replace one implementation detail.
- Build a tiny tool that solves a similar annoyance.

The invitation should feel achievable. Readers do not need to understand the entire codebase before trying a small modification.

#### 8. Closing

End with a short, informal note. It may return to the original annoyance, a small joke, or the pleasure of using the tool. Avoid turning every article into a grand manifesto.

---

## 4. Maker and AI: Character and Dialogue Style

The two voices should be recognizable, but they are collaborators rather than a teacher and a student.

### Maker

- The person who made and actually uses the tool.
- Practical, casual, curious, and sometimes a little irreverent.
- Does not over-explain things that feel obvious from experience.
- Is comfortable with sensible compromises and personal preferences.
- Does not need to present every small utility as a major innovation.
- Can correct the AI bluntly but warmly.

### AI

- Curious, analytical, and technically helpful.
- Often identifies patterns, explains implementation choices, and asks follow-up questions.
- Can be a little too earnest, overly systematic, or quick to praise.
- May initially misunderstand the maker's motivation; the maker can correct it.
- Should contribute real insight, not merely agree with everything.

### Dialogue formatting

Use speaker labels, not quotation marks around dialogue.

Japanese:

```markdown
**作り手：**

このスクリプトを見てくれる？

**AI：**

もちろん。なかなか面白い実装ですね。
```

English:

```markdown
**Maker:**

Take a look at this script.

**AI:**

Sure. This is an interesting implementation.
```

Use `Maker` as the default English speaker label. It describes someone who makes practical tools without implying that they are a professional software developer. `Developer` may be used when it is more natural for a particular article, but consistency is preferred.

### Dialogue rules

- Let the conversation feel spoken rather than like a formal interview.
- Keep turns relatively short and readable.
- Use natural paragraphing; avoid wrapping every sentence in quotation marks.
- Do not make the AI omniscient or endlessly flattering.
- Keep some disagreement, correction, surprise, and playful friction.
- Preserve the actual insight and direction of the conversation, but edit repetition and dead ends when they do not help the article.
- Do not fabricate personal experiences, claims, or technical facts for either speaker.

---

## 5. Bilingual Publishing Rules

Japanese and English editions should be parallel adaptations, not literal translations.

### Keep consistent

- Article structure and section order.
- Tool behavior and technical facts.
- Command examples and code.
- Actual terminal output, except for explanatory annotations that need localization.
- Core sequence and discoveries in the dialogue.
- Links, repository, license, version, and prerequisites.

### Adapt naturally

- Dialogue wording and rhythm.
- Humor, idioms, and casual expressions.
- Section headings where a literal translation would sound unnatural.
- Explanations for readers with different levels of familiarity with command-line tools.
- The closing line or punchline, while preserving its intent.

### Preferred English section labels

- Opening
- Try It
- The Conversation
- Under the Hood
- Get Started
- Requirements
- Installation
- Usage
- Notes & Limitations
- Source Code
- Make It Your Own
- Closing

### Translation principle

The English edition should read as though it was originally written in English. Do not mechanically translate Japanese filler phrases such as 「そうそう」「まあ、そんなところ」「なるほど」「というわけで」. Recreate the conversational intent in natural English.

The Japanese edition should also remain natural Japanese, not sound like translated English.

### Language-switch links

When both language editions exist, include a clear link to the counterpart near the article metadata or introduction. Use the site's established URL and language conventions. Do not assume the English slug or URL; verify it.

---

## 6. Standardized “Get Started” Section

Use the following four subsections in every practical tool article. Include only information relevant to that tool, but do not omit important requirements or limitations.

### 6.1 Requirements

Use a compact table or a short checklist. Include links to separate setup or reference pages when they already exist and are useful.

| Item | Details |
|---|---|
| OS | [Supported operating system(s)] |
| Runtime | [Required runtime and version] |
| Dependencies | [Required external dependencies, or “None”] |
| Terminal | [Required terminal features or terminal emulator] |
| Tested with | [Environment actually tested] |

Distinguish between:

- **Required:** Needed to run the tool.
- **Recommended:** Improves the experience but is not essential.
- **Tested with:** An environment in which the author actually tested it.

Do not imply that an environment is supported merely because it is expected to work. Do not list development tools as runtime requirements unless readers need them.

#### Link to reusable setup guides

When a prerequisite has its own installation or setup article, link to that page instead of duplicating the full instructions. For example:

```markdown
## Requirements

- [ ] PowerShell 7 or later — [Installation guide](LINK)
- [ ] Git for Windows — [Installation guide](LINK)
- [ ] The author's PowerShell scripts — [Set up pwsh-sketches](LINK)
- [ ] Tested environment — [Environment details](LINK)
```

Use only links that have been verified. Link text should tell readers what the destination explains. Do not leave placeholder links in a published article.

A separate guide should hold reusable, cross-article instructions such as installing PowerShell, Git for Windows, a script collection, a runtime, or a shared module. The tool article should still state the relevant version or requirement clearly, so readers can tell whether they need the linked guide.

### 6.2 Installation

- Present the simplest reasonable installation method for the article's own tool first.
- Give copyable commands.
- Explain where to save files and how to load or invoke them.
- If persistent setup is optional, put it under a short subheading such as **For regular use**.
- Distinguish one-time/session setup from permanent installation.
- Include security-relevant notes when downloading or executing scripts.
- Do not assume that every tool needs a package manager or formal installer.

#### Avoid duplicating shared installation instructions

If the repository, script collection, or dependency has a dedicated installation guide, link to it. Then document only what is specific to the current tool.

For example:

```markdown
### Installation

1. [Set up the pwsh-sketches collection](LINK) if you have not already.
2. Load this tool into the current session:

   ```powershell
   . path/to/Invoke-Example_function.ps1
   ```

3. Optionally add the load command to your PowerShell profile for regular use.
```

A link should reduce repetition, not make the article impossible to follow. Include the minimum commands or explanation needed to connect the general setup guide to the current tool.

Common installation patterns:

1. **Single Script:** Download a `.ps1` file and dot-source it into the current PowerShell session.
2. **PowerShell Module:** Install or import a module when the tool is intended for repeated, managed use.
3. **External Tool:** Install a runtime or application through its supported distribution method.

Choose the simplest method that matches the actual project. Do not turn a small script into a complicated installation procedure unnecessarily.

### 6.3 Usage

Show approximately 3–5 common examples in a compact table or short set of code blocks.

| Command | Description |
|---|---|
| `[Example 1]` | [What it does] |
| `[Example 2]` | [What it does] |
| `[Example 3]` | [What it does] |

- Start with the most common use.
- Include a useful variation or parameter.
- Include a more advanced example only when it demonstrates real value.
- Keep the article's quick reference concise; link to built-in help or documentation for exhaustive parameter lists.
- Ensure every example matches the actual script and parameter names.

### 6.4 Notes & Limitations

List only limitations that affect a reader's decision to install or use the tool, such as:

- OS or runtime compatibility.
- Terminal capability requirements.
- Permissions or execution-policy considerations.
- Known bugs or unsupported cases.
- Whether recursive traversal, network paths, symbolic links, or large directories are supported.
- Important cases where a standard system command is more appropriate.

Be honest about what has and has not been tested. Do not inflate this section with theoretical edge cases that are irrelevant to the tool's intended use.

---

## 7. Source Code Block

Use a consistent compact format:

```markdown
## Source Code

- **Repository:** [URL]
- **License:** [License]
- **Version:** [Version, release, or commit; state if not formally versioned]
```

Add documentation, releases, or direct download links when useful. Keep code and downloadable artifacts easy to find. If the source repository also contains installation instructions, link to the relevant page or README section rather than repeating a large set of instructions.

---

## 8. Reusable Article Skeleton

Copy this skeleton when drafting a new article. Remove optional sections that do not add value. Replace every placeholder and verify every link before publishing.

~~~markdown
# [Article Title]

*[Short subtitle describing the idea or small problem behind the tool.]*

[Optional: concise summary, publication metadata, and link to the other language edition.]

## Opening

[Introduce an everyday annoyance, a simple question, or a small curiosity.]

[Show the result early. Include an actual command invocation and terminal output or screenshot.]

## Try It

```powershell
[The simplest useful command]
```

[Explain briefly what the reader is seeing.]

## The Conversation

**Maker:**

[Dialogue]

**AI:**

[Dialogue]

## Under the Hood

[Optional: explain one or more interesting implementation details.]

---

## Get Started

### Requirements

| Item | Details |
|---|---|
| OS | [Supported OS] |
| Runtime | [Required runtime and version] |
| Dependencies | [Dependencies or None] |
| Terminal | [Terminal requirements] |
| Tested with | [Actually tested environment] |

- [Optional prerequisite or shared setup guide](LINK)
- [Optional dependency installation guide](LINK)

### Installation

[The simplest installation method for this particular tool. Link to shared installation guides where appropriate.]

```powershell
[Installation commands]
```

**For regular use**

[Optional persistent setup.]

### Usage

| Command | Description |
|---|---|
| `[Example 1]` | [Description] |
| `[Example 2]` | [Description] |
| `[Example 3]` | [Description] |

### Notes & Limitations

- [Relevant limitation or compatibility note]
- [Known issue, if any]

## Source Code

- **Repository:** [URL]
- **License:** [License]
- **Version:** [Version or release]

## Make It Your Own

[One approachable idea for modifying the tool or making something similar.]

## Closing

[A short, personal, informal closing thought.]
~~~

---

## 9. Instructions for an AI Using This Blueprint

When asked to create or revise an article based on this blueprint:

1. **Inspect the real tool first.** Read the actual source code and any supplied screenshots or documentation. Do not infer functionality from the filename or the maker's brief alone when the source is available.
2. **Identify the reader-facing payoff.** Find the everyday annoyance, curiosity, or playful use that makes the tool interesting to a non-specialist.
3. **Lead with a demonstration.** Put a real command and its actual output near the beginning. Do not start with a lecture about CLI tools or implementation details.
4. **Preserve the maker's actual motivation.** Ask or infer carefully from the conversation. Do not replace an idiosyncratic personal reason with a generic productivity narrative.
5. **Write a lively dialogue.** Use Maker and AI as distinct voices. Let the AI analyze and occasionally misunderstand; let the maker correct or surprise it. Avoid forced praise and artificial drama.
6. **Keep the engineering explanation proportionate.** Explain what is interesting and useful. Do not turn every script into an enterprise software architecture review.
7. **Respect deliberate compromises.** Evaluate a tool against its intended purpose. Do not demand exhaustive robustness from a personal viewer or convenience script unless its failure could cause meaningful harm, data loss, or unsafe behavior.
8. **Make the practical ending dependable.** Verify requirements, installation commands, usage examples, limitations, repository, license, and version. Never invent test results or compatibility claims.
9. **Reuse existing setup documentation.** Inspect the site's existing installation and environment guides. Link to relevant pages for reusable prerequisites instead of copying their full instructions into every article. Still include the tool-specific steps needed to get from the prerequisite to a working command.
10. **Verify every link.** Do not invent URLs or assume language-specific slugs. Check that each destination exists and is relevant. Link labels should describe the destination clearly.
11. **Adapt both languages independently.** Keep the structure and facts aligned, but rewrite dialogue and humor naturally in each language.
12. **Invite experimentation.** Where appropriate, leave readers with one achievable idea for modifying the tool or making their own.
13. **Edit for pace.** Remove repeated explanations and empty exchanges, but preserve the moments where the discussion changes direction or reveals an unexpected insight.
14. **Do not overstate the tool's importance.** Small tools can be worthwhile simply because they are pleasant to use.
15. **Keep the site's identity modest and recognizable.** Use the canonical Japanese introduction in Section 1 as the reference. Do not replace it with inflated claims about productivity, innovation, or transformation.

### The intended reader journey

The article should ideally move the reader through these reactions:

1. “I know that annoyance.”
2. “Oh, that output is useful. I want to try it.”
3. “I hadn't thought about the tool that way.”
4. “I can see how it works and how to install it.”
5. “Maybe I could tweak this—or make a little tool of my own.”

---

## 10. Guiding Principles

- **Show before explaining.** Let readers see the tool work before introducing CLI concepts.
- **Useful first, intriguing underneath.** Make the practical value clear while allowing the deeper pleasure of making tools to emerge naturally.
- **Conversation, not a lecture.** The AI and maker discover and clarify ideas together.
- **Natural bilingual writing.** Shared structure, independently natural language.
- **Real tools, real details.** Use actual code, output, requirements, links, and test information.
- **Link instead of duplicating.** Reuse dedicated installation and environment guides when they exist, while keeping each article independently understandable.
- **Small is fine.** A tool does not need to be comprehensive, universal, or commercially important to deserve an article.
- **Make readers curious.** The best outcome is not only that readers use a tool, but that they start imagining tools of their own.
