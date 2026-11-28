# Design Specification — Structa

Reverse-documented UI/UX specification and interactive mockups for **Structa**, an Android code editor built with Kotlin and Jetpack Compose.

## 1. Design Artifacts in `docs/mockups/` & `docs/specs/`
- Interactive Mockup Shell (`docs/mockups/`): [`../mockups/index.html`](../mockups/index.html) *(offline, `file://`-safe, zero external dependencies)*
- Design Tokens (Snow & Slate Light + Pure OLED Dark): [`../mockups/tokens.css`](../mockups/tokens.css)
- Shell Styles & Controller: [`../mockups/mockup-shell.css`](../mockups/mockup-shell.css), [`../mockups/mockup-shell.js`](../mockups/mockup-shell.js)

### Screen & Platform Inventory
All screens target Android APK form factors (**Mobile** `390×844` and **Tablet** `768×1024`), matching `enum class Screen { HOME, BROWSER, EDITOR, SETTINGS, SELECT_DIRECTORY }`.

| Screen | File | Viewports | Contextual Sub-States / Actions |
| :--- | :--- | :--- | :--- |
| `01 · Inicio` | [`../mockups/screens/01-home.html`](../mockups/screens/01-home.html) | Mobile, Tablet | `1. Workspaces`, `2. Quitar historial (Dialog)`, `3. Vacío` |
| `02 · Explorador` | [`../mockups/screens/02-browser.html`](../mockups/screens/02-browser.html) | Mobile, Tablet | `1. Árbol de archivos`, `2. Nuevo archivo (Dialog)`, `3. Eliminar (Dialog)`, `4. Cargando`, `5. Sin workspace`, `6. Carpeta vacía`, `7. Error` |
| `03 · Selector de Carpeta` | [`../mockups/screens/03-directory-picker.html`](../mockups/screens/03-directory-picker.html) | Mobile, Tablet | `1. Directorios`, `2. Nueva carpeta (Dialog)`, `3. Cargando`, `4. Sin permiso / Error` |
| `04 · Editor` | [`../mockups/screens/04-editor.html`](../mockups/screens/04-editor.html) | Mobile, Tablet | `1. Código (Edición)`, `2. Buscar y Reemplazar`, `3. Vista Markdown`, `4. Borrador recuperado`, `5. Abrir rápido (Dialog)`, `6. Buscar Workspace (Dialog)`, `7. Lenguaje (Dialog)`, `8. Codificación (Dialog)`, `9. Cambios sin guardar`, `10. Sin archivo` |
| `05 · Ajustes` | [`../mockups/screens/05-settings.html`](../mockups/screens/05-settings.html) | Mobile, Tablet | `1. Permiso activo`, `2. Sin permiso` |

## 2. Experience & Interface Breakdown

### Theme & Visual System
Extracted directly from `app/src/main/java/com/edro08/structa/ui/theme/{Color,Theme,Spacing,ScreenStyle}.kt`:
- **Dark Theme (Pure OLED — Default)**: Canvas `#000000`, Surface `#0E0F12`, Raised `#18191E`, Container High `#1B1E26`, Primary `#4F46E5` (`StructaPurple`), Lavender `#818CF8`, Cyan `#38BDF8`, Text Primary `#F8FAFC`, Secondary `#94A3B8`.
- **Light Theme (Snow & Slate)**: Canvas `#F8F9FB`, Surface `#FFFFFF`, Raised `#F1F3F7`, Container High `#E8ECF2`, Primary `#4F46E5` (`StructaIndigo`), Deep Indigo `#4338CA`, Text Primary `#111827`, Secondary `#4B5563`.
- **Status Feedback**: Success `#10B981`, Warning / Unsaved `#F59E0B`, Error `#EF4444`.
- **Syntax Highlighting**: Dedicated light and dark palettes for keywords, functions, strings, numbers, comments, and operators.

### Navigation Flow & Chrome Visibility
- **Bottom Navigation (`AppNavigation`)**: Visible on `Inicio`, `Explorar`, and `Ajustes` with 4 destinations (`Inicio`, `Explorar`, `Editor`, `Ajustes`).
- **Focused Chrome**: Bottom navigation is intentionally hidden on `Editor` (`04-editor.html`) and `Selector de Carpeta` (`03-directory-picker.html`) to maximize vertical space for code editing and directory traversal.
- **Primary Journeys**:
  1. `Inicio` → tap favorite/recent workspace → `Explorar` → tap file → `Editor`.
  2. `Inicio` (`Abrir workspace`) → `Selector de Carpeta` (`Usar esta carpeta`) → `Explorar`.
  3. `Editor` → top toolbar (`Archivo`, `Editar`, `Navegación`, `Más`) opens Quick Open (`Ctrl+P`), Global Search (`Ctrl+Shift+F`), inline Find & Replace, Language/Encoding selectors, Markdown preview, and Unsaved Changes confirmation.

## 3. User Review & Decisions (`Gate 1`)
- **Date**: 2026-11-28
- **Approved by User**: Documented (Docs Mode — Reverse-documented from existing codebase)
- **Agreed Adjustments**:
  - None (initial reverse-documentation baseline).
