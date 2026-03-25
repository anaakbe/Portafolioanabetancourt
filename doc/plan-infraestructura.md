# 🏗️ Plan de Infraestructura — Fullstack TypeScript
> Stack: Next.js · TypeScript · Vercel · GitHub · JSON como base de datos

---

## 1. Visión General

Sistema web fullstack construido sobre **Next.js 14 (App Router)** con TypeScript estricto, desplegado automáticamente en **Vercel** desde un repositorio **GitHub**. La persistencia de datos se gestiona mediante archivos `.json` dentro de una carpeta `/data`, eliminando la necesidad de un motor de base de datos convencional.

---

## 2. Stack Tecnológico

| Capa | Tecnología | Versión recomendada |
|---|---|---|
| Framework | Next.js (App Router) | 14.x |
| Lenguaje | TypeScript | 5.x |
| Estilos | Tailwind CSS | 3.x |
| Runtime | Node.js | 20 LTS |
| Deploy | Vercel | — |
| Repositorio | GitHub | — |
| "Base de datos" | JSON files (`/data`) | — |

---

## 3. Estructura del Repositorio

```
/
├── .github/
│   └── workflows/
│       └── ci.yml                  # Pipeline CI (lint + type-check)
├── data/                           # 📦 "Base de datos" JSON
│   ├── site.json                   # Configuración global del sitio
│   └── pages/
│       └── home.json               # Contenido de la Home
├── src/
│   ├── app/                        # App Router de Next.js
│   │   ├── layout.tsx              # Root layout
│   │   ├── page.tsx                # Home → ruta "/"
│   │   └── globals.css             # Estilos globales + animaciones
│   ├── lib/
│   │   └── db.ts                   # Helper: leer/escribir archivos JSON
│   ├── types/
│   │   └── index.ts                # Tipos e interfaces globales
│   └── components/
│       └── HolaMundo.tsx           # Componente principal con efecto
├── public/                         # Assets estáticos
├── .env.local                      # Variables de entorno locales
├── .env.example                    # Plantilla de variables de entorno
├── next.config.ts                  # Configuración Next.js
├── tailwind.config.ts              # Configuración Tailwind
├── tsconfig.json                   # Configuración TypeScript estricta
├── package.json
└── README.md
```

---

## 4. Arquitectura de Datos (JSON como DB)

### 4.1 Principio de funcionamiento

Los archivos `.json` en `/data` actúan como tablas. El helper `src/lib/db.ts` expone funciones tipadas para leer y escribir datos, simulando operaciones CRUD.

```
/data
  └── site.json          →  "tabla" de configuración global
  └── pages/
        └── home.json    →  "tabla" de contenido de la página Home
```

### 4.2 Esquema `data/pages/home.json`

```json
{
  "hero": {
    "title": "Hola Mundo",
    "subtitle": "Bienvenido al sistema",
    "effect": "glitch-fade"
  }
}
```

### 4.3 Esquema `data/site.json`

```json
{
  "name": "Mi App",
  "version": "1.0.0",
  "language": "es",
  "theme": "dark"
}
```

### 4.4 Helper `src/lib/db.ts`

```typescript
import fs from "fs";
import path from "path";

const DATA_DIR = path.join(process.cwd(), "data");

export function readData<T>(filePath: string): T {
  const fullPath = path.join(DATA_DIR, filePath);
  const raw = fs.readFileSync(fullPath, "utf-8");
  return JSON.parse(raw) as T;
}

export function writeData<T>(filePath: string, data: T): void {
  const fullPath = path.join(DATA_DIR, filePath);
  fs.mkdirSync(path.dirname(fullPath), { recursive: true });
  fs.writeFileSync(fullPath, JSON.stringify(data, null, 2), "utf-8");
}
```

> ⚠️ **Nota Vercel:** Las escrituras (`writeData`) solo funcionan en rutas API durante desarrollo local. En producción Vercel el filesystem es de solo lectura; para escrituras en prod se recomienda migrar a Vercel KV o un storage externo.

---

## 5. Tipos TypeScript (`src/types/index.ts`)

```typescript
export interface HeroContent {
  title: string;
  subtitle: string;
  effect: "glitch-fade" | "typewriter" | "float";
}

export interface HomeData {
  hero: HeroContent;
}

export interface SiteConfig {
  name: string;
  version: string;
  language: string;
  theme: "dark" | "light";
}
```

---

## 6. Implementación — Página Home

### 6.1 Server Component (`src/app/page.tsx`)

```typescript
import { readData } from "@/lib/db";
import type { HomeData } from "@/types";
import HolaMundo from "@/components/HolaMundo";

export default function HomePage() {
  const { hero } = readData<HomeData>("pages/home.json");

  return (
    <main className="min-h-screen flex items-center justify-center bg-black">
      <HolaMundo title={hero.title} subtitle={hero.subtitle} />
    </main>
  );
}
```

### 6.2 Componente con efecto (`src/components/HolaMundo.tsx`)

```typescript
"use client";

import { useEffect, useState } from "react";

interface Props {
  title: string;
  subtitle: string;
}

export default function HolaMundo({ title, subtitle }: Props) {
  const [visible, setVisible] = useState(false);

  useEffect(() => {
    const timer = setTimeout(() => setVisible(true), 100);
    return () => clearTimeout(timer);
  }, []);

  return (
    <div className="text-center space-y-4">
      <h1
        className={`
          text-6xl font-bold tracking-tight text-white
          transition-all duration-1000 ease-out
          ${visible ? "opacity-100 translate-y-0" : "opacity-0 translate-y-8"}
        `}
        style={{ textShadow: "0 0 40px rgba(99,102,241,0.8)" }}
      >
        {title}
      </h1>
      <p
        className={`
          text-lg text-indigo-300
          transition-all duration-1000 delay-300 ease-out
          ${visible ? "opacity-100 translate-y-0" : "opacity-0 translate-y-4"}
        `}
      >
        {subtitle}
      </p>
    </div>
  );
}
```

### 6.3 Efecto visual (`src/app/globals.css`)

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  background: #000;
}

/* Glow pulse sobre el título */
@keyframes glow-pulse {
  0%, 100% { text-shadow: 0 0 20px rgba(99,102,241,0.6); }
  50%       { text-shadow: 0 0 60px rgba(99,102,241,1), 0 0 100px rgba(139,92,246,0.5); }
}

.glow-text {
  animation: glow-pulse 3s ease-in-out infinite;
}
```

---

## 7. Configuración TypeScript Estricta (`tsconfig.json`)

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": false,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

---

## 8. Configuración Next.js (`next.config.ts`)

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  reactStrictMode: true,
  experimental: {
    typedRoutes: true,
  },
};

export default nextConfig;
```

---

## 9. Pipeline CI/CD

### 9.1 GitHub → Vercel (automático)

```
Push a main  →  Vercel detecta cambio  →  Build automático  →  Deploy a producción
Push a PR    →  Vercel crea Preview URL  →  Review  →  Merge  →  Deploy
```

### 9.2 GitHub Actions (`.github/workflows/ci.yml`)

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      - name: Type check
        run: npx tsc --noEmit

      - name: Lint
        run: npm run lint

      - name: Build
        run: npm run build
```

---

## 10. Variables de Entorno

### `.env.example`
```env
# App
NEXT_PUBLIC_APP_NAME="Mi App"
NEXT_PUBLIC_APP_URL="https://mi-app.vercel.app"

# Entorno
NODE_ENV="development"
```

> Las variables `NEXT_PUBLIC_*` son expuestas al cliente. Las demás solo están disponibles en el servidor.

---

## 11. Configuración Vercel

| Parámetro | Valor |
|---|---|
| Framework Preset | Next.js |
| Root Directory | `/` |
| Build Command | `npm run build` |
| Output Directory | `.next` |
| Node.js Version | 20.x |
| Branch de producción | `main` |

**Pasos de vinculación:**
1. Ir a [vercel.com](https://vercel.com) → **Add New Project**
2. Importar el repositorio GitHub
3. Vercel detecta Next.js automáticamente
4. Agregar variables de entorno en **Settings → Environment Variables**
5. Click en **Deploy**

---

## 12. Scripts `package.json`

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "type-check": "tsc --noEmit"
  }
}
```

---

## 13. Dependencias

### Producción
```bash
npm install next@14 react react-dom
```

### Desarrollo
```bash
npm install -D typescript @types/node @types/react @types/react-dom \
  tailwindcss postcss autoprefixer \
  eslint eslint-config-next
```

---

## 14. Pasos de Implementación (Checklist)

```
□ 1. Crear repositorio en GitHub (visibility: public o private)
□ 2. Inicializar proyecto: npx create-next-app@latest --typescript --tailwind --app
□ 3. Configurar tsconfig.json con strict: true
□ 4. Crear estructura /data con archivos JSON iniciales
□ 5. Implementar src/lib/db.ts
□ 6. Definir tipos en src/types/index.ts
□ 7. Crear componente HolaMundo.tsx con efecto
□ 8. Implementar src/app/page.tsx (Server Component)
□ 9. Estilizar globals.css con animación glow
□ 10. Agregar .github/workflows/ci.yml
□ 11. Crear .env.example y .env.local
□ 12. Push a GitHub (rama main)
□ 13. Vincular repositorio en Vercel
□ 14. Verificar deploy y URL de producción
□ 15. Validar TypeScript: npm run type-check ✅
```

---

## 15. Criterios de Validación

| Criterio | Cómo verificar |
|---|---|
| TypeScript sin errores | `npm run type-check` → sin output |
| Home renderiza "Hola Mundo" centrado | Abrir URL en browser |
| Efecto de aparición elegante | Observar animación fade + glow al cargar |
| Datos leídos desde JSON | Cambiar `title` en `home.json` y hacer rebuild |
| Deploy automático funciona | Push a `main` → nueva URL en Vercel |
| CI pasa en GitHub Actions | Badge verde en el repositorio |

---

*Plan generado para arquitectura Fullstack TypeScript · Next.js 14 · Vercel · GitHub · JSON DB*
