# Notebook Note-Taking Rules

Rules for replicating lecture PDFs into Jupyter Notebook (`.ipynb`) Markdown notes.

## 1. General & Cell Rules
- **Markdown cells only**: Since DBMS is not a Python subject (Python will be introduced later), do not use code cells unless explicitly needed to generate diagrams using Python.
- **Diagrams & Flowcharts**: For flowcharts and related diagrams, use **Mermaid** code blocks (`` ```mermaid ``) inside Markdown cells.
- **Reference Notebooks**: Read `Week_3_Sept_2026_DBMS.ipynb` as a read-only style reference. **Never modify** `Week_3_Sept_2026_DBMS.ipynb` unless explicitly instructed.
- **Jupyter Compatibility**: Maintain valid Jupyter Notebook JSON (`nbformat: 4`, `nbformat_minor: 4`, Python 3 kernelspec metadata) so notes open and render cleanly in Jupyter Notebook.
- **Incremental Scope**: Only add/edit content for the lecture(s) explicitly requested.

## 2. Heading & Cell Structure
- **Separate Heading Cells**: Place every top-level module heading (`#`), section heading (`##`), and slide/subsection heading (`###`) in its own Markdown cell, followed by a separate Markdown cell for that section's/slide's body content.
- **Module Title (`#`)**: Use the module title from slide 1 without the `"Module XX: "` prefix (e.g., `# Formal Relational Query Languages/1`).
- **Module Overview (`## Module`)**: Follow the module title with a `## Module` cell, then a content cell containing:
  - `### Week Recap`
  - `### Objectives`
  - `### Outline`
- **Sections (`##`)**: Major section dividers from the lecture deck use `## <Section Name>`.
- **Slides / Subsections (`###` or `##`)**: Individual slide titles under a `##` section use `### <Slide Title>` (or `## <Slide Title>` if not nested under a section).
- **Module Summary (`## Module Summary`)**: End the module with `## Module Summary` and its bullet-point summary cell.

## 3. Markdown Content Conventions
- **Bullet Lists**:
  - Use `- ` for top-level bullets.
  - Indent nested sub-bullets with 4 spaces (`    - `).
- **Text Formatting**:
  - Use `**bold**` for key terms, operators, and important notes.
  - Use `*italics*` for relation names, attribute names in prose, or emphasis where appropriate.
  - Use `` `inline code` `` for SQL/identifier snippets in prose.
- **SQL Blocks**: Use fenced ```` ```sql ```` code blocks inside Markdown cells.
- **Math & Relational Algebra**:
  - Use inline LaTeX `$ ... $` for symbols, attributes, and short expressions in text.
  - Use display LaTeX `$$ ... $$` for standalone formulas and multi-operator relational algebra expressions.
- **Tables (Relations)**:
  - Represent relations using standard GitHub-flavored Markdown tables with left-aligned columns (`| :--- |`).
  - Italicize column header names (`| *A* | *B* |`).
  - Label each relation table clearly (e.g., `*r*`, `*s*`, `Figure: *classroom* relation`, or the resulting expression).
