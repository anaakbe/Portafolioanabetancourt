# 🚀 Plan de Implementación por Fases
> Fullstack TypeScript · Next.js 14 · Vercel · GitHub · JSON DB

---

## Resumen Ejecutivo

| Fase | Nombre | Duración estimada | Entregable clave |
|------|--------|-------------------|-----------------|
| 0 | Preparación del entorno | 1 día | Entorno local listo |
| 1 | Scaffolding del proyecto | 1 día | Repositorio base en GitHub |
| 2 | Capa de datos JSON | 1 día | Helper DB + tipos funcionando |
| 3 | Home "Hola Mundo" | 1 día | Página desplegada con efecto |
| 4 | CI/CD y Deploy | 1 día | Pipeline verde + URL en Vercel |
| 5 | Validación y cierre | 1 día | Todos los criterios cumplidos |

**Duración total estimada:** 5–6 días de trabajo efectivo

---

## FASE 0 — Preparación del Entorno
> 🎯 Objetivo: Tener todas las herramientas instaladas y cuentas vinculadas antes de escribir una sola línea de código.

### 0.1 Requisitos de sistema

```
□ Node.js v20 LTS instalado  →  node -v  (debe mostrar v20.x.x)
□ npm v10+                   →  npm -v
□ Git instalado              →  git --version
□ VS Code (recomendado)      →  code --version
```

### 0.2 Extensiones VS Code recomendadas

```
□ ESLint                  (dbaeumer.vscode-eslint)
□ Prettier                (esbenp.prettier-vscode)
□ Tailwind CSS IntelliSense (bradlc.vscode-tailwindcss)
□ TypeScript Hero         (ms-vscode.vscode-typescript-next)
□ Error Lens              (usernamehereohwait.errorlens)
```

### 0.3 Cuentas y accesos

```
□ Cuenta GitHub activa
□ Cuenta Vercel activa (registrar con la misma cuenta de GitHub)
□ Vercel vinculado a GitHub:
      Vercel Dashboard → Settings → Integrations → GitHub → Connect
```

### 0.4 Configuración Git local

```bash
git config --global user.name  "Tu Nombre"
git config --global user.email "tu@email.com"
git config --global init.defaultBranch main
```

### ✅ Criterio de salida Fase 0
- `node -v` retorna `v20.x.x`
- GitHub y Vercel vinculados correctamente
- VS Code con extensiones activas

---

## FASE 1 — Scaffolding del Proyecto
> 🎯 Objetivo: Crear la estructura base del proyecto con Next.js, TypeScript y Tailwind, y subirla a GitHub.

### 1.1 Crear el proyecto con Create Next App

```bash
npx create-next-app@14 nombre-de-tu-proyecto \
  --typescript \
  --tailwind \
  --app \
  --src-dir \
  --import-alias "@/*" \
  --no-eslint
```

> Responde `Yes` a todas las opciones del wizard.

### 1.2 Ingresar al proyecto e instalar dependencias de desarrollo

```bash
cd nombre-de-tu-proyecto

npm install -D eslint eslint-config-next @typescript-eslint/eslint-plugin
```

### 1.3 Configurar TypeScript estricto

Reemplazar el contenido de `tsconfig.json`:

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

### 1.4 Configurar `next.config.ts`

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

### 1.5 Configurar scripts en `package.json`

```json
{
  "scripts": {
    "dev":        "next dev",
    "build":      "next build",
    "start":      "next start",
    "lint":       "next lint",
    "type-check": "tsc --noEmit"
  }
}
```

### 1.6 Crear la estructura de carpetas base

```bash
mkdir -p src/lib src/types src/components
mkdir -p data/pages
mkdir -p .github/workflows
```

### 1.7 Crear `.gitignore` y `.env.example`

`.env.example`:
```env
NEXT_PUBLIC_APP_NAME="Mi App"
NEXT_PUBLIC_APP_URL="https://mi-app.vercel.app"
NODE_ENV="development"
```

`.env.local` (no se sube a GitHub):
```env
NEXT_PUBLIC_APP_NAME="Mi App"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
NODE_ENV="development"
```

### 1.8 Crear repositorio en GitHub y hacer primer push

```bash
# Inicializar Git si no está inicializado
git init

# Agregar todos los archivos
git add .
git commit -m "feat: scaffolding inicial del proyecto"

# Crear repositorio en GitHub (vía CLI o manualmente en github.com)
gh repo create nombre-de-tu-proyecto --public --source=. --remote=origin --push
# — O manualmente —
git remote add origin https://github.com/TU_USUARIO/nombre-de-tu-proyecto.git
git push -u origin main
```

### ✅ Criterio de salida Fase 1
- `npm run dev` levanta el servidor en `localhost:3000` sin errores
- `npm run type-check` retorna sin errores
- Repositorio visible en GitHub con estructura de carpetas correcta

---

## FASE 2 — Capa de Datos JSON
> 🎯 Objetivo: Implementar la "base de datos" JSON con su helper tipado, y definir todos los tipos del sistema.

### 2.1 Crear los archivos JSON de datos

**`data/site.json`**
```json
{
  "name": "Mi App",
  "version": "1.0.0",
  "language": "es",
  "theme": "dark"
}
```

**`data/pages/home.json`**
```json
{
  "hero": {
    "title": "Hola Mundo",
    "subtitle": "Bienvenido al sistema",
    "effect": "glitch-fade"
  }
}
```

### 2.2 Crear los tipos globales (`src/types/index.ts`)

```typescript
// Tipos de configuración del sitio
export interface SiteConfig {
  name: string;
  version: string;
  language: string;
  theme: "dark" | "light";
}

// Tipos del contenido hero
export interface HeroContent {
  title: string;
  subtitle: string;
  effect: "glitch-fade" | "typewriter" | "float";
}

// Tipos de la página Home
export interface HomeData {
  hero: HeroContent;
}
```

### 2.3 Implementar el helper de base de datos (`src/lib/db.ts`)

```typescript
import fs from "fs";
import path from "path";

const DATA_DIR = path.join(process.cwd(), "data");

/**
 * Lee un archivo JSON de la carpeta /data y lo retorna tipado.
 * @param filePath - Ruta relativa desde /data. Ej: "pages/home.json"
 */
export function readData<T>(filePath: string): T {
  const fullPath = path.join(DATA_DIR, filePath);

  if (!fs.existsSync(fullPath)) {
    throw new Error(`[DB] Archivo no encontrado: ${fullPath}`);
  }

  const raw = fs.readFileSync(fullPath, "utf-8");

  try {
    return JSON.parse(raw) as T;
  } catch {
    throw new Error(`[DB] Error al parsear JSON: ${fullPath}`);
  }
}

/**
 * Escribe datos tipados en un archivo JSON dentro de /data.
 * ⚠️ Solo disponible en entorno local (Vercel es read-only en producción).
 * @param filePath - Ruta relativa desde /data. Ej: "pages/home.json"
 * @param data - Objeto a persistir
 */
export function writeData<T>(filePath: string, data: T): void {
  const fullPath = path.join(DATA_DIR, filePath);
  fs.mkdirSync(path.dirname(fullPath), { recursive: true });
  fs.writeFileSync(fullPath, JSON.stringify(data, null, 2), "utf-8");
}
```

### 2.4 Verificar que TypeScript resuelve los tipos correctamente

```bash
npm run type-check
```

> No debe haber errores. Si los hay, revisar que `resolveJsonModule: true` esté en `tsconfig.json`.

### 2.5 Commit de la capa de datos

```bash
git add .
git commit -m "feat: capa de datos JSON + tipos + helper db"
git push
```

### ✅ Criterio de salida Fase 2
- `data/site.json` y `data/pages/home.json` existen con contenido válido
- `src/types/index.ts` tiene todos los tipos definidos
- `src/lib/db.ts` compila sin errores con TypeScript estricto
- `npm run type-check` pasa limpio ✅

---

## FASE 3 — Home "Hola Mundo" con Efecto Elegante
> 🎯 Objetivo: Construir la página principal que consume datos del JSON y muestra "Hola Mundo" centrado con una animación elegante.

### 3.1 Configurar estilos globales con animaciones (`src/app/globals.css`)

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Reset y base */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #000;
  font-family: 'Inter', system-ui, sans-serif;
  overflow: hidden;
}

/* Fondo con gradiente animado */
@keyframes bg-shift {
  0%   { background-position: 0% 50%; }
  50%  { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.animated-bg {
  background: linear-gradient(-45deg, #000000, #0d0d1a, #0f0a2e, #000000);
  background-size: 400% 400%;
  animation: bg-shift 12s ease infinite;
}

/* Glow pulsante sobre el título */
@keyframes glow-pulse {
  0%, 100% {
    text-shadow:
      0 0 20px rgba(99, 102, 241, 0.6),
      0 0 40px rgba(99, 102, 241, 0.3);
  }
  50% {
    text-shadow:
      0 0 40px rgba(99, 102, 241, 1),
      0 0 80px rgba(139, 92, 246, 0.7),
      0 0 120px rgba(167, 139, 250, 0.3);
  }
}

.glow-text {
  animation: glow-pulse 3s ease-in-out infinite;
}

/* Partículas decorativas */
@keyframes float-particle {
  0%   { transform: translateY(0px) translateX(0px); opacity: 0; }
  10%  { opacity: 1; }
  90%  { opacity: 1; }
  100% { transform: translateY(-120px) translateX(30px); opacity: 0; }
}

.particle {
  position: absolute;
  width: 4px;
  height: 4px;
  background: rgba(99, 102, 241, 0.6);
  border-radius: 50%;
  animation: float-particle linear infinite;
}

/* Línea decorativa bajo el título */
@keyframes line-expand {
  from { width: 0%; opacity: 0; }
  to   { width: 100%; opacity: 1; }
}

.expand-line {
  animation: line-expand 1.2s ease-out 0.8s both;
}
```

### 3.2 Crear el componente `HolaMundo` (`src/components/HolaMundo.tsx`)

```typescript
"use client";

import { useEffect, useState } from "react";

interface Props {
  title: string;
  subtitle: string;
}

const PARTICLES = Array.from({ length: 12 }, (_, i) => ({
  id: i,
  left: `${8 + i * 7.5}%`,
  delay: `${i * 0.4}s`,
  duration: `${3 + (i % 4)}s`,
}));

export default function HolaMundo({ title, subtitle }: Props) {
  const [visible, setVisible] = useState<boolean>(false);

  useEffect(() => {
    const timer = setTimeout(() => setVisible(true), 150);
    return () => clearTimeout(timer);
  }, []);

  return (
    <div className="relative flex flex-col items-center justify-center text-center px-8">

      {/* Partículas flotantes */}
      {PARTICLES.map((p) => (
        <span
          key={p.id}
          className="particle"
          style={{
            left: p.left,
            bottom: "0",
            animationDelay: p.delay,
            animationDuration: p.duration,
          }}
        />
      ))}

      {/* Título principal */}
      <h1
        className={`
          text-7xl md:text-8xl font-black tracking-tighter text-white glow-text
          transition-all duration-1000 ease-out
          ${visible ? "opacity-100 translate-y-0 scale-100" : "opacity-0 translate-y-12 scale-95"}
        `}
      >
        {title}
      </h1>

      {/* Línea decorativa */}
      <div
        className={`
          my-4 h-px bg-gradient-to-r from-transparent via-indigo-500 to-transparent
          expand-line
          ${visible ? "block" : "hidden"}
        `}
        style={{ width: "280px" }}
      />

      {/* Subtítulo */}
      <p
        className={`
          text-xl md:text-2xl text-indigo-300 font-light tracking-widest uppercase
          transition-all duration-1000 delay-500 ease-out
          ${visible ? "opacity-100 translate-y-0" : "opacity-0 translate-y-6"}
        `}
      >
        {subtitle}
      </p>

      {/* Badge de validación TypeScript */}
      <div
        className={`
          mt-8 px-4 py-2 rounded-full border border-indigo-800
          bg-indigo-950/50 backdrop-blur-sm
          text-xs text-indigo-400 tracking-widest uppercase
          transition-all duration-1000 delay-700 ease-out
          ${visible ? "opacity-100 translate-y-0" : "opacity-0 translate-y-4"}
        `}
      >
        ⚡ TypeScript · Next.js 14 · Vercel
      </div>
    </div>
  );
}
```

### 3.3 Implementar el Root Layout (`src/app/layout.tsx`)

```typescript
import type { Metadata } from "next";
import { readData } from "@/lib/db";
import type { SiteConfig } from "@/types";
import "./globals.css";

const site = readData<SiteConfig>("site.json");

export const metadata: Metadata = {
  title: site.name,
  description: `${site.name} v${site.version}`,
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang={site.language}>
      <body className="animated-bg">{children}</body>
    </html>
  );
}
```

### 3.4 Implementar la página Home (`src/app/page.tsx`)

```typescript
import { readData } from "@/lib/db";
import type { HomeData } from "@/types";
import HolaMundo from "@/components/HolaMundo";

export default function HomePage() {
  const { hero } = readData<HomeData>("pages/home.json");

  return (
    <main className="min-h-screen flex items-center justify-center">
      <HolaMundo
        title={hero.title}
        subtitle={hero.subtitle}
      />
    </main>
  );
}
```

### 3.5 Ejecutar en local y validar visualmente

```bash
npm run dev
# Abrir http://localhost:3000
```

Verificar:
```
□ "Hola Mundo" aparece centrado vertical y horizontalmente
□ Efecto fade-in + escala al cargar (duración ~1s)
□ Glow púrpura pulsante sobre el texto
□ Línea decorativa se expande bajo el título
□ Subtítulo aparece con delay
□ Badge "TypeScript · Next.js 14 · Vercel" visible
□ Partículas flotando en el fondo
□ Fondo con gradiente animado oscuro
```

### 3.6 Validar TypeScript y hacer commit

```bash
npm run type-check
npm run build

git add .
git commit -m "feat: Home HolaMundo con efecto elegante y datos desde JSON"
git push
```

### ✅ Criterio de salida Fase 3
- Página renderiza correctamente en `localhost:3000`
- Todos los efectos visuales funcionan
- `npm run build` completa sin errores ni warnings de TypeScript
- Datos (`title`, `subtitle`) provienen del archivo JSON, no hardcodeados

---

## FASE 4 — CI/CD y Deploy en Vercel
> 🎯 Objetivo: Automatizar la validación de calidad y publicar el proyecto en Vercel con deploy continuo.

### 4.1 Crear el workflow de GitHub Actions (`.github/workflows/ci.yml`)

```yaml
name: CI — Quality Gate

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  quality:
    name: Type Check · Lint · Build
    runs-on: ubuntu-latest

    steps:
      - name: 📥 Checkout del repositorio
        uses: actions/checkout@v4

      - name: ⚙️ Setup Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"

      - name: 📦 Instalar dependencias
        run: npm ci

      - name: 🔷 TypeScript — verificar tipos
        run: npx tsc --noEmit

      - name: 🔍 ESLint — verificar código
        run: npm run lint

      - name: 🏗️ Build de producción
        run: npm run build

      - name: ✅ Todos los checks pasaron
        run: echo "Pipeline completado exitosamente"
```

### 4.2 Vincular el proyecto en Vercel

**Pasos en la interfaz de Vercel:**

```
1. Ir a https://vercel.com/dashboard
2. Click en "Add New..." → "Project"
3. Seleccionar "Import Git Repository"
4. Buscar y seleccionar tu repositorio de GitHub
5. Configurar el proyecto:
   - Framework Preset: Next.js (auto-detectado)
   - Root Directory: ./  (dejar vacío)
   - Build Command: npm run build
   - Output Directory: .next
   - Install Command: npm ci
6. Agregar variables de entorno:
   - NEXT_PUBLIC_APP_NAME = "Mi App"
   - NEXT_PUBLIC_APP_URL  = "https://TU-PROYECTO.vercel.app"
7. Click en "Deploy"
```

### 4.3 Configurar rama de producción en Vercel

```
Vercel Dashboard → Tu Proyecto → Settings → Git
  → Production Branch: main
  → Preview Branches: All branches except production
```

### 4.4 Verificar el flujo completo de deploy

```
□ Push a main                →  deploy automático a producción
□ Push a rama feature/xxx    →  deploy automático a Preview URL
□ Pull Request abierto       →  Vercel comenta con Preview URL en el PR
□ GitHub Actions             →  pipeline verde en cada push
```

### 4.5 Hacer push final para disparar deploy completo

```bash
git add .
git commit -m "ci: agregar GitHub Actions CI pipeline"
git push origin main
```

### 4.6 Validar el deploy en Vercel

```
□ Dashboard Vercel muestra "Ready" con checkmark verde
□ URL de producción abre el Home correctamente
□ Efectos visuales funcionan igual que en local
□ GitHub Actions muestra check verde en el commit
```

### ✅ Criterio de salida Fase 4
- URL de producción pública en `*.vercel.app` funcional
- GitHub Actions pipeline verde ✅
- Deploy automático confirmado (nuevo push → nueva versión en Vercel)
- Preview URLs activas para ramas y PRs

---

## FASE 5 — Validación Final y Cierre
> 🎯 Objetivo: Ejecutar todos los criterios de aceptación del sistema y documentar el resultado.

### 5.1 Checklist de validación completa

#### TypeScript
```
□ npm run type-check     →  0 errores, 0 warnings
□ npm run build          →  Compilación exitosa
□ strict: true activo    →  Verificado en tsconfig.json
□ Tipos tipados          →  SiteConfig, HomeData, HeroContent definidos
```

#### Funcionalidad Visual
```
□ "Hola Mundo" centrado perfectamente (horizontal y vertical)
□ Animación fade-in funciona al cargar la página
□ Glow pulsante visible en el título
□ Línea decorativa se expande suavemente
□ Partículas flotantes activas
□ Fondo con gradiente animado oscuro
□ Badge de stack tecnológico visible
```

#### Capa de Datos JSON
```
□ Cambiar title en data/pages/home.json  →  Rebuild refleja el cambio
□ Cambiar subtitle                       →  Rebuild refleja el cambio
□ readData<T> retorna el tipo correcto   →  Sin cast manual necesario
```

#### CI/CD
```
□ Push a main            →  Deploy automático en Vercel (<2 min)
□ GitHub Actions verde   →  type-check + lint + build pasaron
□ Preview URL en PR      →  Vercel comenta automáticamente
```

#### Producción
```
□ URL pública accesible  →  https://TU-PROYECTO.vercel.app
□ Performance Vercel     →  Build time < 60 segundos
□ HTTPS activo           →  Certificado SSL automático de Vercel
□ Variables de entorno   →  Configuradas en Vercel Dashboard
```

### 5.2 Actualizar README.md del repositorio

```markdown
# Nombre del Proyecto

Stack: Next.js 14 · TypeScript · Tailwind CSS · Vercel

## Desarrollo local

\`\`\`bash
npm install
cp .env.example .env.local
npm run dev
\`\`\`

## Scripts disponibles

| Comando             | Descripción                    |
|---------------------|-------------------------------|
| npm run dev         | Servidor de desarrollo         |
| npm run build       | Build de producción            |
| npm run type-check  | Verificar tipos TypeScript     |
| npm run lint        | Verificar ESLint               |

## Estructura de datos

Los datos se gestionan desde archivos JSON en `/data`:
- `data/site.json`          → Configuración global
- `data/pages/home.json`    → Contenido de la Home

## Deploy

Desplegado automáticamente en Vercel desde la rama `main`.
```

### 5.3 Commit de cierre

```bash
git add .
git commit -m "docs: README actualizado + validación final completa"
git push origin main
```

### ✅ Criterio de salida Fase 5 (y del proyecto completo)
- Todos los checkboxes de validación marcados ✅
- README documentado en el repositorio
- URL de producción estable y accesible
- Pipeline CI verde en el último commit

---

## Resumen de Commits por Fase

```
feat: scaffolding inicial del proyecto                  ← Fase 1
feat: capa de datos JSON + tipos + helper db            ← Fase 2
feat: Home HolaMundo con efecto elegante                ← Fase 3
ci:   agregar GitHub Actions CI pipeline                ← Fase 4
docs: README actualizado + validación final completa    ← Fase 5
```

---

## Diagrama de Flujo del Sistema

```
GitHub Repository (main)
        │
        ├──▶  GitHub Actions CI
        │         ├── tsc --noEmit
        │         ├── eslint
        │         └── next build
        │
        └──▶  Vercel (auto-deploy)
                  │
                  ├── Lee /data/site.json         ← SiteConfig
                  ├── Lee /data/pages/home.json   ← HomeData
                  │
                  └──▶  https://TU-PROYECTO.vercel.app
                              │
                              └── Home: "Hola Mundo" ✨
```

---

## Notas Finales de Arquitectura

| Decisión | Justificación |
|----------|--------------|
| Next.js App Router | Server Components por defecto = lectura de JSON en servidor sin API extra |
| TypeScript strict | Detección temprana de errores + autocompletado total |
| JSON como DB | Sin dependencias externas, editable directamente, versionado con Git |
| Vercel | Zero-config para Next.js, HTTPS automático, deploy en segundos |
| GitHub Actions | Validación previa al deploy, protege la rama main |

---

*Plan de implementación por fases — Fullstack TypeScript · Next.js 14 · Vercel · GitHub · JSON DB*
