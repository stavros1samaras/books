---
name: book-toc-extractor
description: 'Extract the Table of Contents from a book file (.html or .txt) and generate a clean Markdown file in the md/ folder. Use when: user provides a book file and wants its table of contents converted to Markdown; user asks to extract TOC from a book; user says "find the table of contents" or "create md from book".'
argument-hint: "<path-to-book-file> (e.g. html/How to Win Friends and Influence People.html)"
user-invocable: true
---

# Book Table of Contents Extractor

## Purpose

Given a book file (`.html` or `.txt`), locate the **Table of Contents** section, extract it, and produce a clean, well-formatted Markdown file saved under the `md/` folder at the project root.

## When to Use

- User provides or references a `.html` or `.txt` book file and wants its TOC in Markdown.
- User asks to "extract the table of contents" or "create an md from this book".
- The book lives under `html/`, `pdf/`, or the workspace root.

## Procedure

> **Important:** Take your time scanning the source file. Read the entire file thoroughly in multiple passes if needed. Do not rush — accuracy matters more than speed. Only produce output after you have fully understood the structure and content of the book.

### Step 1 — Locate the Table of Contents

1. **Read the file** using `read_file`. For `.html` files, search for common TOC markers:
   - A heading or bold text containing "Contents", "Table of Contents", "TOC", or similar.
   - A `<nav>`, `<ol>`, or `<ul>` element that appears near the start of the book (often after title pages and before the first chapter).
   - The TOC often spans multiple pages/sections in HTML books wrapped in `<div style="page-break-before:always">` blocks.

2. **For `.txt` files**, look for a block that lists chapters/sections with numbering or dots/leaders. Typical patterns:
   - Lines starting with "PART ONE", "PART TWO", etc.
   - Numbered items like `1.`, `Chapter 1`, etc.
   - A section headed by "Contents" or "Table of Contents".

3. **Identify the boundary** of the TOC — it starts at the "Contents" heading and ends just before the first real content heading (e.g., "Preface", "Chapter 1", "Introduction").

### Step 2 — Parse and Structure the TOC

Once located, parse the TOC into a hierarchy:

| Level                        | Markdown syntax        | Example                                                             |
| ---------------------------- | ---------------------- | ------------------------------------------------------------------- |
| Book title                   | `# <Book Title>`       | `# How to Win Friends and Influence People`                         |
| Book parts / major divisions | `## Part Title`        | `## Part One — Fundamental Techniques in Handling People`           |
| Chapters or sections         | `### N. Chapter Title` | `### 1. "If You Want to Gather Honey, Don't Kick Over the Beehive"` |

**Rules:**

- Convert HTML entities (`&#8221;` → `"`, `&#8212;` → `—`, `&amp;` → `&`, etc.).
- Preserve the original numbering of chapters/sections.
- If the TOC includes part numbers (PART ONE, PART TWO…), make them `##` headings.
- Each chapter becomes a `###` heading (one level smaller than its parent `##` part), without numbering: `### Chapter Title`.
- Strip any HTML tags and produce clean plain-text Markdown.
- If a chapter title spans multiple lines (as in the HTML source), join them into a single line.
- Do **not** include page numbers or other non-semantic text.
- After extracting the TOC, **read the content of each part's chapters** in the source file. Write a brief summary (2-3 sentences) for each part that captures the overarching theme and main takeaway. Place the summary as a **plain paragraph** (separated by blank lines) immediately below each `##` part heading, before the chapter list.
- Additionally, **write a 1-2 sentence summary for EVERY chapter** in the book. Read the full content of each chapter (its openings, examples, key principles, conclusions) and distill its core message. Place each chapter summary as a **plain paragraph** (separated by blank lines) immediately below its respective `###` chapter heading.
- If the book contains explicit **PRINCIPLE** statements (e.g., `<p>PRINCIPLE 1<br/><b>Don't criticize, condemn or complain.</b></p>`), extract each one and place it as a **blockquote** directly under the corresponding `###` chapter heading, **above** the summary paragraph. Format: `> <principle text>`. Do not include the word "Principle" or any numbering.
- If the author gives **specific examples, anecdotes, or actionable advice** in a chapter (e.g., stories of people applying the principle, concrete techniques, or what to say instead), capture them as a **bullet list** directly under the chapter summary paragraph. Introduce the list with a short lead-in phrase (e.g., "Specific examples of criticism being futile:" or "Worked examples:"). Each bullet should be a concise, self-contained point naming the person/story and the outcome. Only add a bullet list when the chapter actually contains such concrete examples — do not invent them.
- Summaries are rendered as normal paragraphs — **never** as blockquotes (no `>` prefix). Only PRINCIPLE statements use blockquotes. Separate each summary from neighboring elements with blank lines.

### Step 3 — Generate the Markdown File

Create a `.md` file in the `md/` folder with:

- **File name**: Same base name as the source file, with `.md` extension (e.g., `How to Win Friends and Influence People.md`).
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

**Exclusions**: Do **not** include front matter sections such as Preface, Introduction, "How This Book Was Written", "Suggestions on How to Get the Most Out of This Book", or similar introductory/preparatory content. Do **not** include back matter such as Index, "About the Author/Training", "A Shortcut to Distinction", appendices, or similar end-of-book content. Only include the main body parts and their chapters.

- Use `#` for the book title.
- Use `##` for parts/major sections.
- Use `###` for individual chapters (without numbering).
- Under each `##` part, add a part-summary plain paragraph.
- Under each `###` chapter, add a chapter-summary plain paragraph.
- Under each chapter summary, add a bullet list of the specific examples/anecdotes/actionable advice the author gives (only if the chapter contains them).
- Preserve the **exact original titles** as written in the book (including quotes, colons, em dashes, etc.), only cleaning up HTML artifacts.

### Step 4 — Save and Confirm

1. Use `create_file` to write the Markdown file to `md/<Book Title>.md`.
2. Report back to the user:
   - That the file was created.
   - The path to the new file.
   - A brief summary of what was extracted (e.g., "Extracted 4 parts and 30 chapters from the Table of Contents").

## Example

**Source**: `html/How to Win Friends and Influence People.html`

**Output**: `md/How to Win Friends and Influence People.md`

```markdown
# How to Win Friends and Influence People

## Table of Contents

## Part One — Fundamental Techniques in Handling People

Part One establishes the three foundational principles: don't criticize, condemn, or complain; give honest and sincere appreciation; and arouse in the other person an eager want.

### 1. "If You Want to Gather Honey, Don't Kick Over the Beehive"

Criticism is futile because it puts people on the defensive and arouses resentment rather than changing behavior.

### 2. The Big Secret of Dealing with People

### 3. "He Who Can Do This Has the Whole World with Him. He Who Cannot Walks a Lonely Way"

## Part Two — Six Ways to Make People Like You

Part Two teaches that the surest path to being liked is to stop focusing on yourself and instead become genuinely interested in others.

### 1. Do This and You'll Be Welcome Anywhere

### 2. A Simple Way to Make a Good First Impression
```

## Notes

- The `md/` folder is expected to exist at the workspace root. Create it if it doesn't.
- If the TOC is ambiguous or the book has no clear TOC section, inform the user and show what was found so they can confirm.
- For very large TOC sections spanning many HTML `<div>` blocks, read enough context (use large line ranges) to capture the complete TOC before parsing.
- Always prefer **semantic accuracy** over visual fidelity — the Markdown should represent the logical structure, not the exact HTML layout.
