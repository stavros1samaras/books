---
name: book-toc-extractor
description: This skill should be used when the user asks to "extract the table of contents", "create md from book", "find the table of contents", "build the TOC for this book", or provides a .html/.txt book file and wants it converted into a structured Markdown file under md/. Produces part and chapter summaries, PRINCIPLE blockquotes, and worked-example bullet lists.
triggers:
  - table of contents
  - toc
  - extract toc
  - create md from book
  - book outline
  - περιεχόμενα
  - πίνακας περιεχομένων
---

# Book Table of Contents Extractor

## Purpose

Given a book file (`.html` or `.txt`), locate the **Table of Contents** section, extract it, and produce a clean, well-formatted Markdown file saved under the `md/` folder at the project root.

## When to Use

- A `.html` or `.txt` book file is provided or referenced and its TOC is wanted as Markdown.
- The request is "extract the table of contents" or "create an md from this book".
- The book lives under `html/`, `pdf/`, or the workspace root.

## Procedure

> **Important:** Scan the source file slowly and read it in multiple passes if needed. Accuracy matters more than speed. Produce output only after fully understanding the structure and content of the book.

### Step 1 — Locate the Table of Contents

1. **Read the file** with `file_editor` (`view` command). For `.html` files, search for common TOC markers:
   - A heading or bold text containing "Contents", "Table of Contents", "TOC", or similar.
   - A `<nav>`, `<ol>`, or `<ul>` element near the start of the book (often after title pages and before the first chapter).
   - The TOC often spans multiple pages/sections in HTML books wrapped in `<div style="page-break-before:always">` blocks.

2. **For `.txt` files**, look for a block listing chapters/sections with numbering or dot leaders. Typical patterns:
   - Lines starting with "PART ONE", "PART TWO", etc.
   - Numbered items like `1.`, `Chapter 1`, etc.
   - A section headed by "Contents" or "Table of Contents".

3. **Identify the boundary** of the TOC — it starts at the "Contents" heading and ends just before the first real content heading (e.g., "Preface", "Chapter 1", "Introduction").

### Step 2 — Parse and Structure the TOC

Parse the located TOC into a hierarchy:

| Level                        | Markdown syntax     | Example                                                          |
| ---------------------------- | ------------------- | ---------------------------------------------------------------- |
| Book title                   | `# <Book Title>`    | `# How to Win Friends and Influence People`                      |
| Book parts / major divisions | `## Part Title`     | `## Part One — Fundamental Techniques in Handling People`        |
| Chapters or sections         | `### Chapter Title` | `### "If You Want to Gather Honey, Don't Kick Over the Beehive"` |

**Rules:**

- Convert HTML entities (`&#8221;` → `"`, `&#8212;` → `—`, `&amp;` → `&`, etc.).
- Preserve the original numbering of chapters/sections in the source, but drop it from the heading.
- If the TOC includes part numbers (PART ONE, PART TWO…), make them `##` headings.
- Each chapter becomes a `###` heading, one level below its parent `##` part, without numbering: `### Chapter Title`.
- Strip HTML tags and produce clean plain-text Markdown.
- If a chapter title spans multiple lines (as in the HTML source), join them into a single line.
- Do **not** include page numbers or other non-semantic text.
- After extracting the TOC, **read the content of each part's chapters** in the source file. Write a brief summary (2-3 sentences) for each part capturing the overarching theme and main takeaway. Place the summary as a **plain paragraph** (surrounded by blank lines) immediately below each `##` part heading, before the chapter list.
- **Write a 1-2 sentence summary for EVERY chapter.** Read the full content of each chapter (openings, examples, key principles, conclusions) and distill its core message. Place each chapter summary as a **plain paragraph** (surrounded by blank lines) immediately below its `###` chapter heading.
- If the book contains explicit **PRINCIPLE** statements (e.g., `<p>PRINCIPLE 1<br/><b>Don't criticize, condemn or complain.</b></p>`), extract each one as a **blockquote** directly under the corresponding `###` chapter heading, **above** the summary paragraph. Format: `> <principle text>`. Omit the word "Principle" and any numbering.
- If the author gives **specific examples, anecdotes, or actionable advice** in a chapter (e.g., stories of people applying the principle, concrete techniques, what to say instead), capture them as a **bullet list** directly under the chapter summary paragraph. Introduce the list with a short lead-in phrase (e.g., "Specific examples of criticism being futile:" or "Worked examples:"). Each bullet should be a concise, self-contained point naming the person/story and the outcome. Add a bullet list only when the chapter actually contains such concrete examples — never invent them.
- Render summaries as normal paragraphs, **never** as blockquotes (no `>` prefix). Only PRINCIPLE statements use blockquotes. Separate each summary from neighboring elements with blank lines.

### Step 3 — Generate the Markdown File

Create a `.md` file in the `md/` folder with:

- **File name**: same base name as the source file, with `.md` extension (e.g., `How to Win Friends and Influence People.md`).
- **Content structure**:

```markdown
# <Book Title>

## Table of Contents

## Part One — <Part Title>

Brief summary of the part's overarching theme and main takeaway (2-3 sentences).

### <Chapter Title>

> <principle text from the book>

Brief summary of the chapter's core message (1-2 sentences).

- Specific example/anecdote from the chapter (if the author gives any).
- Another specific example or actionable technique from the chapter.

### <Chapter Title>

> <principle text from the book>

Brief summary of the chapter's core message (1-2 sentences).

- Specific example/anecdote from the chapter (if the author gives any).

## Part Two — <Part Title>

Brief summary ...

### <Chapter Title>

Brief summary ...
```

**Exclusions**: Do **not** include front matter sections such as Preface, Introduction, "How This Book Was Written", "Suggestions on How to Get the Most Out of This Book", or similar introductory/preparatory content. Do **not** include back matter such as Index, "About the Author/Training", "A Shortcut to Distinction", appendices, or similar end-of-book content. Include only the main body parts and their chapters.

- Use `#` for the book title.
- Use `##` for parts/major sections.
- Use `###` for individual chapters (without numbering).
- Under each `##` part, add a part-summary plain paragraph.
- Under each `###` chapter, add a chapter-summary plain paragraph.
- Under each chapter summary, add a bullet list of the specific examples/anecdotes/actionable advice the author gives (only if the chapter contains them).
- Preserve the **exact original titles** as written in the book (including quotes, colons, em dashes, etc.), cleaning up only HTML artifacts.

### Step 4 — Save and Confirm

1. Write the Markdown file with `file_editor` (`create` command) to `md/<Book Title>.md`.
2. Report back:
   - that the file was created,
   - the path to the new file,
   - a brief summary of what was extracted (e.g., "Extracted 4 parts and 30 chapters from the Table of Contents").

## Example

**Source**: `html/How to Win Friends and Influence People.html`

**Output**: `md/How to Win Friends and Influence People.md`

```markdown
# How to Win Friends and Influence People

## Table of Contents

## Part One — Fundamental Techniques in Handling People

Part One establishes the three foundational principles: don't criticize, condemn, or complain; give honest and sincere appreciation; and arouse in the other person an eager want.

### "If You Want to Gather Honey, Don't Kick Over the Beehive"

> Don't criticize, condemn or complain.

Criticism is futile because it puts people on the defensive and arouses resentment rather than changing behavior.

- Bob Hoover let his mechanic fly his plane after a fatal fuel mistake instead of criticizing him, and the mechanic went on to become a top aviation technician.

### The Big Secret of Dealing with People

## Part Two — Six Ways to Make People Like You

Part Two teaches that the surest path to being liked is to stop focusing on yourself and instead become genuinely interested in others.
```

## Notes

- The `md/` folder is expected to exist at the workspace root. Create it if it is missing.
- If the TOC is ambiguous or the book has no clear TOC section, report what was found and ask for confirmation instead of guessing.
- For very large TOC sections spanning many HTML `<div>` blocks, read enough context (use large line ranges) to capture the complete TOC before parsing.
- Always prefer **semantic accuracy** over visual fidelity — the Markdown should represent the logical structure, not the exact HTML layout.
