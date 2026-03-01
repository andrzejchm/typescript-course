# 19 — Vite + React SPA

You're building an internal tool. You don't need SSR, ISR, or server components. Vite gives you a fast dev server, optimized builds, and zero framework opinions about how you fetch data or manage state. Think of it as the frontend equivalent of choosing Express over NestJS — less magic, more control.

---

## 1) What Vite Is

Mental model for Flutter devs:
- Flutter's `flutter run` = Vite's dev server (hot reload, fast feedback)
- Flutter's `flutter build` = Vite's `vite build` (optimized production output)
- `pubspec.yaml` = `vite.config.ts` (plugins, build settings)

What Vite actually does:
- **Dev server**: serves your source files using native ES modules. No bundling during dev — that's why it's fast. Changes reflect in <50ms (HMR).
- **Build**: uses Rollup under the hood to produce optimized, minified, code-split bundles for production.
- **Plugin system**: extends functionality (React, SVG imports, PWA, etc.)

Why NOT Next.js for an internal app:
| Concern | Next.js | Vite + React |
|---------|---------|-------------|
| SSR/SSG | Built-in (you don't need it) | Not included (you don't need it) |
| Routing | File-based (opinionated) | You choose (react-router, TanStack Router) |
| Data fetching | Server Components, server actions | React Query (you're using this anyway) |
| Build complexity | Node server required at runtime | Static files — serve from anywhere |
| Bundle size | Larger (framework runtime) | Smaller (just React + your code) |
| Deployment | Needs Node.js process | Static files → Nginx, CDN, Cloud Storage |
| Learning curve | High (RSC, hydration, caching) | Low (it's just React) |

For an internal tool with 10-50 users and a NestJS API: Vite wins on simplicity.

## 2) Project Setup

```bash
# Create new Vite + React + TypeScript project
pnpm create vite@latest apps/web -- --template react-ts

# Or in your existing monorepo
cd apps/web
pnpm add -D vite @vitejs/plugin-react
```

Project structure (what you get):
```
apps/web/
├── index.html          # Entry point (not in /public — Vite serves it directly)
├── src/
│   ├── main.tsx        # React root mount (like main.dart → runApp())
│   ├── App.tsx         # Root component (like MaterialApp)
│   ├── assets/         # Static assets (images, fonts)
│   └── vite-env.d.ts   # Type declarations for Vite-specific imports
├── public/             # Files served as-is (favicon, robots.txt)
├── vite.config.ts      # Build & dev config
├── tsconfig.json
├── tsconfig.app.json
└── package.json
```

Flutter mapping:
| Vite/React | Flutter |
|-----------|---------|
| `index.html` | Native host (AndroidManifest, Info.plist) |
| `src/main.tsx` | `lib/main.dart` |
| `App.tsx` | `MaterialApp` |
| `vite.config.ts` | `pubspec.yaml` + build config |
| `public/` | `assets/` in pubspec |

## 3) Vite Config

```typescript
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "path";

export default defineConfig({
  plugins: [react()],
  
  // Path aliases (like import aliases in tsconfig)
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
  
  // Dev server config
  server: {
    port: 3000,
    
    // Proxy API requests to your NestJS backend
    // This avoids CORS issues during development
    proxy: {
      "/api": {
        target: "http://localhost:4000",
        changeOrigin: true,
      },
      "/auth": {
        target: "http://localhost:4000",
        changeOrigin: true,
      },
    },
  },
  
  // Build config
  build: {
    outDir: "dist",
    sourcemap: true,  // Enable for Sentry error tracking
    
    // Split vendor chunks for better caching
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ["react", "react-dom"],
          router: ["react-router-dom"],
          query: ["@tanstack/react-query"],
          ui: ["@radix-ui/react-dialog", "@radix-ui/react-popover"],
          maps: ["maplibre-gl", "react-map-gl"],
        },
      },
    },
  },
});
```

Key config options explained:
- **`server.proxy`**: forwards `/api/*` requests to your NestJS backend during dev. In production, Nginx or your reverse proxy does this.
- **`resolve.alias`**: lets you write `import { Button } from "@/components/ui/button"` instead of `../../../components/ui/button`. Same concept as barrel files in Dart.
- **`build.rollupOptions.manualChunks`**: splits the bundle so vendor libraries are cached separately from your app code. When you deploy a fix, users only re-download your code, not React itself.

## 4) Environment Variables

Vite only exposes env vars prefixed with `VITE_` to the browser (security — prevents leaking server secrets).

```bash
# .env (all environments)
VITE_API_URL=/api
VITE_APP_NAME=OOH Manager

# .env.development (dev overrides)
VITE_API_URL=http://localhost:4000/api

# .env.production
VITE_API_URL=https://api.oohmanager.com

# .env.local (gitignored, machine-specific overrides)
VITE_MAPLIBRE_KEY=your-key-here
```

```typescript
export {};

// Access in code (fully typed)
const apiUrl = import.meta.env.VITE_API_URL;
const appName = import.meta.env.VITE_APP_NAME;
const isDev = import.meta.env.DEV;   // true in dev server
const isProd = import.meta.env.PROD;  // true in production build
```

```typescript
// Type declarations (src/vite-env.d.ts)
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_API_URL: string;
  readonly VITE_APP_NAME: string;
  readonly VITE_MAPLIBRE_KEY: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

Flutter analogy: `import.meta.env` is like `--dart-define` or `String.fromEnvironment()` — compile-time values baked into the bundle.

**Pitfall**: env vars are baked into the JS bundle at build time. If you change `VITE_API_URL`, you must rebuild. For values that need to change without rebuilding, use a runtime config endpoint (`/config.json` served by your API or Nginx).

## 5) Client-Side Routing

Without Next.js file-based routing, you choose your own router. **React Router** is the standard:

```bash
pnpm add react-router-dom
```

```tsx
// src/main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import { QueryClientProvider } from "@tanstack/react-query";
import { queryClient } from "@/lib/query-client";
import { App } from "@/App";
import "@/index.css";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        <App />
      </BrowserRouter>
    </QueryClientProvider>
  </StrictMode>
);
```

```tsx
// src/App.tsx
import { Routes, Route, Navigate } from "react-router-dom";
import { AuthGuard } from "@/components/auth-guard";
import { DashboardLayout } from "@/layouts/dashboard-layout";
import { LoginPage } from "@/pages/login";
import { InventoryPage } from "@/pages/inventory";
import { ReservationsPage } from "@/pages/reservations";
import { MapPage } from "@/pages/map";
import { OffersPage } from "@/pages/offers";
import { OfferDetailPage } from "@/pages/offer-detail";

export function App() {
  return (
    <Routes>
      <Route path="/login" element={<LoginPage />} />
      
      {/* Protected routes */}
      <Route element={<AuthGuard />}>
        <Route element={<DashboardLayout />}>
          <Route path="/" element={<Navigate to="/inventory" replace />} />
          <Route path="/inventory" element={<InventoryPage />} />
          <Route path="/reservations" element={<ReservationsPage />} />
          <Route path="/map" element={<MapPage />} />
          <Route path="/offers" element={<OffersPage />} />
          <Route path="/offers/:id" element={<OfferDetailPage />} />
        </Route>
      </Route>
      
      <Route path="*" element={<Navigate to="/" replace />} />
    </Routes>
  );
}
```

Flutter mapping:
| React Router | GoRouter |
|-------------|----------|
| `<BrowserRouter>` | `GoRouter()` |
| `<Routes>` | `routes: [...]` |
| `<Route path="/inventory">` | `GoRoute(path: '/inventory')` |
| `<Navigate to>` | `redirect:` |
| `useNavigate()` | `context.go()` / `context.push()` |
| `useParams()` | `GoRouterState.pathParameters` |
| `<Outlet />` | `child` in ShellRoute |
| `<AuthGuard>` (layout route) | `redirect:` guard in GoRouter |

**SPA catch-all**: since all routing is client-side, your production server must return `index.html` for all routes. Otherwise, refreshing `/inventory` gives a 404. See Section 8 (Deployment).

## 6) Dev Workflow

```bash
# Start dev server (HMR, proxy, fast refresh)
pnpm dev

# Type-check (Vite does NOT type-check — it only transforms)
pnpm tsc --noEmit

# Build for production
pnpm build

# Preview production build locally
pnpm preview
```

**Important**: Vite intentionally skips type-checking during dev for speed. Run `tsc` separately (in your editor, in CI, or as a parallel process). This is different from `flutter analyze` which runs automatically.

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "typecheck": "tsc --noEmit",
    "lint": "eslint src/",
    "check": "tsc --noEmit && eslint src/"
  }
}
```

HMR (Hot Module Replacement):
- Change a component → only that component re-renders, state preserved
- Change CSS → injected instantly, no page reload
- Change `vite.config.ts` → full server restart (rare)

Flutter analogy: HMR is like hot reload but even faster. Hot restart equivalent = full page reload (Ctrl+R).

## 7) Integration with Your Stack

Everything you planned works unchanged with Vite:

### shadcn/ui + Tailwind
```bash
# Initialize Tailwind
pnpm add -D tailwindcss @tailwindcss/vite

# Initialize shadcn (it detects Vite automatically)
pnpx shadcn@latest init
```

```typescript
// vite.config.ts — add Tailwind plugin
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
  // ...
});
```

### React Query (data fetching)
Works identically. No changes needed — React Query doesn't care if you use Vite or Next.js.

### React Hook Form + Zod
Works identically. Forms are pure client-side.

### MapLibre
```typescript
// vite.config.ts — MapLibre GL needs this for the worker
export default defineConfig({
  // ...
  optimizeDeps: {
    include: ["maplibre-gl"],
  },
  worker: {
    format: "es",
  },
});
```

### Shared packages (monorepo)
Your `packages/contracts` (shared Zod schemas) work via pnpm workspaces:
```typescript
export {};

// Import from shared package — same as with Next.js
import { MediaSchema, ReservationSchema } from "@ooh/contracts";
```

## 8) Production Deployment

Vite builds to static files. No Node.js runtime needed.

```bash
pnpm build
# Output in dist/:
#   dist/index.html
#   dist/assets/index-a1b2c3.js    (your code)
#   dist/assets/vendor-d4e5f6.js   (React etc.)
#   dist/assets/index-g7h8i9.css   (styles)
```

### Option A: Nginx on your VM (Phase 1)
```nginx
# /etc/nginx/sites-available/ooh-web
server {
    listen 80;
    server_name oohmanager.com;
    root /var/www/ooh-web/dist;
    
    # SPA catch-all: serve index.html for all routes
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # Proxy API requests to NestJS
    location /api/ {
        proxy_pass http://localhost:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    # Cache static assets aggressively (they have content hashes)
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # Gzip
    gzip on;
    gzip_types text/css application/javascript application/json;
}
```

### Option B: Docker (recommended for consistency)
```dockerfile
# Dockerfile
FROM node:22-slim AS builder
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile
COPY . .
RUN pnpm build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

```yaml
# docker-compose.yml (Phase 1 VM)
services:
  web:
    build: ./apps/web
    ports:
      - "80:80"
    depends_on:
      - api
  
  api:
    build: ./apps/api
    ports:
      - "4000:4000"
    environment:
      - DATABASE_URL=postgres://...
      - REDIS_URL=redis://redis:6379
    depends_on:
      - postgres
      - redis
  
  worker:
    build: ./apps/worker
    environment:
      - DATABASE_URL=postgres://...
      - REDIS_URL=redis://redis:6379
    depends_on:
      - postgres
      - redis
  
  postgres:
    image: postgis/postgis:16-3.4
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=ooh_manager
      - POSTGRES_PASSWORD=${DB_PASSWORD}
  
  redis:
    image: redis:7-alpine
    volumes:
      - redisdata:/data

volumes:
  pgdata:
  redisdata:
```

### Option C: Cloud Storage + CDN (Phase 2+)
```bash
# Upload to GCS
gsutil -m rsync -r -d dist/ gs://ooh-manager-web/

# Set up Cloud CDN in front of the bucket (via Terraform)
# Users hit CDN edge → GCS bucket → your static files
```

The beauty of an SPA: your frontend is just files. Deploy by copying files. No Node.js process to manage, no memory leaks, no crashes, no restarts.

## 9) Monorepo Setup with Turborepo

In your Turborepo monorepo, the Vite app is just another workspace:

```
ooh-manager/
├── apps/
│   ├── web/          # Vite + React SPA
│   │   ├── vite.config.ts
│   │   └── package.json
│   ├── api/          # NestJS
│   └── worker/       # NestJS + BullMQ
├── packages/
│   ├── contracts/    # Shared Zod schemas
│   └── ui/           # Shared UI components (optional)
├── turbo.json
├── pnpm-workspace.yaml
└── package.json
```

```yaml
# pnpm-workspace.yaml
packages:
  - "apps/*"
  - "packages/*"
```

```json
{
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "dev": {
      "persistent": true,
      "cache": false
    },
    "typecheck": {
      "dependsOn": ["^build"]
    }
  }
}
```

```bash
# Run all apps in dev mode simultaneously
turbo dev

# Build everything (respects dependency order)
turbo build

# Type-check everything
turbo typecheck
```

## 10) Performance Optimization

### Bundle analysis
```bash
# See what's in your bundle
pnpm add -D rollup-plugin-visualizer
```

```typescript
// vite.config.ts
import { visualizer } from "rollup-plugin-visualizer";

export default defineConfig({
  plugins: [
    react(),
    visualizer({ open: true }),  // Opens a treemap after build
  ],
});
```

### Lazy loading routes (code splitting)
```tsx
import { lazy, Suspense } from "react";

// Each page loads only when navigated to
const InventoryPage = lazy(() => import("@/pages/inventory"));
const MapPage = lazy(() => import("@/pages/map"));
const OffersPage = lazy(() => import("@/pages/offers"));

// In your routes
<Route
  path="/map"
  element={
    <Suspense fallback={<PageSkeleton />}>
      <MapPage />
    </Suspense>
  }
/>
```

Flutter analogy: lazy loading is like deferred components / deferred imports in Dart. The code isn't loaded until you navigate there.

### Image optimization
```bash
pnpm add -D vite-plugin-image-optimizer
```

### Preload critical chunks
```html
<!-- Vite auto-adds modulepreload for entry chunks in index.html -->
<!-- For critical routes, you can add manual preloads -->
<link rel="modulepreload" href="/assets/vendor-d4e5f6.js" />
```

## 11) Common Pitfalls

1. **Forgetting `tsc` in CI** — Vite doesn't type-check. Your build succeeds with type errors. Always run `tsc --noEmit` before or alongside `vite build`.

2. **SPA routing 404s** — Refreshing `/inventory` returns 404 from Nginx because the file doesn't exist. Fix: `try_files $uri /index.html` (see Section 8).

3. **Env vars not updating** — `VITE_*` vars are baked at build time. Changed the API URL? Rebuild. For runtime config, serve a `/config.json` from your API.

4. **Large bundle from barrel exports** — If `@ooh/ui` re-exports everything from one `index.ts`, Vite may not tree-shake well. Use direct imports: `import { Button } from "@ooh/ui/button"` not `import { Button } from "@ooh/ui"`.

5. **MapLibre CSS missing** — MapLibre needs its CSS imported explicitly:
```typescript
import "maplibre-gl/dist/maplibre-gl.css";
```

6. **Proxy only works in dev** — `server.proxy` is dev-only. In production, Nginx/your reverse proxy must handle the routing.

7. **CORS confusion** — In dev, the proxy avoids CORS. In production without a proxy (separate domains), your NestJS API must set CORS headers. Pick one strategy and stick with it.

## 12) Vite vs Next.js — Decision Framework

When to use which:

| Choose Vite + React when... | Choose Next.js when... |
|-----------------------------|----------------------|
| Internal tool / dashboard | Public-facing marketing site |
| No SEO needed | SEO is critical |
| All data via API (React Query) | Need server-side data fetching |
| Small team, simple deployment | Team has Next.js experience |
| Want full control over architecture | Want conventions/guardrails |
| Static hosting is fine | Need edge/serverless features |

For OOH Manager: internal tool, NestJS API owns all business logic, 1-2 devs, simple GCP deployment → **Vite is the right call**.

## 13) Practice Tasks

1. **Scaffold a project.** Run `pnpm create vite@latest` with the `react-ts` template. Start the dev server. Change a component and observe HMR.

2. **Add path aliases.** Configure `@/` alias in both `vite.config.ts` and `tsconfig.json`. Create a component in `src/components/` and import it using the alias.

3. **Set up routing.** Install `react-router-dom`. Create 3 pages with a shared layout (sidebar + outlet). Add a catch-all redirect. Test that browser refresh works on a nested route.

4. **Configure API proxy.** Add a proxy rule for `/api` pointing to a local server (or use a mock). Verify requests from the browser go through the proxy without CORS issues.

5. **Production build.** Run `vite build`. Inspect the `dist/` output. Serve it with `vite preview`. Verify routing works, assets load, and the bundle is split as expected.

6. **Docker deployment.** Write a multi-stage Dockerfile (build with Node, serve with Nginx). Include an Nginx config with SPA catch-all and asset caching. Build and run the container.

---

**Previous:** [18-infrastructure-as-code.md](./18-infrastructure-as-code.md) - Infrastructure as Code
**Next:** [20-exercises.md](./20-exercises.md) - Production Exercises
