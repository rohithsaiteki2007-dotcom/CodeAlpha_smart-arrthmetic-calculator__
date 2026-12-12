# Smart Arithmetic Calculator — Complete Code Document

A full-stack arithmetic calculator built with **React 19**, **Vite 8**, and an **Express 4 (TypeScript)** backend with JSON-file history persistence.

---

## Project Structure

```text
smart-arithmetic-calculator/
├── .env.example
├── .gitignore
├── index.html
├── metadata.json
├── package.json
├── README.md
├── tsconfig.json
├── vite.config.ts
├── server.ts
├── server/
│   ├── calculator.ts
│   └── historyStore.ts
└── src/
    ├── App.css
    ├── App.jsx
    ├── index.css
    ├── main.jsx
    ├── api/
    │   └── calculatorApi.js
    └── components/
        ├── Calculator.jsx
        ├── History.jsx
        └── Result.jsx
```

---

## Quick Start

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start integrated development server (Vite + Express API on port `3000`):
   ```bash
   npm run dev
   ```
3. Type-check and build for production:
   ```bash
   npm run lint
   npm run build
   npm start
   ```

---

## Configuration & Root Files

### `package.json`

```json
{
  "name": "react-example",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "tsx server.ts",
    "dev:client": "vite --port=3000 --host=0.0.0.0",
    "dev:server": "tsx server.ts",
    "build": "vite build && esbuild server.ts --bundle --platform=node --packages=external --format=esm --outfile=server.js",
    "start": "node server.js",
    "preview": "vite preview",
    "clean": "rm -rf dist server.js",
    "lint": "tsc --noEmit"
  },
  "dependencies": {
    "@google/genai": "^2.4.0",
    "@tailwindcss/vite": "^4.3.3",
    "@vitejs/plugin-react": "^6.1.1",
    "lucide-react": "^0.546.0",
    "react": "^19.0.1",
    "react-dom": "^19.0.1",
    "vite": "^8.3.0",
    "express": "^4.21.2",
    "dotenv": "^17.2.3",
    "motion": "^12.23.24"
  },
  "devDependencies": {
    "@types/node": "^22.14.0",
    "@types/react": "^19.3.0",
    "@types/react-dom": "^19.3.0",
    "autoprefixer": "^10.4.21",
    "esbuild": "^0.28.0",
    "tailwindcss": "^4.3.3",
    "tsx": "^4.21.0",
    "typescript": "^7.0.2",
    "@types/express": "^4.17.21"
  }
}
```

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "experimentalDecorators": true,
    "useDefineForClassFields": false,
    "module": "ESNext",
    "types": ["vite/client", "node"],
    "lib": [
      "ES2022",
      "DOM",
      "DOM.Iterable"
    ],
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "isolatedModules": true,
    "moduleDetection": "force",
    "allowJs": true,
    "jsx": "react-jsx",
    "paths": {
      "@/*": [
        "./*"
      ]
    },
    "allowImportingTsExtensions": true,
    "noEmit": true
  },
  "exclude": ["dist"]
}
```

### `vite.config.ts`

```ts
import tailwindcss from '@tailwindcss/vite';
import react from '@vitejs/plugin-react';
import fs from 'fs';
import path from 'path';
import {defineConfig} from 'vite';

export default defineConfig(() => {
  return {
    plugins: [
      react(),
      tailwindcss(),
      // Copies src/assets into dist/ so root-relative URLs like
      // "/src/assets/images/..." (e.g. generate_image output) still resolve
      // in production builds. Do not remove.
      {
        name: 'copy-unbundled-src-assets',
        apply: 'build',
        closeBundle(error?: Error): void {
          if (error) {
            return;
          }
          const distDir = path.resolve(__dirname, 'dist');
          const srcAssets = path.resolve(__dirname, 'src/assets');
          const distAssets = path.resolve(distDir, 'src/assets');
          if (fs.existsSync(distDir) && fs.existsSync(srcAssets)) {
            fs.cpSync(srcAssets, distAssets, {recursive: true, force: true});
          }
        },
      },
    ],
    resolve: {
      alias: {
        '@': path.resolve(__dirname, '.'),
      },
    },
    server: {
      // HMR is disabled in AI Studio via DISABLE_HMR env var.
      // Do not modify—file watching is disabled to prevent flickering during agent edits.
      hmr: process.env.DISABLE_HMR !== 'true',
      // Disable file watching when DISABLE_HMR is true to save CPU during agent edits.
      watch: process.env.DISABLE_HMR === 'true' ? null : {},
      proxy: {
        '/api': {
          target: process.env.VITE_API_URL || 'http://localhost:3001',
          changeOrigin: true,
        },
      },
    },
  };
});
```

### `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Smart Arithmetic Calculator</title>
    <meta name="description" content="A modern, responsive arithmetic calculator with glassmorphism UI, calculation history, light/dark mode, and instant copy support." />
    <meta property="og:title" content="Smart Arithmetic Calculator" />
    <meta property="og:description" content="A modern, responsive arithmetic calculator with glassmorphism UI, calculation history, light/dark mode, and instant copy support." />
    <meta property="og:type" content="website" />
    <meta name="twitter:card" content="summary_large_image" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

### `.env.example`

```env
# GEMINI_API_KEY: Required for Gemini AI API calls.
# AI Studio automatically injects this at runtime from user secrets.
# Users configure this via the Secrets panel in the AI Studio UI.
GEMINI_API_KEY="MY_GEMINI_API_KEY"

# APP_URL: The URL where this applet is hosted.
# AI Studio automatically injects this at runtime with the Cloud Run service URL.
# Used for self-referential links, OAuth callbacks, and API endpoints.
APP_URL="MY_APP_URL"
```

### `.gitignore`

```gitignore
node_modules/
build/
dist/
coverage/
.DS_Store
*.log
.env*
!.env.example
data/
server.js
```

### `metadata.json`

```json
{
  "name": "Smart Arithmetic Calculator",
  "description": "A modern, responsive arithmetic calculator with glassmorphism UI, calculation history, light/dark mode, and instant copy support.",
  "requestFramePermissions": [],
  "majorCapabilities": ["MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API"]
}
```

### `README.md`

```markdown
<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/702224b6-6e30-405b-81ae-fd6a3a45e9cd

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`
```

---

## Backend Source Code

### `server.ts`

```ts
import 'dotenv/config';
import express, { type NextFunction, type Request, type Response } from 'express';
import fs from 'fs';
import path from 'path';
import { fileURLToPath } from 'url';
import { evaluateCalculation } from './server/calculator.ts';
import {
  addHistoryEntry,
  clearHistory,
  deleteHistoryItem,
  getHistory,
} from './server/historyStore.ts';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

export function createApiRouter() {
  const router = express.Router();

  router.get('/health', (_req: Request, res: Response) => {
    res.json({
      status: 'ok',
      timestamp: new Date().toISOString(),
    });
  });

  router.get('/history', async (_req: Request, res: Response, next: NextFunction) => {
    try {
      const items = await getHistory();
      res.json({ items });
    } catch (err) {
      next(err);
    }
  });

  router.post('/calculate', async (req: Request, res: Response, next: NextFunction) => {
    try {
      const outcome = evaluateCalculation(req.body ?? {});
      if (!outcome.ok) {
        res.status(outcome.status).json({ error: outcome.error });
        return;
      }

      const history = await addHistoryEntry(outcome.entry);
      res.status(201).json({
        result: outcome.result,
        entry: outcome.entry,
        history,
      });
    } catch (err) {
      next(err);
    }
  });

  router.delete('/history', async (_req: Request, res: Response, next: NextFunction) => {
    try {
      const items = await clearHistory();
      res.json({ items });
    } catch (err) {
      next(err);
    }
  });

  router.delete('/history/:id', async (req: Request, res: Response, next: NextFunction) => {
    try {
      const rawId = req.params.id;
      const id = Array.isArray(rawId) ? rawId[0] : rawId;
      if (!id) {
        res.status(400).json({ error: 'History item id is required.' });
        return;
      }

      const { deleted, items } = await deleteHistoryItem(id);
      if (!deleted) {
        res.status(404).json({ error: 'History item not found.' });
        return;
      }

      res.json({ items });
    } catch (err) {
      next(err);
    }
  });

  router.use((_req: Request, res: Response) => {
    res.status(404).json({ error: 'API endpoint not found.' });
  });

  return router;
}

export async function createApp() {
  const app = express();

  app.use(express.json({ limit: '64kb' }));

  app.use((err: unknown, _req: Request, res: Response, next: NextFunction) => {
    if (err instanceof SyntaxError && 'body' in err) {
      res.status(400).json({ error: 'Invalid JSON request body.' });
      return;
    }
    next(err);
  });

  app.use('/api', createApiRouter());

  app.use('/api', (err: unknown, _req: Request, res: Response, _next: NextFunction) => {
    console.error('API error:', err);
    res.status(500).json({ error: 'An unexpected server error occurred.' });
  });

  const isBundledServer = path.basename(__filename) === 'server.js';
  const isProduction =
    process.env.NODE_ENV === 'production' ||
    (isBundledServer && process.env.NODE_ENV !== 'development');
  const apiOnly = process.env.API_ONLY === 'true';

  if (!apiOnly && !isProduction) {
    const { createServer: createViteServer } = await import('vite');
    const vite = await createViteServer({
      server: { middlewareMode: true },
      appType: 'spa',
    });
    app.use(vite.middlewares);
  } else if (!apiOnly && isProduction) {
    const distDir = path.resolve(__dirname, 'dist');
    if (fs.existsSync(distDir)) {
      app.use(express.static(distDir));
      app.get('/{*splat}', (_req: Request, res: Response) => {
        res.sendFile(path.join(distDir, 'index.html'));
      });
    }
  }

  return app;
}

const isEntrypoint =
  process.argv[1] && path.resolve(process.argv[1]) === path.resolve(__filename);

if (isEntrypoint) {
  const port = Number(process.env.PORT) || 3000;
  const host = process.env.HOST || '0.0.0.0';

  createApp()
    .then((app) => {
      app.listen(port, host, () => {
        console.log(`Smart Arithmetic Calculator server listening on http://${host}:${port}`);
      });
    })
    .catch((err) => {
      console.error('Failed to start server:', err);
      process.exit(1);
    });
}
```

### `server/calculator.ts`

```ts
export type OperationSymbol = '+' | '-' | '×' | '÷';

export interface CalculationResult {
  raw: string;
  formatted: string;
  expression: string;
}

export interface HistoryEntry {
  id: string;
  firstNumber: string;
  secondNumber: string;
  operation: OperationSymbol;
  rawResult: string;
  formattedResult: string;
  expression: string;
  timestamp: string;
  createdAt: string;
}

export interface CalculationOutcome {
  ok: true;
  result: CalculationResult;
  entry: HistoryEntry;
}

export interface CalculationError {
  ok: false;
  status: number;
  error: string;
}

const OPERATION_ALIASES: Record<string, OperationSymbol> = {
  '+': '+',
  '-': '-',
  '×': '×',
  '*': '×',
  x: '×',
  X: '×',
  '÷': '÷',
  '/': '÷',
};

export function normalizeOperation(value: unknown): OperationSymbol | null {
  if (typeof value !== 'string') return null;
  return OPERATION_ALIASES[value.trim()] ?? null;
}

export function isValidNumberString(value: string): boolean {
  const trimmed = value.trim();
  if (!trimmed) return false;
  if (!/^[+-]?(\d+\.?\d*|\.\d+)$/.test(trimmed)) return false;
  return Number.isFinite(Number(trimmed));
}

export function formatResult(value: number): { raw: string; formatted: string } {
  const rounded = Math.round((value + Number.EPSILON) * 100) / 100;
  const normalized = Object.is(rounded, -0) ? 0 : rounded;
  return {
    raw: String(normalized),
    formatted: normalized.toLocaleString('en-US', {
      minimumFractionDigits: 0,
      maximumFractionDigits: 2,
    }),
  };
}

export function evaluateCalculation(payload: {
  firstNumber?: unknown;
  secondNumber?: unknown;
  operation?: unknown;
}): CalculationOutcome | CalculationError {
  const firstRaw = typeof payload.firstNumber === 'number'
    ? String(payload.firstNumber)
    : typeof payload.firstNumber === 'string'
      ? payload.firstNumber
      : '';

  const secondRaw = typeof payload.secondNumber === 'number'
    ? String(payload.secondNumber)
    : typeof payload.secondNumber === 'string'
      ? payload.secondNumber
      : '';

  const firstTrimmed = firstRaw.trim();
  const secondTrimmed = secondRaw.trim();

  if (firstTrimmed === '' || secondTrimmed === '') {
    return {
      ok: false,
      status: 400,
      error: 'Please enter both numbers before calculating.',
    };
  }

  if (!isValidNumberString(firstTrimmed) || !isValidNumberString(secondTrimmed)) {
    return {
      ok: false,
      status: 400,
      error: 'Please enter valid numeric values (for example: 12, -4.5, or 0.75).',
    };
  }

  const normalizedOp = normalizeOperation(payload.operation);
  if (!normalizedOp) {
    return {
      ok: false,
      status: 400,
      error: 'Please select a valid arithmetic operation.',
    };
  }

  const num1 = Number(firstTrimmed);
  const num2 = Number(secondTrimmed);
  let computedValue: number;

  switch (normalizedOp) {
    case '+':
      computedValue = num1 + num2;
      break;
    case '-':
      computedValue = num1 - num2;
      break;
    case '×':
      computedValue = num1 * num2;
      break;
    case '÷':
      if (num2 === 0) {
        return {
          ok: false,
          status: 400,
          error: 'Cannot divide by zero. Please enter a non-zero second number.',
        };
      }
      computedValue = num1 / num2;
      break;
  }

  if (!Number.isFinite(computedValue)) {
    return {
      ok: false,
      status: 400,
      error: 'The resulting value is outside the supported numeric range.',
    };
  }

  const { raw, formatted } = formatResult(computedValue);
  const expression = `${firstTrimmed} ${normalizedOp} ${secondTrimmed}`;
  const now = new Date();

  const entry: HistoryEntry = {
    id: `${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
    firstNumber: firstTrimmed,
    secondNumber: secondTrimmed,
    operation: normalizedOp,
    rawResult: raw,
    formattedResult: formatted,
    expression,
    timestamp: now.toLocaleTimeString([], {
      hour: '2-digit',
      minute: '2-digit',
    }),
    createdAt: now.toISOString(),
  };

  return {
    ok: true,
    result: {
      raw,
      formatted,
      expression,
    },
    entry,
  };
}
```

### `server/historyStore.ts`

```ts
import fs from 'fs/promises';
import path from 'path';
import type { HistoryEntry } from './calculator.ts';

const MAX_HISTORY_ITEMS = 50;
const DATA_DIR = path.resolve(process.cwd(), 'data');
const HISTORY_FILE = path.join(DATA_DIR, 'history.json');

let writeQueue: Promise<unknown> = Promise.resolve();

function serialize<T>(task: () => Promise<T>): Promise<T> {
  const next = writeQueue.then(task, task);
  writeQueue = next.catch(() => {});
  return next;
}

async function readHistoryFile(): Promise<HistoryEntry[]> {
  try {
    const raw = await fs.readFile(HISTORY_FILE, 'utf-8');
    const parsed = JSON.parse(raw);
    return Array.isArray(parsed) ? (parsed as HistoryEntry[]) : [];
  } catch (err: unknown) {
    if (err && typeof err === 'object' && 'code' in err && err.code === 'ENOENT') {
      return [];
    }
    throw err;
  }
}

async function writeHistoryFile(items: HistoryEntry[]): Promise<void> {
  await fs.mkdir(DATA_DIR, { recursive: true });
  await fs.writeFile(HISTORY_FILE, JSON.stringify(items, null, 2), 'utf-8');
}

export async function getHistory(): Promise<HistoryEntry[]> {
  return serialize(() => readHistoryFile());
}

export async function addHistoryEntry(entry: HistoryEntry): Promise<HistoryEntry[]> {
  return serialize(async () => {
    const current = await readHistoryFile();
    const updated = [entry, ...current].slice(0, MAX_HISTORY_ITEMS);
    await writeHistoryFile(updated);
    return updated;
  });
}

export async function deleteHistoryItem(
  id: string
): Promise<{ deleted: boolean; items: HistoryEntry[] }> {
  return serialize(async () => {
    const current = await readHistoryFile();
    const updated = current.filter((item) => item.id !== id);
    if (updated.length === current.length) {
      return { deleted: false, items: current };
    }
    await writeHistoryFile(updated);
    return { deleted: true, items: updated };
  });
}

export async function clearHistory(): Promise<HistoryEntry[]> {
  return serialize(async () => {
    await writeHistoryFile([]);
    return [];
  });
}
```

---

## Frontend Source Code

### `src/main.jsx`

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import './index.css';
import App from './App.jsx';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

### `src/index.css`

```css
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));
```

### `src/api/calculatorApi.js`

```js
async function requestJson(url, options = {}) {
  const headers = {
    ...(options.body ? { 'Content-Type': 'application/json' } : {}),
    ...options.headers,
  };

  let response;
  try {
    response = await fetch(url, {
      ...options,
      headers,
    });
  } catch {
    throw new Error('Unable to reach the calculation server. Please make sure the backend is running.');
  }

  const data = await response.json().catch(() => ({}));

  if (!response.ok) {
    throw new Error(data.error || 'Something went wrong while communicating with the server.');
  }

  return data;
}

export async function fetchHistory() {
  const data = await requestJson('/api/history');
  return Array.isArray(data.items) ? data.items : [];
}

export async function calculateExpression({ firstNumber, secondNumber, operation }) {
  return requestJson('/api/calculate', {
    method: 'POST',
    body: JSON.stringify({ firstNumber, secondNumber, operation }),
  });
}

export async function deleteHistoryEntry(id) {
  const data = await requestJson(`/api/history/${encodeURIComponent(id)}`, {
    method: 'DELETE',
  });
  return Array.isArray(data.items) ? data.items : [];
}

export async function clearAllHistory() {
  const data = await requestJson('/api/history', {
    method: 'DELETE',
  });
  return Array.isArray(data.items) ? data.items : [];
}
```

### `src/App.jsx`

```jsx
import { useEffect, useState } from 'react';
import { Moon, Sun } from 'lucide-react';
import {
  clearAllHistory,
  deleteHistoryEntry,
  fetchHistory,
} from './api/calculatorApi.js';
import Calculator from './components/Calculator.jsx';
import History from './components/History.jsx';
import './App.css';

const THEME_STORAGE_KEY = 'smart_calculator_theme';

export default function App() {
  const [theme, setTheme] = useState(() => {
    try {
      const saved = localStorage.getItem(THEME_STORAGE_KEY);
      return saved === 'light' ? 'light' : 'dark';
    } catch {
      return 'dark';
    }
  });

  const [history, setHistory] = useState([]);
  const [historyLoading, setHistoryLoading] = useState(true);
  const [historyError, setHistoryError] = useState('');
  const [presetEntry, setPresetEntry] = useState(null);

  useEffect(() => {
    const root = document.documentElement;
    if (theme === 'dark') {
      root.classList.add('dark');
    } else {
      root.classList.remove('dark');
    }
    try {
      localStorage.setItem(THEME_STORAGE_KEY, theme);
    } catch {
      // Ignore storage failures in restricted contexts
    }
  }, [theme]);

  useEffect(() => {
    let isActive = true;

    async function loadHistory() {
      setHistoryLoading(true);
      setHistoryError('');
      try {
        const items = await fetchHistory();
        if (isActive) {
          setHistory(items);
        }
      } catch (err) {
        if (isActive) {
          setHistoryError(
            err instanceof Error ? err.message : 'Unable to load calculation history.'
          );
        }
      } finally {
        if (isActive) {
          setHistoryLoading(false);
        }
      }
    }

    loadHistory();

    return () => {
      isActive = false;
    };
  }, []);

  const toggleTheme = () => {
    setTheme((prev) => (prev === 'dark' ? 'light' : 'dark'));
  };

  const handleAddHistory = (data) => {
    setHistoryError('');
    if (Array.isArray(data?.history)) {
      setHistory(data.history);
      return;
    }
    if (data?.entry) {
      setHistory((prev) => [data.entry, ...prev].slice(0, 50));
    }
  };

  const handleDeleteHistory = async () => {
    setHistoryError('');
    try {
      const items = await clearAllHistory();
      setHistory(items);
    } catch (err) {
      setHistoryError(
        err instanceof Error ? err.message : 'Unable to clear calculation history.'
      );
    }
  };

  const handleDeleteHistoryItem = async (id) => {
    setHistoryError('');
    try {
      const items = await deleteHistoryEntry(id);
      setHistory(items);
    } catch (err) {
      setHistoryError(
        err instanceof Error ? err.message : 'Unable to remove calculation entry.'
      );
    }
  };

  const handleSelectHistoryItem = (item) => {
    setPresetEntry({
      ...item,
      loadedAt: Date.now(),
    });
  };

  return (
    <div className="calc-shell">
      <div className="ambient-glow ambient-glow-blue" aria-hidden="true" />
      <div className="ambient-glow ambient-glow-purple" aria-hidden="true" />

      <div className="calc-container">
        <header className="calc-header">
          <div className="calc-brand">
            <h1 className="calc-title">SMART CALCULATOR</h1>
          </div>

          <button
            type="button"
            onClick={toggleTheme}
            className="theme-toggle-btn"
            aria-label={theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'}
          >
            {theme === 'dark' ? (
              <>
                <Sun className="w-4 h-4" aria-hidden="true" />
                <span>Light Mode</span>
              </>
            ) : (
              <>
                <Moon className="w-4 h-4" aria-hidden="true" />
                <span>Dark Mode</span>
              </>
            )}
          </button>
        </header>

        <main className="calc-workspace">
          <Calculator
            onCalculateSuccess={handleAddHistory}
            presetEntry={presetEntry}
          />
          <History
            items={history}
            isLoading={historyLoading}
            error={historyError}
            onClearHistory={handleDeleteHistory}
            onDeleteItem={handleDeleteHistoryItem}
            onSelectItem={handleSelectHistoryItem}
          />
        </main>
      </div>
    </div>
  );
}
```

### `src/components/Calculator.jsx`

```jsx
import { useEffect, useState } from 'react';
import { ArrowLeftRight, Divide, Minus, Plus, RotateCcw, X } from 'lucide-react';
import { calculateExpression } from '../api/calculatorApi.js';
import Result from './Result.jsx';

const OPERATIONS = [
  { symbol: '+', label: 'Add', icon: Plus },
  { symbol: '-', label: 'Subtract', icon: Minus },
  { symbol: '×', label: 'Multiply', icon: X },
  { symbol: '÷', label: 'Divide', icon: Divide },
];

export default function Calculator({ onCalculateSuccess, presetEntry }) {
  const [firstNumber, setFirstNumber] = useState('');
  const [secondNumber, setSecondNumber] = useState('');
  const [operation, setOperation] = useState('+');
  const [result, setResult] = useState(null);
  const [error, setError] = useState('');
  const [isCalculating, setIsCalculating] = useState(false);

  useEffect(() => {
    if (!presetEntry) return;
    setFirstNumber(String(presetEntry.firstNumber));
    setSecondNumber(String(presetEntry.secondNumber));
    setOperation(presetEntry.operation);
    setResult({
      raw: presetEntry.rawResult,
      formatted: presetEntry.formattedResult,
      expression: presetEntry.expression,
    });
    setError('');
  }, [presetEntry]);

  const handleCalculate = async (e) => {
    if (e) e.preventDefault();
    if (isCalculating) return;

    setIsCalculating(true);
    try {
      const data = await calculateExpression({
        firstNumber,
        secondNumber,
        operation,
      });

      setError('');
      setResult(data.result);
      onCalculateSuccess(data);
    } catch (err) {
      setResult(null);
      setError(err instanceof Error ? err.message : 'Unable to complete calculation.');
    } finally {
      setIsCalculating(false);
    }
  };

  const handleReset = () => {
    setFirstNumber('');
    setSecondNumber('');
    setOperation('+');
    setResult(null);
    setError('');
  };

  const handleSwap = () => {
    setFirstNumber(secondNumber);
    setSecondNumber(firstNumber);
    setError('');
  };

  const handleInputChange = (setter) => (e) => {
    setter(e.target.value);
    if (error) setError('');
  };

  return (
    <section className="glass-card calculator-card" aria-label="Arithmetic Calculator">
      <form onSubmit={handleCalculate} noValidate className="calculator-form">
        <div className="card-header-row">
          <div>
            <h2 className="section-heading">Arithmetic Workspace</h2>
            <p className="section-subtext">
              Enter two values, choose an operation, and calculate up to two decimal places.
            </p>
          </div>
          <button
            type="button"
            onClick={handleSwap}
            className="swap-btn"
            aria-label="Swap first and second numbers"
            title="Swap numbers"
          >
            <ArrowLeftRight className="w-4 h-4" aria-hidden="true" />
            <span>Swap</span>
          </button>
        </div>

        <div className="inputs-grid">
          <div className="input-group">
            <label htmlFor="first-number" className="input-label">
              First Number
            </label>
            <input
              id="first-number"
              type="text"
              inputMode="decimal"
              value={firstNumber}
              onChange={handleInputChange(setFirstNumber)}
              placeholder="e.g. 24.5"
              autoComplete="off"
              className="number-input"
            />
          </div>

          <div className="input-group">
            <label htmlFor="second-number" className="input-label">
              Second Number
            </label>
            <input
              id="second-number"
              type="text"
              inputMode="decimal"
              value={secondNumber}
              onChange={handleInputChange(setSecondNumber)}
              placeholder="e.g. 6"
              autoComplete="off"
              className="number-input"
            />
          </div>
        </div>

        <div className="operations-section">
          <span className="input-label" id="operation-label">
            Operation
          </span>
          <div
            className="operations-grid"
            role="radiogroup"
            aria-labelledby="operation-label"
          >
            {OPERATIONS.map((op) => {
              const Icon = op.icon;
              const isSelected = operation === op.symbol;
              return (
                <button
                  key={op.symbol}
                  type="button"
                  role="radio"
                  aria-checked={isSelected}
                  onClick={() => {
                    setOperation(op.symbol);
                    if (error) setError('');
                  }}
                  className={`op-btn ${isSelected ? 'op-btn-active' : ''}`}
                >
                  <Icon className="w-4 h-4 op-icon" aria-hidden="true" />
                  <span className="op-label">{op.label}</span>
                  <span className="op-symbol" aria-hidden="true">
                    {op.symbol}
                  </span>
                </button>
              );
            })}
          </div>
        </div>

        <div className="actions-row">
          <button
            type="submit"
            disabled={isCalculating}
            className="calculate-btn"
          >
            {isCalculating ? 'Calculating...' : 'Calculate'}
          </button>
          <button
            type="button"
            onClick={handleReset}
            className="reset-btn"
          >
            <RotateCcw className="w-4 h-4" aria-hidden="true" />
            <span>Reset</span>
          </button>
        </div>
      </form>

      <Result result={result} error={error} />
    </section>
  );
}
```

### `src/components/History.jsx`

```jsx
import { AlertCircle, History as HistoryIcon, Trash2, X } from 'lucide-react';

export default function History({
  items,
  isLoading = false,
  error = '',
  onClearHistory,
  onDeleteItem,
  onSelectItem,
}) {
  return (
    <aside className="glass-card history-card" aria-label="Calculation History">
      <div className="history-header">
        <div className="history-title-group">
          <HistoryIcon className="w-4 h-4 history-header-icon" aria-hidden="true" />
          <h2 className="section-heading">Calculation History</h2>
          {items.length > 0 && (
            <span className="history-count" aria-label={`${items.length} saved calculations`}>
              · {items.length}
            </span>
          )}
        </div>

        <button
          type="button"
          onClick={onClearHistory}
          disabled={items.length === 0 || isLoading}
          className="delete-history-btn"
          aria-label="Delete all calculation history"
        >
          <Trash2 className="w-4 h-4" aria-hidden="true" />
          <span>Delete History</span>
        </button>
      </div>

      {error && (
        <div className="error-banner" role="alert" style={{ marginBottom: '1rem' }}>
          <AlertCircle className="w-5 h-5 shrink-0 error-icon" aria-hidden="true" />
          <div className="error-copy">
            <span className="error-title">History Sync Error</span>
            <p className="error-message">{error}</p>
          </div>
        </div>
      )}

      {isLoading && items.length === 0 ? (
        <div className="history-empty">
          <p className="history-empty-title">Loading history...</p>
          <p className="history-empty-copy">
            Fetching saved calculations from the server.
          </p>
        </div>
      ) : items.length === 0 ? (
        <div className="history-empty">
          <p className="history-empty-title">No calculations yet</p>
          <p className="history-empty-copy">
            Completed calculations are recorded here so you can review or reload any expression in one click.
          </p>
        </div>
      ) : (
        <ul className="history-list">
          {items.map((item) => (
            <li key={item.id} className="history-item">
              <button
                type="button"
                onClick={() => onSelectItem(item)}
                className="history-item-btn"
                title="Load this calculation"
              >
                <div className="history-item-top">
                  <span className="history-expression">{item.expression}</span>
                  <span className="history-time">{item.timestamp}</span>
                </div>
                <div className="history-answer">= {item.formattedResult}</div>
              </button>

              <button
                type="button"
                onClick={() => onDeleteItem(item.id)}
                className="history-remove-one"
                aria-label={`Remove ${item.expression} from history`}
                title="Remove entry"
              >
                <X className="w-3.5 h-3.5" aria-hidden="true" />
              </button>
            </li>
          ))}
        </ul>
      )}
    </aside>
  );
}
```

### `src/components/Result.jsx`

```jsx
import { useEffect, useState } from 'react';
import { AlertCircle, Check, Copy } from 'lucide-react';

export default function Result({ result, error }) {
  const [copied, setCopied] = useState(false);

  useEffect(() => {
    setCopied(false);
  }, [result]);

  const handleCopy = async () => {
    if (!result) return;
    try {
      await navigator.clipboard.writeText(result.raw);
      setCopied(true);
    } catch {
      const textarea = document.createElement('textarea');
      textarea.value = result.raw;
      textarea.setAttribute('readonly', '');
      textarea.style.position = 'absolute';
      textarea.style.left = '-9999px';
      document.body.appendChild(textarea);
      textarea.select();
      document.execCommand('copy');
      document.body.removeChild(textarea);
      setCopied(true);
    }
  };

  useEffect(() => {
    if (!copied) return;
    const timer = setTimeout(() => setCopied(false), 1800);
    return () => clearTimeout(timer);
  }, [copied]);

  return (
    <div className="result-wrapper" aria-live="polite">
      {error ? (
        <div className="error-banner" role="alert">
          <AlertCircle className="w-5 h-5 shrink-0 error-icon" aria-hidden="true" />
          <div className="error-copy">
            <span className="error-title">Invalid Calculation</span>
            <p className="error-message">{error}</p>
          </div>
        </div>
      ) : result ? (
        <div className="result-display">
          <div className="result-meta-row">
            <span className="result-label">Result</span>
            <span className="result-expression">{result.expression} =</span>
          </div>

          <div className="result-value-row">
            <output className="result-value">{result.formatted}</output>

            <button
              type="button"
              onClick={handleCopy}
              className={`copy-btn ${copied ? 'copy-btn-success' : ''}`}
              aria-label="Copy calculation result"
            >
              {copied ? (
                <>
                  <Check className="w-4 h-4" aria-hidden="true" />
                  <span>Copied</span>
                </>
              ) : (
                <>
                  <Copy className="w-4 h-4" aria-hidden="true" />
                  <span>Copy Result</span>
                </>
              )}
            </button>
          </div>
        </div>
      ) : (
        <div className="result-placeholder">
          <span className="result-label">Result</span>
          <p className="result-empty-text">
            Your computed answer will appear here immediately after clicking Calculate.
          </p>
        </div>
      )}
    </div>
  );
}
```

### `src/App.css`

```css
:root {
  --bg-canvas: #f3f6fc;
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --text-muted: #64748b;
  --surface-glass: rgba(255, 255, 255, 0.78);
  --surface-elevated: rgba(248, 250, 252, 0.9);
  --surface-hover: rgba(226, 232, 240, 0.55);
  --border-hairline: rgba(15, 23, 42, 0.1);
  --border-strong: rgba(79, 70, 229, 0.35);
  --input-bg: rgba(255, 255, 255, 0.92);
  --accent-blue: #2563eb;
  --accent-purple: #7c3aed;
  --accent-gradient: linear-gradient(135deg, #2563eb 0%, #7c3aed 100%);
  --accent-gradient-hover: linear-gradient(135deg, #1d4ed8 0%, #6d28d9 100%);
  --glow-blue: rgba(59, 130, 246, 0.16);
  --glow-purple: rgba(139, 92, 246, 0.16);
  --card-shadow: 0 20px 50px -18px rgba(15, 23, 42, 0.12);
  --error-bg: rgba(239, 68, 68, 0.08);
  --error-border: rgba(220, 38, 38, 0.3);
  --error-text: #b91c1c;
  --success-bg: rgba(16, 185, 129, 0.12);
  --success-border: rgba(5, 150, 105, 0.35);
  --success-text: #047857;
  --focus-ring: rgba(59, 130, 246, 0.45);
}

.dark {
  --bg-canvas: #060914;
  --text-primary: #f8fafc;
  --text-secondary: #cbd5e1;
  --text-muted: #94a3b8;
  --surface-glass: rgba(15, 23, 42, 0.68);
  --surface-elevated: rgba(15, 23, 42, 0.85);
  --surface-hover: rgba(30, 41, 59, 0.72);
  --border-hairline: rgba(148, 163, 184, 0.16);
  --border-strong: rgba(96, 165, 250, 0.55);
  --input-bg: rgba(9, 14, 28, 0.78);
  --accent-blue: #38bdf8;
  --accent-purple: #a855f7;
  --accent-gradient: linear-gradient(135deg, #2563eb 0%, #9333ea 100%);
  --accent-gradient-hover: linear-gradient(135deg, #38bdf8 0%, #a855f7 100%);
  --glow-blue: rgba(56, 189, 248, 0.22);
  --glow-purple: rgba(168, 85, 247, 0.22);
  --card-shadow: 0 24px 60px -16px rgba(2, 6, 23, 0.75);
  --error-bg: rgba(239, 68, 68, 0.12);
  --error-border: rgba(248, 113, 113, 0.36);
  --error-text: #fca5a5;
  --success-bg: rgba(16, 185, 129, 0.14);
  --success-border: rgba(52, 211, 153, 0.4);
  --success-text: #6ee7b7;
  --focus-ring: rgba(56, 189, 248, 0.5);
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
  background-color: var(--bg-canvas);
  color: var(--text-primary);
  -webkit-font-smoothing: antialiased;
  transition: background-color 0.2s cubic-bezier(0.16, 1, 0.3, 1),
    color 0.2s cubic-bezier(0.16, 1, 0.3, 1);
}

.calc-shell {
  position: relative;
  min-height: 100dvh;
  overflow-x: hidden;
  padding: 1.5rem 1rem 3rem;
}

.ambient-glow {
  position: fixed;
  border-radius: 9999px;
  filter: blur(110px);
  pointer-events: none;
  z-index: 0;
  opacity: 0.9;
}

.ambient-glow-blue {
  top: -120px;
  left: -80px;
  width: 460px;
  height: 460px;
  background: radial-gradient(circle, var(--glow-blue) 0%, transparent 70%);
}

.ambient-glow-purple {
  right: -100px;
  bottom: -140px;
  width: 520px;
  height: 520px;
  background: radial-gradient(circle, var(--glow-purple) 0%, transparent 70%);
}

.calc-container {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 1120px;
  margin: 0 auto;
}

.calc-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
  padding: 0.75rem 0 1.75rem;
  margin-bottom: 1.5rem;
  border-bottom: 1px solid var(--border-hairline);
}

.calc-title {
  margin: 0;
  font-size: clamp(1.25rem, 2.4vw, 1.75rem);
  font-weight: 800;
  letter-spacing: 0.04em;
  background: linear-gradient(135deg, var(--accent-blue), var(--accent-purple));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  white-space: nowrap;
}

.theme-toggle-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  min-height: 42px;
  padding: 0.5rem 1rem;
  border-radius: 0.75rem;
  border: 1px solid var(--border-hairline);
  background: var(--surface-glass);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  color: var(--text-primary);
  font-size: 0.875rem;
  font-weight: 600;
  white-space: nowrap;
  cursor: pointer;
  transition: transform 0.16s cubic-bezier(0.16, 1, 0.3, 1),
    border-color 0.16s ease,
    background-color 0.16s ease;
}

.theme-toggle-btn:hover {
  transform: translateY(-1px);
  border-color: var(--border-strong);
  background: var(--surface-hover);
}

.theme-toggle-btn:focus-visible,
button:focus-visible,
input:focus-visible {
  outline: 2px solid var(--focus-ring);
  outline-offset: 2px;
}

.calc-workspace {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
  align-items: stretch;
}

.glass-card {
  position: relative;
  border-radius: 1.25rem;
  border: 1px solid var(--border-hairline);
  background: var(--surface-glass);
  backdrop-filter: blur(22px);
  -webkit-backdrop-filter: blur(22px);
  box-shadow: var(--card-shadow);
  padding: 1.5rem;
}

.card-header-row {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.section-heading {
  margin: 0;
  font-size: 1.125rem;
  font-weight: 700;
  letter-spacing: -0.01em;
  color: var(--text-primary);
}

.section-subtext {
  margin: 0.35rem 0 0;
  font-size: 0.875rem;
  line-height: 1.5;
  color: var(--text-muted);
}

.swap-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  min-height: 40px;
  padding: 0.5rem 0.875rem;
  border-radius: 0.65rem;
  border: 1px solid var(--border-hairline);
  background: var(--input-bg);
  color: var(--text-secondary);
  font-size: 0.8125rem;
  font-weight: 600;
  white-space: nowrap;
  flex-shrink: 0;
  cursor: pointer;
  transition: transform 0.16s cubic-bezier(0.16, 1, 0.3, 1),
    color 0.16s ease,
    border-color 0.16s ease;
}

.swap-btn:hover {
  transform: translateY(-1px);
  color: var(--text-primary);
  border-color: var(--border-strong);
}

.inputs-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.input-label {
  display: block;
  font-size: 0.8125rem;
  font-weight: 600;
  color: var(--text-secondary);
}

.number-input {
  width: 100%;
  min-height: 52px;
  padding: 0.75rem 1rem;
  border-radius: 0.85rem;
  border: 1px solid var(--border-hairline);
  background: var(--input-bg);
  color: var(--text-primary);
  font-family: 'JetBrains Mono', monospace;
  font-variant-numeric: tabular-nums;
  font-size: 1.125rem;
  font-weight: 600;
  transition: border-color 0.16s ease, box-shadow 0.16s ease;
}

.number-input::placeholder {
  color: var(--text-muted);
  font-weight: 400;
  opacity: 0.7;
}

.number-input:hover {
  border-color: var(--border-strong);
}

.number-input:focus {
  border-color: var(--accent-blue);
  box-shadow: 0 0 0 3px var(--glow-blue);
  outline: none;
}

.operations-section {
  margin-bottom: 1.5rem;
}

.operations-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.75rem;
  margin-top: 0.55rem;
}

.op-btn {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  min-height: 50px;
  padding: 0.625rem 0.9rem;
  border-radius: 0.85rem;
  border: 1px solid var(--border-hairline);
  background: var(--input-bg);
  color: var(--text-secondary);
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.16s cubic-bezier(0.16, 1, 0.3, 1),
    border-color 0.16s ease,
    background 0.16s ease,
    color 0.16s ease;
}

.op-btn:hover {
  transform: translateY(-2px);
  border-color: var(--border-strong);
  color: var(--text-primary);
}

.op-btn:active {
  transform: translateY(0);
}

.op-btn-active {
  background: var(--accent-gradient);
  border-color: transparent;
  color: #ffffff;
  box-shadow: 0 10px 24px -10px var(--glow-purple);
}

.op-btn-active:hover {
  color: #ffffff;
  background: var(--accent-gradient-hover);
}

.op-symbol {
  font-family: 'JetBrains Mono', monospace;
  font-size: 1.125rem;
  font-weight: 700;
  opacity: 0.9;
}

.actions-row {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 0.75rem;
  margin-bottom: 1.5rem;
}

.calculate-btn {
  min-height: 50px;
  padding: 0.75rem 1.5rem;
  border-radius: 0.85rem;
  border: none;
  background: var(--accent-gradient);
  color: #ffffff;
  font-size: 0.9375rem;
  font-weight: 700;
  letter-spacing: 0.01em;
  white-space: nowrap;
  cursor: pointer;
  box-shadow: 0 12px 28px -10px var(--glow-blue);
  transition: transform 0.16s cubic-bezier(0.16, 1, 0.3, 1),
    filter 0.16s ease,
    box-shadow 0.16s ease;
}

.calculate-btn:hover {
  transform: translateY(-2px);
  filter: brightness(1.06);
  box-shadow: 0 16px 32px -10px var(--glow-purple);
}

.calculate-btn:active {
  transform: translateY(0);
}

.calculate-btn:disabled {
  opacity: 0.65;
  cursor: not-allowed;
  transform: none;
}

.reset-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  min-height: 50px;
  padding: 0.75rem 1.25rem;
  border-radius: 0.85rem;
  border: 1px solid var(--border-hairline);
  background: var(--input-bg);
  color: var(--text-primary);
  font-size: 0.9375rem;
  font-weight: 600;
  white-space: nowrap;
  cursor: pointer;
  transition: transform 0.16s cubic-bezier(0.16, 1, 0.3, 1),
    background-color 0.16s ease,
    border-color 0.16s ease;
}

.reset-btn:hover {
  transform: translateY(-2px);
  border-color: var(--border-strong);
  background: var(--surface-hover);
}

.result-wrapper {
  padding-top: 1.25rem;
  border-top: 1px solid var(--border-hairline);
}

.result-display,
.result-placeholder,
.error-banner {
  border-radius: 0.95rem;
  padding: 1.125rem 1.25rem;
  animation: fadeSlideUp 0.2s cubic-bezier(0.16, 1, 0.3, 1);
}

.result-display {
  border: 1px solid var(--border-strong);
  background: var(--input-bg);
}

.result-placeholder {
  border: 1px dashed var(--border-hairline);
  background: transparent;
}

.result-meta-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  margin-bottom: 0.65rem;
}

.result-label {
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  color: var(--text-muted);
}

.result-expression {
  font-family: 'JetBrains Mono', monospace;
  font-variant-numeric: tabular-nums;
  font-size: 0.875rem;
  color: var(--text-secondary);
}

.result-value-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.result-value {
  font-family: 'JetBrains Mono', monospace;
  font-variant-numeric: tabular-nums;
  font-size: clamp(1.85rem, 3.5vw, 2.5rem);
  font-weight: 700;
  line-height: 1.15;
  color: var(--text-primary);
  word-break: break-all;
}

.result-empty-text {
  margin: 0.45rem 0 0;
  font-size: 0.875rem;
  color: var(--text-muted);
  line-height: 1.5;
}

.copy-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  min-height: 40px;
  padding: 0.5rem 0.95rem;
  border-radius: 0.7rem;
  border: 1px solid var(--border-hairline);
  background: var(--surface-elevated);
  color: var(--text-primary);
  font-size: 0.8125rem;
  font-weight: 600;
  white-space: nowrap;
  cursor: pointer;
  transition: transform 0.16s cubic-bezier(0.16, 1, 0.3, 1),
    border-color 0.16s ease,
    background-color 0.16s ease;
}

.copy-btn:hover {
  transform: translateY(-1px);
  border-color: var(--border-strong);
}

.copy-btn-success {
  background: var(--success-bg);
  border-color: var(--success-border);
  color: var(--success-text);
}

.error-banner {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
  border: 1px solid var(--error-border);
  background: var(--error-bg);
  color: var(--error-text);
}

.error-icon {
  margin-top: 0.1rem;
}

.error-copy {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.error-title {
  font-size: 0.875rem;
  font-weight: 700;
}

.error-message {
  margin: 0;
  font-size: 0.875rem;
  line-height: 1.45;
}

.history-card {
  display: flex;
  flex-direction: column;
  min-height: 360px;
}

.history-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  padding-bottom: 1rem;
  margin-bottom: 1rem;
  border-bottom: 1px solid var(--border-hairline);
}

.history-title-group {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.history-header-icon {
  color: var(--accent-blue);
}

.history-count {
  font-family: 'JetBrains Mono', monospace;
  font-variant-numeric: tabular-nums;
  font-size: 0.875rem;
  color: var(--text-muted);
}

.delete-history-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  min-height: 40px;
  padding: 0.45rem 0.85rem;
  border-radius: 0.7rem;
  border: 1px solid var(--border-hairline);
  background: var(--input-bg);
  color: var(--text-secondary);
  font-size: 0.8125rem;
  font-weight: 600;
  white-space: nowrap;
  cursor: pointer;
  transition: transform 0.16s cubic-bezier(0.16, 1, 0.3, 1),
    color 0.16s ease,
    border-color 0.16s ease,
    background-color 0.16s ease;
}

.delete-history-btn:hover:not(:disabled) {
  transform: translateY(-1px);
  color: var(--error-text);
  border-color: var(--error-border);
  background: var(--error-bg);
}

.delete-history-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.history-empty {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 2rem 1rem;
}

.history-empty-title {
  margin: 0;
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--text-primary);
}

.history-empty-copy {
  margin: 0.45rem 0 0;
  max-width: 30ch;
  font-size: 0.85rem;
  line-height: 1.5;
  color: var(--text-muted);
}

.history-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  max-height: 420px;
  overflow-y: auto;
}

.history-item {
  display: flex;
  align-items: stretch;
  gap: 0.4rem;
  border-radius: 0.85rem;
  border: 1px solid var(--border-hairline);
  background: var(--input-bg);
  transition: border-color 0.16s ease, transform 0.16s cubic-bezier(0.16, 1, 0.3, 1);
  animation: fadeSlideUp 0.18s cubic-bezier(0.16, 1, 0.3, 1);
}

.history-item:hover {
  border-color: var(--border-strong);
  transform: translateY(-1px);
}

.history-item-btn {
  flex: 1;
  min-width: 0;
  text-align: left;
  padding: 0.75rem 0.9rem;
  border: none;
  background: transparent;
  cursor: pointer;
  color: inherit;
}

.history-item-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  margin-bottom: 0.25rem;
}

.history-expression {
  font-family: 'JetBrains Mono', monospace;
  font-variant-numeric: tabular-nums;
  font-size: 0.85rem;
  color: var(--text-secondary);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.history-time {
  font-size: 0.75rem;
  color: var(--text-muted);
  white-space: nowrap;
}

.history-answer {
  font-family: 'JetBrains Mono', monospace;
  font-variant-numeric: tabular-nums;
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--text-primary);
}

.history-remove-one {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  border: none;
  border-left: 1px solid var(--border-hairline);
  background: transparent;
  color: var(--text-muted);
  cursor: pointer;
  border-top-right-radius: 0.85rem;
  border-bottom-right-radius: 0.85rem;
  transition: color 0.16s ease, background-color 0.16s ease;
}

.history-remove-one:hover {
  color: var(--error-text);
  background: var(--error-bg);
}

@keyframes fadeSlideUp {
  from {
    opacity: 0;
    transform: translateY(4px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (min-width: 640px) {
  .calc-shell {
    padding: 2rem 1.75rem 3.5rem;
  }

  .glass-card {
    padding: 2rem;
  }

  .inputs-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .operations-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}

@media (min-width: 1024px) {
  .calc-shell {
    padding: 2.5rem 2.5rem 4rem;
  }

  .calc-workspace {
    grid-template-columns: 1.2fr 0.8fr;
    gap: 1.75rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```
