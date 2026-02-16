---
title: La Meta-Guía de MyST Markdown
subtitle: Todo lo que necesitas saber para escribir documentación moderna.
---

# Bienvenido a MyST

Esta es una **Meta-Guía**: un sitio construido con MyST para enseñarte a usar MyST. Aquí aprenderás desde la teoría del AST hasta cómo desplegar tu propio sitio.

## 1. Fundamentos Técnicos: ¿Por qué MyST?

MyST (Markedly Structured Text) no es "otro sabor de Markdown". Es una evolución diseñada para el **futuro de la comunicación técnica**.

### El Poder del AST (Abstract Syntax Tree)

A diferencia del Markdown estándar (CommonMark) que se traduce línea por línea a HTML, MyST procesa tu contenido convirtiéndolo primero en un **AST**.

1.  **Parsing**: El texto se convierte en una estructura de árbol de objetos (nodos).
2.  **Transformación**: Se aplican reglas poderosas al árbol (ej. resolver referencias cruzadas, ejecutar código, generar índices).
3.  **Renderizado**: El árbol transformado se exporta a múltiples formatos: HTML (React), PDF (LaTeX), DOCX, JATS (XML científico).

Esto permite que MyST entienda el *significado* de tu documento, no solo su *formato*.

### Roles y Directivas

MyST extiende CommonMark con dos conceptos clave de reStructuredText:

*   **Directivas (`:::{nombre}`)**: Bloques de contenido con argumentos y opciones. Usados para admonitions, figuras, tablas complejas.
*   **Roles (`{nombre}`)**: Elementos en línea dentro del texto. Usados para referencias, citas, matemáticas pequeñas.

## 2. Batalla de Herramientas: MyST vs Quarto

Ambas son herramientas increíbles de "Docs-as-Code", pero tienen enfoques distintos.

:::{table} Comparativa MyST vs Quarto
:header-rows: 1

*   - Característica
    - MyST (mystmd)
    - Quarto
*   - **Ecosistema Base**
    - Node.js / React (Jupyter Book)
    - Pandoc / Python / R
*   - **Punto Fuerte**
    - Integración Web moderna, Interactividad, Componentes React.
    - Reportes científicos multi-lenguaje, Papers académicos (PDF/LaTeX).
*   - **Curva de Aprendizaje**
    - Media (Sintaxis estricta pero potente).
    - Baja/Media (Muy amigable para usuarios de RStudio/Jupyter).
*   - **Caso de Uso Ideal**
    - Documentación de software, Libros técnicos interactivos, Webs modernas.
    - Análisis de datos reproducibles, Papers académicos, Blogs de Data Science.
:::

## 3. Configuración del Entorno (WSL)

Para trabajar con MyST en WSL (Ubuntu) sin dolores de cabeza, evita `apt install nodejs`. Sigue estos pasos:

### Paso 1: Instalar NVM (Node Version Manager)
Esto te permite instalar Node.js en tu usuario sin necesitar `sudo` para instalar paquetes globales.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
# Cierra y abre tu terminal, o ejecuta:
source ~/.bashrc
```

### Paso 2: Instalar Node.js y MyST CLI

```bash
nvm install --lts       # Instala la versión Long Term Support de Node
npm install -g mystmd   # Instala la herramienta de línea de comandos de MyST
```

### Paso 3: Comandos Esenciales

| Comando | Descripción |
| :--- | :--- |
| `myst init` | Inicializa un nuevo proyecto en la carpeta actual. |
| `myst start` | Inicia un servidor local en `localhost:3000` con recarga en vivo. |
| `myst build` | Construye el sitio estático (HTML) en `_build/html`. |
| `myst build --pdf` | Genera un PDF del sitio (requiere LaTeX). |
| `myst clean` | Borra la caché y los archivos generados. |

## 4. Cheat Sheet de Sintaxis

Copia y pega estos ejemplos para potenciar tu documentación.

### Admonitions (Notas y Alertas)

:::{note}
Esto es una nota informativa simple.
:::

:::{warning} ¡Cuidado!
Esto es una advertencia con un título personalizado.
:::

:::{tip} Pro-Tip
Usa admonitions para resaltar información clave sin romper el flujo de lectura.
:::

### Pestañas (Tabs)

Ideales para mostrar instrucciones en múltiples sistemas operativos o lenguajes.

:::{tab-set}
:class: platform-selector

:::{tab-item} Windows
1. Descarga el instalador `.msi`.
2. Ejecuta Siguiente, Siguiente, Siguiente.
:::

:::{tab-item} Ubuntu (WSL)
```bash
sudo apt update && sudo apt install paquete
```
:::

:::{tab-item} macOS
```bash
brew install paquete
```
:::
:::

### Figuras y Referencias Cruzadas

Puedes agregar imágenes con título y una etiqueta (`:label:`) para referenciarlas después.

:::{figure} https://myst-tools.org/images/banner.png
:label: fig-myst-banner
:width: 80%

El banner oficial de las herramientas MyST.
:::

Como vimos en la {ref}`fig-myst-banner`, MyST tiene un diseño visual limpio. También puedes volver a leer la sección {ref}`fundamentos-tecnicos-por-que-myst` para recordar sobre el AST.
