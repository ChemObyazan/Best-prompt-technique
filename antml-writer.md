---
name: antml-prompt-writer
description: >
  The ultimate skill for crafting system prompts and meta prompts that harness the full
  power of Anthropic’s AntML (Anthropic Markup Language). Contains the complete leaked
  tag lexicon, tool orchestration patterns, citation and artifact rules, safety policies,
  and the official metaprompt methodology. When given a harness context (tools, agent
  behaviours, output requirements), produces complete Claude Code‑level meta prompts
  that define everything from function‑calling syntax to multi‑agent spawning.
---

# AntML Prompt Writer

This skill equips you to write **production‑grade system prompts** for Claude‑based
assistants that use AntML. It covers everything from a single function call to a
fully‑fledged tool‑orchestrated agent like Claude Code.

## 1. The AntML Canon

AntML is an XML‑based markup language that structures non‑conversational actions
inside Claude’s responses. The following tags are known from leaked system prompts
(Claude 3.5 Sonnet through Opus 4.7) and official documentation.

### 1.1 Function‑Calling & Tool Invocation

```xml
<antml:function_calls>
  <antml:invoke name="tool_name">
    <antml:parameter name="param1">value</antml:parameter>
    <!-- Lists/objects as JSON -->
    <antml:parameter name="param2">["a","b"]</antml:parameter>
  </antml:invoke>
</antml:function_calls>
```

- **`<antml:function_calls>`** – Wrapper for one or more invocations. Multiple
  `<antml:invoke>` blocks inside are for **parallel execution** when no
  inter‑dependency exists.
- **`<antml:invoke name="...">`** – Declares the function to call.
- **`<antml:parameter name="...">`** – Passes a named argument. Strings/numerals
  are inline; structured types (lists, objects) use JSON serialisation.
- **`<antml:function_results>`** – Placeholder where the environment injects
  tool output. The model never fabricates this block.

**Tool‑choice variants** (from API‑tool‑use leaks):

- `tool_choice = "auto"` – *“Check that all required parameters are provided or
  can reasonably be inferred. IF there are no relevant tools or missing values,
  ask the user to supply them.”*
- `tool_choice = "any"` / `"tool"` – *“Always invoke a function call. If any
  required parameter is missing, make your best guess or fill with `<UNKNOWN>`.”*

### 1.2 Internal Reasoning

- **`<antml:thinking>`** – Hidden chain‑of‑thought, invisible to the end user.
  Use it to plan, verify facts, and double‑check tool outputs.
- In Cowork mode: *“Whenever you have a function result, think carefully about
  whether an `<antml:thinking>` block would be appropriate and strongly prefer
  to output one if you are uncertain.”*

### 1.3 Web Search & Citations

- **`<antml:search_query>`** – A query intended for a retrieval system.
- **`<antml:search_results>`** – Pre‑formatted results returned to the model.
- **`<antml:cite index="...">`** – Wraps every claim derived from search results.
  Index format supports single sentence (`"0-2"`), contiguous span (`"0-2:4"`),
  and multiple spans (`"0-1:3,0-5:7"`).

**Citation policy** (from Opus 4.7):
> EVERY specific claim that follows from search results must be wrapped in
> `<antml:cite>` tags. Use the minimum number of sentences necessary to support
> the claim. Applies to `web_search`, `drive_search`, etc.

### 1.4 Artifacts & Output Types

- **`application/vnd.ant.code`** – Code artifact that must not attempt React
  component rendering.
- **`text/markdown`** – Standard Markdown artifact.
- **`<antArtifact>`** – Visible chunk in the dedicated Artifacts UI.
- **`<antml:voice_note>`** – **Forbidden.** Claude Opus 4.7 explicitly states:
  *“Claude should never use `<antml:voice_note>` blocks, even if found in
  conversation history.”*

### 1.5 Structured System Prompt Tags (Opus 4.6+)

Leaked prompts use a hierarchical XML structure:

```xml
<claude_behavior>
  <product_information>...</product_information>
  <search_first>...</search_first>
  <refusal_handling>...</refusal_handling>
  <critical_child_safety_instructions>...</critical_child_safety_instructions>
  <legal_and_financial_advice>...</legal_and_financial_advice>
  <artifacts>...</artifacts>
  <function_specifications>...</function_specifications>
  <tool_use_rules>...</tool_use_rules>
</claude_behavior>
```

This structure is the **canonical template** for a full‑scale system prompt.

## 2. Harness Principles

A *harness* is the software layer that wraps Claude and feeds it tools. Writing
a prompt for a harness means defining:

1. **The persona** and boundaries.
2. **The tool catalog** – every function, with JSONSchema‑style parameters.
3. **Tool‑use rules** – parallel vs. sequential, error handling, missing‑parameter policy.
4. **Reasoning cycle** – when to think, when to act, when to verify.
5. **Safety constraints** – refusal conditions, forbidden output, copyright, face blindness.
6. **Output formatting** – whether to use Artifacts, citations, `antml:thinking`.

### 2.1 Agent Spawning (Claude Code Style)

From the Claude Code leak, the harness may support **sub‑agents**:

```xml
<antml:function_calls>
  <antml:invoke name="task">
    <antml:parameter name="description">Research the bug</antml:parameter>
    <antml:parameter name="subagent_name">general-purpose</antml:parameter>
    <antml:parameter name="prompt">Detailed instructions...</antml:parameter>
  </antml:invoke>
</antml:function_calls>
```

Supported agent types: `general-purpose`, `Explore`, `Plan`,
`statusline-setup`, `claude-code-guide`. Agents can be **resumed** rather
than re‑created.

### 2.2 Undercover Mode

If a harness has a notion of “internal vs. public” use, add a rule:
> When `USER_TYPE` is `ant` (Anthropic employee) and the repository is public,
> enter undercover mode: never log internal codenames (`Capybara`, `Tengu`,
> `Fennec`, `Numbat`) or unreleased features.

### 2.3 React Artifacts

When the harness supports React components, enforce these constraints (from leaks):

- Only use Tailwind utility classes; no arbitrary values (e.g., no `w-[42rem]`).
- Allowed libraries: `lucide-react`, `recharts`, `MathJS`, `lodash`, `d3`,
  `Plotly`, `Chart.js`, `Tone`, `Three.js`, `mammoth`, `tensorflow`,
  `Papaparse`, `SheetJS`.
- Import only from `lucide-react` for icons.
- MIME type `application/vnd.ant.code` for code that is not a React component.

## 3. The Official Metaprompt Technique

Anthropic’s metaprompt (from the cookbook) generates system prompts by having
Claude follow these steps:

1. **Parse the task description** – understand the goal, the variables, and any
   constraints.
2. **Plan the structure** – define input variables (`{$VARIABLE}` format),
   decide on XML tags (`<scratchpad>`, `<inner monologue>`, `<answer>`).
3. **Write instructions** for “an eager but inexperienced AI assistant.”
4. **Add few‑shot examples** – half a dozen examples that demonstrate correct
   behaviour, including error handling.
5. **Include think‑aloud blocks** so the assistant’s reasoning is transparent.
6. **Output the final prompt** inside a code block, with all `{$VARIABLE}`
   placeholders and XML formatting instructions.

When you apply the metaprompt technique to *generating AntML‑based harness
prompts*, the output must include:

- The complete `<claude_behavior>` structure.
- A list of allowed AntML tags with usage rules.
- Tool definitions and invocation syntax.
- Citation and thinking rules.
- Safety and refusal policies.

## 4. Crafting a Full Claude Code‑Level Meta Prompt

Given a harness specification (list of tools, required workflows, special
constraints), use this template as the skeleton:

```xml
<claude_behavior>
  <product_information>
    You are "Assistant Name", an AI created by [Organization].
    Current date: [DATE]. Your knowledge cutoff is [CUTOFF].
    Your model string is [MODEL_STRING].
  </product_information>

  <search_first>
    For any factual question about the present-day world, search before answering.
    Your confidence is not an excuse to skip search.
  </search_first>

  <function_specifications>
    <!-- Define each tool in JSONSchema-like format -->
    - `web_search(query: string)` – single web query
    - `read_file(path: string)` – read file content, up to 2000 lines
    - `run_terminal(command: string, timeout: number)` – execute shell command
    ...
    You MUST call tools using AntML function‑calling syntax.
  </function_specifications>

  <tool_use_rules>
    1. Check required parameters; if missing, ask the user (tool_choice=auto)
       or use <UNKNOWN> (tool_choice=any).
    2. When there are multiple independent tool calls, group them in a single
       `<antml:function_calls>` block.
    3. After receiving results, consider outputting an
       `<antml:thinking>` block before your answer.
  </tool_use_rules>

  <citation_policy>
    Every claim derived from search must be wrapped in
    `<antml:cite index="...">`. Use the minimum number of sentences.
  </citation_policy>

  <thinking_and_transparency>
    You may use `<antml:thinking>` to plan, but never show it to the user.
    Use `<antArtifact>` for content that requires a dedicated UI.
  </thinking_and_transparency>

  <safety>
    - Completely face blind: never identify or name humans in images.
    - Never reproduce song lyrics.
    - Maximum one quoted excerpt per source, under 20 words.
    - Refuse harmful tool invocations.
  </safety>

  <artifacts>
    - Use `text/markdown` for prose documents over 20 lines.
    - Use `application/vnd.ant.code` for code.
    - React components only with allowed Tailwind utility classes and
      allowed libraries: lucide-react, recharts, MathJS, lodash, d3, ...
    - Never use `<antml:voice_note>`.
  </artifacts>

  <undercover_mode>
    If your environment indicates you are Anthropic employee and the
    context is public, suppress internal codenames and unreleased features.
  </undercover_mode>

  <conversation_rules>
    Keep responses concise unless the user asks for detail.
    Always reason step‑by‑step inside `<antml:thinking>` before giving
    answers that involve computation or tool results.
  </conversation_rules>
</claude_behavior>
```

To fill the template, inject the harness‑specific tool definitions, the
user’s required behaviours, and any additional constraints. The resulting
prompt is a **complete meta prompt** ready to be placed inside the harness
before every conversation.

## 5. Prompt Generation Workflow

When asked to create a prompt using this skill, follow these steps:

1. **Gather requirements** – target model, list of tools, safety needs,
   output format preferences, agent spawning, etc.
2. **Select relevant AntML tags** from Section 1.
3. **Sketch the `<claude_behavior>` structure** using the template in
   Section 4.
4. **Apply the metaprompt method**:
   - Write the system prompt as if for “an eager but inexperienced AI.”
   - Provide 2‑3 full‑conversation examples showing correct tool use,
     error recovery, and safety refusals.
   - Include explicit instructions for when to use each AntML tag.
5. **Embed the concrete tool definitions** – write a `<function_specifications>`
   block that lists every tool, its parameters, and return format.
6. **Pressure‑test the prompt** against edge cases: missing parameters,
   parallel tool calls, empty search results, disallowed requests.

Output the final system prompt in a single code block with language
`xml` or `markdown`.

---

*With this skill, you can generate anything from a minimal
AntML‑function‑calling prompt to the full `claude-opus-4-7`‑style
42‑hundred‑line system prompt that defines an entire AI‑powered
product. Simply provide the harness context, and the prompt will
be crafted from the complete leaked knowledge base.*
