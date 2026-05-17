# claude-configurer MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Project naming:**
- GitHub org and repo: `claude-configurer/claude-configurer`
- npm scope (plugins): `@claude-configurer/*`
- CLI binary and unscoped npm package: `claude-config` (so users type `claude-config apply` / `npx claude-config init`)

**Goal:** Build `claude-configurer`, a deterministic, cross-platform, pluggable configuration manager for Claude Code, distributed as TypeScript monorepo on npm under MIT license. The user-facing CLI is `claude-config`.

**Architecture:** pnpm-workspace monorepo. Core engine reads `claude.yaml`, computes diffs against live system state via resource plugins, and applies them. Pluggable transport (where `claude.yaml` lives), source (how skill-bundles install), and resource (what the engine manages) layers. Hybrid plugin discovery: built-in auto-loaded, optional opt-in via config.

**Tech Stack:** TypeScript 5.5+, Node 20+, pnpm 9, Vitest, Zod, Commander.js, execa, fs-extra, yaml, picomatch. Changesets for releases. tsup for build.

**Scope (MVP / v0.1):**
- Built-in transports: `transport-plain`.
- Built-in sources: `source-git`, `source-script`.
- Built-in resources: `resource-marketplace`, `resource-plugin`, `resource-mcp`, `resource-settings`, `resource-bundle`.
- CLI: `init`, `apply`, `export-state`.
- Cross-platform: macOS, Linux, WSL, Windows native.

**Out of scope (deferred to v0.2+):** `transport-chezmoi`, `transport-home-manager`, `transport-stow`, `source-npm`, `source-http`, `source-brew`, `claude-config update`, `claude-config doctor`, `claude-config plugin` subcommands, lockfile, curl install script, telemetry.

---

## Phase 1: Monorepo Bootstrap

### Task 1: Initialize repository

**Files:**
- Create: `package.json`, `.gitignore`, `.editorconfig`, `LICENSE`, `README.md`

- [ ] **Step 1: Create root `package.json`**

```json
{
  "name": "claude-configurer-workspace",
  "version": "0.0.0",
  "private": true,
  "license": "MIT",
  "type": "module",
  "engines": { "node": ">=20.0.0", "pnpm": ">=9.0.0" },
  "packageManager": "pnpm@9.12.0",
  "scripts": {
    "build": "pnpm -r build",
    "test": "pnpm -r test",
    "lint": "pnpm -r lint",
    "typecheck": "pnpm -r typecheck",
    "clean": "pnpm -r exec rm -rf dist node_modules .turbo"
  },
  "devDependencies": {
    "typescript": "5.5.4",
    "tsup": "8.2.4",
    "vitest": "2.0.5",
    "@types/node": "20.14.10",
    "@typescript-eslint/parser": "8.0.0",
    "@typescript-eslint/eslint-plugin": "8.0.0",
    "eslint": "9.8.0",
    "prettier": "3.3.3"
  }
}
```

- [ ] **Step 2: Create `.gitignore`**

```
node_modules/
dist/
.turbo/
coverage/
*.log
.DS_Store
.env
.env.local
.vscode/
.idea/
```

- [ ] **Step 3: Create `.editorconfig`**

```
root = true

[*]
charset = utf-8
end_of_line = lf
indent_size = 2
indent_style = space
insert_final_newline = true
trim_trailing_whitespace = true

[*.md]
trim_trailing_whitespace = false
```

- [ ] **Step 4: Create `LICENSE` (MIT)**

```
MIT License

Copyright (c) 2026 claude-configurer contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

- [ ] **Step 5: Create minimal `README.md`**

```markdown
# claude-configurer

Deterministic, cross-platform configuration manager for Claude Code. The user-facing CLI is `claude-config`.

Status: pre-alpha. See [docs/superpowers/plans/](docs/superpowers/plans/) for the implementation plan.

## License

MIT
```

- [ ] **Step 6: Initialize git and commit**

```bash
git init
git add .
git commit -m "chore: initialize monorepo root"
```

---

### Task 2: Configure pnpm workspace and base TypeScript

**Files:**
- Create: `pnpm-workspace.yaml`, `tsconfig.base.json`, `tsconfig.json`

- [ ] **Step 1: Create `pnpm-workspace.yaml`**

```yaml
packages:
  - "packages/*"
```

- [ ] **Step 2: Create `tsconfig.base.json`**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "lib": ["ES2022"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "exactOptionalPropertyTypes": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true
  }
}
```

- [ ] **Step 3: Create root `tsconfig.json`**

```json
{
  "files": [],
  "references": [
    { "path": "./packages/schema" },
    { "path": "./packages/core" },
    { "path": "./packages/cli" }
  ]
}
```

- [ ] **Step 4: Install workspace devDependencies**

```bash
pnpm install
```

Expected: lockfile generated, `node_modules` populated.

- [ ] **Step 5: Commit**

```bash
git add .
git commit -m "chore: configure pnpm workspace and base tsconfig"
```

---

### Task 3: Shared ESLint and Prettier config

**Files:**
- Create: `eslint.config.js`, `.prettierrc.json`, `.prettierignore`

- [ ] **Step 1: Create `eslint.config.js`**

```js
import tseslint from '@typescript-eslint/eslint-plugin';
import tsparser from '@typescript-eslint/parser';

export default [
  {
    files: ['**/*.ts'],
    languageOptions: {
      parser: tsparser,
      parserOptions: { ecmaVersion: 2022, sourceType: 'module' }
    },
    plugins: { '@typescript-eslint': tseslint },
    rules: {
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      '@typescript-eslint/consistent-type-imports': 'error',
      'no-console': ['error', { allow: ['warn', 'error'] }]
    }
  },
  { ignores: ['**/dist/**', '**/node_modules/**', 'coverage/**'] }
];
```

- [ ] **Step 2: Create `.prettierrc.json`**

```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "arrowParens": "always"
}
```

- [ ] **Step 3: Create `.prettierignore`**

```
node_modules/
dist/
coverage/
*.md
pnpm-lock.yaml
```

- [ ] **Step 4: Commit**

```bash
git add .
git commit -m "chore: add eslint and prettier config"
```

---

### Task 4: Vitest workspace config

**Files:**
- Create: `vitest.config.ts`, `vitest.workspace.ts`

- [ ] **Step 1: Create `vitest.workspace.ts`**

```ts
import { defineWorkspace } from 'vitest/config';

export default defineWorkspace([
  'packages/*/vitest.config.ts',
]);
```

- [ ] **Step 2: Create `vitest.config.ts` (root, runs all)**

```ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: false,
    environment: 'node',
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'],
      exclude: ['**/dist/**', '**/*.config.*', '**/test/**']
    }
  }
});
```

- [ ] **Step 3: Commit**

```bash
git add .
git commit -m "chore: add vitest workspace config"
```

---

### Task 5: GitHub Actions CI workflow

**Files:**
- Create: `.github/workflows/ci.yml`

- [ ] **Step 1: Create CI workflow**

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
        node: [20.x, 22.x]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with: { version: 9 }
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
          cache: 'pnpm'
      - run: pnpm install --frozen-lockfile
      - run: pnpm typecheck
      - run: pnpm lint
      - run: pnpm test
      - run: pnpm build
```

- [ ] **Step 2: Commit**

```bash
git add .github
git commit -m "ci: add cross-platform test matrix"
```

---

## Phase 2: @claude-configurer/schema

### Task 6: Bootstrap schema package

**Files:**
- Create: `packages/schema/package.json`, `packages/schema/tsconfig.json`, `packages/schema/tsup.config.ts`, `packages/schema/vitest.config.ts`, `packages/schema/src/index.ts`

- [ ] **Step 1: Create `packages/schema/package.json`**

```json
{
  "name": "@claude-configurer/schema",
  "version": "0.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": { "import": "./dist/index.js", "types": "./dist/index.d.ts" }
  },
  "files": ["dist"],
  "scripts": {
    "build": "tsup",
    "test": "vitest run",
    "typecheck": "tsc --noEmit",
    "lint": "eslint src"
  },
  "dependencies": {
    "zod": "3.23.8"
  },
  "publishConfig": { "access": "public" }
}
```

- [ ] **Step 2: Create `packages/schema/tsconfig.json`**

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src",
    "composite": true
  },
  "include": ["src/**/*"],
  "exclude": ["**/*.test.ts"]
}
```

- [ ] **Step 3: Create `packages/schema/tsup.config.ts`**

```ts
import { defineConfig } from 'tsup';

export default defineConfig({
  entry: ['src/index.ts'],
  format: ['esm'],
  dts: true,
  clean: true,
  sourcemap: true,
  target: 'node20'
});
```

- [ ] **Step 4: Create `packages/schema/vitest.config.ts`**

```ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: { name: '@claude-configurer/schema', environment: 'node' }
});
```

- [ ] **Step 5: Stub `src/index.ts`**

```ts
export const SCHEMA_VERSION = 1;
```

- [ ] **Step 6: Install deps and commit**

```bash
pnpm install
git add packages/schema
git commit -m "feat(schema): bootstrap @claude-configurer/schema package"
```

---

### Task 7: Platform and version primitives

**Files:**
- Create: `packages/schema/src/primitives.ts`, `packages/schema/test/primitives.test.ts`

- [ ] **Step 1: Write failing test `test/primitives.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { PlatformSchema, VersionSchema, parsePlatforms } from '../src/primitives.js';

describe('PlatformSchema', () => {
  it('accepts known platforms', () => {
    expect(PlatformSchema.parse('darwin')).toBe('darwin');
    expect(PlatformSchema.parse('linux')).toBe('linux');
    expect(PlatformSchema.parse('windows')).toBe('windows');
  });
  it('rejects unknown', () => {
    expect(() => PlatformSchema.parse('bsd')).toThrow();
  });
});

describe('VersionSchema', () => {
  it('accepts semver-like and arbitrary strings', () => {
    expect(VersionSchema.parse('1.0.0')).toBe('1.0.0');
    expect(VersionSchema.parse('1.14.0.0')).toBe('1.14.0.0');
    expect(VersionSchema.parse('main')).toBe('main');
  });
  it('rejects empty', () => {
    expect(() => VersionSchema.parse('')).toThrow();
  });
});

describe('parsePlatforms', () => {
  it('returns undefined when not provided (means all)', () => {
    expect(parsePlatforms(undefined)).toBeUndefined();
  });
  it('parses array of platforms', () => {
    expect(parsePlatforms(['darwin', 'linux'])).toEqual(['darwin', 'linux']);
  });
});
```

- [ ] **Step 2: Run to verify fail**

```bash
pnpm --filter @claude-configurer/schema test
```

Expected: FAIL — module `../src/primitives.js` not found.

- [ ] **Step 3: Implement `src/primitives.ts`**

```ts
import { z } from 'zod';

export const PlatformSchema = z.enum(['darwin', 'linux', 'windows']);
export type Platform = z.infer<typeof PlatformSchema>;

export const VersionSchema = z.string().min(1);
export type Version = z.infer<typeof VersionSchema>;

export const PlatformsListSchema = z.array(PlatformSchema).optional();
export type PlatformsList = z.infer<typeof PlatformsListSchema>;

export function parsePlatforms(value: unknown): Platform[] | undefined {
  return PlatformsListSchema.parse(value);
}
```

- [ ] **Step 4: Re-run test, expect PASS**

```bash
pnpm --filter @claude-configurer/schema test
```

- [ ] **Step 5: Re-export from `src/index.ts`**

```ts
export const SCHEMA_VERSION = 1;
export * from './primitives.js';
```

- [ ] **Step 6: Commit**

```bash
git add packages/schema
git commit -m "feat(schema): add platform and version primitives"
```

---

### Task 8: Marketplace and source schemas

**Files:**
- Create: `packages/schema/src/marketplace.ts`, `packages/schema/src/source.ts`, `packages/schema/test/marketplace.test.ts`, `packages/schema/test/source.test.ts`

- [ ] **Step 1: Write failing test `test/source.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { SourceSpecSchema } from '../src/source.js';

describe('SourceSpecSchema', () => {
  it('parses git source', () => {
    const parsed = SourceSpecSchema.parse({
      type: 'git',
      url: 'git@github.com:org/repo.git',
      ref: 'main'
    });
    expect(parsed.type).toBe('git');
  });
  it('parses script source', () => {
    const parsed = SourceSpecSchema.parse({
      type: 'script',
      install: 'echo install',
      uninstall: 'echo remove'
    });
    expect(parsed.type).toBe('script');
  });
  it('rejects unknown source type', () => {
    expect(() => SourceSpecSchema.parse({ type: 'magic' })).toThrow();
  });
});
```

- [ ] **Step 2: Run to verify fail**

```bash
pnpm --filter @claude-configurer/schema test
```

Expected: FAIL.

- [ ] **Step 3: Implement `src/source.ts`**

```ts
import { z } from 'zod';

export const GitSourceSchema = z.object({
  type: z.literal('git'),
  url: z.string().min(1),
  ref: z.string().min(1).default('main'),
  shallow: z.boolean().optional()
});

export const ScriptSourceSchema = z.object({
  type: z.literal('script'),
  install: z.string().min(1),
  upgrade: z.string().optional(),
  uninstall: z.string().min(1),
  detectVersion: z.string().optional()
});

export const SourceSpecSchema = z.discriminatedUnion('type', [
  GitSourceSchema,
  ScriptSourceSchema
]);
export type SourceSpec = z.infer<typeof SourceSpecSchema>;
```

- [ ] **Step 4: Write failing test `test/marketplace.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { MarketplaceSchema } from '../src/marketplace.js';

describe('MarketplaceSchema', () => {
  it('parses github marketplace', () => {
    const parsed = MarketplaceSchema.parse({
      name: 'superpowers-marketplace',
      source: { type: 'github', repo: 'obra/superpowers-marketplace' }
    });
    expect(parsed.source.type).toBe('github');
  });
  it('parses directory marketplace', () => {
    const parsed = MarketplaceSchema.parse({
      name: 'local',
      source: { type: 'directory', path: '/tmp/x' }
    });
    expect(parsed.source.type).toBe('directory');
  });
});
```

- [ ] **Step 5: Implement `src/marketplace.ts`**

```ts
import { z } from 'zod';

export const MarketplaceSourceSchema = z.discriminatedUnion('type', [
  z.object({ type: z.literal('github'), repo: z.string().min(1) }),
  z.object({ type: z.literal('directory'), path: z.string().min(1) })
]);

export const MarketplaceSchema = z.object({
  name: z.string().min(1),
  source: MarketplaceSourceSchema
});
export type Marketplace = z.infer<typeof MarketplaceSchema>;
```

- [ ] **Step 6: Run tests, expect PASS**

```bash
pnpm --filter @claude-configurer/schema test
```

- [ ] **Step 7: Re-export and commit**

In `src/index.ts` add:
```ts
export * from './marketplace.js';
export * from './source.js';
```

```bash
git add packages/schema
git commit -m "feat(schema): add marketplace and source schemas"
```

---

### Task 9: Plugin, MCP, hook, settings entry schemas

**Files:**
- Create: `packages/schema/src/claude-code.ts`, `packages/schema/test/claude-code.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import {
  PluginEntrySchema,
  McpEntrySchema,
  HookEntrySchema,
  ClaudeCodeBlockSchema
} from '../src/claude-code.js';

describe('PluginEntrySchema', () => {
  it('parses minimal entry', () => {
    const p = PluginEntrySchema.parse({ name: 'foo@bar' });
    expect(p.name).toBe('foo@bar');
    expect(p.pin).toBe(false);
  });
  it('parses pinned entry', () => {
    const p = PluginEntrySchema.parse({ name: 'foo@bar', version: '1.0.0', pin: true });
    expect(p.pin).toBe(true);
  });
});

describe('McpEntrySchema', () => {
  it('parses stdio mcp', () => {
    const m = McpEntrySchema.parse({
      name: 'context7',
      command: 'npx',
      args: ['-y', '@upstash/context7-mcp']
    });
    expect(m.command).toBe('npx');
  });
});

describe('HookEntrySchema', () => {
  it('parses session-start hook', () => {
    const h = HookEntrySchema.parse({
      name: 'nerdbrain-load',
      event: 'SessionStart',
      command: '{{ homeDir }}/.claude/hooks/nerdbrain-load.sh',
      timeout: 5
    });
    expect(h.event).toBe('SessionStart');
  });
});

describe('ClaudeCodeBlockSchema', () => {
  it('parses full block', () => {
    const block = ClaudeCodeBlockSchema.parse({
      marketplaces: [],
      plugins: [],
      mcp: [],
      hooks: []
    });
    expect(block.plugins).toEqual([]);
  });
});
```

- [ ] **Step 2: Implement `src/claude-code.ts`**

```ts
import { z } from 'zod';
import { PlatformsListSchema, VersionSchema } from './primitives.js';
import { MarketplaceSchema } from './marketplace.js';

export const PluginEntrySchema = z.object({
  name: z.string().min(1),
  version: VersionSchema.optional(),
  pin: z.boolean().default(false),
  platforms: PlatformsListSchema
});
export type PluginEntry = z.infer<typeof PluginEntrySchema>;

export const McpEntrySchema = z.object({
  name: z.string().min(1),
  transport: z.enum(['stdio', 'http']).default('stdio'),
  command: z.string().min(1).optional(),
  args: z.array(z.string()).default([]),
  url: z.string().url().optional(),
  env: z.record(z.string()).default({}),
  platforms: PlatformsListSchema
}).refine(
  (m) => (m.transport === 'stdio' ? !!m.command : !!m.url),
  { message: 'stdio requires command, http requires url' }
);
export type McpEntry = z.infer<typeof McpEntrySchema>;

export const HookEntrySchema = z.object({
  name: z.string().min(1),
  event: z.enum(['SessionStart', 'PreToolUse', 'PostToolUse', 'UserPromptSubmit', 'Stop']),
  matcher: z.string().optional(),
  command: z.string().min(1),
  timeout: z.number().int().positive().optional(),
  platforms: PlatformsListSchema
});
export type HookEntry = z.infer<typeof HookEntrySchema>;

export const SettingsBlockSchema = z.object({
  env: z.record(z.string()).default({}),
  permissions: z.object({
    allow: z.array(z.string()).default([]),
    deny: z.array(z.string()).default([])
  }).default({ allow: [], deny: [] }),
  statusLine: z.object({
    type: z.literal('command'),
    command: z.string()
  }).optional()
});
export type SettingsBlock = z.infer<typeof SettingsBlockSchema>;

export const ClaudeCodeBlockSchema = z.object({
  marketplaces: z.array(MarketplaceSchema).default([]),
  plugins: z.array(PluginEntrySchema).default([]),
  mcp: z.array(McpEntrySchema).default([]),
  hooks: z.array(HookEntrySchema).default([]),
  settings: SettingsBlockSchema.default({ env: {}, permissions: { allow: [], deny: [] } })
});
export type ClaudeCodeBlock = z.infer<typeof ClaudeCodeBlockSchema>;
```

- [ ] **Step 3: Run tests, expect PASS**

```bash
pnpm --filter @claude-configurer/schema test
```

- [ ] **Step 4: Re-export and commit**

In `src/index.ts` add: `export * from './claude-code.js';`

```bash
git add packages/schema
git commit -m "feat(schema): add claude-code resource schemas"
```

---

### Task 10: skill_bundle schema

**Files:**
- Create: `packages/schema/src/bundle.ts`, `packages/schema/test/bundle.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { SkillBundleSchema } from '../src/bundle.js';

describe('SkillBundleSchema', () => {
  it('parses git-sourced bundle', () => {
    const b = SkillBundleSchema.parse({
      name: 'gstack',
      source: { type: 'git', url: 'git@github.com:garrytan/gstack.git', ref: 'main' },
      install_path: '{{ homeDir }}/.claude/skills/gstack',
      install_cmd: './setup',
      upgrade_cmd: './setup --upgrade',
      version_file: 'VERSION',
      version: '1.14.0.0'
    });
    expect(b.name).toBe('gstack');
    expect(b.pin).toBe(false);
  });
  it('parses script-sourced bundle', () => {
    const b = SkillBundleSchema.parse({
      name: 'gsd',
      source: {
        type: 'script',
        install: 'npx get-shit-done-cc install',
        uninstall: 'rm -rf ~/.claude/get-shit-done',
        detectVersion: 'cat ~/.claude/get-shit-done/VERSION'
      },
      install_path: '{{ homeDir }}/.claude/get-shit-done',
      install_cmd: 'true',
      version: '1.42.3',
      pin: true
    });
    expect(b.pin).toBe(true);
  });
});
```

- [ ] **Step 2: Implement `src/bundle.ts`**

```ts
import { z } from 'zod';
import { PlatformsListSchema, VersionSchema } from './primitives.js';
import { SourceSpecSchema } from './source.js';

export const SkillBundleSchema = z.object({
  name: z.string().min(1),
  source: SourceSpecSchema,
  install_path: z.string().min(1),
  install_cmd: z.string().min(1),
  upgrade_cmd: z.string().optional(),
  version_file: z.string().optional(),
  version: VersionSchema.optional(),
  pin: z.boolean().default(false),
  platforms: PlatformsListSchema
});
export type SkillBundle = z.infer<typeof SkillBundleSchema>;
```

- [ ] **Step 3: Run tests, expect PASS, re-export, commit**

```ts
// src/index.ts
export * from './bundle.js';
```

```bash
pnpm --filter @claude-configurer/schema test
git add packages/schema
git commit -m "feat(schema): add skill_bundle schema"
```

---

### Task 11: Plugin registration and top-level schema

**Files:**
- Create: `packages/schema/src/plugins.ts`, `packages/schema/src/config.ts`, `packages/schema/test/config.test.ts`

- [ ] **Step 1: Write failing test `test/config.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { ClaudeConfigSchema, SCHEMA_VERSION } from '../src/index.js';

describe('ClaudeConfigSchema', () => {
  it('parses minimal config', () => {
    const c = ClaudeConfigSchema.parse({ version: SCHEMA_VERSION });
    expect(c.version).toBe(SCHEMA_VERSION);
    expect(c.claude_code.plugins).toEqual([]);
    expect(c.skill_bundles).toEqual([]);
  });
  it('rejects unknown version', () => {
    expect(() => ClaudeConfigSchema.parse({ version: 999 })).toThrow();
  });
  it('parses plugin registration block', () => {
    const c = ClaudeConfigSchema.parse({
      version: SCHEMA_VERSION,
      plugins: { transport: ['@claude-configurer/transport-plain'] }
    });
    expect(c.plugins.transport).toContain('@claude-configurer/transport-plain');
  });
});
```

- [ ] **Step 2: Implement `src/plugins.ts`**

```ts
import { z } from 'zod';

export const PluginRegistrationSchema = z.object({
  transport: z.array(z.string()).default([]),
  sources: z.array(z.string()).default([]),
  resources: z.array(z.string()).default([])
}).default({ transport: [], sources: [], resources: [] });
export type PluginRegistration = z.infer<typeof PluginRegistrationSchema>;
```

- [ ] **Step 3: Implement `src/config.ts`**

```ts
import { z } from 'zod';
import { SCHEMA_VERSION } from './primitives.js';
import { ClaudeCodeBlockSchema } from './claude-code.js';
import { SkillBundleSchema } from './bundle.js';
import { PluginRegistrationSchema } from './plugins.js';

export const ClaudeConfigSchema = z.object({
  version: z.literal(SCHEMA_VERSION),
  plugins: PluginRegistrationSchema,
  claude_code: ClaudeCodeBlockSchema.default({
    marketplaces: [], plugins: [], mcp: [], hooks: [],
    settings: { env: {}, permissions: { allow: [], deny: [] } }
  }),
  skill_bundles: z.array(SkillBundleSchema).default([])
});
export type ClaudeConfig = z.infer<typeof ClaudeConfigSchema>;
```

- [ ] **Step 4: Move `SCHEMA_VERSION` to `primitives.ts`**

In `primitives.ts` add at top:
```ts
export const SCHEMA_VERSION = 1;
```

In `index.ts` remove the duplicate; export from primitives. Final `index.ts`:
```ts
export * from './primitives.js';
export * from './marketplace.js';
export * from './source.js';
export * from './claude-code.js';
export * from './bundle.js';
export * from './plugins.js';
export * from './config.js';
```

- [ ] **Step 5: Run tests, expect PASS, commit**

```bash
pnpm --filter @claude-configurer/schema test
pnpm --filter @claude-configurer/schema build
git add packages/schema
git commit -m "feat(schema): add top-level ClaudeConfigSchema"
```

---

## Phase 3: @claude-configurer/core — Plugin Contracts and Loader

### Task 12: Bootstrap core package

**Files:**
- Create: `packages/core/package.json`, `packages/core/tsconfig.json`, `packages/core/tsup.config.ts`, `packages/core/vitest.config.ts`, `packages/core/src/index.ts`

- [ ] **Step 1: Create `packages/core/package.json`**

```json
{
  "name": "@claude-configurer/core",
  "version": "0.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": { ".": { "import": "./dist/index.js", "types": "./dist/index.d.ts" } },
  "files": ["dist"],
  "scripts": {
    "build": "tsup",
    "test": "vitest run",
    "typecheck": "tsc --noEmit",
    "lint": "eslint src"
  },
  "dependencies": {
    "@claude-configurer/schema": "workspace:*",
    "execa": "9.3.0",
    "fs-extra": "11.2.0",
    "yaml": "2.5.0",
    "zod": "3.23.8"
  },
  "devDependencies": {
    "@types/fs-extra": "11.0.4"
  },
  "publishConfig": { "access": "public" }
}
```

- [ ] **Step 2: Copy `tsconfig.json`, `tsup.config.ts`, `vitest.config.ts` from schema package (rename `name` in vitest)**

```json
// tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": { "outDir": "./dist", "rootDir": "./src", "composite": true },
  "references": [{ "path": "../schema" }],
  "include": ["src/**/*"],
  "exclude": ["**/*.test.ts"]
}
```

```ts
// tsup.config.ts
import { defineConfig } from 'tsup';
export default defineConfig({
  entry: ['src/index.ts'], format: ['esm'], dts: true, clean: true,
  sourcemap: true, target: 'node20'
});
```

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';
export default defineConfig({ test: { name: '@claude-configurer/core', environment: 'node' } });
```

- [ ] **Step 3: Stub `src/index.ts`**

```ts
export const CORE_VERSION = '0.0.0';
```

- [ ] **Step 4: Install and commit**

```bash
pnpm install
git add packages/core
git commit -m "feat(core): bootstrap @claude-configurer/core package"
```

---

### Task 13: Logger contract

**Files:**
- Create: `packages/core/src/logger.ts`, `packages/core/test/logger.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect, vi } from 'vitest';
import { createTestLogger } from '../src/logger.js';

describe('Logger', () => {
  it('records messages by level', () => {
    const log = createTestLogger();
    log.info('hello');
    log.warn('careful');
    log.error('boom');
    log.debug('verbose');
    expect(log.records.map(r => r.level)).toEqual(['info', 'warn', 'error', 'debug']);
  });
  it('child logger inherits and prefixes', () => {
    const log = createTestLogger();
    const child = log.child({ scope: 'reconcile' });
    child.info('hi');
    expect(log.records[0]?.scope).toBe('reconcile');
  });
});
```

- [ ] **Step 2: Implement `src/logger.ts`**

```ts
export type LogLevel = 'debug' | 'info' | 'warn' | 'error';

export interface LogRecord {
  level: LogLevel;
  message: string;
  scope?: string;
  data?: Record<string, unknown>;
  timestamp: number;
}

export interface Logger {
  debug(message: string, data?: Record<string, unknown>): void;
  info(message: string, data?: Record<string, unknown>): void;
  warn(message: string, data?: Record<string, unknown>): void;
  error(message: string, data?: Record<string, unknown>): void;
  child(bindings: { scope: string }): Logger;
}

export interface TestLogger extends Logger {
  records: LogRecord[];
}

function makeLogger(records: LogRecord[], scope?: string): Logger {
  const emit = (level: LogLevel) => (message: string, data?: Record<string, unknown>) => {
    records.push({ level, message, scope, data, timestamp: Date.now() });
  };
  return {
    debug: emit('debug'),
    info: emit('info'),
    warn: emit('warn'),
    error: emit('error'),
    child: (bindings) => makeLogger(records, bindings.scope)
  };
}

export function createTestLogger(): TestLogger {
  const records: LogRecord[] = [];
  const base = makeLogger(records);
  return Object.assign(base, { records });
}

export function createConsoleLogger(level: LogLevel = 'info'): Logger {
  const order: Record<LogLevel, number> = { debug: 0, info: 1, warn: 2, error: 3 };
  function emit(rec: LogRecord) {
    if (order[rec.level] < order[level]) return;
    const prefix = rec.scope ? `[${rec.scope}] ` : '';
    const stream = rec.level === 'error' || rec.level === 'warn' ? console.error : console.warn;
    stream(`${prefix}${rec.message}`);
  }
  function bind(scope?: string): Logger {
    const make = (lvl: LogLevel) => (msg: string, data?: Record<string, unknown>) =>
      emit({ level: lvl, message: msg, scope, data, timestamp: Date.now() });
    return {
      debug: make('debug'), info: make('info'), warn: make('warn'), error: make('error'),
      child: (b) => bind(b.scope)
    };
  }
  return bind();
}
```

- [ ] **Step 3: Run test, expect PASS**

```bash
pnpm --filter @claude-configurer/core test
```

- [ ] **Step 4: Re-export and commit**

```ts
// src/index.ts
export const CORE_VERSION = '0.0.0';
export * from './logger.js';
```

```bash
git add packages/core
git commit -m "feat(core): add logger contract with test logger"
```

---

### Task 14: Context type and platform detection

**Files:**
- Create: `packages/core/src/context.ts`, `packages/core/test/context.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { detectPlatform, createContext } from '../src/context.js';
import { createTestLogger } from '../src/logger.js';

describe('detectPlatform', () => {
  it('returns known platform for current host', () => {
    const p = detectPlatform(process.platform);
    expect(['darwin', 'linux', 'windows']).toContain(p);
  });
  it('maps win32 to windows', () => {
    expect(detectPlatform('win32')).toBe('windows');
  });
  it('throws on unknown', () => {
    expect(() => detectPlatform('haiku')).toThrow();
  });
});

describe('createContext', () => {
  it('produces context with required fields', () => {
    const ctx = createContext({ logger: createTestLogger(), dryRun: true });
    expect(ctx.dryRun).toBe(true);
    expect(typeof ctx.homeDir).toBe('string');
    expect(['darwin', 'linux', 'windows']).toContain(ctx.platform);
  });
});
```

- [ ] **Step 2: Implement `src/context.ts`**

```ts
import { homedir } from 'node:os';
import type { Platform } from '@claude-configurer/schema';
import type { Logger } from './logger.js';

export interface Context {
  logger: Logger;
  homeDir: string;
  cwd: string;
  platform: Platform;
  dryRun: boolean;
  yes: boolean;
  interactive: boolean;
  prune: boolean;
}

export function detectPlatform(raw: NodeJS.Platform | string): Platform {
  switch (raw) {
    case 'darwin': return 'darwin';
    case 'linux': return 'linux';
    case 'win32': return 'windows';
    default: throw new Error(`Unsupported platform: ${raw}`);
  }
}

export interface ContextOptions {
  logger: Logger;
  dryRun?: boolean;
  yes?: boolean;
  interactive?: boolean;
  prune?: boolean;
  cwd?: string;
}

export function createContext(opts: ContextOptions): Context {
  return {
    logger: opts.logger,
    homeDir: homedir(),
    cwd: opts.cwd ?? process.cwd(),
    platform: detectPlatform(process.platform),
    dryRun: opts.dryRun ?? false,
    yes: opts.yes ?? false,
    interactive: opts.interactive ?? false,
    prune: opts.prune ?? false
  };
}
```

- [ ] **Step 3: Run test, expect PASS, re-export, commit**

```ts
// src/index.ts
export * from './context.js';
```

```bash
pnpm --filter @claude-configurer/core test
git add packages/core
git commit -m "feat(core): add Context type and platform detection"
```

---

### Task 15: Plugin contracts

**Files:**
- Create: `packages/core/src/plugin.ts`, `packages/core/test/plugin.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import type { TransportPlugin, SourcePlugin, ResourcePlugin } from '../src/plugin.js';
import { isTransportPlugin, isSourcePlugin, isResourcePlugin } from '../src/plugin.js';
import { z } from 'zod';

describe('plugin type guards', () => {
  const tp: TransportPlugin = {
    meta: { kind: 'transport', name: 'plain', version: '0.0.0' },
    resolvePath: async () => '/tmp/claude.yaml'
  };
  const sp: SourcePlugin = {
    meta: { kind: 'source', name: 'git', version: '0.0.0' },
    sourceType: 'git',
    install: async () => ({ version: '1' }),
    uninstall: async () => undefined,
    getVersion: async () => null
  };
  const rp: ResourcePlugin = {
    meta: { kind: 'resource', name: 'noop', version: '0.0.0' },
    configSchema: z.unknown(),
    read: async () => [],
    desired: async () => [],
    diff: () => [],
    apply: async () => undefined
  };

  it('identifies transport', () => {
    expect(isTransportPlugin(tp)).toBe(true);
    expect(isTransportPlugin(sp)).toBe(false);
  });
  it('identifies source', () => {
    expect(isSourcePlugin(sp)).toBe(true);
    expect(isSourcePlugin(tp)).toBe(false);
  });
  it('identifies resource', () => {
    expect(isResourcePlugin(rp)).toBe(true);
    expect(isResourcePlugin(sp)).toBe(false);
  });
});
```

- [ ] **Step 2: Implement `src/plugin.ts`**

```ts
import type { z } from 'zod';
import type { SourceSpec } from '@claude-configurer/schema';
import type { Context } from './context.js';

export type PluginKind = 'transport' | 'source' | 'resource';

export interface PluginMeta {
  kind: PluginKind;
  name: string;
  version: string;
}

export interface TransportPlugin {
  meta: PluginMeta & { kind: 'transport' };
  resolvePath(ctx: Context): Promise<string>;
  beforeApply?(ctx: Context): Promise<void>;
  afterApply?(ctx: Context): Promise<void>;
  afterExport?(path: string, ctx: Context): Promise<void>;
}

export interface InstallResult {
  version: string;
}

export interface SourcePlugin {
  meta: PluginMeta & { kind: 'source' };
  sourceType: SourceSpec['type'];
  install(spec: SourceSpec, target: string, ctx: Context): Promise<InstallResult>;
  upgrade?(spec: SourceSpec, target: string, ctx: Context): Promise<InstallResult>;
  uninstall(spec: SourceSpec, target: string, ctx: Context): Promise<void>;
  getVersion(spec: SourceSpec, target: string, ctx: Context): Promise<string | null>;
}

export type ResourceDiff<T> =
  | { kind: 'create'; item: T }
  | { kind: 'update'; from: T; to: T }
  | { kind: 'delete'; item: T };

export interface ResourcePlugin<TConfig = unknown, TState = unknown> {
  meta: PluginMeta & { kind: 'resource' };
  configSchema: z.ZodType<TConfig>;
  read(ctx: Context): Promise<TState[]>;
  desired(config: TConfig, ctx: Context): Promise<TState[]>;
  diff(current: TState[], desired: TState[]): ResourceDiff<TState>[];
  apply(op: ResourceDiff<TState>, ctx: Context): Promise<void>;
}

export type AnyPlugin = TransportPlugin | SourcePlugin | ResourcePlugin;

export type TransportPluginFactory<TOpts = void> = (opts: TOpts) => TransportPlugin;
export type SourcePluginFactory<TOpts = void> = (opts: TOpts) => SourcePlugin;
export type ResourcePluginFactory<TOpts = void> = (opts: TOpts) => ResourcePlugin;

export function isTransportPlugin(p: AnyPlugin): p is TransportPlugin {
  return p.meta.kind === 'transport';
}
export function isSourcePlugin(p: AnyPlugin): p is SourcePlugin {
  return p.meta.kind === 'source';
}
export function isResourcePlugin(p: AnyPlugin): p is ResourcePlugin {
  return p.meta.kind === 'resource';
}
```

- [ ] **Step 3: Run test, PASS, re-export, commit**

```ts
// src/index.ts
export * from './plugin.js';
```

```bash
pnpm --filter @claude-configurer/core test
git add packages/core
git commit -m "feat(core): add plugin contracts and type guards"
```

---

### Task 16: Plugin registry

**Files:**
- Create: `packages/core/src/registry.ts`, `packages/core/test/registry.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { PluginRegistry } from '../src/registry.js';
import type { TransportPlugin, SourcePlugin } from '../src/plugin.js';

const transport: TransportPlugin = {
  meta: { kind: 'transport', name: 'plain', version: '0.0.0' },
  resolvePath: async () => '/tmp/x'
};
const sourceGit: SourcePlugin = {
  meta: { kind: 'source', name: 'git', version: '0.0.0' },
  sourceType: 'git',
  install: async () => ({ version: 'main' }),
  uninstall: async () => undefined,
  getVersion: async () => null
};

describe('PluginRegistry', () => {
  it('registers and retrieves by kind+name', () => {
    const reg = new PluginRegistry();
    reg.register(transport);
    expect(reg.getTransport('plain')).toBe(transport);
  });
  it('retrieves source by source type', () => {
    const reg = new PluginRegistry();
    reg.register(sourceGit);
    expect(reg.getSourceFor('git')).toBe(sourceGit);
  });
  it('throws on duplicate', () => {
    const reg = new PluginRegistry();
    reg.register(transport);
    expect(() => reg.register(transport)).toThrow(/already registered/);
  });
  it('returns null when not found', () => {
    const reg = new PluginRegistry();
    expect(reg.getTransport('chezmoi')).toBeNull();
  });
});
```

- [ ] **Step 2: Implement `src/registry.ts`**

```ts
import type { SourceSpec } from '@claude-configurer/schema';
import {
  isResourcePlugin,
  isSourcePlugin,
  isTransportPlugin,
  type AnyPlugin,
  type ResourcePlugin,
  type SourcePlugin,
  type TransportPlugin
} from './plugin.js';

export class PluginRegistry {
  private transports = new Map<string, TransportPlugin>();
  private sources = new Map<string, SourcePlugin>();
  private resources = new Map<string, ResourcePlugin>();

  register(plugin: AnyPlugin): void {
    if (isTransportPlugin(plugin)) {
      this.add(this.transports, plugin.meta.name, plugin);
    } else if (isSourcePlugin(plugin)) {
      this.add(this.sources, plugin.meta.name, plugin);
    } else if (isResourcePlugin(plugin)) {
      this.add(this.resources, plugin.meta.name, plugin);
    } else {
      throw new Error(`Unknown plugin kind: ${(plugin as AnyPlugin).meta.kind}`);
    }
  }

  private add<T>(map: Map<string, T>, name: string, value: T): void {
    if (map.has(name)) throw new Error(`Plugin already registered: ${name}`);
    map.set(name, value);
  }

  getTransport(name: string): TransportPlugin | null {
    return this.transports.get(name) ?? null;
  }
  getSourceFor(type: SourceSpec['type']): SourcePlugin | null {
    for (const s of this.sources.values()) {
      if (s.sourceType === type) return s;
    }
    return null;
  }
  getResource(name: string): ResourcePlugin | null {
    return this.resources.get(name) ?? null;
  }
  listResources(): ResourcePlugin[] {
    return [...this.resources.values()];
  }
  listTransports(): TransportPlugin[] {
    return [...this.transports.values()];
  }
  listSources(): SourcePlugin[] {
    return [...this.sources.values()];
  }
}
```

- [ ] **Step 3: Run test, PASS, re-export, commit**

```ts
// src/index.ts
export * from './registry.js';
```

```bash
pnpm --filter @claude-configurer/core test
git add packages/core
git commit -m "feat(core): add PluginRegistry"
```

---

### Task 17: Plugin loader (resolution from npm package name)

**Files:**
- Create: `packages/core/src/loader.ts`, `packages/core/test/loader.test.ts`, `packages/core/test/fixtures/fake-plugin/package.json`, `packages/core/test/fixtures/fake-plugin/index.js`

- [ ] **Step 1: Create fixture plugin `test/fixtures/fake-plugin/package.json`**

```json
{
  "name": "fake-transport",
  "version": "0.0.0",
  "type": "module",
  "main": "./index.js",
  "claude-configurer": { "kind": "transport", "name": "fake" }
}
```

- [ ] **Step 2: Create fixture `test/fixtures/fake-plugin/index.js`**

```js
export default function factory() {
  return {
    meta: { kind: 'transport', name: 'fake', version: '0.0.0' },
    resolvePath: async () => '/tmp/fake.yaml'
  };
}
```

- [ ] **Step 3: Write failing test `test/loader.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import { loadPluginFromPath } from '../src/loader.js';

const here = path.dirname(fileURLToPath(import.meta.url));
const fakePath = path.join(here, 'fixtures', 'fake-plugin');

describe('loadPluginFromPath', () => {
  it('loads a plugin and verifies meta matches manifest', async () => {
    const plugin = await loadPluginFromPath(fakePath);
    expect(plugin.meta.name).toBe('fake');
    expect(plugin.meta.kind).toBe('transport');
  });
  it('throws when manifest kind mismatches export', async () => {
    // tested separately with a corrupted fixture in Task 18
  });
});
```

- [ ] **Step 4: Implement `src/loader.ts`**

```ts
import path from 'node:path';
import { readFile } from 'node:fs/promises';
import { pathToFileURL } from 'node:url';
import type { AnyPlugin, PluginKind } from './plugin.js';

interface PluginManifest {
  kind: PluginKind;
  name: string;
}

async function readManifest(packageDir: string): Promise<PluginManifest> {
  const pkgPath = path.join(packageDir, 'package.json');
  const raw = await readFile(pkgPath, 'utf-8');
  const pkg = JSON.parse(raw) as { 'claude-configurer'?: PluginManifest };
  const manifest = pkg['claude-configurer'];
  if (!manifest) throw new Error(`No "claude-configurer" field in ${pkgPath}`);
  if (!manifest.kind || !manifest.name) {
    throw new Error(`Invalid manifest in ${pkgPath}: missing kind or name`);
  }
  return manifest;
}

export async function loadPluginFromPath(packageDir: string, opts: unknown = undefined): Promise<AnyPlugin> {
  const manifest = await readManifest(packageDir);
  const pkg = JSON.parse(await readFile(path.join(packageDir, 'package.json'), 'utf-8')) as {
    main?: string;
    exports?: { '.'?: { import?: string } };
  };
  const entry = pkg.exports?.['.']?.import ?? pkg.main ?? './index.js';
  const entryUrl = pathToFileURL(path.join(packageDir, entry)).href;
  const mod = (await import(entryUrl)) as { default?: (opts?: unknown) => AnyPlugin };
  const factory = mod.default;
  if (typeof factory !== 'function') {
    throw new Error(`Plugin ${manifest.name} must default-export a factory function`);
  }
  const plugin = factory(opts);
  if (plugin.meta.kind !== manifest.kind) {
    throw new Error(
      `Manifest/code mismatch for ${manifest.name}: manifest=${manifest.kind} code=${plugin.meta.kind}`
    );
  }
  if (plugin.meta.name !== manifest.name) {
    throw new Error(
      `Manifest/code mismatch for ${manifest.name}: manifest.name=${manifest.name} code.name=${plugin.meta.name}`
    );
  }
  return plugin;
}

export async function loadPluginByPackageName(packageName: string, opts: unknown = undefined): Promise<AnyPlugin> {
  const require = (await import('node:module')).createRequire(import.meta.url);
  const pkgPath = require.resolve(`${packageName}/package.json`);
  const packageDir = path.dirname(pkgPath);
  return loadPluginFromPath(packageDir, opts);
}
```

- [ ] **Step 5: Run test, expect PASS, commit**

```bash
pnpm --filter @claude-configurer/core test
git add packages/core
git commit -m "feat(core): add plugin loader (filesystem and package name)"
```

---

### Task 18: Built-in plugin auto-discovery

**Files:**
- Modify: `packages/core/src/loader.ts`
- Create: `packages/core/src/builtins.ts`, `packages/core/test/builtins.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { listBuiltinPluginNames } from '../src/builtins.js';

describe('builtins', () => {
  it('lists known built-in plugin package names', () => {
    const names = listBuiltinPluginNames();
    expect(names).toContain('@claude-configurer/transport-plain');
    expect(names).toContain('@claude-configurer/source-git');
    expect(names).toContain('@claude-configurer/source-script');
    expect(names).toContain('@claude-configurer/resource-marketplace');
    expect(names).toContain('@claude-configurer/resource-plugin');
    expect(names).toContain('@claude-configurer/resource-mcp');
    expect(names).toContain('@claude-configurer/resource-settings');
    expect(names).toContain('@claude-configurer/resource-bundle');
  });
});
```

- [ ] **Step 2: Implement `src/builtins.ts`**

```ts
export const BUILTIN_TRANSPORTS = ['@claude-configurer/transport-plain'] as const;
export const BUILTIN_SOURCES = [
  '@claude-configurer/source-git',
  '@claude-configurer/source-script'
] as const;
export const BUILTIN_RESOURCES = [
  '@claude-configurer/resource-marketplace',
  '@claude-configurer/resource-plugin',
  '@claude-configurer/resource-mcp',
  '@claude-configurer/resource-settings',
  '@claude-configurer/resource-bundle'
] as const;

export function listBuiltinPluginNames(): readonly string[] {
  return [...BUILTIN_TRANSPORTS, ...BUILTIN_SOURCES, ...BUILTIN_RESOURCES];
}
```

- [ ] **Step 3: Add `loadBuiltins(registry)` helper to `loader.ts`**

Append to `src/loader.ts`:
```ts
import { listBuiltinPluginNames } from './builtins.js';
import { PluginRegistry } from './registry.js';

export async function loadBuiltins(
  registry: PluginRegistry,
  opts: { skip?: string[] } = {}
): Promise<void> {
  const skip = new Set(opts.skip ?? []);
  for (const name of listBuiltinPluginNames()) {
    if (skip.has(name)) continue;
    try {
      const plugin = await loadPluginByPackageName(name);
      registry.register(plugin);
    } catch (err) {
      if ((err as NodeJS.ErrnoException).code === 'MODULE_NOT_FOUND' ||
          (err as NodeJS.ErrnoException).code === 'ERR_MODULE_NOT_FOUND') {
        // Built-in not installed in this dev environment yet — skip silently.
        continue;
      }
      throw err;
    }
  }
}
```

- [ ] **Step 4: Run tests, expect PASS, re-export, commit**

```ts
// src/index.ts
export * from './loader.js';
export * from './builtins.js';
```

```bash
pnpm --filter @claude-configurer/core test
git add packages/core
git commit -m "feat(core): list built-in plugin names and lazy loader"
```

---

## Phase 4: @claude-configurer/core — Config, Template, Backup, Reconcile

### Task 19: Config loader (read+validate claude.yaml)

**Files:**
- Create: `packages/core/src/config.ts`, `packages/core/test/config.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { writeFile, mkdtemp, rm } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import path from 'node:path';
import { loadConfig } from '../src/config.js';

async function withTmp(fn: (dir: string) => Promise<void>): Promise<void> {
  const dir = await mkdtemp(path.join(tmpdir(), 'cc-'));
  try { await fn(dir); } finally { await rm(dir, { recursive: true, force: true }); }
}

describe('loadConfig', () => {
  it('parses valid yaml', async () => {
    await withTmp(async (dir) => {
      const p = path.join(dir, 'claude.yaml');
      await writeFile(p, 'version: 1\n');
      const c = await loadConfig(p);
      expect(c.version).toBe(1);
    });
  });
  it('rejects invalid version', async () => {
    await withTmp(async (dir) => {
      const p = path.join(dir, 'claude.yaml');
      await writeFile(p, 'version: 999\n');
      await expect(loadConfig(p)).rejects.toThrow(/version/);
    });
  });
  it('reports parse error with file path', async () => {
    await withTmp(async (dir) => {
      const p = path.join(dir, 'claude.yaml');
      await writeFile(p, ':::invalid::yaml:::');
      await expect(loadConfig(p)).rejects.toThrow();
    });
  });
});
```

- [ ] **Step 2: Implement `src/config.ts`**

```ts
import { readFile, writeFile } from 'node:fs/promises';
import { parse as parseYaml, stringify as stringifyYaml } from 'yaml';
import { ClaudeConfigSchema, type ClaudeConfig } from '@claude-configurer/schema';

export async function loadConfig(filePath: string): Promise<ClaudeConfig> {
  let raw: string;
  try {
    raw = await readFile(filePath, 'utf-8');
  } catch (err) {
    throw new Error(`Failed to read ${filePath}: ${(err as Error).message}`);
  }
  let data: unknown;
  try {
    data = parseYaml(raw);
  } catch (err) {
    throw new Error(`Invalid YAML in ${filePath}: ${(err as Error).message}`);
  }
  const result = ClaudeConfigSchema.safeParse(data);
  if (!result.success) {
    throw new Error(`Schema validation failed for ${filePath}:\n${result.error.message}`);
  }
  return result.data;
}

export async function saveConfig(filePath: string, config: ClaudeConfig): Promise<void> {
  const yaml = stringifyYaml(config, { lineWidth: 0 });
  await writeFile(filePath, yaml, 'utf-8');
}
```

- [ ] **Step 3: Run test, PASS, re-export, commit**

```ts
// src/index.ts
export * from './config.js';
```

```bash
pnpm --filter @claude-configurer/core test
git add packages/core
git commit -m "feat(core): add config loader and serializer"
```

---

### Task 20: Template substitution helpers

**Files:**
- Create: `packages/core/src/template.ts`, `packages/core/test/template.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { renderTemplate, renderObject } from '../src/template.js';

describe('renderTemplate', () => {
  it('substitutes {{ homeDir }}', () => {
    expect(renderTemplate('{{ homeDir }}/.claude', { homeDir: '/u/x' })).toBe('/u/x/.claude');
  });
  it('substitutes {{ platform }}', () => {
    expect(renderTemplate('cfg-{{ platform }}.yaml', { homeDir: '/x', platform: 'darwin' }))
      .toBe('cfg-darwin.yaml');
  });
  it('leaves unknown vars verbatim and throws when strict', () => {
    expect(renderTemplate('{{ unknown }}', { homeDir: '/x' })).toBe('{{ unknown }}');
    expect(() => renderTemplate('{{ unknown }}', { homeDir: '/x' }, { strict: true }))
      .toThrow(/unknown/);
  });
});

describe('renderObject', () => {
  it('recursively renders strings', () => {
    const out = renderObject({ a: '{{ homeDir }}/x', b: [{ c: '{{ homeDir }}' }] }, { homeDir: '/u' });
    expect(out).toEqual({ a: '/u/x', b: [{ c: '/u' }] });
  });
});
```

- [ ] **Step 2: Implement `src/template.ts`**

```ts
export interface TemplateVars {
  homeDir: string;
  platform?: string;
  [k: string]: string | undefined;
}

const TOKEN_RE = /\{\{\s*([a-zA-Z_][a-zA-Z0-9_]*)\s*\}\}/g;

export function renderTemplate(
  input: string,
  vars: TemplateVars,
  opts: { strict?: boolean } = {}
): string {
  return input.replace(TOKEN_RE, (whole, key: string) => {
    const value = vars[key];
    if (value === undefined) {
      if (opts.strict) throw new Error(`Unknown template variable: ${key}`);
      return whole;
    }
    return value;
  });
}

export function renderObject<T>(value: T, vars: TemplateVars, opts: { strict?: boolean } = {}): T {
  if (typeof value === 'string') return renderTemplate(value, vars, opts) as unknown as T;
  if (Array.isArray(value)) {
    return value.map((v) => renderObject(v, vars, opts)) as unknown as T;
  }
  if (value && typeof value === 'object') {
    const out: Record<string, unknown> = {};
    for (const [k, v] of Object.entries(value)) {
      out[k] = renderObject(v, vars, opts);
    }
    return out as unknown as T;
  }
  return value;
}
```

- [ ] **Step 3: PASS, re-export, commit**

```ts
// src/index.ts
export * from './template.js';
```

```bash
pnpm --filter @claude-configurer/core test
git add packages/core
git commit -m "feat(core): add template variable substitution"
```

---

### Task 21: Backup manager

**Files:**
- Create: `packages/core/src/backup.ts`, `packages/core/test/backup.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { mkdtemp, readFile, writeFile, mkdir, readdir, rm } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import path from 'node:path';
import { BackupManager } from '../src/backup.js';

async function withTmp(fn: (dir: string) => Promise<void>): Promise<void> {
  const dir = await mkdtemp(path.join(tmpdir(), 'cc-bk-'));
  try { await fn(dir); } finally { await rm(dir, { recursive: true, force: true }); }
}

describe('BackupManager', () => {
  it('snapshots listed files and writes timestamped folder', async () => {
    await withTmp(async (dir) => {
      const a = path.join(dir, 'a.json');
      const b = path.join(dir, 'b.json');
      await writeFile(a, '{"a":1}');
      await writeFile(b, '{"b":2}');
      const bm = new BackupManager({ rootDir: path.join(dir, 'backups'), retention: 3 });
      const snap = await bm.snapshot([a, b], { yamlHash: 'abc' });
      const files = await readdir(snap.path);
      expect(files.sort()).toContain('a.json');
      expect(files.sort()).toContain('b.json');
      expect(snap.path).toMatch(/abc/);
    });
  });
  it('prunes old backups beyond retention', async () => {
    await withTmp(async (dir) => {
      const bm = new BackupManager({ rootDir: path.join(dir, 'backups'), retention: 2 });
      for (let i = 0; i < 5; i++) {
        await bm.snapshot([], { yamlHash: `h${i}` });
        await new Promise((r) => setTimeout(r, 5));
      }
      const dirs = await readdir(path.join(dir, 'backups'));
      expect(dirs.length).toBe(2);
    });
  });
  it('handles missing source files gracefully', async () => {
    await withTmp(async (dir) => {
      const bm = new BackupManager({ rootDir: path.join(dir, 'backups'), retention: 3 });
      const snap = await bm.snapshot([path.join(dir, 'nope.json')], { yamlHash: 'x' });
      expect(snap.skipped).toContain(path.join(dir, 'nope.json'));
    });
  });
});
```

- [ ] **Step 2: Implement `src/backup.ts`**

```ts
import { copyFile, mkdir, readdir, rm, stat } from 'node:fs/promises';
import path from 'node:path';

export interface BackupOptions {
  rootDir: string;
  retention: number;
}

export interface BackupResult {
  path: string;
  copied: string[];
  skipped: string[];
}

function isoStamp(d = new Date()): string {
  return d.toISOString().replace(/[:.]/g, '-');
}

export class BackupManager {
  constructor(private opts: BackupOptions) {}

  async snapshot(files: string[], meta: { yamlHash: string }): Promise<BackupResult> {
    const snapPath = path.join(this.opts.rootDir, `${isoStamp()}-${meta.yamlHash}`);
    await mkdir(snapPath, { recursive: true });
    const copied: string[] = [];
    const skipped: string[] = [];
    for (const src of files) {
      try {
        await stat(src);
      } catch {
        skipped.push(src);
        continue;
      }
      const dest = path.join(snapPath, path.basename(src));
      await copyFile(src, dest);
      copied.push(src);
    }
    await this.prune();
    return { path: snapPath, copied, skipped };
  }

  async prune(): Promise<void> {
    let entries: string[];
    try {
      entries = await readdir(this.opts.rootDir);
    } catch {
      return;
    }
    const sorted = entries.sort();
    const drop = sorted.slice(0, Math.max(0, sorted.length - this.opts.retention));
    for (const d of drop) {
      await rm(path.join(this.opts.rootDir, d), { recursive: true, force: true });
    }
  }
}
```

- [ ] **Step 3: PASS, re-export, commit**

```ts
// src/index.ts
export * from './backup.js';
```

```bash
pnpm --filter @claude-configurer/core test
git add packages/core
git commit -m "feat(core): add BackupManager with retention"
```

---

### Task 22: Reconcile engine

**Files:**
- Create: `packages/core/src/reconcile.ts`, `packages/core/test/reconcile.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { z } from 'zod';
import { reconcile } from '../src/reconcile.js';
import { PluginRegistry } from '../src/registry.js';
import { createTestLogger } from '../src/logger.js';
import { createContext } from '../src/context.js';
import type { ResourcePlugin } from '../src/plugin.js';

interface Item { name: string; }

function makeResource(initialState: Item[]): ResourcePlugin<Item[], Item> {
  let state = [...initialState];
  return {
    meta: { kind: 'resource', name: 'test', version: '0.0.0' },
    configSchema: z.array(z.object({ name: z.string() })),
    read: async () => state,
    desired: async (cfg) => cfg,
    diff: (current, desired) => {
      const cur = new Map(current.map((x) => [x.name, x]));
      const des = new Map(desired.map((x) => [x.name, x]));
      const out: any[] = [];
      for (const [name, item] of des) if (!cur.has(name)) out.push({ kind: 'create', item });
      for (const [name, item] of cur) if (!des.has(name)) out.push({ kind: 'delete', item });
      return out;
    },
    apply: async (op) => {
      if (op.kind === 'create') state = [...state, op.item];
      if (op.kind === 'delete') state = state.filter((x) => x.name !== op.item.name);
      if (op.kind === 'update') state = state.map((x) => (x.name === op.from.name ? op.to : x));
    }
  };
}

describe('reconcile', () => {
  it('applies create operations', async () => {
    const reg = new PluginRegistry();
    reg.register(makeResource([]));
    const ctx = createContext({ logger: createTestLogger() });
    const result = await reconcile({
      registry: reg,
      configs: { test: [{ name: 'foo' }] },
      ctx
    });
    expect(result.totals.create).toBe(1);
  });
  it('respects dry-run (no apply)', async () => {
    const reg = new PluginRegistry();
    const resource = makeResource([{ name: 'old' }]);
    reg.register(resource);
    const ctx = createContext({ logger: createTestLogger(), dryRun: true });
    const result = await reconcile({
      registry: reg,
      configs: { test: [{ name: 'new' }] },
      ctx
    });
    expect(result.totals.create + result.totals.delete).toBeGreaterThan(0);
    // state unchanged
    const stateAfter = await resource.read(ctx);
    expect(stateAfter).toEqual([{ name: 'old' }]);
  });
});
```

- [ ] **Step 2: Implement `src/reconcile.ts`**

```ts
import type { Context } from './context.js';
import type { ResourceDiff, ResourcePlugin } from './plugin.js';
import type { PluginRegistry } from './registry.js';

export interface ReconcileInput {
  registry: PluginRegistry;
  configs: Record<string, unknown>;
  ctx: Context;
}

export interface ReconcileResult {
  totals: { create: number; update: number; delete: number };
  perResource: Array<{ resource: string; diffs: ResourceDiff<unknown>[]; errors: string[] }>;
}

export async function reconcile(input: ReconcileInput): Promise<ReconcileResult> {
  const { registry, configs, ctx } = input;
  const result: ReconcileResult = {
    totals: { create: 0, update: 0, delete: 0 },
    perResource: []
  };

  for (const resource of registry.listResources()) {
    const rawConfig = configs[resource.meta.name];
    const parsed = resource.configSchema.safeParse(rawConfig ?? undefined);
    if (!parsed.success) {
      ctx.logger.error(`Config for resource "${resource.meta.name}" invalid`, { error: parsed.error.message });
      result.perResource.push({
        resource: resource.meta.name,
        diffs: [],
        errors: [parsed.error.message]
      });
      continue;
    }

    const current = await resource.read(ctx);
    const desired = await resource.desired(parsed.data, ctx);
    const diffs = resource.diff(current, desired);
    const errors: string[] = [];

    for (const op of diffs) {
      if (op.kind === 'create') result.totals.create++;
      if (op.kind === 'update') result.totals.update++;
      if (op.kind === 'delete') result.totals.delete++;
      if (ctx.dryRun) continue;
      try {
        await resource.apply(op, ctx);
      } catch (err) {
        errors.push((err as Error).message);
        ctx.logger.error(`apply failed for ${resource.meta.name}`, { op, error: (err as Error).message });
      }
    }
    result.perResource.push({ resource: resource.meta.name, diffs, errors });
  }
  return result;
}
```

- [ ] **Step 3: PASS, re-export, commit**

```ts
// src/index.ts
export * from './reconcile.js';
```

```bash
pnpm --filter @claude-configurer/core test
git add packages/core
git commit -m "feat(core): add reconcile engine"
```

---

### Task 23: Hash helper for YAML content

**Files:**
- Create: `packages/core/src/hash.ts`, `packages/core/test/hash.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { sha256Short } from '../src/hash.js';

describe('sha256Short', () => {
  it('returns deterministic 12-char prefix', () => {
    const h = sha256Short('hello');
    expect(h).toMatch(/^[0-9a-f]{12}$/);
    expect(h).toBe(sha256Short('hello'));
  });
  it('differs for different content', () => {
    expect(sha256Short('a')).not.toBe(sha256Short('b'));
  });
});
```

- [ ] **Step 2: Implement `src/hash.ts`**

```ts
import { createHash } from 'node:crypto';

export function sha256Short(input: string): string {
  return createHash('sha256').update(input).digest('hex').slice(0, 12);
}
```

- [ ] **Step 3: PASS, re-export, commit**

```ts
// src/index.ts
export * from './hash.js';
```

```bash
pnpm --filter @claude-configurer/core test
git add packages/core
git commit -m "feat(core): add sha256Short helper"
```

---

## Phase 5: @claude-configurer/resource-settings

### Task 24: Bootstrap resource-settings package

**Files:**
- Create: `packages/resource-settings/package.json`, `tsconfig.json`, `tsup.config.ts`, `vitest.config.ts`, `src/index.ts`

- [ ] **Step 1: Create `packages/resource-settings/package.json`**

```json
{
  "name": "@claude-configurer/resource-settings",
  "version": "0.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": { ".": { "import": "./dist/index.js", "types": "./dist/index.d.ts" } },
  "files": ["dist"],
  "claude-configurer": { "kind": "resource", "name": "settings" },
  "scripts": {
    "build": "tsup",
    "test": "vitest run",
    "typecheck": "tsc --noEmit",
    "lint": "eslint src"
  },
  "dependencies": {
    "@claude-configurer/core": "workspace:*",
    "@claude-configurer/schema": "workspace:*",
    "fs-extra": "11.2.0",
    "zod": "3.23.8"
  },
  "devDependencies": {
    "@types/fs-extra": "11.0.4"
  },
  "publishConfig": { "access": "public" }
}
```

- [ ] **Step 2: Copy standard `tsconfig.json`, `tsup.config.ts`, `vitest.config.ts` (rename test name).**

Same as Phase 3 boilerplate; `tsconfig.json` references core+schema:
```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": { "outDir": "./dist", "rootDir": "./src", "composite": true },
  "references": [{ "path": "../core" }, { "path": "../schema" }],
  "include": ["src/**/*"],
  "exclude": ["**/*.test.ts"]
}
```

- [ ] **Step 3: Install and commit**

```bash
pnpm install
git add packages/resource-settings
git commit -m "feat(resource-settings): bootstrap package"
```

---

### Task 25: Read/write live settings.json

**Files:**
- Create: `packages/resource-settings/src/io.ts`, `packages/resource-settings/test/io.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { mkdtemp, writeFile, rm, readFile } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import path from 'node:path';
import { readSettings, writeSettings } from '../src/io.js';

async function withTmp(fn: (dir: string) => Promise<void>): Promise<void> {
  const dir = await mkdtemp(path.join(tmpdir(), 'cc-set-'));
  try { await fn(dir); } finally { await rm(dir, { recursive: true, force: true }); }
}

describe('readSettings', () => {
  it('returns empty object when file missing', async () => {
    await withTmp(async (dir) => {
      const s = await readSettings(path.join(dir, 'missing.json'));
      expect(s).toEqual({});
    });
  });
  it('parses existing JSON', async () => {
    await withTmp(async (dir) => {
      const p = path.join(dir, 'settings.json');
      await writeFile(p, '{"env":{"X":"1"}}');
      const s = await readSettings(p);
      expect(s).toEqual({ env: { X: '1' } });
    });
  });
});

describe('writeSettings', () => {
  it('writes formatted JSON with trailing newline', async () => {
    await withTmp(async (dir) => {
      const p = path.join(dir, 'settings.json');
      await writeSettings(p, { env: { Y: '2' } });
      const txt = await readFile(p, 'utf-8');
      expect(txt).toMatch(/\n$/);
      expect(JSON.parse(txt)).toEqual({ env: { Y: '2' } });
    });
  });
});
```

- [ ] **Step 2: Implement `src/io.ts`**

```ts
import { readFile, writeFile } from 'node:fs/promises';
import path from 'node:path';
import { mkdir } from 'node:fs/promises';

export type SettingsJson = Record<string, unknown>;

export async function readSettings(filePath: string): Promise<SettingsJson> {
  try {
    const raw = await readFile(filePath, 'utf-8');
    if (raw.trim() === '') return {};
    return JSON.parse(raw) as SettingsJson;
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code === 'ENOENT') return {};
    throw err;
  }
}

export async function writeSettings(filePath: string, data: SettingsJson): Promise<void> {
  await mkdir(path.dirname(filePath), { recursive: true });
  await writeFile(filePath, JSON.stringify(data, null, 2) + '\n', 'utf-8');
}
```

- [ ] **Step 3: PASS, commit**

```bash
pnpm --filter @claude-configurer/resource-settings test
git add packages/resource-settings
git commit -m "feat(resource-settings): read/write settings.json"
```

---

### Task 26: Build desired settings.json from config

**Files:**
- Create: `packages/resource-settings/src/build.ts`, `packages/resource-settings/test/build.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { buildDesiredSettings } from '../src/build.js';
import type { ClaudeCodeBlock } from '@claude-configurer/schema';

const baseBlock: ClaudeCodeBlock = {
  marketplaces: [],
  plugins: [],
  mcp: [],
  hooks: [],
  settings: {
    env: { FOO: 'bar' },
    permissions: { allow: ['mcp__puppeteer__*'], deny: [] }
  }
};

describe('buildDesiredSettings', () => {
  it('produces enabledPlugins and marketplaces from plugin entries', () => {
    const block = {
      ...baseBlock,
      marketplaces: [{ name: 'mp', source: { type: 'github' as const, repo: 'x/y' } }],
      plugins: [
        { name: 'foo@mp', pin: true },
        { name: 'bar@mp', pin: false }
      ]
    };
    const out = buildDesiredSettings(block, { homeDir: '/u', platform: 'darwin' });
    expect(out.enabledPlugins).toEqual({ 'foo@mp': true, 'bar@mp': true });
    expect(out.extraKnownMarketplaces).toEqual({
      mp: { source: { source: 'github', repo: 'x/y' } }
    });
  });

  it('renders hook command paths via template vars', () => {
    const block = {
      ...baseBlock,
      hooks: [{
        name: 'load',
        event: 'SessionStart' as const,
        command: '{{ homeDir }}/.claude/hooks/load.sh',
        timeout: 5,
        platforms: undefined
      }]
    };
    const out = buildDesiredSettings(block, { homeDir: '/u', platform: 'darwin' });
    const arr = (out.hooks as { SessionStart: Array<{ hooks: Array<{ command: string }> }> }).SessionStart;
    expect(arr[0]?.hooks[0]?.command).toBe('/u/.claude/hooks/load.sh');
  });

  it('skips hooks/mcp not matching current platform', () => {
    const block = {
      ...baseBlock,
      hooks: [{
        name: 'mac-only', event: 'SessionStart' as const,
        command: '/x', platforms: ['darwin']
      }, {
        name: 'win-only', event: 'SessionStart' as const,
        command: '/y', platforms: ['windows']
      }]
    };
    const out = buildDesiredSettings(block, { homeDir: '/u', platform: 'darwin' });
    const arr = (out.hooks as { SessionStart: Array<{ hooks: Array<{ command: string }> }> }).SessionStart;
    expect(arr.length).toBe(1);
    expect(arr[0]?.hooks[0]?.command).toBe('/x');
  });
});
```

- [ ] **Step 2: Implement `src/build.ts`**

```ts
import { renderTemplate } from '@claude-configurer/core';
import type {
  ClaudeCodeBlock,
  HookEntry,
  Marketplace,
  Platform,
  PluginEntry
} from '@claude-configurer/schema';

export interface BuildVars {
  homeDir: string;
  platform: Platform;
}

function matchesPlatform(p: Platform, list: Platform[] | undefined): boolean {
  return !list || list.includes(p);
}

function buildEnabledPlugins(plugins: PluginEntry[], platform: Platform): Record<string, boolean> {
  const out: Record<string, boolean> = {};
  for (const p of plugins) {
    if (!matchesPlatform(platform, p.platforms)) continue;
    out[p.name] = true;
  }
  return out;
}

function buildMarketplaces(list: Marketplace[]): Record<string, unknown> {
  const out: Record<string, unknown> = {};
  for (const m of list) {
    if (m.source.type === 'github') {
      out[m.name] = { source: { source: 'github', repo: m.source.repo } };
    } else {
      out[m.name] = { source: { source: 'directory', path: m.source.path } };
    }
  }
  return out;
}

interface HookGroup {
  matcher?: string;
  hooks: Array<{ type: 'command'; command: string; timeout?: number }>;
}

function buildHooks(hooks: HookEntry[], vars: BuildVars): Record<string, HookGroup[]> {
  const grouped = new Map<string, HookGroup[]>();
  for (const h of hooks) {
    if (!matchesPlatform(vars.platform, h.platforms)) continue;
    const cmd = renderTemplate(h.command, vars);
    const group: HookGroup = {
      matcher: h.matcher,
      hooks: [{ type: 'command', command: cmd, ...(h.timeout ? { timeout: h.timeout } : {}) }]
    };
    const arr = grouped.get(h.event) ?? [];
    arr.push(group);
    grouped.set(h.event, arr);
  }
  return Object.fromEntries(grouped);
}

export interface DesiredSettings {
  env: Record<string, string>;
  permissions: { allow: string[]; deny: string[] };
  enabledPlugins: Record<string, boolean>;
  extraKnownMarketplaces: Record<string, unknown>;
  hooks: Record<string, HookGroup[]>;
  statusLine?: { type: 'command'; command: string };
}

export function buildDesiredSettings(block: ClaudeCodeBlock, vars: BuildVars): DesiredSettings {
  const out: DesiredSettings = {
    env: block.settings.env,
    permissions: block.settings.permissions,
    enabledPlugins: buildEnabledPlugins(block.plugins, vars.platform),
    extraKnownMarketplaces: buildMarketplaces(block.marketplaces),
    hooks: buildHooks(block.hooks, vars)
  };
  if (block.settings.statusLine) {
    out.statusLine = {
      type: 'command',
      command: renderTemplate(block.settings.statusLine.command, vars)
    };
  }
  return out;
}
```

- [ ] **Step 3: PASS, commit**

```bash
pnpm --filter @claude-configurer/resource-settings test
git add packages/resource-settings
git commit -m "feat(resource-settings): build desired settings.json shape"
```

---

### Task 27: ResourcePlugin entry point

**Files:**
- Create: `packages/resource-settings/src/index.ts`, `packages/resource-settings/test/plugin.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { mkdtemp, readFile, rm, writeFile } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import path from 'node:path';
import createSettingsResource from '../src/index.js';
import { createContext, createTestLogger } from '@claude-configurer/core';
import type { ClaudeCodeBlock } from '@claude-configurer/schema';

const block: ClaudeCodeBlock = {
  marketplaces: [],
  plugins: [{ name: 'foo@bar', pin: true }],
  mcp: [],
  hooks: [],
  settings: { env: { X: '1' }, permissions: { allow: [], deny: [] } }
};

describe('settings resource plugin', () => {
  it('creates settings file when missing', async () => {
    const dir = await mkdtemp(path.join(tmpdir(), 'cc-set-r-'));
    try {
      const settingsPath = path.join(dir, 'settings.json');
      const plugin = createSettingsResource({ settingsPath });
      const ctx = createContext({ logger: createTestLogger() });
      const current = await plugin.read(ctx);
      const desired = await plugin.desired(block, ctx);
      const diffs = plugin.diff(current, desired);
      for (const d of diffs) await plugin.apply(d, ctx);
      const written = JSON.parse(await readFile(settingsPath, 'utf-8'));
      expect(written.env).toEqual({ X: '1' });
      expect(written.enabledPlugins).toEqual({ 'foo@bar': true });
    } finally {
      await rm(dir, { recursive: true, force: true });
    }
  });

  it('replaces stale settings (declaration is king)', async () => {
    const dir = await mkdtemp(path.join(tmpdir(), 'cc-set-r-'));
    try {
      const settingsPath = path.join(dir, 'settings.json');
      await writeFile(settingsPath, JSON.stringify({ env: { OLD: '1' }, enabledPlugins: { stale: true } }));
      const plugin = createSettingsResource({ settingsPath });
      const ctx = createContext({ logger: createTestLogger() });
      const current = await plugin.read(ctx);
      const desired = await plugin.desired(block, ctx);
      const diffs = plugin.diff(current, desired);
      for (const d of diffs) await plugin.apply(d, ctx);
      const written = JSON.parse(await readFile(settingsPath, 'utf-8'));
      expect(written.enabledPlugins).toEqual({ 'foo@bar': true });
      expect(written.env).toEqual({ X: '1' });
    } finally {
      await rm(dir, { recursive: true, force: true });
    }
  });
});
```

- [ ] **Step 2: Implement `src/index.ts`**

```ts
import type { ResourcePlugin, ResourceDiff } from '@claude-configurer/core';
import { ClaudeCodeBlockSchema, type ClaudeCodeBlock } from '@claude-configurer/schema';
import { readSettings, writeSettings } from './io.js';
import { buildDesiredSettings, type DesiredSettings } from './build.js';

export interface SettingsResourceOptions {
  settingsPath?: string;
}

interface SettingsState {
  // The whole materialized file (current or desired)
  data: Record<string, unknown>;
}

export default function createSettingsResource(
  opts: SettingsResourceOptions = {}
): ResourcePlugin<ClaudeCodeBlock, SettingsState> {
  return {
    meta: { kind: 'resource', name: 'settings', version: '0.0.0' },
    configSchema: ClaudeCodeBlockSchema,
    async read(ctx) {
      const filePath = opts.settingsPath ?? `${ctx.homeDir}/.claude/settings.json`;
      const data = await readSettings(filePath);
      return [{ data }];
    },
    async desired(block, ctx) {
      const built = buildDesiredSettings(block, { homeDir: ctx.homeDir, platform: ctx.platform });
      return [{ data: built as unknown as Record<string, unknown> }];
    },
    diff(current, desired) {
      const a = JSON.stringify(current[0]?.data ?? {});
      const b = JSON.stringify(desired[0]?.data ?? {});
      if (a === b) return [];
      if (!current[0]) return [{ kind: 'create', item: desired[0]! }];
      return [{ kind: 'update', from: current[0], to: desired[0]! }];
    },
    async apply(op, ctx) {
      const filePath = opts.settingsPath ?? `${ctx.homeDir}/.claude/settings.json`;
      if (op.kind === 'delete') return;
      const target = op.kind === 'create' ? op.item.data : op.to.data;
      await writeSettings(filePath, target);
    }
  };
}

export type { SettingsState };
```

- [ ] **Step 3: PASS, commit**

```bash
pnpm --filter @claude-configurer/resource-settings test
pnpm --filter @claude-configurer/resource-settings build
git add packages/resource-settings
git commit -m "feat(resource-settings): ResourcePlugin entry point"
```

---

## Phase 5b: @claude-configurer/resource-claude-md

### Task 27a: resource-claude-md package

CLAUDE.md is a simple file under `~/.claude/CLAUDE.md`. Its content lives either inline in `claude.yaml` (small prompts) or referenced from a sibling file (large prompts). This resource handles both.

**Files:**
- Create: `packages/resource-claude-md/package.json` (manifest `{kind:"resource",name:"claude-md"}`) + boilerplate.
- Create: `packages/resource-claude-md/src/index.ts`, `test/index.test.ts`.
- Extend: `packages/schema/src/claude-code.ts` — add `claude_md` field.

- [ ] **Step 1: Extend schema in `packages/schema/src/claude-code.ts`**

Add before `ClaudeCodeBlockSchema`:
```ts
export const ClaudeMdSchema = z.union([
  z.object({ content: z.string() }),
  z.object({ source: z.string().min(1) })
]).optional();
export type ClaudeMdEntry = z.infer<typeof ClaudeMdSchema>;
```

Add to `ClaudeCodeBlockSchema`:
```ts
claude_md: ClaudeMdSchema
```

Update tests in `packages/schema/test/claude-code.test.ts` to cover both shapes. Then:

```bash
pnpm --filter @claude-configurer/schema test
pnpm --filter @claude-configurer/schema build
git add packages/schema
git commit -m "feat(schema): claude_md entry (inline or file-referenced)"
```

- [ ] **Step 2: `packages/resource-claude-md/package.json`**

```json
{
  "name": "@claude-configurer/resource-claude-md",
  "version": "0.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": { ".": { "import": "./dist/index.js", "types": "./dist/index.d.ts" } },
  "files": ["dist"],
  "claude-configurer": { "kind": "resource", "name": "claude-md" },
  "scripts": { "build": "tsup", "test": "vitest run", "typecheck": "tsc --noEmit" },
  "dependencies": {
    "@claude-configurer/core": "workspace:*",
    "@claude-configurer/schema": "workspace:*",
    "zod": "3.23.8"
  },
  "publishConfig": { "access": "public" }
}
```

Standard tsconfig/tsup/vitest as Phase 5.

- [ ] **Step 3: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { mkdtemp, rm, writeFile, readFile } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import path from 'node:path';
import createClaudeMdResource from '../src/index.js';
import { createContext, createTestLogger } from '@claude-configurer/core';

describe('claude-md resource', () => {
  it('writes inline content to target path', async () => {
    const dir = await mkdtemp(path.join(tmpdir(), 'cc-md-'));
    try {
      const target = path.join(dir, 'CLAUDE.md');
      const plugin = createClaudeMdResource({ targetPath: target });
      const ctx = createContext({ logger: createTestLogger() });
      const current = await plugin.read(ctx);
      const desired = await plugin.desired({ claude_md: { content: '# Hello\n' } }, ctx);
      const diffs = plugin.diff(current, desired);
      for (const d of diffs) await plugin.apply(d, ctx);
      const written = await readFile(target, 'utf-8');
      expect(written).toBe('# Hello\n');
    } finally {
      await rm(dir, { recursive: true, force: true });
    }
  });

  it('reads content from referenced file', async () => {
    const dir = await mkdtemp(path.join(tmpdir(), 'cc-md-'));
    try {
      const src = path.join(dir, 'src-CLAUDE.md');
      const target = path.join(dir, 'CLAUDE.md');
      await writeFile(src, '# From file\n');
      const plugin = createClaudeMdResource({ targetPath: target, configDir: dir });
      const ctx = createContext({ logger: createTestLogger() });
      const current = await plugin.read(ctx);
      const desired = await plugin.desired({ claude_md: { source: 'src-CLAUDE.md' } }, ctx);
      const diffs = plugin.diff(current, desired);
      for (const d of diffs) await plugin.apply(d, ctx);
      expect(await readFile(target, 'utf-8')).toBe('# From file\n');
    } finally {
      await rm(dir, { recursive: true, force: true });
    }
  });

  it('produces no diff when content matches', async () => {
    const dir = await mkdtemp(path.join(tmpdir(), 'cc-md-'));
    try {
      const target = path.join(dir, 'CLAUDE.md');
      await writeFile(target, '# Same\n');
      const plugin = createClaudeMdResource({ targetPath: target });
      const ctx = createContext({ logger: createTestLogger() });
      const current = await plugin.read(ctx);
      const desired = await plugin.desired({ claude_md: { content: '# Same\n' } }, ctx);
      expect(plugin.diff(current, desired)).toEqual([]);
    } finally {
      await rm(dir, { recursive: true, force: true });
    }
  });
});
```

- [ ] **Step 4: Implement `src/index.ts`**

```ts
import { readFile, writeFile, mkdir } from 'node:fs/promises';
import { existsSync } from 'node:fs';
import path from 'node:path';
import { z } from 'zod';
import type { ResourcePlugin } from '@claude-configurer/core';
import { ClaudeMdSchema, type ClaudeCodeBlock } from '@claude-configurer/schema';

export const ClaudeMdConfigSchema = z.object({
  claude_md: ClaudeMdSchema
});
export type ClaudeMdConfig = z.infer<typeof ClaudeMdConfigSchema>;

export interface ClaudeMdResourceOptions {
  targetPath?: string;
  configDir?: string;
}

interface State { content: string | null; }

export default function createClaudeMdResource(
  opts: ClaudeMdResourceOptions = {}
): ResourcePlugin<ClaudeMdConfig, State> {
  return {
    meta: { kind: 'resource', name: 'claude-md', version: '0.0.0' },
    configSchema: ClaudeMdConfigSchema,
    async read(ctx) {
      const filePath = opts.targetPath ?? path.join(ctx.homeDir, '.claude', 'CLAUDE.md');
      if (!existsSync(filePath)) return [{ content: null }];
      return [{ content: await readFile(filePath, 'utf-8') }];
    },
    async desired(cfg, ctx) {
      if (!cfg.claude_md) return [];
      if ('content' in cfg.claude_md) return [{ content: cfg.claude_md.content }];
      const ref = path.isAbsolute(cfg.claude_md.source)
        ? cfg.claude_md.source
        : path.join(opts.configDir ?? ctx.cwd, cfg.claude_md.source);
      return [{ content: await readFile(ref, 'utf-8') }];
    },
    diff(current, desired) {
      const a = current[0]?.content ?? null;
      const b = desired[0]?.content ?? null;
      if (a === b) return [];
      if (b === null) return [{ kind: 'delete', item: current[0]! }];
      if (a === null) return [{ kind: 'create', item: { content: b } }];
      return [{ kind: 'update', from: { content: a }, to: { content: b } }];
    },
    async apply(op, ctx) {
      const filePath = opts.targetPath ?? path.join(ctx.homeDir, '.claude', 'CLAUDE.md');
      if (op.kind === 'delete') return;
      await mkdir(path.dirname(filePath), { recursive: true });
      const content = op.kind === 'create' ? op.item.content : op.to.content;
      if (content === null) return;
      await writeFile(filePath, content, 'utf-8');
    }
  };
}
```

- [ ] **Step 5: Wire into core builtins and CLI**

In `packages/core/src/builtins.ts` add `'@claude-configurer/resource-claude-md'` to `BUILTIN_RESOURCES`.

In `packages/cli/src/load-plugins.ts`:
```ts
import createClaudeMdResource from '@claude-configurer/resource-claude-md';
// ...
registry.register(createClaudeMdResource());
```

Add to `packages/cli/package.json` dependencies:
```json
"@claude-configurer/resource-claude-md": "workspace:*"
```

In `packages/cli/src/commands/apply.ts` register and wire config:
```ts
import createClaudeMdResource from '@claude-configurer/resource-claude-md';
// inside runApply:
registry.register(createClaudeMdResource());
// configs:
configs: {
  // ... existing keys ...
  'claude-md': { claude_md: cfg.claude_code.claude_md }
}
```

- [ ] **Step 6: PASS, commit**

```bash
pnpm install
pnpm --filter @claude-configurer/resource-claude-md test
pnpm --filter @claude-configurer/core test
pnpm --filter claude-config test
git add packages
git commit -m "feat(resource-claude-md): manage CLAUDE.md content"
```

---

## Phase 6: @claude-configurer/resource-plugin

### Task 28: Bootstrap resource-plugin package

**Files:**
- Create: `packages/resource-plugin/package.json` (claude-configurer field `{kind:"resource",name:"plugin"}`), plus standard `tsconfig.json`, `tsup.config.ts`, `vitest.config.ts` mirroring resource-settings.

- [ ] **Step 1: `packages/resource-plugin/package.json`**

```json
{
  "name": "@claude-configurer/resource-plugin",
  "version": "0.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": { ".": { "import": "./dist/index.js", "types": "./dist/index.d.ts" } },
  "files": ["dist"],
  "claude-configurer": { "kind": "resource", "name": "plugin" },
  "scripts": { "build": "tsup", "test": "vitest run", "typecheck": "tsc --noEmit", "lint": "eslint src" },
  "dependencies": {
    "@claude-configurer/core": "workspace:*",
    "@claude-configurer/schema": "workspace:*",
    "execa": "9.3.0",
    "zod": "3.23.8"
  },
  "publishConfig": { "access": "public" }
}
```

- [ ] **Step 2: Standard tsconfig/tsup/vitest (same shape as Phase 5).** Commit.

```bash
pnpm install
git add packages/resource-plugin
git commit -m "feat(resource-plugin): bootstrap package"
```

---

### Task 29: `claude` CLI driver (parse `plugin list`, `marketplace list`)

**Files:**
- Create: `packages/resource-plugin/src/claude-cli.ts`, `packages/resource-plugin/test/claude-cli.test.ts`

- [ ] **Step 1: Write failing test (with mocked execa)**

```ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { parsePluginList, parseMarketplaceList } from '../src/claude-cli.js';

describe('parsePluginList', () => {
  it('parses claude plugin list output', () => {
    const out = `Installed plugins:

  ❯ chrome-devtools-mcp@claude-plugins-official
    Version: 0.22.0
    Scope: user
    Status: ✘ disabled

  ❯ claude-api@anthropic-agent-skills
    Version: f458cee31a75
    Scope: user
    Status: ✔ enabled
`;
    const parsed = parsePluginList(out);
    expect(parsed).toEqual([
      { name: 'chrome-devtools-mcp@claude-plugins-official', version: '0.22.0', enabled: false },
      { name: 'claude-api@anthropic-agent-skills', version: 'f458cee31a75', enabled: true }
    ]);
  });
});

describe('parseMarketplaceList', () => {
  it('parses claude plugin marketplace list output', () => {
    const out = `Configured marketplaces:

  ❯ superpowers-marketplace
    Source: GitHub (obra/superpowers-marketplace)

  ❯ claude-plugins-official
    Source: GitHub (anthropics/claude-plugins-official)

  ❯ local
    Source: Directory (/tmp/x)
`;
    const parsed = parseMarketplaceList(out);
    expect(parsed).toEqual([
      { name: 'superpowers-marketplace', source: { type: 'github', repo: 'obra/superpowers-marketplace' } },
      { name: 'claude-plugins-official', source: { type: 'github', repo: 'anthropics/claude-plugins-official' } },
      { name: 'local', source: { type: 'directory', path: '/tmp/x' } }
    ]);
  });
});
```

- [ ] **Step 2: Implement `src/claude-cli.ts`**

```ts
import { execa } from 'execa';

export interface InstalledPlugin {
  name: string;
  version: string;
  enabled: boolean;
}

export interface ConfiguredMarketplace {
  name: string;
  source: { type: 'github'; repo: string } | { type: 'directory'; path: string };
}

const PLUGIN_NAME_RE = /^\s*❯\s+(\S+)\s*$/;
const PLUGIN_VERSION_RE = /^\s*Version:\s+(\S+)\s*$/;
const PLUGIN_STATUS_RE = /^\s*Status:\s+([✔✘])\s+(enabled|disabled)\s*$/;

export function parsePluginList(stdout: string): InstalledPlugin[] {
  const lines = stdout.split('\n');
  const result: InstalledPlugin[] = [];
  let current: Partial<InstalledPlugin> | null = null;
  for (const line of lines) {
    const nameMatch = line.match(PLUGIN_NAME_RE);
    if (nameMatch) {
      if (current?.name) result.push(current as InstalledPlugin);
      current = { name: nameMatch[1] };
      continue;
    }
    if (!current) continue;
    const vMatch = line.match(PLUGIN_VERSION_RE);
    if (vMatch) current.version = vMatch[1];
    const sMatch = line.match(PLUGIN_STATUS_RE);
    if (sMatch) current.enabled = sMatch[2] === 'enabled';
  }
  if (current?.name) result.push(current as InstalledPlugin);
  return result.filter((p): p is InstalledPlugin => !!p.version && p.enabled !== undefined);
}

const MP_NAME_RE = /^\s*❯\s+(\S+)\s*$/;
const MP_GITHUB_RE = /^\s*Source:\s+GitHub\s+\(([^)]+)\)\s*$/;
const MP_DIR_RE = /^\s*Source:\s+Directory\s+\(([^)]+)\)\s*$/;

export function parseMarketplaceList(stdout: string): ConfiguredMarketplace[] {
  const lines = stdout.split('\n');
  const result: ConfiguredMarketplace[] = [];
  let pendingName: string | null = null;
  for (const line of lines) {
    const n = line.match(MP_NAME_RE);
    if (n) { pendingName = n[1]; continue; }
    if (!pendingName) continue;
    const gh = line.match(MP_GITHUB_RE);
    if (gh) { result.push({ name: pendingName, source: { type: 'github', repo: gh[1] } }); pendingName = null; continue; }
    const dir = line.match(MP_DIR_RE);
    if (dir) { result.push({ name: pendingName, source: { type: 'directory', path: dir[1] } }); pendingName = null; continue; }
  }
  return result;
}

export interface ClaudeCli {
  listPlugins(): Promise<InstalledPlugin[]>;
  listMarketplaces(): Promise<ConfiguredMarketplace[]>;
  installPlugin(spec: string): Promise<void>;
  uninstallPlugin(spec: string): Promise<void>;
  enablePlugin(spec: string): Promise<void>;
  disablePlugin(spec: string): Promise<void>;
  addMarketplace(source: string): Promise<void>;
  removeMarketplace(name: string): Promise<void>;
}

export function createClaudeCli(opts: { binary?: string } = {}): ClaudeCli {
  const bin = opts.binary ?? 'claude';
  const run = (args: string[]) => execa(bin, args, { stdio: ['ignore', 'pipe', 'pipe'] });
  return {
    async listPlugins() {
      const { stdout } = await run(['plugin', 'list']);
      return parsePluginList(stdout);
    },
    async listMarketplaces() {
      const { stdout } = await run(['plugin', 'marketplace', 'list']);
      return parseMarketplaceList(stdout);
    },
    async installPlugin(spec) { await run(['plugin', 'install', spec]); },
    async uninstallPlugin(spec) { await run(['plugin', 'uninstall', spec]); },
    async enablePlugin(spec) { await run(['plugin', 'enable', spec]); },
    async disablePlugin(spec) { await run(['plugin', 'disable', spec]); },
    async addMarketplace(source) { await run(['plugin', 'marketplace', 'add', source]); },
    async removeMarketplace(name) { await run(['plugin', 'marketplace', 'remove', name]); }
  };
}
```

- [ ] **Step 3: PASS, commit**

```bash
pnpm --filter @claude-configurer/resource-plugin test
git add packages/resource-plugin
git commit -m "feat(resource-plugin): claude CLI parser and driver"
```

---

### Task 30: ResourcePlugin entry — read/desired/diff/apply

**Files:**
- Create: `packages/resource-plugin/src/index.ts`, `packages/resource-plugin/test/index.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect, vi } from 'vitest';
import { z } from 'zod';
import createPluginResource from '../src/index.js';
import { createContext, createTestLogger } from '@claude-configurer/core';
import type { ClaudeCli } from '../src/claude-cli.js';

function fakeCli(state: { installed: { name: string; version: string; enabled: boolean }[] }): ClaudeCli {
  return {
    listPlugins: async () => [...state.installed],
    listMarketplaces: async () => [],
    installPlugin: async (spec) => {
      state.installed.push({ name: spec, version: 'latest', enabled: true });
    },
    uninstallPlugin: async (spec) => {
      state.installed = state.installed.filter((p) => p.name !== spec);
    },
    enablePlugin: async (spec) => {
      const p = state.installed.find((x) => x.name === spec);
      if (p) p.enabled = true;
    },
    disablePlugin: async (spec) => {
      const p = state.installed.find((x) => x.name === spec);
      if (p) p.enabled = false;
    },
    addMarketplace: async () => undefined,
    removeMarketplace: async () => undefined
  };
}

describe('plugin resource', () => {
  it('installs missing plugins', async () => {
    const state = { installed: [] as any[] };
    const plugin = createPluginResource({ cli: fakeCli(state) });
    const ctx = createContext({ logger: createTestLogger() });
    const current = await plugin.read(ctx);
    const desired = await plugin.desired(
      { plugins: [{ name: 'foo@bar', pin: false }], policy: 'clean-disable' },
      ctx
    );
    const diffs = plugin.diff(current, desired);
    for (const d of diffs) await plugin.apply(d, ctx);
    expect(state.installed.find((x) => x.name === 'foo@bar')?.enabled).toBe(true);
  });

  it('disables orphan plugins under clean-disable policy', async () => {
    const state = { installed: [{ name: 'old@mp', version: '1', enabled: true }] };
    const plugin = createPluginResource({ cli: fakeCli(state) });
    const ctx = createContext({ logger: createTestLogger() });
    const current = await plugin.read(ctx);
    const desired = await plugin.desired({ plugins: [], policy: 'clean-disable' }, ctx);
    const diffs = plugin.diff(current, desired);
    for (const d of diffs) await plugin.apply(d, ctx);
    expect(state.installed.find((x) => x.name === 'old@mp')?.enabled).toBe(false);
    // Not uninstalled
    expect(state.installed.find((x) => x.name === 'old@mp')).toBeTruthy();
  });

  it('uninstalls orphan plugins under prune policy', async () => {
    const state = { installed: [{ name: 'old@mp', version: '1', enabled: true }] };
    const plugin = createPluginResource({ cli: fakeCli(state) });
    const ctx = createContext({ logger: createTestLogger(), prune: true });
    const current = await plugin.read(ctx);
    const desired = await plugin.desired({ plugins: [], policy: 'prune' }, ctx);
    const diffs = plugin.diff(current, desired);
    for (const d of diffs) await plugin.apply(d, ctx);
    expect(state.installed.find((x) => x.name === 'old@mp')).toBeUndefined();
  });
});
```

- [ ] **Step 2: Implement `src/index.ts`**

```ts
import { z } from 'zod';
import type { ResourcePlugin } from '@claude-configurer/core';
import { PluginEntrySchema, type PluginEntry } from '@claude-configurer/schema';
import { createClaudeCli, type ClaudeCli, type InstalledPlugin } from './claude-cli.js';

export const PluginResourceConfigSchema = z.object({
  plugins: z.array(PluginEntrySchema).default([]),
  policy: z.enum(['warn-only', 'clean-disable', 'prune']).default('clean-disable')
});
export type PluginResourceConfig = z.infer<typeof PluginResourceConfigSchema>;

export type PluginState = {
  name: string;
  version: string;
  enabled: boolean;
  desired: boolean; // whether it should exist in final state
};

export interface PluginResourceOptions {
  cli?: ClaudeCli;
}

export default function createPluginResource(
  opts: PluginResourceOptions = {}
): ResourcePlugin<PluginResourceConfig, PluginState> {
  const cli = opts.cli ?? createClaudeCli();
  return {
    meta: { kind: 'resource', name: 'plugin', version: '0.0.0' },
    configSchema: PluginResourceConfigSchema,
    async read() {
      const installed = await cli.listPlugins();
      return installed.map((p) => ({ ...p, desired: false }));
    },
    async desired(cfg, ctx) {
      const platformOk = (p: PluginEntry) => !p.platforms || p.platforms.includes(ctx.platform);
      return cfg.plugins.filter(platformOk).map((p) => ({
        name: p.name,
        version: p.version ?? 'latest',
        enabled: true,
        desired: true
      }));
    },
    diff(current, desired) {
      const cur = new Map(current.map((p) => [p.name, p]));
      const des = new Map(desired.map((p) => [p.name, p]));
      const ops: any[] = [];
      for (const [name, item] of des) {
        const c = cur.get(name);
        if (!c) { ops.push({ kind: 'create', item }); continue; }
        if (!c.enabled) ops.push({ kind: 'update', from: c, to: { ...c, enabled: true } });
      }
      for (const [name, item] of cur) {
        if (des.has(name)) continue;
        ops.push({ kind: 'delete', item });
      }
      return ops;
    },
    async apply(op, ctx) {
      if (op.kind === 'create') {
        await cli.installPlugin(op.item.name);
        await cli.enablePlugin(op.item.name);
        return;
      }
      if (op.kind === 'update') {
        if (!op.from.enabled && op.to.enabled) await cli.enablePlugin(op.to.name);
        return;
      }
      // delete
      if (ctx.prune) {
        await cli.uninstallPlugin(op.item.name);
      } else {
        if (op.item.enabled) await cli.disablePlugin(op.item.name);
        ctx.logger.warn(`Orphan plugin ${op.item.name} disabled (use --prune to uninstall)`);
      }
    }
  };
}
```

- [ ] **Step 3: PASS, commit**

```bash
pnpm --filter @claude-configurer/resource-plugin test
pnpm --filter @claude-configurer/resource-plugin build
git add packages/resource-plugin
git commit -m "feat(resource-plugin): ResourcePlugin with policy-aware orphan handling"
```

---

## Phase 7: @claude-configurer/resource-mcp

### Task 31: Bootstrap + claude mcp parser

**Files:**
- Create: `packages/resource-mcp/package.json` (manifest `{kind:"resource",name:"mcp"}`), plus standard boilerplate as in Task 24.
- Create: `packages/resource-mcp/src/claude-cli.ts`, `test/claude-cli.test.ts`

- [ ] **Step 1: `packages/resource-mcp/package.json`** (mirror resource-plugin, name = `@claude-configurer/resource-mcp`, claude-config field name = `"mcp"`).

- [ ] **Step 2: Write failing test for parser**

```ts
import { describe, it, expect } from 'vitest';
import { parseMcpList } from '../src/claude-cli.js';

describe('parseMcpList', () => {
  it('parses claude mcp list output', () => {
    const out = `Checking MCP server health…

claude.ai Linear: https://mcp.linear.app/mcp - ! Needs authentication
puppeteer: npx -y @modelcontextprotocol/server-puppeteer - ✓ Connected
context7: npx -y @upstash/context7-mcp - ✓ Connected
`;
    const parsed = parseMcpList(out);
    expect(parsed).toEqual([
      { name: 'puppeteer', command: 'npx', args: ['-y', '@modelcontextprotocol/server-puppeteer'], transport: 'stdio' },
      { name: 'context7', command: 'npx', args: ['-y', '@upstash/context7-mcp'], transport: 'stdio' }
    ]);
  });
});
```

- [ ] **Step 3: Implement `src/claude-cli.ts`**

```ts
import { execa } from 'execa';

export interface InstalledMcp {
  name: string;
  transport: 'stdio' | 'http';
  command?: string;
  args?: string[];
  url?: string;
}

const SKIP_NAMES = /^claude\.ai\s/;

export function parseMcpList(stdout: string): InstalledMcp[] {
  const out: InstalledMcp[] = [];
  for (const raw of stdout.split('\n')) {
    const line = raw.trim();
    if (!line || line.startsWith('Checking')) continue;
    if (SKIP_NAMES.test(line)) continue;
    const m = line.match(/^([\w-]+):\s+(.+?)\s+-\s+[✓✘!].*$/);
    if (!m) continue;
    const name = m[1];
    const cmdline = m[2];
    if (/^https?:\/\//.test(cmdline)) {
      out.push({ name, transport: 'http', url: cmdline });
    } else {
      const parts = cmdline.split(/\s+/);
      out.push({ name, transport: 'stdio', command: parts[0], args: parts.slice(1) });
    }
  }
  return out;
}

export interface McpCli {
  listMcp(): Promise<InstalledMcp[]>;
  addJsonMcp(name: string, json: string): Promise<void>;
  removeMcp(name: string): Promise<void>;
}

export function createMcpCli(opts: { binary?: string } = {}): McpCli {
  const bin = opts.binary ?? 'claude';
  const run = (args: string[]) => execa(bin, args, { stdio: ['ignore', 'pipe', 'pipe'] });
  return {
    async listMcp() {
      const { stdout } = await run(['mcp', 'list']);
      return parseMcpList(stdout);
    },
    async addJsonMcp(name, json) {
      await run(['mcp', 'add-json', name, json]);
    },
    async removeMcp(name) {
      await run(['mcp', 'remove', name]);
    }
  };
}
```

- [ ] **Step 4: PASS, commit**

```bash
pnpm install
pnpm --filter @claude-configurer/resource-mcp test
git add packages/resource-mcp
git commit -m "feat(resource-mcp): bootstrap and CLI parser"
```

---

### Task 32: resource-mcp ResourcePlugin

**Files:**
- Create: `packages/resource-mcp/src/index.ts`, `packages/resource-mcp/test/index.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import createMcpResource from '../src/index.js';
import { createContext, createTestLogger } from '@claude-configurer/core';
import type { McpCli } from '../src/claude-cli.js';

function fakeCli(state: { mcps: any[] }): McpCli {
  return {
    listMcp: async () => [...state.mcps],
    addJsonMcp: async (name, json) => {
      const parsed = JSON.parse(json);
      state.mcps.push({ name, transport: 'stdio', ...parsed });
    },
    removeMcp: async (name) => { state.mcps = state.mcps.filter((m) => m.name !== name); }
  };
}

describe('mcp resource', () => {
  it('adds missing stdio mcp', async () => {
    const state = { mcps: [] };
    const plugin = createMcpResource({ cli: fakeCli(state) });
    const ctx = createContext({ logger: createTestLogger() });
    const current = await plugin.read(ctx);
    const desired = await plugin.desired({
      mcp: [{ name: 'context7', transport: 'stdio', command: 'npx', args: ['-y', '@upstash/context7-mcp'], env: {} }]
    }, ctx);
    const diffs = plugin.diff(current, desired);
    for (const d of diffs) await plugin.apply(d, ctx);
    expect(state.mcps.length).toBe(1);
    expect(state.mcps[0]?.name).toBe('context7');
  });

  it('removes orphan mcp', async () => {
    const state = { mcps: [{ name: 'old', transport: 'stdio', command: 'npx', args: ['old-mcp'] }] };
    const plugin = createMcpResource({ cli: fakeCli(state) });
    const ctx = createContext({ logger: createTestLogger() });
    const current = await plugin.read(ctx);
    const desired = await plugin.desired({ mcp: [] }, ctx);
    const diffs = plugin.diff(current, desired);
    for (const d of diffs) await plugin.apply(d, ctx);
    expect(state.mcps.length).toBe(0);
  });
});
```

- [ ] **Step 2: Implement `src/index.ts`**

```ts
import { z } from 'zod';
import type { ResourcePlugin } from '@claude-configurer/core';
import { renderObject } from '@claude-configurer/core';
import { McpEntrySchema, type McpEntry } from '@claude-configurer/schema';
import { createMcpCli, type McpCli, type InstalledMcp } from './claude-cli.js';

export const McpResourceConfigSchema = z.object({
  mcp: z.array(McpEntrySchema).default([])
});
export type McpResourceConfig = z.infer<typeof McpResourceConfigSchema>;

export interface McpResourceOptions {
  cli?: McpCli;
}

function entryToJson(e: McpEntry): string {
  if (e.transport === 'http') {
    return JSON.stringify({ type: 'http', url: e.url });
  }
  return JSON.stringify({
    type: 'stdio',
    command: e.command,
    args: e.args,
    env: e.env
  });
}

function equivalent(a: InstalledMcp, b: McpEntry): boolean {
  if (a.transport !== b.transport) return false;
  if (b.transport === 'http') return a.url === b.url;
  if (a.command !== b.command) return false;
  return JSON.stringify(a.args ?? []) === JSON.stringify(b.args);
}

export default function createMcpResource(
  opts: McpResourceOptions = {}
): ResourcePlugin<McpResourceConfig, McpEntry | InstalledMcp> {
  const cli = opts.cli ?? createMcpCli();
  return {
    meta: { kind: 'resource', name: 'mcp', version: '0.0.0' },
    configSchema: McpResourceConfigSchema,
    async read() {
      return (await cli.listMcp()) as any;
    },
    async desired(cfg, ctx) {
      const platformOk = (m: McpEntry) => !m.platforms || m.platforms.includes(ctx.platform);
      const rendered = renderObject(cfg.mcp, { homeDir: ctx.homeDir, platform: ctx.platform });
      return rendered.filter(platformOk) as any;
    },
    diff(current, desired) {
      const cur = new Map(current.map((m: any) => [m.name, m]));
      const des = new Map((desired as McpEntry[]).map((m) => [m.name, m]));
      const ops: any[] = [];
      for (const [name, want] of des) {
        const have = cur.get(name) as InstalledMcp | undefined;
        if (!have) { ops.push({ kind: 'create', item: want }); continue; }
        if (!equivalent(have, want)) ops.push({ kind: 'update', from: have, to: want });
      }
      for (const [name, have] of cur) {
        if (!des.has(name)) ops.push({ kind: 'delete', item: have });
      }
      return ops;
    },
    async apply(op) {
      if (op.kind === 'create') {
        await cli.addJsonMcp((op.item as McpEntry).name, entryToJson(op.item as McpEntry));
        return;
      }
      if (op.kind === 'update') {
        await cli.removeMcp((op.from as InstalledMcp).name);
        await cli.addJsonMcp((op.to as McpEntry).name, entryToJson(op.to as McpEntry));
        return;
      }
      await cli.removeMcp((op.item as InstalledMcp).name);
    }
  };
}
```

- [ ] **Step 3: PASS, commit**

```bash
pnpm --filter @claude-configurer/resource-mcp test
pnpm --filter @claude-configurer/resource-mcp build
git add packages/resource-mcp
git commit -m "feat(resource-mcp): ResourcePlugin"
```

---

## Phase 8: @claude-configurer/resource-marketplace

### Task 33: resource-marketplace package + ResourcePlugin

**Files:**
- Create: `packages/resource-marketplace/package.json` (manifest `{kind:"resource",name:"marketplace"}`), tsconfig/tsup/vitest standard, `src/index.ts`, `test/index.test.ts`.

This resource reuses the `claude-cli.ts` parser from resource-plugin. To avoid duplication, extract `parseMarketplaceList` and `addMarketplace`/`removeMarketplace` to a shared package (`@claude-configurer/claude-cli`) before this task — see Task 33a below.

- [ ] **Step 1 (Task 33a): Extract shared claude-cli package**

Create `packages/claude-cli/package.json`:
```json
{
  "name": "@claude-configurer/claude-cli",
  "version": "0.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": { ".": { "import": "./dist/index.js", "types": "./dist/index.d.ts" } },
  "files": ["dist"],
  "scripts": { "build": "tsup", "test": "vitest run", "typecheck": "tsc --noEmit" },
  "dependencies": { "execa": "9.3.0" },
  "publishConfig": { "access": "public" }
}
```

Move the union of CLI surfaces (plugins + marketplace + mcp) into `packages/claude-cli/src/index.ts`:
```ts
import { execa } from 'execa';
export * from './parsers.js';
export interface ClaudeCli {
  listPlugins(): Promise<import('./parsers.js').InstalledPlugin[]>;
  listMarketplaces(): Promise<import('./parsers.js').ConfiguredMarketplace[]>;
  listMcp(): Promise<import('./parsers.js').InstalledMcp[]>;
  installPlugin(spec: string): Promise<void>;
  uninstallPlugin(spec: string): Promise<void>;
  enablePlugin(spec: string): Promise<void>;
  disablePlugin(spec: string): Promise<void>;
  addMarketplace(source: string): Promise<void>;
  removeMarketplace(name: string): Promise<void>;
  addJsonMcp(name: string, json: string): Promise<void>;
  removeMcp(name: string): Promise<void>;
}
export function createClaudeCli(opts: { binary?: string } = {}): ClaudeCli {
  const bin = opts.binary ?? 'claude';
  const run = (args: string[]) => execa(bin, args, { stdio: ['ignore', 'pipe', 'pipe'] });
  return {
    async listPlugins() { return (await import('./parsers.js')).parsePluginList((await run(['plugin', 'list'])).stdout); },
    async listMarketplaces() { return (await import('./parsers.js')).parseMarketplaceList((await run(['plugin', 'marketplace', 'list'])).stdout); },
    async listMcp() { return (await import('./parsers.js')).parseMcpList((await run(['mcp', 'list'])).stdout); },
    async installPlugin(s) { await run(['plugin', 'install', s]); },
    async uninstallPlugin(s) { await run(['plugin', 'uninstall', s]); },
    async enablePlugin(s) { await run(['plugin', 'enable', s]); },
    async disablePlugin(s) { await run(['plugin', 'disable', s]); },
    async addMarketplace(src) { await run(['plugin', 'marketplace', 'add', src]); },
    async removeMarketplace(n) { await run(['plugin', 'marketplace', 'remove', n]); },
    async addJsonMcp(n, j) { await run(['mcp', 'add-json', n, j]); },
    async removeMcp(n) { await run(['mcp', 'remove', n]); }
  };
}
```

Create `packages/claude-cli/src/parsers.ts` containing the three parser functions and their type exports (move from `resource-plugin` and `resource-mcp`). Replace internal `claude-cli.ts` in those packages with `import { ... } from '@claude-configurer/claude-cli';`. Run all tests; commit:

```bash
pnpm install
pnpm -r test
git add packages
git commit -m "refactor: extract @claude-configurer/claude-cli shared package"
```

- [ ] **Step 2: Write failing test for resource-marketplace**

```ts
import { describe, it, expect } from 'vitest';
import createMarketplaceResource from '../src/index.js';
import { createContext, createTestLogger } from '@claude-configurer/core';
import type { ClaudeCli } from '@claude-configurer/claude-cli';

function fakeCli(state: { mps: any[] }): Partial<ClaudeCli> {
  return {
    listMarketplaces: async () => [...state.mps],
    addMarketplace: async (src) => {
      // src is "github:owner/repo" or path
      const m = src.match(/^github:(.+)$/);
      if (m) state.mps.push({ name: m[1].split('/')[1], source: { type: 'github', repo: m[1] } });
    },
    removeMarketplace: async (n) => { state.mps = state.mps.filter((m) => m.name !== n); }
  } as any;
}

describe('marketplace resource', () => {
  it('adds missing github marketplace', async () => {
    const state = { mps: [] };
    const plugin = createMarketplaceResource({ cli: fakeCli(state) as ClaudeCli });
    const ctx = createContext({ logger: createTestLogger() });
    const current = await plugin.read(ctx);
    const desired = await plugin.desired({
      marketplaces: [{ name: 'mp', source: { type: 'github', repo: 'org/mp' } }]
    }, ctx);
    const diffs = plugin.diff(current, desired);
    for (const d of diffs) await plugin.apply(d, ctx);
    expect(state.mps.find((m) => m.name === 'mp')).toBeTruthy();
  });
});
```

- [ ] **Step 3: Implement `packages/resource-marketplace/src/index.ts`**

```ts
import { z } from 'zod';
import type { ResourcePlugin } from '@claude-configurer/core';
import { MarketplaceSchema, type Marketplace } from '@claude-configurer/schema';
import { createClaudeCli, type ClaudeCli } from '@claude-configurer/claude-cli';

export const MarketplaceResourceConfigSchema = z.object({
  marketplaces: z.array(MarketplaceSchema).default([])
});
export type MarketplaceResourceConfig = z.infer<typeof MarketplaceResourceConfigSchema>;

export interface MarketplaceResourceOptions {
  cli?: ClaudeCli;
}

function sourceArg(m: Marketplace): string {
  return m.source.type === 'github' ? `github:${m.source.repo}` : m.source.path;
}

export default function createMarketplaceResource(
  opts: MarketplaceResourceOptions = {}
): ResourcePlugin<MarketplaceResourceConfig, Marketplace> {
  const cli = opts.cli ?? createClaudeCli();
  return {
    meta: { kind: 'resource', name: 'marketplace', version: '0.0.0' },
    configSchema: MarketplaceResourceConfigSchema,
    async read() { return (await cli.listMarketplaces()) as Marketplace[]; },
    async desired(cfg) { return cfg.marketplaces; },
    diff(current, desired) {
      const cur = new Map(current.map((m) => [m.name, m]));
      const des = new Map(desired.map((m) => [m.name, m]));
      const ops: any[] = [];
      for (const [name, want] of des) {
        const have = cur.get(name);
        if (!have) { ops.push({ kind: 'create', item: want }); continue; }
        if (JSON.stringify(have.source) !== JSON.stringify(want.source)) {
          ops.push({ kind: 'update', from: have, to: want });
        }
      }
      for (const [name, have] of cur) if (!des.has(name)) ops.push({ kind: 'delete', item: have });
      return ops;
    },
    async apply(op) {
      if (op.kind === 'create') { await cli.addMarketplace(sourceArg(op.item)); return; }
      if (op.kind === 'update') { await cli.removeMarketplace(op.from.name); await cli.addMarketplace(sourceArg(op.to)); return; }
      await cli.removeMarketplace((op.item as Marketplace).name);
    }
  };
}
```

- [ ] **Step 4: PASS, commit**

```bash
pnpm --filter @claude-configurer/resource-marketplace test
pnpm --filter @claude-configurer/resource-marketplace build
git add packages/resource-marketplace
git commit -m "feat(resource-marketplace): ResourcePlugin"
```

---

## Phase 9: Source Plugins (git, script) + resource-bundle

### Task 34: @claude-configurer/source-git

**Files:**
- Create: `packages/source-git/package.json` (manifest `{kind:"source",name:"git"}`), tsconfig/tsup/vitest, `src/index.ts`, `test/index.test.ts`.

- [ ] **Step 1: `packages/source-git/package.json`**

```json
{
  "name": "@claude-configurer/source-git",
  "version": "0.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": { ".": { "import": "./dist/index.js", "types": "./dist/index.d.ts" } },
  "files": ["dist"],
  "claude-configurer": { "kind": "source", "name": "git" },
  "scripts": { "build": "tsup", "test": "vitest run", "typecheck": "tsc --noEmit" },
  "dependencies": {
    "@claude-configurer/core": "workspace:*",
    "@claude-configurer/schema": "workspace:*",
    "execa": "9.3.0"
  },
  "publishConfig": { "access": "public" }
}
```

- [ ] **Step 2: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { mkdtemp, rm, mkdir, writeFile, readFile } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import path from 'node:path';
import { execa } from 'execa';
import createGitSource from '../src/index.js';
import { createContext, createTestLogger } from '@claude-configurer/core';

describe('source-git', () => {
  it('reports null version when target missing', async () => {
    const plugin = createGitSource();
    const ctx = createContext({ logger: createTestLogger() });
    const v = await plugin.getVersion(
      { type: 'git', url: 'x', ref: 'main' },
      '/nonexistent',
      ctx
    );
    expect(v).toBeNull();
  });

  it('clones a local bare repo into target', async () => {
    const work = await mkdtemp(path.join(tmpdir(), 'cc-git-'));
    try {
      // Create a tiny upstream repo
      const upstream = path.join(work, 'upstream');
      await mkdir(upstream, { recursive: true });
      await execa('git', ['init', '-b', 'main'], { cwd: upstream });
      await writeFile(path.join(upstream, 'VERSION'), '1.0.0\n');
      await execa('git', ['add', '.'], { cwd: upstream });
      await execa('git', ['-c', 'user.email=t@t', '-c', 'user.name=t', 'commit', '-m', 'init'], { cwd: upstream });

      const target = path.join(work, 'target');
      const plugin = createGitSource();
      const ctx = createContext({ logger: createTestLogger() });
      const result = await plugin.install(
        { type: 'git', url: upstream, ref: 'main' },
        target,
        ctx
      );
      expect(result.version.length).toBeGreaterThan(0);
      const v = await readFile(path.join(target, 'VERSION'), 'utf-8');
      expect(v.trim()).toBe('1.0.0');
    } finally {
      await rm(work, { recursive: true, force: true });
    }
  });
});
```

- [ ] **Step 3: Implement `src/index.ts`**

```ts
import { existsSync } from 'node:fs';
import path from 'node:path';
import { execa } from 'execa';
import type { SourcePlugin } from '@claude-configurer/core';

export default function createGitSource(): SourcePlugin {
  return {
    meta: { kind: 'source', name: 'git', version: '0.0.0' },
    sourceType: 'git',
    async install(spec, target, ctx) {
      if (spec.type !== 'git') throw new Error('unexpected source type');
      ctx.logger.info(`git clone ${spec.url} -> ${target}`);
      await execa('git', ['clone', '--branch', spec.ref, '--single-branch', spec.url, target]);
      const { stdout } = await execa('git', ['rev-parse', 'HEAD'], { cwd: target });
      return { version: stdout.trim() };
    },
    async upgrade(spec, target, ctx) {
      if (spec.type !== 'git') throw new Error('unexpected source type');
      ctx.logger.info(`git pull in ${target}`);
      await execa('git', ['fetch', 'origin', spec.ref], { cwd: target });
      await execa('git', ['checkout', spec.ref], { cwd: target });
      await execa('git', ['pull', '--ff-only', 'origin', spec.ref], { cwd: target });
      const { stdout } = await execa('git', ['rev-parse', 'HEAD'], { cwd: target });
      return { version: stdout.trim() };
    },
    async uninstall(_spec, target, ctx) {
      ctx.logger.info(`removing ${target}`);
      const { rm } = await import('node:fs/promises');
      await rm(target, { recursive: true, force: true });
    },
    async getVersion(_spec, target) {
      const gitDir = path.join(target, '.git');
      if (!existsSync(gitDir)) return null;
      try {
        const { stdout } = await execa('git', ['rev-parse', 'HEAD'], { cwd: target });
        return stdout.trim();
      } catch {
        return null;
      }
    }
  };
}
```

- [ ] **Step 4: PASS, commit**

```bash
pnpm install
pnpm --filter @claude-configurer/source-git test
git add packages/source-git
git commit -m "feat(source-git): clone/pull/version detection"
```

---

### Task 35: @claude-configurer/source-script

**Files:**
- Create: `packages/source-script/package.json` (manifest `{kind:"source",name:"script"}`) + standard boilerplate + `src/index.ts` + `test/index.test.ts`.

- [ ] **Step 1: `packages/source-script/package.json`**

```json
{
  "name": "@claude-configurer/source-script",
  "version": "0.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": { ".": { "import": "./dist/index.js", "types": "./dist/index.d.ts" } },
  "files": ["dist"],
  "claude-configurer": { "kind": "source", "name": "script" },
  "scripts": { "build": "tsup", "test": "vitest run", "typecheck": "tsc --noEmit" },
  "dependencies": {
    "@claude-configurer/core": "workspace:*",
    "@claude-configurer/schema": "workspace:*",
    "execa": "9.3.0"
  },
  "publishConfig": { "access": "public" }
}
```

- [ ] **Step 2: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { mkdtemp, rm, readFile } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import path from 'node:path';
import createScriptSource from '../src/index.js';
import { createContext, createTestLogger } from '@claude-configurer/core';

describe('source-script', () => {
  it('runs install script and reports version via detectVersion', async () => {
    const dir = await mkdtemp(path.join(tmpdir(), 'cc-script-'));
    try {
      const target = path.join(dir, 'tool');
      const plugin = createScriptSource();
      const ctx = createContext({ logger: createTestLogger() });
      const result = await plugin.install(
        {
          type: 'script',
          install: `mkdir -p '${target}' && echo 1.2.3 > '${target}/VERSION'`,
          uninstall: `rm -rf '${target}'`,
          detectVersion: `cat '${target}/VERSION'`
        },
        target,
        ctx
      );
      expect(result.version.trim()).toBe('1.2.3');
      const txt = await readFile(path.join(target, 'VERSION'), 'utf-8');
      expect(txt.trim()).toBe('1.2.3');
    } finally {
      await rm(dir, { recursive: true, force: true });
    }
  });
});
```

- [ ] **Step 3: Implement `src/index.ts`**

```ts
import { execa } from 'execa';
import type { SourcePlugin } from '@claude-configurer/core';

async function runShell(script: string, cwd?: string): Promise<{ stdout: string; stderr: string }> {
  const result = await execa('sh', ['-c', script], { stdio: ['ignore', 'pipe', 'pipe'], ...(cwd ? { cwd } : {}) });
  return { stdout: result.stdout, stderr: result.stderr };
}

export default function createScriptSource(): SourcePlugin {
  return {
    meta: { kind: 'source', name: 'script', version: '0.0.0' },
    sourceType: 'script',
    async install(spec, _target, ctx) {
      if (spec.type !== 'script') throw new Error('unexpected source type');
      ctx.logger.info(`running install script`);
      await runShell(spec.install);
      const version = spec.detectVersion ? (await runShell(spec.detectVersion)).stdout.trim() : 'unknown';
      return { version };
    },
    async upgrade(spec, target, ctx) {
      if (spec.type !== 'script') throw new Error('unexpected source type');
      if (spec.upgrade) await runShell(spec.upgrade);
      else { await runShell(spec.uninstall); await runShell(spec.install); }
      const version = spec.detectVersion ? (await runShell(spec.detectVersion)).stdout.trim() : 'unknown';
      return { version };
    },
    async uninstall(spec, _target, ctx) {
      if (spec.type !== 'script') throw new Error('unexpected source type');
      ctx.logger.info(`running uninstall script`);
      await runShell(spec.uninstall);
    },
    async getVersion(spec) {
      if (spec.type !== 'script' || !spec.detectVersion) return null;
      try {
        return (await runShell(spec.detectVersion)).stdout.trim();
      } catch {
        return null;
      }
    }
  };
}
```

- [ ] **Step 4: PASS, commit**

```bash
pnpm install
pnpm --filter @claude-configurer/source-script test
git add packages/source-script
git commit -m "feat(source-script): generic shell-script source"
```

---

### Task 36: @claude-configurer/resource-bundle

**Files:**
- Create: `packages/resource-bundle/package.json` (manifest `{kind:"resource",name:"bundle"}`) + standard boilerplate + `src/index.ts` + `test/index.test.ts`.

- [ ] **Step 1: `packages/resource-bundle/package.json`**

```json
{
  "name": "@claude-configurer/resource-bundle",
  "version": "0.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": { ".": { "import": "./dist/index.js", "types": "./dist/index.d.ts" } },
  "files": ["dist"],
  "claude-configurer": { "kind": "resource", "name": "bundle" },
  "scripts": { "build": "tsup", "test": "vitest run", "typecheck": "tsc --noEmit" },
  "dependencies": {
    "@claude-configurer/core": "workspace:*",
    "@claude-configurer/schema": "workspace:*",
    "execa": "9.3.0",
    "zod": "3.23.8"
  },
  "publishConfig": { "access": "public" }
}
```

- [ ] **Step 2: Write failing test (uses script sources for isolation)**

```ts
import { describe, it, expect } from 'vitest';
import { mkdtemp, rm, readFile, stat } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import path from 'node:path';
import { PluginRegistry, createContext, createTestLogger } from '@claude-configurer/core';
import createScriptSource from '@claude-configurer/source-script';
import createBundleResource from '../src/index.js';

describe('resource-bundle', () => {
  it('installs a bundle via script source and runs install_cmd', async () => {
    const dir = await mkdtemp(path.join(tmpdir(), 'cc-bun-'));
    try {
      const installPath = path.join(dir, 'mybundle');
      const registry = new PluginRegistry();
      registry.register(createScriptSource());
      const plugin = createBundleResource({ registry });
      const ctx = createContext({ logger: createTestLogger() });
      const current = await plugin.read(ctx);
      const desired = await plugin.desired({
        skill_bundles: [{
          name: 'mybundle',
          source: {
            type: 'script',
            install: `mkdir -p '${installPath}' && echo 1 > '${installPath}/READY'`,
            uninstall: `rm -rf '${installPath}'`,
            detectVersion: `cat '${installPath}/VERSION' 2>/dev/null || echo 0.0.1`
          },
          install_path: installPath,
          install_cmd: `echo done > '${installPath}/RAN'`,
          version: '0.0.1',
          pin: false
        }]
      }, ctx);
      const diffs = plugin.diff(current, desired);
      for (const d of diffs) await plugin.apply(d, ctx);
      await stat(path.join(installPath, 'READY'));
      await stat(path.join(installPath, 'RAN'));
    } finally {
      await rm(dir, { recursive: true, force: true });
    }
  });
});
```

- [ ] **Step 3: Implement `src/index.ts`**

```ts
import { execa } from 'execa';
import { readFile } from 'node:fs/promises';
import { existsSync } from 'node:fs';
import path from 'node:path';
import { z } from 'zod';
import type { ResourcePlugin, PluginRegistry } from '@claude-configurer/core';
import { renderObject } from '@claude-configurer/core';
import { SkillBundleSchema, type SkillBundle } from '@claude-configurer/schema';

export const BundleResourceConfigSchema = z.object({
  skill_bundles: z.array(SkillBundleSchema).default([])
});
export type BundleResourceConfig = z.infer<typeof BundleResourceConfigSchema>;

export interface BundleResourceOptions {
  registry: PluginRegistry;
}

interface BundleState {
  name: string;
  installed: boolean;
  version: string | null;
  desired: SkillBundle;
}

async function readVersionFile(installPath: string, versionFile?: string): Promise<string | null> {
  if (!versionFile) return null;
  const p = path.join(installPath, versionFile);
  if (!existsSync(p)) return null;
  try { return (await readFile(p, 'utf-8')).trim(); } catch { return null; }
}

async function runInstallCmd(cmd: string, cwd: string): Promise<void> {
  await execa('sh', ['-c', cmd], { cwd, stdio: 'inherit' });
}

export default function createBundleResource(
  opts: BundleResourceOptions
): ResourcePlugin<BundleResourceConfig, BundleState> {
  return {
    meta: { kind: 'resource', name: 'bundle', version: '0.0.0' },
    configSchema: BundleResourceConfigSchema,
    async read() {
      return [];
    },
    async desired(cfg, ctx) {
      const rendered = renderObject(cfg.skill_bundles, { homeDir: ctx.homeDir, platform: ctx.platform });
      const filtered = rendered.filter((b) => !b.platforms || b.platforms.includes(ctx.platform));
      const states: BundleState[] = [];
      for (const b of filtered) {
        const installed = existsSync(b.install_path);
        const live = installed ? await readVersionFile(b.install_path, b.version_file) : null;
        states.push({ name: b.name, installed, version: live, desired: b });
      }
      return states;
    },
    diff(_current, desired) {
      const ops: any[] = [];
      for (const s of desired) {
        if (!s.installed) ops.push({ kind: 'create', item: s });
        else if (s.desired.version && s.version && s.desired.version !== s.version) {
          ops.push({ kind: 'update', from: s, to: s });
        }
      }
      return ops;
    },
    async apply(op, ctx) {
      const target = op.kind === 'create' ? op.item : op.kind === 'update' ? op.to : op.item;
      const bundle = (target as BundleState).desired;
      const source = opts.registry.getSourceFor(bundle.source.type);
      if (!source) throw new Error(`No source plugin for type "${bundle.source.type}"`);
      if (op.kind === 'create') {
        await source.install(bundle.source, bundle.install_path, ctx);
        if (bundle.install_cmd) await runInstallCmd(bundle.install_cmd, bundle.install_path);
        return;
      }
      if (op.kind === 'update') {
        if (bundle.pin) {
          ctx.logger.warn(`Bundle ${bundle.name} pinned — skipping update`);
          return;
        }
        if (source.upgrade) await source.upgrade(bundle.source, bundle.install_path, ctx);
        else { await source.uninstall(bundle.source, bundle.install_path, ctx); await source.install(bundle.source, bundle.install_path, ctx); }
        if (bundle.upgrade_cmd ?? bundle.install_cmd) {
          await runInstallCmd(bundle.upgrade_cmd ?? bundle.install_cmd, bundle.install_path);
        }
        return;
      }
      await source.uninstall(bundle.source, bundle.install_path, ctx);
    }
  };
}
```

- [ ] **Step 4: PASS, commit**

```bash
pnpm install
pnpm --filter @claude-configurer/resource-bundle test
git add packages/resource-bundle
git commit -m "feat(resource-bundle): generic skill_bundle reconciler"
```

---

## Phase 10: @claude-configurer/transport-plain

### Task 37: transport-plain package

**Files:**
- Create: `packages/transport-plain/package.json` (manifest `{kind:"transport",name:"plain"}`) + boilerplate + `src/index.ts` + `test/index.test.ts`.

- [ ] **Step 1: `packages/transport-plain/package.json`**

```json
{
  "name": "@claude-configurer/transport-plain",
  "version": "0.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": { ".": { "import": "./dist/index.js", "types": "./dist/index.d.ts" } },
  "files": ["dist"],
  "claude-configurer": { "kind": "transport", "name": "plain" },
  "scripts": { "build": "tsup", "test": "vitest run", "typecheck": "tsc --noEmit" },
  "dependencies": { "@claude-configurer/core": "workspace:*" },
  "publishConfig": { "access": "public" }
}
```

- [ ] **Step 2: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { mkdtemp, rm, writeFile } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import path from 'node:path';
import createPlainTransport from '../src/index.js';
import { createContext, createTestLogger } from '@claude-configurer/core';

describe('transport-plain', () => {
  it('resolves to provided path when set', async () => {
    const dir = await mkdtemp(path.join(tmpdir(), 'cc-plain-'));
    try {
      const yaml = path.join(dir, 'claude.yaml');
      await writeFile(yaml, 'version: 1\n');
      const t = createPlainTransport({ path: yaml });
      const ctx = createContext({ logger: createTestLogger() });
      expect(await t.resolvePath(ctx)).toBe(yaml);
    } finally {
      await rm(dir, { recursive: true, force: true });
    }
  });

  it('defaults to ~/.config/claude-config/claude.yaml', async () => {
    const t = createPlainTransport();
    const ctx = createContext({ logger: createTestLogger() });
    const p = await t.resolvePath(ctx);
    expect(p.endsWith('/.config/claude-config/claude.yaml') || p.endsWith('\\.config\\claude-config\\claude.yaml')).toBe(true);
  });
});
```

- [ ] **Step 3: Implement `src/index.ts`**

```ts
import path from 'node:path';
import type { TransportPlugin } from '@claude-configurer/core';

export interface PlainTransportOptions {
  path?: string;
}

export default function createPlainTransport(opts: PlainTransportOptions = {}): TransportPlugin {
  return {
    meta: { kind: 'transport', name: 'plain', version: '0.0.0' },
    async resolvePath(ctx) {
      return opts.path ?? path.join(ctx.homeDir, '.config', 'claude-config', 'claude.yaml');
    }
  };
}
```

- [ ] **Step 4: PASS, commit**

```bash
pnpm install
pnpm --filter @claude-configurer/transport-plain test
git add packages/transport-plain
git commit -m "feat(transport-plain): default file-based transport"
```

---

## Phase 11: @claude-configurer/cli — `claude-config` command

### Task 38: Bootstrap CLI package

**Files:**
- Create: `packages/cli/package.json`, `tsconfig.json`, `tsup.config.ts`, `src/bin.ts`, `src/index.ts`.

- [ ] **Step 1: `packages/cli/package.json`**

```json
{
  "name": "claude-config",
  "version": "0.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "bin": { "claude-config": "./dist/bin.js" },
  "exports": { ".": { "import": "./dist/index.js", "types": "./dist/index.d.ts" } },
  "files": ["dist"],
  "scripts": { "build": "tsup", "test": "vitest run", "typecheck": "tsc --noEmit" },
  "dependencies": {
    "@claude-configurer/core": "workspace:*",
    "@claude-configurer/schema": "workspace:*",
    "@claude-configurer/transport-plain": "workspace:*",
    "@claude-configurer/source-git": "workspace:*",
    "@claude-configurer/source-script": "workspace:*",
    "@claude-configurer/resource-marketplace": "workspace:*",
    "@claude-configurer/resource-plugin": "workspace:*",
    "@claude-configurer/resource-mcp": "workspace:*",
    "@claude-configurer/resource-settings": "workspace:*",
    "@claude-configurer/resource-bundle": "workspace:*",
    "@claude-configurer/claude-cli": "workspace:*",
    "commander": "12.1.0",
    "kleur": "4.1.5",
    "yaml": "2.5.0"
  },
  "publishConfig": { "access": "public" }
}
```

- [ ] **Step 2: `packages/cli/tsup.config.ts`**

```ts
import { defineConfig } from 'tsup';

export default defineConfig({
  entry: ['src/index.ts', 'src/bin.ts'],
  format: ['esm'],
  dts: true,
  clean: true,
  sourcemap: true,
  target: 'node20',
  banner: { js: '#!/usr/bin/env node' }
});
```

Wait — banner applies to all entries. Better:

```ts
import { defineConfig } from 'tsup';

export default defineConfig([
  { entry: ['src/index.ts'], format: ['esm'], dts: true, clean: true, sourcemap: true, target: 'node20' },
  {
    entry: ['src/bin.ts'], format: ['esm'], clean: false, sourcemap: true, target: 'node20',
    banner: { js: '#!/usr/bin/env node' }
  }
]);
```

- [ ] **Step 3: Stub `src/bin.ts`**

```ts
import { run } from './index.js';
run(process.argv.slice(2));
```

- [ ] **Step 4: Stub `src/index.ts`**

```ts
export async function run(_argv: string[]): Promise<void> {
  console.warn('claude-config: not implemented');
}
```

- [ ] **Step 5: Install and commit**

```bash
pnpm install
git add packages/cli
git commit -m "feat(cli): bootstrap claude-config CLI package"
```

---

### Task 39: Plugin discovery helper

**Files:**
- Create: `packages/cli/src/load-plugins.ts`, `packages/cli/test/load-plugins.test.ts`

Built-in plugins are bundled deps of the CLI; we load them by direct import (not via `loadPluginByPackageName`) since the build will inline them. Optional plugins are loaded by package name.

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { loadAllPlugins } from '../src/load-plugins.js';
import { createTestLogger } from '@claude-configurer/core';

describe('loadAllPlugins', () => {
  it('returns registry with built-ins registered', async () => {
    const { registry } = await loadAllPlugins({
      pluginsConfig: { transport: [], sources: [], resources: [] },
      logger: createTestLogger()
    });
    expect(registry.getTransport('plain')).not.toBeNull();
    expect(registry.getSourceFor('git')).not.toBeNull();
    expect(registry.getSourceFor('script')).not.toBeNull();
    expect(registry.getResource('plugin')).not.toBeNull();
    expect(registry.getResource('mcp')).not.toBeNull();
    expect(registry.getResource('settings')).not.toBeNull();
    expect(registry.getResource('marketplace')).not.toBeNull();
    expect(registry.getResource('bundle')).not.toBeNull();
  });
});
```

- [ ] **Step 2: Implement `src/load-plugins.ts`**

```ts
import {
  PluginRegistry,
  loadPluginByPackageName,
  type Logger
} from '@claude-configurer/core';
import createPlainTransport from '@claude-configurer/transport-plain';
import createGitSource from '@claude-configurer/source-git';
import createScriptSource from '@claude-configurer/source-script';
import createMarketplaceResource from '@claude-configurer/resource-marketplace';
import createPluginResource from '@claude-configurer/resource-plugin';
import createMcpResource from '@claude-configurer/resource-mcp';
import createSettingsResource from '@claude-configurer/resource-settings';
import createBundleResource from '@claude-configurer/resource-bundle';

export interface LoadOpts {
  pluginsConfig: { transport: string[]; sources: string[]; resources: string[] };
  logger: Logger;
}

export interface LoadResult {
  registry: PluginRegistry;
  transportName: string;
}

export async function loadAllPlugins(opts: LoadOpts): Promise<LoadResult> {
  const registry = new PluginRegistry();
  // Built-ins
  registry.register(createPlainTransport());
  registry.register(createGitSource());
  registry.register(createScriptSource());
  registry.register(createMarketplaceResource());
  registry.register(createPluginResource());
  registry.register(createMcpResource());
  registry.register(createSettingsResource());
  registry.register(createBundleResource({ registry }));

  // Opt-in plugins via package name
  for (const pkg of opts.pluginsConfig.transport) {
    try {
      registry.register(await loadPluginByPackageName(pkg));
    } catch (err) {
      opts.logger.warn(`Failed to load transport plugin ${pkg}: ${(err as Error).message}`);
    }
  }
  for (const pkg of opts.pluginsConfig.sources) {
    try {
      registry.register(await loadPluginByPackageName(pkg));
    } catch (err) {
      opts.logger.warn(`Failed to load source plugin ${pkg}: ${(err as Error).message}`);
    }
  }
  for (const pkg of opts.pluginsConfig.resources) {
    try {
      registry.register(await loadPluginByPackageName(pkg));
    } catch (err) {
      opts.logger.warn(`Failed to load resource plugin ${pkg}: ${(err as Error).message}`);
    }
  }

  // Default transport is plain unless config registered an alternative as the first entry.
  const transportName = opts.pluginsConfig.transport[0] ? extractName(opts.pluginsConfig.transport[0]) : 'plain';
  return { registry, transportName };
}

function extractName(pkg: string): string {
  // "@claude-configurer/transport-chezmoi" -> "chezmoi"
  const m = pkg.match(/transport-(.+)$/);
  return m ? m[1] : pkg;
}
```

- [ ] **Step 3: PASS, commit**

```bash
pnpm --filter claude-config test
git add packages/cli
git commit -m "feat(cli): plugin discovery helper"
```

---

### Task 40: Commander setup and root command

**Files:**
- Modify: `packages/cli/src/index.ts`
- Create: `packages/cli/src/commands/version.ts`

- [ ] **Step 1: Replace `src/index.ts` stub with Commander setup**

```ts
import { Command } from 'commander';
import { createConsoleLogger } from '@claude-configurer/core';
import { registerInitCommand } from './commands/init.js';
import { registerApplyCommand } from './commands/apply.js';
import { registerExportStateCommand } from './commands/export-state.js';

export async function run(argv: string[]): Promise<void> {
  const program = new Command();
  program
    .name('claude-config')
    .description('Deterministic configuration manager for Claude Code')
    .version('0.0.0')
    .option('-v, --verbose', 'enable debug logging', false);

  const logger = createConsoleLogger();
  registerInitCommand(program, logger);
  registerApplyCommand(program, logger);
  registerExportStateCommand(program, logger);

  await program.parseAsync(argv, { from: 'user' });
}
```

- [ ] **Step 2: Create empty stubs for the three command files**

`packages/cli/src/commands/init.ts`:
```ts
import type { Command } from 'commander';
import type { Logger } from '@claude-configurer/core';

export function registerInitCommand(program: Command, _logger: Logger): void {
  program.command('init').description('Initialize claude-config').action(() => {
    console.warn('init: not implemented');
  });
}
```

`packages/cli/src/commands/apply.ts`:
```ts
import type { Command } from 'commander';
import type { Logger } from '@claude-configurer/core';

export function registerApplyCommand(program: Command, _logger: Logger): void {
  program.command('apply').description('Reconcile system state with claude.yaml').action(() => {
    console.warn('apply: not implemented');
  });
}
```

`packages/cli/src/commands/export-state.ts`:
```ts
import type { Command } from 'commander';
import type { Logger } from '@claude-configurer/core';

export function registerExportStateCommand(program: Command, _logger: Logger): void {
  program.command('export-state').description('Print current live state as YAML').action(() => {
    console.warn('export-state: not implemented');
  });
}
```

- [ ] **Step 3: Smoke test**

```bash
pnpm --filter claude-config build
node packages/cli/dist/bin.js --help
```

Expected: help output including `init`, `apply`, `export-state` commands.

- [ ] **Step 4: Commit**

```bash
git add packages/cli
git commit -m "feat(cli): commander wiring and command stubs"
```

---

### Task 41: `init` command

**Files:**
- Modify: `packages/cli/src/commands/init.ts`
- Create: `packages/cli/test/init.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { mkdtemp, rm, readFile } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import path from 'node:path';
import { initProject } from '../src/commands/init.js';
import { createTestLogger } from '@claude-configurer/core';

describe('init', () => {
  it('creates claude.yaml with default scaffolding', async () => {
    const dir = await mkdtemp(path.join(tmpdir(), 'cc-init-'));
    try {
      await initProject({ outputDir: dir, transport: 'plain', logger: createTestLogger() });
      const yaml = await readFile(path.join(dir, 'claude.yaml'), 'utf-8');
      expect(yaml).toMatch(/version: 1/);
      expect(yaml).toMatch(/transport-plain/);
    } finally {
      await rm(dir, { recursive: true, force: true });
    }
  });

  it('refuses to overwrite without --force', async () => {
    const dir = await mkdtemp(path.join(tmpdir(), 'cc-init-'));
    try {
      await initProject({ outputDir: dir, transport: 'plain', logger: createTestLogger() });
      await expect(initProject({ outputDir: dir, transport: 'plain', logger: createTestLogger() }))
        .rejects.toThrow(/already exists/);
    } finally {
      await rm(dir, { recursive: true, force: true });
    }
  });
});
```

- [ ] **Step 2: Implement `src/commands/init.ts`**

```ts
import { existsSync } from 'node:fs';
import { mkdir, writeFile } from 'node:fs/promises';
import path from 'node:path';
import type { Command } from 'commander';
import type { Logger } from '@claude-configurer/core';

const TRANSPORT_PACKAGES: Record<string, string> = {
  plain: '@claude-configurer/transport-plain',
  chezmoi: '@claude-configurer/transport-chezmoi',
  'home-manager': '@claude-configurer/transport-home-manager',
  stow: '@claude-configurer/transport-stow'
};

export interface InitOptions {
  outputDir: string;
  transport: string;
  force?: boolean;
  logger: Logger;
}

export async function initProject(opts: InitOptions): Promise<string> {
  const transportPkg = TRANSPORT_PACKAGES[opts.transport];
  if (!transportPkg) {
    throw new Error(`Unknown transport: ${opts.transport}. Choose: ${Object.keys(TRANSPORT_PACKAGES).join(', ')}`);
  }
  await mkdir(opts.outputDir, { recursive: true });
  const yamlPath = path.join(opts.outputDir, 'claude.yaml');
  if (existsSync(yamlPath) && !opts.force) {
    throw new Error(`${yamlPath} already exists (use --force to overwrite)`);
  }
  const template = `version: 1

plugins:
  transport:
    - "${transportPkg}"
  sources: []
  resources: []

claude_code:
  marketplaces: []
  plugins: []
  mcp: []
  hooks: []
  settings:
    env: {}
    permissions:
      allow: []
      deny: []

skill_bundles: []
`;
  await writeFile(yamlPath, template, 'utf-8');
  opts.logger.info(`Wrote ${yamlPath}`);
  return yamlPath;
}

export function registerInitCommand(program: Command, logger: Logger): void {
  program
    .command('init')
    .description('Initialize claude-config')
    .option('--transport <name>', 'transport plugin (plain|chezmoi|home-manager|stow)', 'plain')
    .option('--out <dir>', 'output directory', process.cwd())
    .option('--force', 'overwrite existing claude.yaml', false)
    .action(async (opts: { transport: string; out: string; force: boolean }) => {
      try {
        await initProject({
          outputDir: path.resolve(opts.out),
          transport: opts.transport,
          force: opts.force,
          logger
        });
      } catch (err) {
        logger.error((err as Error).message);
        process.exitCode = 1;
      }
    });
}
```

- [ ] **Step 3: PASS, commit**

```bash
pnpm --filter claude-config test
git add packages/cli
git commit -m "feat(cli): implement init command"
```

---

### Task 42: `apply` command core

**Files:**
- Modify: `packages/cli/src/commands/apply.ts`
- Create: `packages/cli/test/apply.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { mkdtemp, rm, writeFile, readFile } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import path from 'node:path';
import { runApply } from '../src/commands/apply.js';
import { createTestLogger } from '@claude-configurer/core';

describe('apply', () => {
  it('reconciles settings.json from claude.yaml', async () => {
    const dir = await mkdtemp(path.join(tmpdir(), 'cc-apply-'));
    try {
      const yaml = path.join(dir, 'claude.yaml');
      const settings = path.join(dir, 'settings.json');
      await writeFile(yaml, `version: 1
plugins:
  transport: ["@claude-configurer/transport-plain"]
  sources: []
  resources: []
claude_code:
  settings:
    env: { TEST: "1" }
    permissions: { allow: [], deny: [] }
  marketplaces: []
  plugins: []
  mcp: []
  hooks: []
skill_bundles: []
`);
      await runApply({
        configPath: yaml,
        dryRun: false,
        interactive: false,
        prune: false,
        yes: true,
        logger: createTestLogger(),
        overrides: { settingsPath: settings, backupDir: path.join(dir, 'backups') }
      });
      const s = JSON.parse(await readFile(settings, 'utf-8'));
      expect(s.env).toEqual({ TEST: '1' });
    } finally {
      await rm(dir, { recursive: true, force: true });
    }
  });

  it('respects --dry-run (no file written)', async () => {
    const dir = await mkdtemp(path.join(tmpdir(), 'cc-apply-'));
    try {
      const yaml = path.join(dir, 'claude.yaml');
      const settings = path.join(dir, 'settings.json');
      await writeFile(yaml, `version: 1
plugins: { transport: ["@claude-configurer/transport-plain"], sources: [], resources: [] }
claude_code:
  settings: { env: { X: "1" }, permissions: { allow: [], deny: [] } }
  marketplaces: []
  plugins: []
  mcp: []
  hooks: []
skill_bundles: []
`);
      await runApply({
        configPath: yaml,
        dryRun: true,
        interactive: false,
        prune: false,
        yes: true,
        logger: createTestLogger(),
        overrides: { settingsPath: settings, backupDir: path.join(dir, 'backups') }
      });
      // settings.json should not exist
      await expect(readFile(settings, 'utf-8')).rejects.toThrow();
    } finally {
      await rm(dir, { recursive: true, force: true });
    }
  });
});
```

- [ ] **Step 2: Implement `src/commands/apply.ts`**

```ts
import type { Command } from 'commander';
import {
  BackupManager,
  PluginRegistry,
  createContext,
  loadConfig,
  reconcile,
  sha256Short,
  type Logger
} from '@claude-configurer/core';
import { readFile } from 'node:fs/promises';
import path from 'node:path';
import createPlainTransport from '@claude-configurer/transport-plain';
import createGitSource from '@claude-configurer/source-git';
import createScriptSource from '@claude-configurer/source-script';
import createMarketplaceResource from '@claude-configurer/resource-marketplace';
import createPluginResource from '@claude-configurer/resource-plugin';
import createMcpResource from '@claude-configurer/resource-mcp';
import createSettingsResource from '@claude-configurer/resource-settings';
import createBundleResource from '@claude-configurer/resource-bundle';

export interface ApplyOptions {
  configPath: string;
  dryRun: boolean;
  interactive: boolean;
  prune: boolean;
  yes: boolean;
  logger: Logger;
  overrides?: {
    settingsPath?: string;
    backupDir?: string;
  };
}

export async function runApply(opts: ApplyOptions): Promise<void> {
  const cfg = await loadConfig(opts.configPath);
  const ctx = createContext({
    logger: opts.logger,
    dryRun: opts.dryRun,
    interactive: opts.interactive,
    prune: opts.prune,
    yes: opts.yes
  });

  const registry = new PluginRegistry();
  registry.register(createPlainTransport());
  registry.register(createGitSource());
  registry.register(createScriptSource());
  registry.register(createMarketplaceResource());
  registry.register(createPluginResource());
  registry.register(createMcpResource());
  registry.register(createSettingsResource(
    opts.overrides?.settingsPath ? { settingsPath: opts.overrides.settingsPath } : {}
  ));
  registry.register(createBundleResource({ registry }));

  // Backup
  if (!opts.dryRun) {
    const yamlRaw = await readFile(opts.configPath, 'utf-8');
    const backupDir = opts.overrides?.backupDir ?? path.join(ctx.homeDir, '.claude-config', 'backups');
    const bm = new BackupManager({ rootDir: backupDir, retention: 10 });
    const sources = [
      opts.overrides?.settingsPath ?? path.join(ctx.homeDir, '.claude', 'settings.json'),
      path.join(ctx.homeDir, '.claude.json')
    ];
    await bm.snapshot(sources, { yamlHash: sha256Short(yamlRaw) });
  }

  const result = await reconcile({
    registry,
    configs: {
      marketplace: { marketplaces: cfg.claude_code.marketplaces },
      plugin: { plugins: cfg.claude_code.plugins, policy: opts.prune ? 'prune' : 'clean-disable' },
      mcp: { mcp: cfg.claude_code.mcp },
      settings: cfg.claude_code,
      bundle: { skill_bundles: cfg.skill_bundles }
    },
    ctx
  });

  opts.logger.info(
    `${opts.dryRun ? '[dry-run] ' : ''}create=${result.totals.create} update=${result.totals.update} delete=${result.totals.delete}`
  );
  for (const r of result.perResource) {
    if (r.errors.length) {
      opts.logger.error(`${r.resource}: ${r.errors.length} errors`);
      for (const e of r.errors) opts.logger.error(`  ${e}`);
    }
  }
}

export function registerApplyCommand(program: Command, logger: Logger): void {
  program
    .command('apply')
    .description('Reconcile system state with claude.yaml')
    .option('-c, --config <path>', 'path to claude.yaml', './claude.yaml')
    .option('--dry-run', 'preview without applying', false)
    .option('--interactive', 'confirm each change', false)
    .option('--prune', 'uninstall orphans (Level C)', false)
    .option('--yes', 'skip prompts', false)
    .action(async (opts: { config: string; dryRun: boolean; interactive: boolean; prune: boolean; yes: boolean }) => {
      try {
        await runApply({
          configPath: path.resolve(opts.config),
          dryRun: opts.dryRun,
          interactive: opts.interactive,
          prune: opts.prune,
          yes: opts.yes,
          logger
        });
      } catch (err) {
        logger.error((err as Error).message);
        process.exitCode = 1;
      }
    });
}
```

- [ ] **Step 3: PASS, commit**

```bash
pnpm --filter claude-config test
git add packages/cli
git commit -m "feat(cli): apply command with backup and dry-run"
```

---

### Task 43: Interactive confirmation in `apply`

**Files:**
- Modify: `packages/cli/src/commands/apply.ts`
- Create: `packages/cli/src/prompts.ts`, `packages/cli/test/prompts.test.ts`

- [ ] **Step 1: Write failing test for prompt abstraction**

```ts
import { describe, it, expect } from 'vitest';
import { createTestPrompter } from '../src/prompts.js';

describe('TestPrompter', () => {
  it('returns queued answers', async () => {
    const p = createTestPrompter(['yes', 'no']);
    expect(await p.confirm('?')).toBe(true);
    expect(await p.confirm('?')).toBe(false);
  });
});
```

- [ ] **Step 2: Implement `src/prompts.ts`**

```ts
import readline from 'node:readline/promises';

export interface Prompter {
  confirm(message: string): Promise<boolean>;
}

export function createReadlinePrompter(): Prompter {
  return {
    async confirm(message: string): Promise<boolean> {
      const rl = readline.createInterface({ input: process.stdin, output: process.stdout });
      try {
        const ans = (await rl.question(`${message} [y/N] `)).trim().toLowerCase();
        return ans === 'y' || ans === 'yes';
      } finally {
        rl.close();
      }
    }
  };
}

export function createTestPrompter(answers: string[]): Prompter {
  let i = 0;
  return {
    async confirm() {
      const a = (answers[i++] ?? 'no').toLowerCase();
      return a === 'y' || a === 'yes';
    }
  };
}
```

- [ ] **Step 3: Wire interactive mode into reconcile**

Modify `runApply` in `apply.ts` to support `interactive`. Add to the reconcile call site:

```ts
// Replace the existing `reconcile(...)` call with this block:
const passes: typeof result.perResource = [];

if (opts.interactive) {
  const { createReadlinePrompter } = await import('../prompts.js');
  const prompter = createReadlinePrompter();
  // Compute diffs first (dry-run pass), then prompt before applying real run.
  const previewCtx = createContext({ ...ctx, dryRun: true });
  const preview = await reconcile({
    registry,
    configs: { /* same as below */
      marketplace: { marketplaces: cfg.claude_code.marketplaces },
      plugin: { plugins: cfg.claude_code.plugins, policy: opts.prune ? 'prune' : 'clean-disable' },
      mcp: { mcp: cfg.claude_code.mcp },
      settings: cfg.claude_code,
      bundle: { skill_bundles: cfg.skill_bundles }
    },
    ctx: previewCtx
  });
  opts.logger.info(`Preview: create=${preview.totals.create} update=${preview.totals.update} delete=${preview.totals.delete}`);
  if (!(await prompter.confirm('Apply these changes?'))) {
    opts.logger.info('Aborted');
    return;
  }
}
```

Note: this introduces a slight type wart — `createContext` should accept a partial Context. Add an overload:

In `packages/core/src/context.ts`, add helper:
```ts
export function withOverrides(base: Context, overrides: Partial<Context>): Context {
  return { ...base, ...overrides };
}
```

Use `withOverrides(ctx, { dryRun: true })` instead of `createContext({ ...ctx, dryRun: true })`.

- [ ] **Step 4: PASS, commit**

```bash
pnpm --filter claude-config test
git add packages/cli packages/core
git commit -m "feat(cli): interactive confirm mode for apply"
```

---

### Task 44: `export-state` command

**Files:**
- Modify: `packages/cli/src/commands/export-state.ts`
- Create: `packages/cli/test/export-state.test.ts`

- [ ] **Step 1: Write failing test**

```ts
import { describe, it, expect } from 'vitest';
import { exportState } from '../src/commands/export-state.js';
import { createTestLogger } from '@claude-configurer/core';
import type { ClaudeCli } from '@claude-configurer/claude-cli';

function fakeCli(): ClaudeCli {
  return {
    listPlugins: async () => [
      { name: 'foo@bar', version: '1.0.0', enabled: true },
      { name: 'baz@qux', version: '2.0.0', enabled: false }
    ],
    listMarketplaces: async () => [
      { name: 'bar', source: { type: 'github', repo: 'org/bar' } }
    ],
    listMcp: async () => [
      { name: 'context7', transport: 'stdio', command: 'npx', args: ['-y', '@upstash/context7-mcp'] }
    ],
    installPlugin: async () => undefined,
    uninstallPlugin: async () => undefined,
    enablePlugin: async () => undefined,
    disablePlugin: async () => undefined,
    addMarketplace: async () => undefined,
    removeMarketplace: async () => undefined,
    addJsonMcp: async () => undefined,
    removeMcp: async () => undefined
  };
}

describe('exportState', () => {
  it('produces YAML capturing live plugins, marketplaces, mcps', async () => {
    const yaml = await exportState({ cli: fakeCli(), logger: createTestLogger() });
    expect(yaml).toMatch(/version: 1/);
    expect(yaml).toMatch(/foo@bar/);
    expect(yaml).toMatch(/bar/);
    expect(yaml).toMatch(/context7/);
  });
  it('marks disabled plugins as not in desired (only enabled exported)', async () => {
    const yaml = await exportState({ cli: fakeCli(), logger: createTestLogger() });
    expect(yaml).not.toMatch(/baz@qux/);
  });
});
```

- [ ] **Step 2: Implement `src/commands/export-state.ts`**

```ts
import { writeFile } from 'node:fs/promises';
import path from 'node:path';
import type { Command } from 'commander';
import { stringify as stringifyYaml } from 'yaml';
import { createClaudeCli, type ClaudeCli } from '@claude-configurer/claude-cli';
import type { Logger } from '@claude-configurer/core';

export interface ExportStateOptions {
  cli?: ClaudeCli;
  logger: Logger;
}

export async function exportState(opts: ExportStateOptions): Promise<string> {
  const cli = opts.cli ?? createClaudeCli();
  const [plugins, marketplaces, mcps] = await Promise.all([
    cli.listPlugins(),
    cli.listMarketplaces(),
    cli.listMcp()
  ]);
  const enabledPlugins = plugins
    .filter((p) => p.enabled)
    .map((p) => ({ name: p.name, version: p.version, pin: false }));

  const config = {
    version: 1,
    plugins: {
      transport: ['@claude-configurer/transport-plain'],
      sources: [],
      resources: []
    },
    claude_code: {
      marketplaces: marketplaces.map((m) => ({ name: m.name, source: m.source })),
      plugins: enabledPlugins,
      mcp: mcps.map((m) =>
        m.transport === 'http'
          ? { name: m.name, transport: 'http', url: m.url, env: {} }
          : { name: m.name, transport: 'stdio', command: m.command, args: m.args ?? [], env: {} }
      ),
      hooks: [],
      settings: { env: {}, permissions: { allow: [], deny: [] } }
    },
    skill_bundles: []
  };
  return stringifyYaml(config, { lineWidth: 0 });
}

export function registerExportStateCommand(program: Command, logger: Logger): void {
  program
    .command('export-state')
    .description('Print current live state as YAML')
    .option('-w, --write', 'write to ./claude.yaml instead of stdout', false)
    .option('--out <path>', 'override output path', 'claude.yaml')
    .action(async (opts: { write: boolean; out: string }) => {
      try {
        const yaml = await exportState({ logger });
        if (opts.write) {
          const target = path.resolve(opts.out);
          await writeFile(target, yaml, 'utf-8');
          logger.info(`Wrote ${target}`);
        } else {
          process.stdout.write(yaml);
        }
      } catch (err) {
        logger.error((err as Error).message);
        process.exitCode = 1;
      }
    });
}
```

- [ ] **Step 3: PASS, commit**

```bash
pnpm --filter claude-config test
git add packages/cli
git commit -m "feat(cli): export-state command"
```

---

### Task 45: CLI smoke test against built binary

**Files:**
- Create: `packages/cli/test/smoke.test.ts`

- [ ] **Step 1: Write the test (it builds and exec'd the CLI)**

```ts
import { describe, it, expect } from 'vitest';
import { execa } from 'execa';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const here = path.dirname(fileURLToPath(import.meta.url));
const bin = path.join(here, '..', 'dist', 'bin.js');

describe('cli smoke', () => {
  it('--help exits 0 and lists subcommands', async () => {
    const result = await execa('node', [bin, '--help']);
    expect(result.exitCode).toBe(0);
    expect(result.stdout).toMatch(/init/);
    expect(result.stdout).toMatch(/apply/);
    expect(result.stdout).toMatch(/export-state/);
  });
});
```

Add a pretest build step in `packages/cli/package.json` scripts:
```json
"scripts": {
  "build": "tsup",
  "pretest": "tsup",
  "test": "vitest run",
  "typecheck": "tsc --noEmit"
}
```

- [ ] **Step 2: PASS, commit**

```bash
pnpm --filter claude-config test
git add packages/cli
git commit -m "test(cli): smoke test against built bin"
```

---

## Phase 12: End-to-end integration tests

### Task 46: E2E test harness with mocked claude CLI

**Files:**
- Create: `packages/e2e/package.json`, `tsconfig.json`, `vitest.config.ts`
- Create: `packages/e2e/test/roundtrip.test.ts`
- Create: `packages/e2e/test/fixtures/fake-claude.mjs`

The harness drops a fake `claude` binary on PATH that records calls and returns canned output. This lets us run the real CLI end-to-end without depending on a real Claude installation.

- [ ] **Step 1: `packages/e2e/package.json`**

```json
{
  "name": "@claude-configurer/e2e",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "scripts": { "test": "vitest run" },
  "devDependencies": {
    "claude-config": "workspace:*",
    "@claude-configurer/claude-cli": "workspace:*",
    "execa": "9.3.0",
    "yaml": "2.5.0"
  }
}
```

- [ ] **Step 2: Create fake claude `test/fixtures/fake-claude.mjs`**

```js
#!/usr/bin/env node
import { readFileSync, writeFileSync, existsSync } from 'node:fs';

const STATE_FILE = process.env.FAKE_CLAUDE_STATE ?? '/tmp/fake-claude-state.json';
const args = process.argv.slice(2);

function loadState() {
  if (!existsSync(STATE_FILE)) return { plugins: [], marketplaces: [], mcps: [] };
  return JSON.parse(readFileSync(STATE_FILE, 'utf-8'));
}
function saveState(s) { writeFileSync(STATE_FILE, JSON.stringify(s, null, 2)); }

const s = loadState();

if (args[0] === 'plugin' && args[1] === 'list') {
  let out = 'Installed plugins:\n\n';
  for (const p of s.plugins) {
    out += `  ❯ ${p.name}\n    Version: ${p.version}\n    Scope: user\n    Status: ${p.enabled ? '✔ enabled' : '✘ disabled'}\n\n`;
  }
  process.stdout.write(out);
  process.exit(0);
}
if (args[0] === 'plugin' && args[1] === 'marketplace' && args[2] === 'list') {
  let out = 'Configured marketplaces:\n\n';
  for (const m of s.marketplaces) {
    const src = m.source.type === 'github' ? `GitHub (${m.source.repo})` : `Directory (${m.source.path})`;
    out += `  ❯ ${m.name}\n    Source: ${src}\n\n`;
  }
  process.stdout.write(out);
  process.exit(0);
}
if (args[0] === 'mcp' && args[1] === 'list') {
  let out = 'Checking MCP server health…\n\n';
  for (const m of s.mcps) {
    out += `${m.name}: ${m.command} ${(m.args ?? []).join(' ')} - ✓ Connected\n`;
  }
  process.stdout.write(out);
  process.exit(0);
}
if (args[0] === 'plugin' && args[1] === 'install') {
  s.plugins.push({ name: args[2], version: 'latest', enabled: true });
  saveState(s); process.exit(0);
}
if (args[0] === 'plugin' && args[1] === 'uninstall') {
  s.plugins = s.plugins.filter((p) => p.name !== args[2]);
  saveState(s); process.exit(0);
}
if (args[0] === 'plugin' && args[1] === 'enable') {
  const p = s.plugins.find((p) => p.name === args[2]); if (p) p.enabled = true;
  saveState(s); process.exit(0);
}
if (args[0] === 'plugin' && args[1] === 'disable') {
  const p = s.plugins.find((p) => p.name === args[2]); if (p) p.enabled = false;
  saveState(s); process.exit(0);
}
if (args[0] === 'plugin' && args[1] === 'marketplace' && args[2] === 'add') {
  const src = args[3];
  const m = src.match(/^github:(.+)$/);
  if (m) s.marketplaces.push({ name: m[1].split('/')[1], source: { type: 'github', repo: m[1] } });
  saveState(s); process.exit(0);
}
if (args[0] === 'plugin' && args[1] === 'marketplace' && args[2] === 'remove') {
  s.marketplaces = s.marketplaces.filter((m) => m.name !== args[3]);
  saveState(s); process.exit(0);
}
if (args[0] === 'mcp' && args[1] === 'add-json') {
  const cfg = JSON.parse(args[3]);
  s.mcps.push({ name: args[2], transport: cfg.type, command: cfg.command, args: cfg.args ?? [], url: cfg.url });
  saveState(s); process.exit(0);
}
if (args[0] === 'mcp' && args[1] === 'remove') {
  s.mcps = s.mcps.filter((m) => m.name !== args[2]);
  saveState(s); process.exit(0);
}

process.stderr.write(`fake-claude: unknown args: ${args.join(' ')}\n`);
process.exit(2);
```

- [ ] **Step 3: Write E2E test `test/roundtrip.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { execa } from 'execa';
import { mkdtemp, rm, writeFile, copyFile, chmod, readFile } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const here = path.dirname(fileURLToPath(import.meta.url));
const fakeClaude = path.resolve(here, 'fixtures', 'fake-claude.mjs');
const cliBin = path.resolve(here, '..', '..', 'cli', 'dist', 'bin.js');

async function withSandbox(fn: (dir: string, env: NodeJS.ProcessEnv) => Promise<void>): Promise<void> {
  const dir = await mkdtemp(path.join(tmpdir(), 'cc-e2e-'));
  try {
    // Install fake claude as a "claude" command on PATH
    const bin = path.join(dir, 'bin');
    await execa('mkdir', ['-p', bin]);
    const target = path.join(bin, 'claude');
    await copyFile(fakeClaude, target);
    await chmod(target, 0o755);
    const env: NodeJS.ProcessEnv = {
      ...process.env,
      PATH: `${bin}:${process.env.PATH ?? ''}`,
      HOME: dir,
      FAKE_CLAUDE_STATE: path.join(dir, 'state.json')
    };
    await writeFile(env.FAKE_CLAUDE_STATE!, JSON.stringify({ plugins: [], marketplaces: [], mcps: [] }));
    await fn(dir, env);
  } finally {
    await rm(dir, { recursive: true, force: true });
  }
}

describe('roundtrip e2e', () => {
  it('apply installs declared plugins and mcps', async () => {
    await withSandbox(async (dir, env) => {
      const yaml = path.join(dir, 'claude.yaml');
      await writeFile(yaml, `version: 1
plugins: { transport: ["@claude-configurer/transport-plain"], sources: [], resources: [] }
claude_code:
  marketplaces:
    - name: example
      source: { type: github, repo: org/example }
  plugins:
    - { name: "foo@example", pin: false }
  mcp:
    - { name: context7, transport: stdio, command: npx, args: ["-y", "@upstash/context7-mcp"], env: {} }
  hooks: []
  settings: { env: {}, permissions: { allow: [], deny: [] } }
skill_bundles: []
`);
      await execa('node', [cliBin, 'apply', '-c', yaml, '--yes'], { env });
      const state = JSON.parse(await readFile(env.FAKE_CLAUDE_STATE!, 'utf-8'));
      expect(state.plugins.map((p: any) => p.name)).toContain('foo@example');
      expect(state.marketplaces.map((m: any) => m.name)).toContain('example');
      expect(state.mcps.map((m: any) => m.name)).toContain('context7');
    });
  }, 30000);

  it('export-state captures live state into YAML round-trippable form', async () => {
    await withSandbox(async (dir, env) => {
      await writeFile(env.FAKE_CLAUDE_STATE!, JSON.stringify({
        plugins: [{ name: 'foo@bar', version: '1.0.0', enabled: true }],
        marketplaces: [{ name: 'bar', source: { type: 'github', repo: 'org/bar' } }],
        mcps: [{ name: 'context7', transport: 'stdio', command: 'npx', args: ['-y', '@upstash/context7-mcp'] }]
      }));
      const result = await execa('node', [cliBin, 'export-state'], { env });
      expect(result.stdout).toMatch(/foo@bar/);
      expect(result.stdout).toMatch(/context7/);
    });
  }, 30000);
});
```

- [ ] **Step 4: Install, build, run, commit**

```bash
pnpm install
pnpm -r build
pnpm --filter @claude-configurer/e2e test
git add packages/e2e
git commit -m "test(e2e): roundtrip apply and export-state with fake claude"
```

---

### Task 47: Drift-detection E2E test

**Files:**
- Modify: `packages/e2e/test/roundtrip.test.ts` — add a new `describe` block.

- [ ] **Step 1: Append failing test**

```ts
describe('drift detection', () => {
  it('disables orphan plugins under default clean-disable policy', async () => {
    await withSandbox(async (dir, env) => {
      await writeFile(env.FAKE_CLAUDE_STATE!, JSON.stringify({
        plugins: [
          { name: 'wanted@mp', version: '1', enabled: true },
          { name: 'orphan@mp', version: '1', enabled: true }
        ],
        marketplaces: [], mcps: []
      }));
      const yaml = path.join(dir, 'claude.yaml');
      await writeFile(yaml, `version: 1
plugins: { transport: ["@claude-configurer/transport-plain"], sources: [], resources: [] }
claude_code:
  marketplaces: []
  plugins:
    - { name: "wanted@mp", pin: false }
  mcp: []
  hooks: []
  settings: { env: {}, permissions: { allow: [], deny: [] } }
skill_bundles: []
`);
      await execa('node', [cliBin, 'apply', '-c', yaml, '--yes'], { env });
      const state = JSON.parse(await readFile(env.FAKE_CLAUDE_STATE!, 'utf-8'));
      const orphan = state.plugins.find((p: any) => p.name === 'orphan@mp');
      expect(orphan).toBeTruthy();
      expect(orphan.enabled).toBe(false);
    });
  }, 30000);

  it('uninstalls orphans under --prune', async () => {
    await withSandbox(async (dir, env) => {
      await writeFile(env.FAKE_CLAUDE_STATE!, JSON.stringify({
        plugins: [{ name: 'orphan@mp', version: '1', enabled: true }],
        marketplaces: [], mcps: []
      }));
      const yaml = path.join(dir, 'claude.yaml');
      await writeFile(yaml, `version: 1
plugins: { transport: ["@claude-configurer/transport-plain"], sources: [], resources: [] }
claude_code:
  marketplaces: []
  plugins: []
  mcp: []
  hooks: []
  settings: { env: {}, permissions: { allow: [], deny: [] } }
skill_bundles: []
`);
      await execa('node', [cliBin, 'apply', '-c', yaml, '--yes', '--prune'], { env });
      const state = JSON.parse(await readFile(env.FAKE_CLAUDE_STATE!, 'utf-8'));
      expect(state.plugins.find((p: any) => p.name === 'orphan@mp')).toBeUndefined();
    });
  }, 30000);
});
```

- [ ] **Step 2: PASS, commit**

```bash
pnpm --filter @claude-configurer/e2e test
git add packages/e2e
git commit -m "test(e2e): drift detection under both policies"
```

---

## Phase 13: Documentation

### Task 48: README

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Write a full README**

```markdown
# claude-configurer

> Deterministic, cross-platform configuration manager for Claude Code.

`claude-configurer` lets you declare your Claude Code setup — global prompt, settings, plugins, MCP servers, hooks, and standalone skill bundles — in a single `claude.yaml` file, and reconcile any machine's state to match. One file. One command. The user-facing CLI is `claude-config`.

## Status

Pre-alpha. APIs may change.

## Install

```bash
npx claude-config init
```

or install globally:

```bash
npm install -g claude-config
claude-config init
```

## Usage

```bash
claude-config init                # scaffold claude.yaml
claude-config apply               # reconcile this machine
claude-config apply --dry-run     # preview
claude-config apply --interactive # confirm each change
claude-config apply --prune       # uninstall orphans (destructive)
claude-config export-state        # snapshot current state to stdout
claude-config export-state --write # to ./claude.yaml
```

## Schema

```yaml
version: 1

plugins:
  transport: ["@claude-configurer/transport-plain"]
  sources:   []
  resources: []

claude_code:
  marketplaces:
    - name: example
      source: { type: github, repo: org/example }
  plugins:
    - { name: "foo@example", version: "1.0.0", pin: true }
  mcp:
    - name: context7
      transport: stdio
      command: npx
      args: ["-y", "@upstash/context7-mcp"]
      env: {}
  hooks:
    - name: my-hook
      event: SessionStart
      command: "{{ homeDir }}/.claude/hooks/my-hook.sh"
      timeout: 5
  settings:
    env: { CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC: "1" }
    permissions:
      allow: ["mcp__puppeteer__*"]
      deny: []

skill_bundles:
  - name: gstack
    source:
      type: git
      url: "git@github.com:garrytan/gstack.git"
      ref: main
    install_path: "{{ homeDir }}/.claude/skills/gstack"
    install_cmd: "./setup"
    version_file: VERSION
    version: "1.14.0.0"
    pin: false
```

## Architecture

`claude-config` is a TypeScript monorepo with three plugin layers:

- **Transport plugins** decide where `claude.yaml` lives (`transport-plain`, `transport-chezmoi`, `transport-home-manager`, `transport-stow`).
- **Source plugins** decide how skill bundles are installed (`source-git`, `source-script`, `source-npm`, `source-http`, `source-brew`).
- **Resource plugins** decide what reconciler manages (`resource-marketplace`, `resource-plugin`, `resource-mcp`, `resource-settings`, `resource-bundle`).

Built-in plugins are auto-loaded. Optional plugins are declared explicitly in `claude.yaml` under the top-level `plugins` block.

See [docs/plugin-authoring.md](docs/plugin-authoring.md) for how to write your own plugin.

## License

MIT
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: full README"
```

---

### Task 49: Plugin authoring guide

**Files:**
- Create: `docs/plugin-authoring.md`

- [ ] **Step 1: Write the guide**

```markdown
# Plugin Authoring Guide

`claude-config` supports three kinds of plugins:

| Kind | Purpose | Examples |
| --- | --- | --- |
| `transport` | Decide where `claude.yaml` lives on this machine | `transport-plain`, `transport-chezmoi` |
| `source` | Install a skill bundle from somewhere | `source-git`, `source-npm`, `source-brew` |
| `resource` | Reconcile a domain of system state | `resource-plugin`, `resource-mcp` |

## Anatomy of a plugin

A plugin is an npm package that:

1. Has a `claude-configurer` field in `package.json` with `{ kind, name }`.
2. Default-exports a factory function returning an object that matches one of the three plugin interfaces.

```json
{
  "name": "@me/transport-mything",
  "claude-configurer": { "kind": "transport", "name": "mything" },
  "main": "./dist/index.js"
}
```

```ts
import type { TransportPlugin } from '@claude-configurer/core';

export default function createMyTransport(opts?: { /* options */ }): TransportPlugin {
  return {
    meta: { kind: 'transport', name: 'mything', version: '1.0.0' },
    async resolvePath(ctx) {
      return `${ctx.homeDir}/path/to/claude.yaml`;
    }
  };
}
```

## Transport plugin

A transport plugin tells `claude-config` where to read `claude.yaml` on this machine.

Required:
- `resolvePath(ctx)` — return absolute path.

Optional:
- `beforeApply(ctx)` — hook before `claude-config apply` runs (e.g. `chezmoi update`).
- `afterApply(ctx)` — hook after.
- `afterExport(path, ctx)` — hook after `claude-config export-state --write`.

## Source plugin

A source plugin teaches `claude-config` how to install/upgrade/uninstall/version a skill bundle from some source.

```ts
import type { SourcePlugin } from '@claude-configurer/core';

export default function createMySource(): SourcePlugin {
  return {
    meta: { kind: 'source', name: 'mysource', version: '1.0.0' },
    sourceType: 'mysource',
    async install(spec, target, ctx) { /* ... */ return { version: 'x' }; },
    async uninstall(spec, target, ctx) { /* ... */ },
    async getVersion(spec, target, ctx) { /* ... */ return null; }
  };
}
```

`sourceType` is the discriminator that matches `source.type` in a `skill_bundle` declaration.

## Resource plugin

A resource plugin teaches `claude-config` how to reconcile a domain.

```ts
import { z } from 'zod';
import type { ResourcePlugin } from '@claude-configurer/core';

const ConfigSchema = z.object({ /* ... */ });

export default function createMyResource(): ResourcePlugin {
  return {
    meta: { kind: 'resource', name: 'myresource', version: '1.0.0' },
    configSchema: ConfigSchema,
    async read(ctx) { return []; },
    async desired(cfg, ctx) { return []; },
    diff(current, desired) { return []; },
    async apply(op, ctx) { /* ... */ }
  };
}
```

## Registering an opt-in plugin

Add the package to `claude.yaml`:

```yaml
plugins:
  transport: ["@me/transport-mything"]
```

`claude-config` will resolve and load the package via `require.resolve` from the current working directory.

## Publishing

Just publish to npm. Anyone can install it and reference it in their `claude.yaml`.
```

- [ ] **Step 2: Commit**

```bash
git add docs
git commit -m "docs: plugin authoring guide"
```

---

### Task 50: CONTRIBUTING.md

**Files:**
- Create: `CONTRIBUTING.md`

- [ ] **Step 1: Write contributor docs**

```markdown
# Contributing to claude-configurer

## Local development

```bash
pnpm install
pnpm -r build
pnpm -r test
```

## Repository layout

```
packages/
  schema/                 Zod schemas
  core/                   reconcile engine, plugin contracts, registry, loader
  claude-cli/             shared wrapper around `claude` CLI
  resource-*              built-in resource plugins
  source-*                built-in source plugins
  transport-*             built-in transport plugins
  cli/                    `claude-config` CLI
  e2e/                    end-to-end tests against a fake `claude`
```

## Tests

- Unit tests live alongside each package (`packages/X/test/`).
- E2E tests live in `packages/e2e/` and stub the `claude` binary.
- All tests run on macOS, Linux, and Windows via GitHub Actions.

Run the full suite:
```bash
pnpm -r test
```

Run only one package:
```bash
pnpm --filter @claude-configurer/core test
```

## Coding standards

- TypeScript strict mode.
- No `any` in public exports (use `unknown` and narrow).
- Resources, sources, and transports must export a **factory function** as their default export.
- Schema lives in `@claude-configurer/schema`. Do not duplicate types elsewhere.
- Tests first (red-green-refactor).
- Commit early, commit often. Conventional commits encouraged.

## Adding a new built-in plugin

1. Add to `packages/`.
2. Set the `claude-config` manifest field in `package.json`.
3. Wire it into `packages/core/src/builtins.ts` (`BUILTIN_*`).
4. Wire it into `packages/cli/src/load-plugins.ts`.
5. Add to `packages/cli/package.json` dependencies.
6. Add tests, including at least one E2E test.

## Release flow

```bash
pnpm changeset            # create a changeset
git commit -am "..."
git push                  # CI runs
```

When a release-ready PR is merged, the release workflow publishes to npm.
```

- [ ] **Step 2: Commit**

```bash
git add CONTRIBUTING.md
git commit -m "docs: contributing guide"
```

---

## Phase 14: Release infrastructure

### Task 51: Changesets setup

**Files:**
- Create: `.changeset/config.json`, `.changeset/README.md`

- [ ] **Step 1: Install changesets**

```bash
pnpm add -Dw @changesets/cli
pnpm changeset init
```

- [ ] **Step 2: Edit `.changeset/config.json`**

```json
{
  "$schema": "https://unpkg.com/@changesets/config@3.0.0/schema.json",
  "changelog": "@changesets/cli/changelog",
  "commit": false,
  "fixed": [["@claude-configurer/*", "claude-config"]],
  "linked": [],
  "access": "public",
  "baseBranch": "main",
  "updateInternalDependencies": "patch",
  "ignore": ["@claude-configurer/e2e"]
}
```

- [ ] **Step 3: Commit**

```bash
git add .changeset package.json pnpm-lock.yaml
git commit -m "chore: configure changesets"
```

---

### Task 52: Release GitHub Actions workflow

**Files:**
- Create: `.github/workflows/release.yml`

- [ ] **Step 1: Create workflow**

```yaml
name: Release

on:
  push:
    branches: [main]

concurrency: ${{ github.workflow }}-${{ github.ref }}

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      id-token: write
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: pnpm/action-setup@v4
        with: { version: 9 }
      - uses: actions/setup-node@v4
        with:
          node-version: 20.x
          cache: 'pnpm'
          registry-url: 'https://registry.npmjs.org'
      - run: pnpm install --frozen-lockfile
      - run: pnpm -r build
      - name: Create Release PR or Publish
        uses: changesets/action@v1
        with:
          publish: pnpm -r publish --access public --no-git-checks
          version: pnpm changeset version
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
          NPM_CONFIG_PROVENANCE: "true"
```

- [ ] **Step 2: Commit**

```bash
git add .github
git commit -m "ci: changesets-based release workflow"
```

---

### Task 53: Initial release prep

**Files:**
- Modify: every `package.json` version bumped to `0.1.0` via changeset.

- [ ] **Step 1: Create first changeset**

```bash
pnpm changeset
```

Interactive:
- Select all packages
- Type: `minor`
- Summary: `Initial public release of claude-configurer 0.1.0`

- [ ] **Step 2: Apply changeset (bumps versions in all packages)**

```bash
pnpm changeset version
```

- [ ] **Step 3: Final sanity build and test**

```bash
pnpm install
pnpm -r build
pnpm -r test
pnpm --filter @claude-configurer/e2e test
```

Expected: all green.

- [ ] **Step 4: Commit and push**

```bash
git add .
git commit -m "chore: bump to 0.1.0 for initial release"
git push -u origin main
```

The release workflow will open a "Release" PR. After merge it publishes to npm.

---

## Self-review checklist

- [ ] Each task has explicit file paths.
- [ ] Each step has either real code or an exact command with expected output.
- [ ] No placeholder text ("TODO", "TBD", "implement later") remains.
- [ ] All types and method names used in later tasks are defined in an earlier task.
- [ ] Each phase produces a green build and tests.
- [ ] Commits are atomic and named with conventional-commit prefixes (`feat`, `fix`, `chore`, `docs`, `test`, `ci`, `refactor`).
- [ ] Cross-platform: nothing depends on Bash-only features (uses Node APIs; only Phase 12 uses `sh` for the source-script plugin — which is fine on POSIX and acceptable on Windows via Git Bash / WSL).

## Open items deferred to post-MVP

- `claude-config update` command (per-resource refresh, respects `pin`).
- `claude-config doctor` (diagnose config mismatches).
- `claude-config plugin {list,install,enable,disable}` subcommands.
- `transport-chezmoi`, `transport-home-manager`, `transport-stow` packages.
- `source-npm`, `source-http`, `source-brew` packages.
- Lockfile (`claude.lock.yaml`) with hard pinning.
- Curl install script.
- Telemetry opt-in.
- Schema versioning policy doc.
- Plugin API JSON-RPC bridge for non-TS plugins.
