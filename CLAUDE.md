# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Shopify theme project based on the Skeleton Theme - a minimal, carefully structured theme designed for modularity, maintainability, and Shopify best practices.

## Essential Commands

### Development
```bash
# Start local development server with hot reload
shopify theme dev

# Start on specific store
shopify theme dev --store=your-store.myshopify.com

# Preview theme without syncing changes
shopify theme serve
```

### Theme Management
```bash
# Push theme to Shopify (uploads local changes)
shopify theme push

# Pull theme from Shopify (downloads remote changes)
shopify theme pull

# Check theme for errors and best practices
shopify theme check

# Publish theme as live
shopify theme publish

# View theme info
shopify theme info
```

### Linting
```bash
# Run theme-check linting (configured in .theme-check.yml)
shopify theme check
```

## Architecture

### Directory Structure
```
.
├── assets/          # Static files (CSS, JS, images, fonts)
├── blocks/          # Reusable, nestable UI components with {% schema %}
├── config/          # Global theme settings (settings_schema.json, settings_data.json)
├── layout/          # Top-level page wrappers (must include {{ content_for_header }})
├── locales/         # Translation files (*.json for content, *.schema.json for editor)
├── sections/        # Modular full-width components with {% schema %}
├── snippets/        # Reusable Liquid fragments (no {% schema %})
└── templates/       # JSON files defining page structure
```

### Key Architecture Principles

**Component Hierarchy:**
- **Templates** (JSON) → define which sections appear on page types
- **Sections** (Liquid) → full-width customizable modules with `{% schema %}`
- **Blocks** (Liquid) → smaller reusable components with `{% schema %}`
- **Snippets** (Liquid) → non-customizable reusable code fragments

**When to use each:**
- **Sections**: Hero banners, product grids, testimonials, featured collections
- **Blocks**: Individual testimonials, carousel slides, feature items (nested in sections)
- **Snippets**: Buttons, form elements, meta-tags (reusable logic not edited in theme editor)

### Critical Files

**Layout:**
- Must include `{{ content_for_header }}` in `<head>` (Shopify-required scripts)
- Must include `{{ content_for_layout }}` in `<body>` (renders page content)

**Config:**
- `settings_schema.json`: Defines global theme settings schema
- `settings_data.json`: Stores actual setting values

**Assets:**
- Contains `critical.css` (essential CSS for every page)
- Other CSS/JS should use `{% stylesheet %}` and `{% javascript %}` tags in components

### CSS & JavaScript Patterns

**Component-level styling:**
```liquid
{% stylesheet %}
  .component {
    /* styles here */
  }
{% endstylesheet %}

{% javascript %}
  // JavaScript here
{% endjavascript %}
```

**Schema settings usage:**
- Single CSS property → use CSS variables: `style="--gap: {{ block.settings.gap }}px"`
- Multiple CSS properties → use CSS classes: `class="{{ block.settings.layout }}"`

## Liquid Development Guidelines

**🚨 CRITICAL: When working with Liquid themes, refer to AGENTS.md for comprehensive guidelines on:**
- Complete Liquid syntax reference (tags, filters, objects)
- Schema validation requirements
- Translation and localization standards
- Component examples (snippets, blocks, sections)
- LiquidDoc documentation format

### Quick Reference

**Required headers:**
- **Snippets**: Must have `{% doc %}` tag documenting parameters and usage
- **Blocks** (when statically rendered): Must have `{% doc %}` tag
- **Sections/Blocks**: Must have `{% schema %}` tag with valid JSON

**Translation requirement:**
- All user-facing text must use `{{ 'key' | t }}` filter
- Update `locales/en.default.json` with new translation keys
- Use sentence case for all text (capitalize only first word and proper nouns)

**Liquid conditionals:**
- No parentheses or ternary operators supported
- Use nested `{% if %}` for complex logic
- Use `contains` for string/array checking

## Development Workflow

1. Run `shopify theme dev` to start local development
2. Make changes to Liquid files, sections, blocks, or snippets
3. Changes auto-sync to development theme
4. Preview at the provided URL
5. Run `shopify theme check` before committing
6. Push to theme with `shopify theme push` when ready

## Theme Editor Integration

Merchants customize the theme through Shopify's theme editor by:
- Adjusting settings defined in `{% schema %}` tags
- Adding/removing/reordering sections and blocks
- Changing global settings from `config/settings_schema.json`

Focus on creating flexible, well-documented schema settings for merchant customization.

## File Patterns

**Sections:** `sections/*.liquid` with `{% schema %}` JSON
**Blocks:** `blocks/*.liquid` with `{% schema %}` JSON
**Snippets:** `snippets/*.liquid` with `{% doc %}` header
**Templates:** `templates/*.json` (JSON structure, not Liquid)
**Translations:** `locales/en.default.json` (content) and `locales/en.default.schema.json` (editor UI)

## Validation

- Schema content must be valid JSON
- Run theme-check to validate against Shopify best practices
- Validate schemas against JSON schema files mentioned in AGENTS.md if available