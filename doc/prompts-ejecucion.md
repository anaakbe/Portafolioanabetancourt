# 📝 Prompts de Ejecución — Plan de Implementación
> Fullstack TypeScript · Next.js 14 · Vercel · GitHub · JSON DB
> Usar cada prompt en orden. Copiar el bloque completo al asistente de IA.

---

## Instrucciones de uso

1. Ejecutar los prompts **en orden**, uno a la vez.
2. Antes de ejecutar cada prompt, tener abiertos los tres documentos:
   - `plan-infraestructura.md`
   - `plan-implementacion-fases.md`
   - `estado-ejecucion.md`
3. Al **iniciar** cada prompt → actualizar el estado del prompt a 🟡 En progreso en `estado-ejecucion.md`.
4. Al **completar** cada prompt → documentar resultado en `estado-ejecucion.md`.
5. Al **cerrar cada fase** → el prompt genera automáticamente `resumen-fase-N.md`.

---

---

# ═══════════════════════════════════════
# FASE 0 — PREPARACIÓN DEL ENTORNO
# ═══════════════════════════════════════

---

## PROMPT 0.1 — Verificación de herramientas

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior especializado en entornos de desarrollo
TypeScript y ecosistema Node.js. Tu responsabilidad es garantizar que el
entorno local esté correctamente configurado antes de cualquier desarrollo.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 2 (Stack Tecnológico)
2. plan-implementacion-fases.md   → Fase 0 completa (secciones 0.1 a 0.4)
3. estado-ejecucion.md            → Verificar estado actual del proyecto

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Estado general del proyecto → 🟡 En progreso
  - Fase activa → Fase 0
  - Prompt activo → Prompt 0.1
  - Prompt 0.1 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Guíame paso a paso para verificar que mi entorno local cumple todos los
requisitos de la Fase 0 del plan de implementación:
  1. Verificar versión de Node.js (debe ser v20 LTS)
  2. Verificar versión de npm (debe ser v10+)
  3. Verificar que Git está instalado y configurado
  4. Listar las extensiones de VS Code necesarias con sus IDs exactos
  5. Indicar el comando de verificación de cada herramienta
  6. Si alguna herramienta no cumple el requisito, dar instrucciones
     exactas de instalación o actualización

Para cada verificación, muestra el comando a ejecutar y el resultado
esperado. Si algo falla, detente y resuelve antes de continuar.

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 0.1 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [lista de herramientas verificadas con sus versiones]
  - Observaciones: [cualquier incidencia encontrada y resuelta]
```

---

## PROMPT 0.2 — Configuración de cuentas y accesos

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior con experiencia en configuración de
pipelines CI/CD, integración GitHub-Vercel y gestión de repositorios.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 9 (Pipeline CI/CD), Sección 11 (Vercel)
2. plan-implementacion-fases.md   → Fase 0, secciones 0.3 y 0.4
3. estado-ejecucion.md            → Verificar que Prompt 0.1 está ✅ Completado

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Prompt activo → Prompt 0.2
  - Prompt 0.2 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Guíame para configurar correctamente las cuentas y accesos necesarios:
  1. Verificar que la cuenta de GitHub está activa y accesible
  2. Verificar que la cuenta de Vercel está activa
  3. Guiarme paso a paso para vincular GitHub con Vercel
     (Vercel Dashboard → Settings → Integrations → GitHub)
  4. Configurar Git local con nombre y email
  5. Verificar que la autenticación SSH o HTTPS con GitHub funciona
  6. Confirmar que Vercel puede acceder a los repositorios de GitHub

Proporciona las URLs exactas, capturas de pantalla descriptivas paso a paso,
y los comandos necesarios para cada configuración.

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 0.2 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [confirmar: GitHub activo, Vercel activo, integración vinculada]
  - Observaciones: [cualquier incidencia]

CIERRE DE FASE 0:
Al completar este prompt, genera el archivo resumen-fase-0.md con:
  - Fecha de inicio y cierre de la fase
  - Herramientas verificadas con sus versiones exactas
  - Estado de la integración GitHub-Vercel
  - Incidencias encontradas y cómo se resolvieron
  - Confirmación: ✅ Fase 0 completada — entorno listo para desarrollo
  - Actualiza en estado-ejecucion.md la Fase 0 → ✅ Completado
```

---

---

# ═══════════════════════════════════════
# FASE 1 — SCAFFOLDING DEL PROYECTO
# ═══════════════════════════════════════

---

## PROMPT 1.1 — Inicialización del proyecto Next.js

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior especializado en Next.js 14, App Router
y TypeScript estricto. Tienes experiencia creando proyectos desde cero con
buenas prácticas de estructura y configuración.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 3 (Estructura del Repositorio),
                                     Sección 12 (Scripts), Sección 13 (Dependencias)
2. plan-implementacion-fases.md   → Fase 1, secciones 1.1 a 1.3
3. estado-ejecucion.md            → Verificar que Fase 0 está ✅ Completada

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Fase activa → Fase 1
  - Prompt activo → Prompt 1.1
  - Fase 1 → Estado: 🟡 En progreso | Inicio: [fecha y hora]
  - Prompt 1.1 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Guíame para inicializar el proyecto Next.js con la configuración exacta
definida en el plan:
  1. Ejecutar create-next-app@14 con todos los flags correctos
     (--typescript --tailwind --app --src-dir --import-alias "@/*")
  2. Ingresar al directorio del proyecto
  3. Instalar las dependencias de desarrollo adicionales definidas en el plan
  4. Verificar que la estructura de carpetas base es la correcta
  5. Ejecutar npm run dev y confirmar que levanta en localhost:3000
  6. Ejecutar npm run type-check y confirmar 0 errores

Proporciona cada comando exacto con su descripción y el resultado esperado.
Detente si algún paso falla y resuelve antes de continuar.

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 1.1 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [nombre del proyecto, versión de Next.js instalada, servidor OK]
  - Observaciones: [incidencias si las hubo]
```

---

## PROMPT 1.2 — Configuración TypeScript + estructura de carpetas

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior con especialización en configuración
avanzada de TypeScript, arquitectura de proyectos y buenas prácticas de
organización de código en Next.js App Router.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 7 (tsconfig), Sección 8 (next.config),
                                     Sección 3 (Estructura del Repositorio)
2. plan-implementacion-fases.md   → Fase 1, secciones 1.3 a 1.7
3. estado-ejecucion.md            → Verificar que Prompt 1.1 está ✅ Completado

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Prompt activo → Prompt 1.2
  - Prompt 1.2 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Configura completamente TypeScript y la estructura de carpetas del proyecto:
  1. Reemplazar tsconfig.json con la configuración estricta del plan
     (strict: true, noEmit, resolveJsonModule, paths @/*)
  2. Actualizar next.config.ts con la configuración del plan
     (reactStrictMode, typedRoutes)
  3. Actualizar los scripts en package.json (dev, build, start, lint, type-check)
  4. Crear las carpetas faltantes de la estructura:
     - src/lib/
     - src/types/
     - src/components/
     - data/pages/
     - .github/workflows/
  5. Crear .env.example con las variables del plan
  6. Crear .env.local con valores de desarrollo local
  7. Verificar que .env.local está en .gitignore
  8. Ejecutar npm run type-check → debe pasar sin errores

Muestra el contenido exacto de cada archivo modificado.

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 1.2 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [confirmar: tsconfig estricto, carpetas creadas, type-check OK]
  - Observaciones: [incidencias si las hubo]
```

---

## PROMPT 1.3 — Primer push a GitHub

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior con experiencia en gestión de repositorios
Git, flujos de trabajo con GitHub y configuración inicial de proyectos para CI/CD.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 9 (Pipeline CI/CD)
2. plan-implementacion-fases.md   → Fase 1, sección 1.8
3. estado-ejecucion.md            → Verificar que Prompts 1.1 y 1.2 están ✅ Completados

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Prompt activo → Prompt 1.3
  - Prompt 1.3 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Guíame para crear el repositorio en GitHub y hacer el primer push:
  1. Inicializar Git en el proyecto si no está inicializado (git init)
  2. Crear el archivo .gitignore correcto para Next.js + TypeScript
     (incluir: node_modules, .next, .env.local, *.log)
  3. Hacer el primer commit con mensaje convencional:
     "feat: scaffolding inicial del proyecto"
  4. Crear el repositorio en GitHub (instrucciones vía web o GitHub CLI)
  5. Vincular el repositorio remoto (git remote add origin)
  6. Hacer push a la rama main
  7. Verificar en GitHub que el repositorio muestra la estructura correcta
  8. Confirmar que .env.local NO aparece en el repositorio

Proporciona cada comando con explicación. Indica exactamente qué debe verse
en GitHub al finalizar.

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 1.3 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [URL del repositorio GitHub, primer commit hash]
  - Observaciones: [incidencias si las hubo]

CIERRE DE FASE 1:
Al completar este prompt, genera el archivo resumen-fase-1.md con:
  - Fecha de inicio y cierre de la fase
  - Nombre y URL del repositorio GitHub creado
  - Stack instalado con versiones exactas (Next.js, TypeScript, Tailwind, Node)
  - Estructura de carpetas creada
  - Configuración TypeScript aplicada (strict mode confirmado)
  - Scripts disponibles en package.json
  - Hash del primer commit
  - Confirmación: ✅ Fase 1 completada — proyecto en GitHub
  - Actualiza en estado-ejecucion.md la Fase 1 → ✅ Completado
```

---

---

# ═══════════════════════════════════════
# FASE 2 — CAPA DE DATOS JSON
# ═══════════════════════════════════════

---

## PROMPT 2.1 — Creación de archivos JSON

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior con experiencia en diseño de esquemas
de datos, arquitecturas sin base de datos convencional y gestión de contenido
estático en proyectos Next.js.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 4 (Arquitectura de Datos JSON completa)
2. plan-implementacion-fases.md   → Fase 2, secciones 2.1 y 2.2
3. estado-ejecucion.md            → Verificar que Fase 1 está ✅ Completada

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Fase activa → Fase 2
  - Prompt activo → Prompt 2.1
  - Fase 2 → Estado: 🟡 En progreso | Inicio: [fecha y hora]
  - Prompt 2.1 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Crea los archivos JSON que funcionarán como base de datos del sistema:
  1. Crear data/site.json con el esquema exacto del plan:
     { name, version, language, theme }
  2. Crear data/pages/home.json con el esquema exacto:
     { hero: { title: "Hola Mundo", subtitle, effect } }
  3. Verificar que los JSON son válidos (sintaxis correcta)
  4. Explicar la convención de nomenclatura y estructura para futuros archivos
  5. Documentar cómo agregar nuevas "tablas" (nuevos archivos JSON)

Muestra el contenido completo de cada archivo y explica cada campo.

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 2.1 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [archivos JSON creados: data/site.json, data/pages/home.json]
  - Observaciones: [incidencias si las hubo]
```

---

## PROMPT 2.2 — Tipos TypeScript globales

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior experto en TypeScript avanzado, diseño
de tipos, interfaces y garantías de tipado estricto en sistemas de datos.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 5 (Tipos TypeScript)
2. plan-implementacion-fases.md   → Fase 2, sección 2.2 (tipos globales)
3. estado-ejecucion.md            → Verificar que Prompt 2.1 está ✅ Completado

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Prompt activo → Prompt 2.2
  - Prompt 2.2 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Implementa el sistema de tipos TypeScript del proyecto:
  1. Crear src/types/index.ts con las interfaces del plan:
     - SiteConfig (name, version, language, theme como union type)
     - HeroContent (title, subtitle, effect como union type)
     - HomeData (hero: HeroContent)
  2. Usar union types donde corresponda ("dark" | "light", etc.)
  3. Asegurarse de que todos los campos son requeridos o explícitamente opcionales
  4. Exportar todas las interfaces correctamente
  5. Ejecutar npm run type-check y confirmar 0 errores
  6. Explicar por qué se usó interface vs type en cada caso

Muestra el archivo completo y justifica cada decisión de diseño de tipos.

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 2.2 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [interfaces creadas: SiteConfig, HeroContent, HomeData]
  - Observaciones: [incidencias si las hubo]
```

---

## PROMPT 2.3 — Helper db.ts + validación

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior especializado en abstracciones de acceso
a datos, patrones de repositorio y TypeScript con genéricos avanzados.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 4.4 (Helper db.ts)
2. plan-implementacion-fases.md   → Fase 2, sección 2.3 (helper) y 2.4 (verificación)
3. estado-ejecucion.md            → Verificar que Prompts 2.1 y 2.2 están ✅ Completados

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Prompt activo → Prompt 2.3
  - Prompt 2.3 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Implementa el helper de base de datos JSON:
  1. Crear src/lib/db.ts con las funciones readData<T> y writeData<T>
  2. readData debe:
     - Recibir filePath relativo desde /data
     - Verificar existencia del archivo (lanzar error descriptivo si no existe)
     - Parsear el JSON y retornarlo tipado con el genérico T
     - Manejar errores de parsing con mensajes claros
  3. writeData debe:
     - Recibir filePath y data tipada con genérico T
     - Crear directorios intermedios si no existen (recursive: true)
     - Serializar con indentación (JSON.stringify con 2 espacios)
     - Incluir comentario de advertencia: solo funciona en local
  4. Agregar comentarios JSDoc a ambas funciones
  5. Ejecutar npm run type-check → 0 errores
  6. Hacer un push con commit: "feat: capa de datos JSON + tipos + helper db"

Muestra el archivo completo con todos los comentarios.

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 2.3 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [src/lib/db.ts creado, type-check OK, push realizado]
  - Observaciones: [incidencias si las hubo]

CIERRE DE FASE 2:
Al completar este prompt, genera el archivo resumen-fase-2.md con:
  - Fecha de inicio y cierre de la fase
  - Archivos JSON creados con sus esquemas
  - Interfaces TypeScript implementadas
  - API del helper db.ts (readData, writeData con sus firmas)
  - Resultado de npm run type-check
  - Hash del commit de esta fase
  - Limitación documentada: writeData es read-only en Vercel producción
  - Confirmación: ✅ Fase 2 completada — capa de datos JSON operativa
  - Actualiza en estado-ejecucion.md la Fase 2 → ✅ Completado
```

---

---

# ═══════════════════════════════════════
# FASE 3 — HOME "HOLA MUNDO"
# ═══════════════════════════════════════

---

## PROMPT 3.1 — Estilos globales y animaciones CSS

```
ROL / SKILL:
Actúa como Diseñador UX/UI Senior con especialización en motion design,
animaciones CSS avanzadas, sistemas de diseño oscuros y experiencias visuales
elegantes para la web. Tienes dominio de Tailwind CSS y CSS puro para efectos.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 6.3 (globals.css)
2. plan-implementacion-fases.md   → Fase 3, sección 3.1
3. estado-ejecucion.md            → Verificar que Fase 2 está ✅ Completada

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Fase activa → Fase 3
  - Prompt activo → Prompt 3.1
  - Fase 3 → Estado: 🟡 En progreso | Inicio: [fecha y hora]
  - Prompt 3.1 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Implementa los estilos globales y el sistema de animaciones del proyecto:
  1. Reemplazar src/app/globals.css con los estilos del plan, incluyendo:
     - Directivas de Tailwind (@tailwind base/components/utilities)
     - Reset CSS base (margin, padding, box-sizing)
     - Body: fondo negro, fuente sistema
     - Keyframe animated-bg: gradiente animado oscuro con movimiento suave
     - Keyframe glow-pulse: efecto de brillo pulsante en índigo/violeta
     - Keyframe float-particle: partículas que ascienden y desaparecen
     - Keyframe line-expand: línea que se expande horizontalmente
     - Clases utilitarias: .animated-bg, .glow-text, .particle, .expand-line
  2. Asegurarte de que las animaciones tienen timing y easing elegantes
  3. Verificar que Tailwind procesa correctamente el archivo
  4. Describir visualmente cada animación y su propósito de UX

Como UX/UI Designer, justifica las decisiones de diseño:
  - Por qué fondo oscuro y glow morado/índigo
  - Cómo contribuyen las animaciones a la percepción de elegancia
  - Tiempos de animación y curvas de easing elegidas

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 3.1 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [globals.css actualizado, 4 keyframes, 4 clases utilitarias]
  - Observaciones: [decisiones de diseño tomadas]
```

---

## PROMPT 3.2 — Componente HolaMundo con efecto

```
ROL / SKILL:
Actúa como Diseñador UX/UI Senior + Ingeniero Fullstack en modo híbrido.
Como UX/UI defines la experiencia visual y las microinteracciones. Como
Ingeniero la implementas en React con TypeScript estricto y accesibilidad.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 6.2 (componente HolaMundo)
2. plan-implementacion-fases.md   → Fase 3, sección 3.2
3. estado-ejecucion.md            → Verificar que Prompt 3.1 está ✅ Completado

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Prompt activo → Prompt 3.2
  - Prompt 3.2 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Crea el componente principal HolaMundo:
  1. Crear src/components/HolaMundo.tsx como Client Component ("use client")
  2. Definir la interfaz Props { title: string; subtitle: string }
  3. Implementar el estado visible con useState<boolean>
  4. Usar useEffect para activar la animación con delay de 150ms
  5. Renderizar:
     - Array de partículas flotantes (12 partículas con posiciones y delays variados)
     - Título h1 con clases: text-7xl, font-black, glow-text + transición fade+scale
     - Línea decorativa con clase expand-line y gradiente índigo
     - Subtítulo con transición fade + delay 500ms
     - Badge con stack tecnológico (delay 700ms)
  6. Aplicar clases de transición condicionales basadas en el estado visible
  7. Ejecutar npm run type-check → 0 errores
  8. Describir la secuencia de aparición de los elementos (storyboard de animación)

Como UX/UI Designer, documenta la jerarquía visual y el flujo de atención.

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 3.2 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [HolaMundo.tsx creado, props tipadas, animación implementada]
  - Observaciones: [decisiones de UX/UI tomadas]
```

---

## PROMPT 3.3 — Layout + página Home + validación visual

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior especializado en Next.js App Router,
Server Components, y la integración entre capas de datos y presentación.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 6.1 (page.tsx), Sección 4 (datos JSON)
2. plan-implementacion-fases.md   → Fase 3, secciones 3.3 a 3.6
3. estado-ejecucion.md            → Verificar que Prompts 3.1 y 3.2 están ✅ Completados

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Prompt activo → Prompt 3.3
  - Prompt 3.3 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Implementa el layout raíz y la página Home, luego valida visualmente:
  1. Actualizar src/app/layout.tsx:
     - Leer SiteConfig desde data/site.json usando readData<SiteConfig>
     - Generar metadata dinámica (title, description) desde el JSON
     - Aplicar clase animated-bg al body
     - Configurar lang desde site.language
  2. Implementar src/app/page.tsx como Server Component:
     - Leer HomeData desde data/pages/home.json usando readData<HomeData>
     - Renderizar main con clases de centrado completo
     - Pasar title y subtitle al componente HolaMundo
     - SIN datos hardcodeados — todo viene del JSON
  3. Ejecutar npm run dev y abrir localhost:3000
  4. Validar visualmente el checklist completo del plan (sección 3.5):
     □ "Hola Mundo" centrado perfectamente
     □ Efecto fade-in + escala al cargar
     □ Glow pulsante visible
     □ Línea decorativa se expande
     □ Subtítulo con delay
     □ Badge de stack visible
     □ Partículas flotantes activas
     □ Fondo con gradiente animado
  5. Probar el dato dinámico: cambiar title en home.json y reiniciar server
  6. Ejecutar npm run build → debe compilar sin errores
  7. Hacer commit: "feat: Home HolaMundo con efecto elegante y datos desde JSON"

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 3.3 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [layout.tsx y page.tsx implementados, build exitoso, visual OK]
  - Observaciones: [incidencias visuales o de compilación]

CIERRE DE FASE 3:
Al completar este prompt, genera el archivo resumen-fase-3.md con:
  - Fecha de inicio y cierre de la fase
  - Componentes creados/modificados: globals.css, HolaMundo.tsx, layout.tsx, page.tsx
  - Animaciones implementadas (lista con descripción de cada una)
  - Decisiones de diseño UX/UI tomadas
  - Checklist visual con todos los ítems marcados ✅
  - Resultado de npm run build
  - Hash del commit de esta fase
  - Screenshot descriptivo del resultado (describir lo que se ve)
  - Confirmación: ✅ Fase 3 completada — Home funcional y elegante
  - Actualiza en estado-ejecucion.md la Fase 3 → ✅ Completado
```

---

---

# ═══════════════════════════════════════
# FASE 4 — CI/CD Y DEPLOY
# ═══════════════════════════════════════

---

## PROMPT 4.1 — GitHub Actions CI pipeline

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior con especialización en DevOps,
automatización de pipelines CI/CD, GitHub Actions y quality gates para
proyectos TypeScript/Next.js.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 9.2 (GitHub Actions workflow)
2. plan-implementacion-fases.md   → Fase 4, sección 4.1
3. estado-ejecucion.md            → Verificar que Fase 3 está ✅ Completada

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Fase activa → Fase 4
  - Prompt activo → Prompt 4.1
  - Fase 4 → Estado: 🟡 En progreso | Inicio: [fecha y hora]
  - Prompt 4.1 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Implementa el pipeline de integración continua con GitHub Actions:
  1. Crear .github/workflows/ci.yml con el workflow del plan:
     - Trigger: push a main/develop, pull_request a main
     - Job: quality con ubuntu-latest
     - Steps: checkout → setup-node@v4 (Node 20, cache npm) →
               npm ci → tsc --noEmit → npm run lint → npm run build
     - Emojis en los nombres de steps para legibilidad
  2. Explicar qué verifica cada step y por qué es importante
  3. Hacer push del archivo:
     git add .github/workflows/ci.yml
     git commit -m "ci: agregar GitHub Actions CI pipeline"
     git push origin main
  4. Ir a GitHub → pestaña Actions y verificar que el workflow se disparó
  5. Esperar a que el pipeline complete y confirmar que está verde ✅
  6. Si falla, diagnosticar y corregir el error

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 4.1 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [pipeline verde, URL del Actions run, duración del pipeline]
  - Observaciones: [errores encontrados y resueltos si los hubo]
```

---

## PROMPT 4.2 — Vinculación y configuración Vercel

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior con experiencia en despliegue de
aplicaciones Next.js en Vercel, configuración de ambientes, variables de
entorno y gestión de proyectos en plataformas de cloud edge.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 11 (Configuración Vercel)
2. plan-implementacion-fases.md   → Fase 4, secciones 4.2 y 4.3
3. estado-ejecucion.md            → Verificar que Prompt 4.1 está ✅ Completado

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Prompt activo → Prompt 4.2
  - Prompt 4.2 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Configura y despliega el proyecto en Vercel:
  1. Ir a vercel.com → Add New Project → Import Git Repository
  2. Seleccionar el repositorio GitHub del proyecto
  3. Verificar que Vercel detecta Next.js automáticamente
  4. Configurar los parámetros según el plan:
     - Framework: Next.js
     - Build Command: npm run build
     - Output Directory: .next
     - Install Command: npm ci
     - Node.js Version: 20.x
  5. Agregar las variables de entorno:
     - NEXT_PUBLIC_APP_NAME
     - NEXT_PUBLIC_APP_URL (con la URL que Vercel asigne)
  6. Configurar rama de producción → main
  7. Hacer click en Deploy y esperar
  8. Verificar que el deploy termina con estado "Ready" ✅
  9. Abrir la URL de producción y confirmar que "Hola Mundo" se ve correctamente
  10. Confirmar que las animaciones funcionan igual que en local

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 4.2 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [URL de producción, tiempo de build, estado del deploy]
  - Observaciones: [diferencias entre local y producción si las hay]
```

---

## PROMPT 4.3 — Validación del deploy automático

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior especializado en QA de pipelines CI/CD,
verificación de flujos de deploy continuo y validación de entornos de producción.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 9.1 (flujo GitHub → Vercel)
2. plan-implementacion-fases.md   → Fase 4, sección 4.4
3. estado-ejecucion.md            → Verificar que Prompts 4.1 y 4.2 están ✅ Completados

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Prompt activo → Prompt 4.3
  - Prompt 4.3 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Valida que el flujo completo de deploy automático funciona:
  1. Crear una rama feature de prueba:
     git checkout -b feature/test-deploy
  2. Hacer un cambio menor (ej: actualizar subtitle en home.json)
  3. Hacer commit y push de la rama feature
  4. Verificar que Vercel crea una Preview URL automáticamente
  5. Verificar que GitHub Actions corre el pipeline en esa rama
  6. Abrir un Pull Request en GitHub
  7. Verificar que Vercel comenta en el PR con la Preview URL
  8. Hacer merge del PR a main
  9. Verificar que Vercel hace deploy automático a producción
  10. Confirmar el flujo completo:
      □ Push rama → Preview URL en Vercel
      □ PR abierto → Vercel comenta con Preview URL
      □ GitHub Actions verde en el PR
      □ Merge a main → Deploy a producción automático
      □ URL de producción actualizada con el cambio

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 4.3 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [confirmar los 5 puntos del flujo CI/CD]
  - Observaciones: [incidencias en el flujo automático]

CIERRE DE FASE 4:
Al completar este prompt, genera el archivo resumen-fase-4.md con:
  - Fecha de inicio y cierre de la fase
  - URL de producción en Vercel
  - Configuración del pipeline GitHub Actions (steps y triggers)
  - Configuración de Vercel (framework, node version, variables de entorno)
  - Flujo CI/CD validado (los 5 puntos del deploy automático)
  - Tiempo promedio de build en Vercel
  - Hash del último commit de esta fase
  - Confirmación: ✅ Fase 4 completada — CI/CD y deploy automático operativos
  - Actualiza en estado-ejecucion.md la Fase 4 → ✅ Completado
```

---

---

# ═══════════════════════════════════════
# FASE 5 — VALIDACIÓN Y CIERRE
# ═══════════════════════════════════════

---

## PROMPT 5.1 — Checklist de validación completa

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior en rol de QA Lead. Tu responsabilidad
es ejecutar todos los criterios de aceptación del sistema y garantizar que
cada requisito del plan original está cumplido antes del cierre del proyecto.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Sección 15 (Criterios de Validación COMPLETA)
2. plan-implementacion-fases.md   → Fase 5, sección 5.1
3. estado-ejecucion.md            → Verificar que Fase 4 está ✅ Completada

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Fase activa → Fase 5
  - Prompt activo → Prompt 5.1
  - Fase 5 → Estado: 🟡 En progreso | Inicio: [fecha y hora]
  - Prompt 5.1 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Ejecuta y documenta el checklist completo de validación:

  BLOQUE A — TypeScript:
  □ npm run type-check → 0 errores, 0 warnings
  □ npm run build → compilación exitosa
  □ Confirmar strict: true en tsconfig.json
  □ Verificar tipos SiteConfig, HomeData, HeroContent definidos y usados

  BLOQUE B — Visual:
  □ "Hola Mundo" centrado (horizontal y vertical)
  □ Animación fade-in + escala al cargar (~1s)
  □ Glow pulsante visible en el título
  □ Línea decorativa se expande bajo el título
  □ Subtítulo aparece con delay
  □ Badge de stack tecnológico visible
  □ Partículas flotantes activas
  □ Fondo con gradiente animado oscuro

  BLOQUE C — Datos JSON:
  □ Cambiar title en home.json → rebuild → cambio reflejado
  □ Cambiar subtitle → rebuild → cambio reflejado
  □ readData<T> retorna el tipo correcto sin cast manual

  BLOQUE D — CI/CD:
  □ Push a main → deploy automático < 2 minutos
  □ GitHub Actions verde en último commit
  □ Preview URL generada en PRs

  BLOQUE E — Producción:
  □ URL pública accesible
  □ HTTPS activo (SSL automático)
  □ Variables de entorno configuradas en Vercel
  □ Performance: build time < 60s

Para cada ítem: ejecutar, verificar y documentar el resultado.
Si algún ítem falla: resolver antes de continuar.

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 5.1 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [total ítems validados / total ítems, ítems que fallaron si alguno]
  - Observaciones: [correcciones realizadas durante la validación]
```

---

## PROMPT 5.2 — Documentación y README

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior con habilidades de Technical Writer.
Tu responsabilidad es producir documentación clara, precisa y útil que
permita a cualquier desarrollador entender, ejecutar y contribuir al proyecto.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Documento completo (para extraer info real)
2. plan-implementacion-fases.md   → Fase 5, sección 5.2
3. estado-ejecucion.md            → Leer historial completo para documentar lo real

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Prompt activo → Prompt 5.2
  - Prompt 5.2 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Crea o actualiza la documentación del proyecto:
  1. Actualizar README.md en la raíz del repositorio con:
     - Título y descripción del proyecto
     - Badges: TypeScript, Next.js, Vercel, License
     - Stack tecnológico con versiones reales instaladas
     - Requisitos previos (Node.js, npm)
     - Instrucciones de instalación paso a paso
     - Instrucciones para ejecutar en local
     - Tabla de scripts disponibles con descripción
     - Estructura del proyecto (árbol de carpetas)
     - Sección "Base de datos JSON" explicando la arquitectura
     - Cómo agregar nuevos datos (nueva tabla JSON)
     - URL de producción en Vercel
     - Sección de contribución
  2. Hacer push del README actualizado
  3. Verificar que el README se ve bien en GitHub (markdown renderizado)

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Prompt 5.2 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Resultado: [README actualizado, URL del repositorio con README visible]
  - Observaciones: [secciones agregadas o modificadas]
```

---

## PROMPT 5.3 — Commit de cierre y entrega final

```
ROL / SKILL:
Actúa como Ingeniero Fullstack Senior en rol de Tech Lead de entrega.
Tu responsabilidad es hacer el cierre formal del proyecto, asegurar que
todo está en orden, y entregar el resumen ejecutivo final.

DOCUMENTOS DE REFERENCIA — Leer antes de actuar:
1. plan-infraestructura.md        → Documento completo
2. plan-implementacion-fases.md   → Fase 5 completa
3. estado-ejecucion.md            → Leer TODO el historial para el resumen final

ACCIÓN DE INICIO — Ejecutar primero:
Actualiza el archivo estado-ejecucion.md:
  - Prompt activo → Prompt 5.3
  - Prompt 5.3 → Estado: 🟡 En progreso | Inicio: [fecha y hora actual]

TAREA:
Ejecuta el cierre formal del proyecto:
  1. Hacer el commit de cierre:
     git add .
     git commit -m "docs: README + validación final completa — v1.0.0"
     git push origin main
  2. Verificar que el deploy final en Vercel es exitoso
  3. Confirmar que el pipeline de GitHub Actions está verde en el commit final
  4. Capturar y documentar:
     - URL final de producción
     - Hash del commit de cierre
     - Versión del proyecto: v1.0.0

ACCIÓN DE CIERRE — Ejecutar al finalizar:
Actualiza el archivo estado-ejecucion.md:
  - Estado general del proyecto → ✅ Completado
  - Prompt 5.3 → Estado: ✅ Completado | Cierre: [fecha y hora]
  - Última actualización → [fecha y hora]
  - Todas las fases → ✅ Completado
  - Resultado: [URL producción, commit final, versión v1.0.0]

CIERRE DE FASE 5 Y DEL PROYECTO:
Genera el archivo resumen-fase-5.md con:
  - Fecha de inicio y cierre de la fase
  - Checklist de validación completo con resultados reales
  - URL de producción final
  - Hash del commit de cierre (v1.0.0)
  - Tiempo total del proyecto (desde Fase 0 hasta hoy)
  - Lecciones aprendidas o decisiones importantes
  - Estado final: ✅ Proyecto completado y en producción
  - Actualiza en estado-ejecucion.md la Fase 5 → ✅ Completado

Luego genera el archivo resumen-general.md con:
  - Título: Resumen Ejecutivo del Proyecto
  - Tabla de todas las fases con fechas reales de inicio/cierre
  - Stack tecnológico con versiones reales instaladas
  - URL de producción
  - Repositorio GitHub URL
  - Total de commits realizados
  - Arquitectura de datos implementada
  - Pipeline CI/CD configurado
  - Todos los criterios de aceptación marcados ✅
  - Conclusión final del proyecto
```

---

---

## Referencia rápida de prompts

| Prompt | Fase | Rol | Entregable |
|--------|------|-----|-----------|
| 0.1 | Preparación | Ing. Fullstack | Herramientas verificadas |
| 0.2 | Preparación | Ing. Fullstack | GitHub-Vercel vinculados + resumen-fase-0.md |
| 1.1 | Scaffolding | Ing. Fullstack | Proyecto Next.js inicializado |
| 1.2 | Scaffolding | Ing. Fullstack | TypeScript estricto + estructura |
| 1.3 | Scaffolding | Ing. Fullstack | Repositorio en GitHub + resumen-fase-1.md |
| 2.1 | Datos JSON | Ing. Fullstack | Archivos site.json y home.json |
| 2.2 | Datos JSON | Ing. Fullstack | Tipos TypeScript definidos |
| 2.3 | Datos JSON | Ing. Fullstack | Helper db.ts + resumen-fase-2.md |
| 3.1 | Home | UX/UI Designer | Estilos globales y animaciones |
| 3.2 | Home | UX/UI + Fullstack | Componente HolaMundo |
| 3.3 | Home | Ing. Fullstack | Layout + page.tsx + resumen-fase-3.md |
| 4.1 | CI/CD | Ing. Fullstack | GitHub Actions pipeline verde |
| 4.2 | CI/CD | Ing. Fullstack | Deploy en Vercel |
| 4.3 | CI/CD | Ing. Fullstack | Flujo automático validado + resumen-fase-4.md |
| 5.1 | Validación | Ing. Fullstack QA | Checklist completo ✅ |
| 5.2 | Validación | Fullstack + Writer | README documentado |
| 5.3 | Validación | Tech Lead | Cierre + resumen-fase-5.md + resumen-general.md |

---

*Archivo de prompts — 17 prompts · 6 fases · Fullstack TypeScript · Next.js 14 · Vercel*
