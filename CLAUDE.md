# CLAUDE.md - ezcp Project Guide

This document provides AI assistants with essential context for working with the ezcp codebase.

## Project Overview

**ezcp** (Easy Project Context Copier) is a web-based tool that helps developers share their codebases with AI assistants. It features smart framework detection, intelligent file filtering, and AI-optimized output formatting.

- **Tech Stack**: Next.js 15.3.3, React 19, TypeScript, Tailwind CSS v4
- **Package Manager**: npm
- **Node Version**: 18+

## Quick Reference

### Common Commands

```bash
npm run dev      # Start dev server with turbopack (http://localhost:3000)
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

### Path Alias

Use `@/*` to import from `./app/*`:
```typescript
import { FrameworkConfig } from "@/types/framework";
import { processFiles } from "@/lib/file-processor";
```

## Project Structure

```
ezcp/
├── app/
│   ├── components/         # React UI components
│   │   ├── QuickStart.tsx         # Drag-drop framework detection
│   │   ├── LanguageSelector.tsx   # Language selection grid
│   │   ├── FrameworkSelector.tsx  # Framework cards with status
│   │   ├── FileTree.tsx           # Interactive file tree
│   │   ├── ProjectSettings.tsx    # Settings panel
│   │   ├── CollapsiblePanel.tsx   # Reusable collapsible container
│   │   └── Footer.tsx             # Contact info footer
│   ├── lib/
│   │   ├── frameworks/            # Framework configs
│   │   │   ├── django.ts
│   │   │   ├── flask.ts
│   │   │   ├── nextjs.ts
│   │   │   └── expo.ts
│   │   ├── framework-registry.ts  # Framework registration & detection
│   │   ├── file-processor.ts      # File processing & output generation
│   │   ├── quick-start-detector.ts # Directory drop detection
│   │   └── app-context.tsx        # React context for global state
│   ├── types/
│   │   └── framework.ts           # TypeScript interfaces
│   ├── python/
│   │   ├── django/page.tsx        # Django framework page
│   │   └── flask/page.tsx         # Flask framework page
│   ├── javascript/
│   │   ├── nextjs/page.tsx        # Next.js framework page
│   │   └── expo/page.tsx          # Expo framework page
│   ├── page.tsx                   # Home page
│   ├── layout.tsx                 # Root layout
│   └── globals.css                # Global styles & Tailwind
├── public/                        # Static assets
├── package.json
├── tsconfig.json
└── next.config.ts
```

## Key Interfaces

Located in `app/types/framework.ts`:

```typescript
// Framework definition - implement this to add new framework support
interface FrameworkConfig {
  name: string;
  displayName: string;
  version?: string;
  icon: string;
  detector: (files: FileList) => Promise<boolean>;
  excludePatterns: string[];
  includePatterns?: string[];
  priorityFiles: string[];
  appDetector?: (files: FileList) => Promise<string[]>;
  outputFormatter: (projectName: string, files: ProjectFile[], apps?: string[]) => string;
}

// Processed file representation
interface ProjectFile {
  path: string;
  name: string;
  content: string;
  size: number;
  isDirectory: boolean;
  relativePath: string;
  selected: boolean;
  priority: "high" | "medium" | "low";
  app?: string;
}

// Project metadata
interface ProjectStructure {
  name: string;
  framework: FrameworkConfig;
  files: ProjectFile[];
  apps: string[];
  totalSize: number;
  selectedFiles: number;
}
```

## Code Conventions

### React Patterns
- **Client Components**: Use `"use client"` directive at top of client-side components
- **Hooks**: useState, useCallback, useContext, useEffect, useMemo
- **Context**: Use `AppContext` from `app/lib/app-context.tsx` for global state

### Naming Conventions
- Components: `PascalCase` (e.g., `FrameworkSelector`)
- Functions: `camelCase` (e.g., `processFiles`)
- Interfaces: `PascalCase` (e.g., `FrameworkConfig`)
- File names: `kebab-case.ts` or `PascalCase.tsx` for components

### TypeScript
- Strict mode enabled
- Always define types for function parameters and return values
- Use interfaces for object shapes
- Use union types for constrained values (e.g., `"high" | "medium" | "low"`)

### Styling
- Tailwind CSS v4 with custom utility classes
- Custom classes: `.btn-warm`, `.btn-warm-primary`, `.card-warm`, `.file-tree-item`
- Color scheme: Blue/purple gradients with gray accents

## Adding a New Framework

1. **Create framework config** in `app/lib/frameworks/new-framework.ts`:

```typescript
import { FrameworkConfig, ProjectFile } from "@/types/framework";

export const newFrameworkConfig: FrameworkConfig = {
  name: "new-framework",
  displayName: "New Framework",
  icon: "🔥",

  detector: async (files: FileList) => {
    // Return true if framework detected
    for (let i = 0; i < files.length; i++) {
      if (files[i].name === "key-file.config") return true;
    }
    return false;
  },

  excludePatterns: [
    "node_modules/", ".git/", "*.log", // etc.
  ],

  priorityFiles: [
    "key-file.config", "main.ts", // etc.
  ],

  appDetector: async (files: FileList) => {
    // Optional: detect sub-apps/modules
    return [];
  },

  outputFormatter: (projectName: string, files: ProjectFile[], apps?: string[]) => {
    let output = `=== PROJECT: ${projectName} ===\n`;
    // Format files for AI consumption
    for (const file of files) {
      if (file.selected) {
        output += `\n--- ${file.relativePath} ---\n${file.content}\n`;
      }
    }
    return output;
  },
};
```

2. **Register in `app/lib/framework-registry.ts`**:

```typescript
import { newFrameworkConfig } from "./frameworks/new-framework";

export const frameworks: FrameworkConfig[] = [
  djangoConfig,
  flaskConfig,
  nextjsConfig,
  expoConfig,
  newFrameworkConfig,  // Add here
];
```

3. **Create framework page** at `app/[language]/[framework]/page.tsx`

4. **Update selectors** in `LanguageSelector.tsx` and `FrameworkSelector.tsx`

## Currently Supported Frameworks

| Language   | Framework | Status      |
|------------|-----------|-------------|
| Python     | Django    | Available   |
| Python     | Flask     | In Progress |
| JavaScript | Next.js   | Available   |
| JavaScript | Expo      | Available   |

## Core Functions

### File Processing (`app/lib/file-processor.ts`)
- `processFiles(files, framework)` - Main processing pipeline
- `generateOutput(projectName, files, framework, apps)` - Generate formatted output
- `copyToClipboard(text)` - Cross-browser clipboard copy

### Framework Detection (`app/lib/framework-registry.ts`)
- `detectFramework(files)` - Auto-detect framework from FileList
- `getFrameworkByName(name)` - Get framework config by name

### Quick Start Detection (`app/lib/quick-start-detector.ts`)
- `detectFrameworkFromDirectory(files)` - Returns framework with confidence score
- `getFrameworkRoute(framework)` - Maps framework to page route
- `validateDirectoryDrop(items)` - Validates drag-drop input

## Testing

No testing framework is currently set up. When adding tests:
- Consider Jest or Vitest for unit tests
- Consider Playwright for E2E tests

## Important Notes

- **File size limit**: Default 1MB per file, configurable in settings
- **Text file detection**: Supports 40+ file extensions
- **Clipboard fallback**: Uses `document.execCommand('copy')` if `navigator.clipboard` unavailable
- **Confidence threshold**: Auto-redirects at >70% detection confidence
- **Debouncing**: FileTree search uses 300ms debounce

## Development Tips

1. Run `npm run dev` for hot-reloading with turbopack
2. Use browser DevTools to test drag-and-drop functionality
3. Check console for framework detection confidence scores
4. Test with various project structures for edge cases
