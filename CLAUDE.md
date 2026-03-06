# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Slidev presentation project about "Skills 深度解析" (Deep Dive into Skills). Slidev is a markdown-based presentation tool for developers.

## Common Commands

```bash
# Start development server with hot reload
npx slidev create.md

# Build for production
npx slidev build create.md

# Export to PDF
npx slidev export create.md

# Export to PNG images
npx slidev export create.md --format png
```

## Project Structure

- `create.md` - Main presentation file (Slidev slides written in Markdown)
- Uses `@slidev/theme-apple-basic` theme

## Slidev Conventions

- Slides are separated by `---` on a new line
- Frontmatter at the top configures theme, transition, title, etc.
- Each slide can have its own layout via frontmatter (e.g., `layout: center`, `layout: two-cols`)
- Use `<v-clicks>` for animated list items that appear one by one
- Use `<v-click>` for content that appears on click
- Supports Mermaid diagrams with ` ```mermaid ` code blocks
- UnoCSS/Tailwind utility classes are available for styling
