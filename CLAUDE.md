# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with this headless CMS research project.

## Project Overview

This is a research and evaluation project for open-source JavaScript/Node.js business application builders, focusing on:

- **Database-to-API platforms** (instant REST/GraphQL generation)
- **Admin panel builders** (auto CRUD interfaces)
- **Headless CMS solutions** with custom UI capabilities
- **LLM-friendly architectures** for code modification
- **Document/PDF export** integration

## Research Focus Areas

### Primary Use Case
Building a **Sales Order Management System** with:
1. Database schema for sales orders
2. Admin interface for order management  
3. Layout templates for order details
4. Export to HTML/DOCX/PDF formats
5. LLM-modifiable business logic (TypeScript/JavaScript)

### Technical Requirements
- **JavaScript/TypeScript/Node.js** ecosystem
- **Open source** solutions preferred
- **Code-first** approach (not visual low-code builders)
- **Self-hostable** for data ownership
- **Active development** in 2025

## Key Research Findings

### Top Platforms Evaluated
1. **Windmill** - Code-first with built-in GPT-4 integration
2. **Directus** - Database-to-API with full customization
3. **Supabase** - PostgreSQL platform with instant APIs
4. **Strapi** - Headless CMS with TypeScript support
5. **PocketBase** - Single binary backend solution
6. **Hasura** - GraphQL-first API generator
7. **Payload CMS** - TypeScript/React-based CMS
8. **PostgREST** - PostgreSQL to REST converter

### LLM Integration Capabilities
- **Excellent**: Windmill (built-in AI chat), Custom Next.js/Supabase
- **Good**: Directus (custom hooks), Strapi (plugin system)
- **Limited**: Hasura, PocketBase (configuration-based)

## Development Guidelines

### File Organization
```
├── research/                   # Research documentation
│   ├── comparison-matrix.md   # Feature comparisons
│   ├── implementation-guides/ # Setup tutorials
│   └── benchmarks/           # Performance tests
├── prototypes/               # POC implementations
├── templates/               # Reusable templates
└── docs/                   # Additional documentation
```

### Testing Strategy
- Create proof-of-concept implementations
- Test LLM code modification capabilities
- Benchmark setup time and complexity
- Evaluate PDF export integration
- Document migration paths

### Development Commands
- Document setup instructions for each platform
- Include database seeding and sample data
- Provide clear comparison matrices
- Create implementation templates

## Important Notes

### Research Guidelines
- Focus on **active projects** with recent commits
- Prioritize **JavaScript/TypeScript** ecosystems
- Test **real LLM integration** capabilities
- Evaluate **production readiness**
- Consider **hosting and deployment** options

### Evaluation Criteria
- **Setup Speed**: Time from zero to working prototype
- **LLM Integration**: Direct code modification capability  
- **Flexibility**: Custom business logic support
- **Database Support**: Multi-database compatibility
- **Community**: Active development and documentation
- **Export Features**: PDF/document generation support

## Workflow Notes

- All research should be documented in markdown
- Include working code examples where applicable
- Create comparison matrices for easy decision making
- Test actual implementations, not just documentation
- Focus on 2025-relevant, actively maintained projects

---

*This project aims to identify the best open-source platform for building business applications with LLM-modifiable business logic and comprehensive export capabilities.*