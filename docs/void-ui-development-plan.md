# Void UI — Documento de arranque y plan de desarrollo

**Fecha:** 9 de diciembre de 2026. **Estado:** diseño inicial aprobado en Void Universe, T02 parte 3/5; implementación pendiente.

## 1. Contexto y objetivo

Void Universe es un juego web persistente en desarrollo. Void y VoidAdmin son dos aplicaciones Angular independientes que utilizarán una biblioteca común de componentes estilados. Se crea Void UI como biblioteca genérica, reutilizable también en otros proyectos de Osumi, sin dependencias de reglas, modelos, rutas, API, razas, economía o estado de Void Universe. No desarrollar un sustituto completo de PrimeNG antes de empezar el juego: crear fundamentos y añadir componentes cuando exista una necesidad real. No es requisito llegar a 1.0.0 antes de publicar Void Universe v1.

- Repositorio público: https://github.com/osumionline/void-ui (creado, vacío, rama main verificada el 9/12/2026).
- Showcase/documentación: https://voidui.osumi.dev (subdominio creado por el usuario en Plesk, aún sin configuración de aplicación; no confundir con .es).
- Paquete npm: `@osumi/void-ui` (nombre elegido; disponibilidad en registro pendiente de verificar antes de publicar).
- Licencia MIT; versión inicial 0.1.0; documentación de código y documentación pública en inglés; documentos de trabajo y conversación en castellano.
- Usuario ejecuta comandos y tests, realiza commits y publicaciones; asistente prepara cambios, propone decisiones y revisa resultados. No escribir en GitHub directamente. No comenzar a programar sin acordar el alcance de cada hito.

## 2. Stack y convenciones

- Angular 22.x, CLI y herramientas de empaquetado compatibles; Node 26 LTS (26.15.0 instalado por el usuario); TypeScript 6.0.x compatible; npm y package-lock.json. Verificar versiones exactas y peer dependencies al inicializar; no usar rangos incompatibles ni forzar instalaciones.
- Standalone, zoneless, signals, `inject()`, `input()`, `output()`, `computed()`, control flow `@if`, `@for`, `@switch`; RxJS cuando aporte valor.
- SCSS (`@use`, `@forward`) y CSS Custom Properties; no Angular Material, PrimeNG, Bootstrap, Tailwind ni otras librerías de diseño. Angular CDK se permite como herramienta no visual de accesibilidad, overlay, foco y virtualización cuando resulte útil.
- Tipado estricto y explícito en propiedades, variables, parámetros, retornos, callbacks y generics, incluso tipos obvios (`let connected: boolean = true;`). Preservar tipos literales cuando sea necesario. `unknown` con narrowing antes que `any`. `strict`, `strictTemplates`, `noImplicitReturns`, `noUncheckedIndexedAccess`, `noImplicitOverride`; `exactOptionalPropertyTypes` sujeto a compatibilidad. Documentar API pública.
- ESLint desde el inicio: angular-eslint y typescript-eslint con configuración plana, reglas con información de tipos donde proceda, templates incluidos; desactivar `no-inferrable-types` y exigir retornos explícitos, evitar `any`, promesas sin manejar y operaciones inseguras. No dar por hecho que una sola regla cubre todas las anotaciones. Elegir versiones compatibles durante el arranque.
- Selectores `vui-` (p. ej. `vui-button`), clases `Vui` (p. ej. `VuiButton`), directivas `vui`, custom properties `--vui-`. Nombres concretos de API y componentes aún no cerrados.

## 3. Arquitectura del workspace

Un único workspace Angular con una biblioteca empaquetable y una aplicación showcase independiente. Estructura orientativa:

```text
void-ui/
  projects/
    void-ui/
      src/
        lib/
          components/
          directives/
          services/
          types/
          themes/
        public-api.ts
    showcase/
      src/
  docs/
  angular.json
  eslint.config.js
  package.json
  package-lock.json
  README.md
  CHANGELOG.md
  LICENSE
```

Usar el formato de paquete Angular y compilación parcial apropiada para librerías distribuidas; Angular como peer dependency, no copia interna del framework. Exportar explícitamente API pública y assets de temas/SCSS necesarios; validar que el paquete instalado (no solo el alias de workspace) funciona en aplicación consumidora independiente. No introducir una biblioteca externa de diseño o un monorepo de Void/ApiVoid/VoidAdmin. El showcase utiliza la propia biblioteca, con ejemplos navegables, accesibles y reactivos; despliegue estático mediante GitHub Actions + Plesk/Nginx, sin SSR ni proceso Node permanente como requisito.

## 4. Temas y diseño

Tema base neutro. Void y VoidAdmin definen sus temas en sus propios repositorios; la biblioteca desconoce las razas. Tres niveles de design tokens: paleta/escalas base (`--vui-color-blue-500`), roles semánticos (`--vui-primary`, `--vui-surface`, `--vui-text`, `--vui-border-color`, `--vui-border-radius`, `--vui-control-height`, `--vui-spacing`, `--vui-font-family`) y ajustes por componente (`--vui-button-radius`). Nombres ilustrativos. SCSS para mixins, funciones y variantes estáticas; custom properties para cambio de tema en ejecución y ámbitos anidados. Evitar selectores globales invasivos; definir tema por contenedor y asegurar que diálogos, tooltips y overlays heredan el ámbito de tema correcto aunque estén fuera de su DOM. Contraste, focus-visible, estados disabled/loading/invalid, touch targets, movimiento reducido. No fijar aquí las paletas raciales definitivas.

## 5. Componentes y alcance

Catálogo orientativo, no backlog obligatorio de v0.1.0:

| Familia | Candidatos |
|---|---|
| Fundamentos | Button, IconButton, ButtonGroup, Panel, Card |
| Formularios básicos | Input, Password, Textarea, Checkbox, Radio, Switch, Select |
| Interacción | Dialog, Tooltip, Popover, Alert, Toast |
| Navegación | Tabs, Menu, Sidebar, Breadcrumb, Accordion |
| Datos | Table, Pagination, Badge, Tag, EmptyState, Sort, Filter |
| Indicadores | ProgressBar, Gauge, Spinner, Skeleton |
| Formularios avanzados | Autocomplete, MultiSelect, DatePicker, TimePicker, NumberInput |
| Utilidades | FileUpload, Tree, Drawer, ImagePreview, Avatar, Divider |

Priorizar Button, IconButton, Panel y Card como primeros candidatos, junto a los fundamentos de tokens. Acordar la lista exacta de la primera release antes de implementarla. No crear un mapa estelar, cabina, representación orbital, editor de catálogos ni monitor de combate dentro de Void UI: son específicos de las aplicaciones.

Para cada componente: contrato tipado, composición de contenido, eventos, estados, tema, accesibilidad, documentación, ejemplos y tests. Preferir elementos HTML nativos cuando resuelvan bien la necesidad. Formularios reactivos con ControlValueAccessor cuando corresponda; evaluar APIs de signal forms en su momento sin imponer API experimental. Soporte de teclado, ratón, táctil, foco, etiquetas y ARIA donde corresponda. En tablas: modo local para colecciones pequeñas y remoto para ordenación, paginación y filtros, emitidos a la aplicación consumidora; sin dependencia de endpoints. Gráficos sencillos propios inicialmente; no construir un sistema de visualización avanzado por adelantado.

## 6. Internacionalización

Void y VoidAdmin utilizarán ngx-translate y cambio de idioma en tiempo de ejecución. Void UI no dependerá obligatoriamente de ngx-translate. Recibir textos por inputs y/o configuración reactiva del idioma para textos internos comunes, con valores por defecto documentados. Asegurar actualización dinámica, incluidas etiquetas accesibles. Probar cambio de idioma en ejecución sin remontar la aplicación. No incluir contenido narrativo ni catálogos del juego en la biblioteca.

## 7. Showcase y documentación

Web en inglés, estática, responsive. Introducción, instalación, theming, componentes. Cada componente: descripción, ejemplos interactivos, imports y snippets, props y outputs, estados, variantes, tokens, consideraciones de teclado/accesibilidad. Selector de temas con tema base y ejemplos genéricos, no dependencia de Void. Comprobar navegación por rutas profundas de SPA en Nginx. README conciso para npm; documentación ampliada y showcase, changelog y guía de migración cuando corresponda.

## 8. Hitos propuestos

| Hito | Alcance | Criterio de aceptación |
|---|---|---|
| VUI-00 | Acordar arquitectura, versiones, licencia, API de estilos, primera release y reglas de publicación | Decisiones registradas, compatibilidad y nombre npm comprobados |
| VUI-01 | Inicializar workspace, biblioteca y showcase, lint, types, test, build | Comandos reproducibles en Windows y CI, lockfile, sin código específico del juego |
| VUI-02 | Design tokens, tema neutro y ámbitos de tema | Cambio dinámico y anidado, estados y contraste probados |
| VUI-03 | Primeros componentes acordados | API pública documentada, teclado, accesibilidad, unit/integration tests |
| VUI-04 | Showcase, empaquetado y aplicación consumidora de prueba | `npm pack` e instalación del tarball, assets y exports comprobados, sin duplicar Angular |
| VUI-05 | CI, documentación y despliegue del showcase | Lint, typecheck, tests, build, despliegue estático verificado y rutas profundas |
| VUI-06 | Primera release 0.1.0 | Changelog, tag GitHub, validación previa y posterior, publicación npm por usuario |
| Posteriores | Formularios, overlays, datos y demás componentes según necesidades | Incremental, sin bloquear Void Universe ni desarrollar catálogo completo por adelantado |

Los hitos, orden y lista exacta de v0.1.0 son una propuesta de planificación para la conversación independiente; no implican trabajo realizado. Seleccionar herramienta de tests y estrategias visuales junto a T02 parte 5; verificar compatibilidad en el arranque. No introducir Storybook u otra infraestructura adicional sin necesidad.

## 9. Calidad y publicación

- CI: `npm ci`, lint TypeScript y templates, comprobación de tipos, tests, build de biblioteca/showcase y verificación del paquete; bloquear publicación/despliegue si falla una comprobación.
- Tests de render y contratos, interacción por teclado/táctil, formularios, deshabilitado, foco y cierre, temas anidados, i18n reactiva. Tests de regresión cuando se corrige un fallo. E2E y visuales donde aporten valor.
- SemVer, changelog y releases; 0.x durante evolución temprana, sin asumir estabilidad total; cambios incompatibles documentados. Coordinar cambios Angular/TS/Node entre Void, VoidAdmin y Void UI. Fijar dependencia mediante lockfile en cada aplicación; no publicar credenciales ni tokens. Elegir mecanismo de autenticación de npm seguro durante publicación.
- No afirmar que se ha comprobado ejecución, rendimiento, disponibilidad npm o despliegue hasta realizar pruebas reales.

## 10. Mensaje de reanudación

«Quiero desarrollar @osumi/void-ui, biblioteca Angular independiente para Void Universe, VoidAdmin y futuros proyectos. Adjunto el plan aprobado como contexto; empecemos por VUI-00, revisemos el repositorio vacío y acordemos el alcance de v0.1.0 antes de escribir código. Yo ejecutaré pruebas, subiré archivos y publicaré versiones. El desarrollo de la librería será incremental y no bloqueará el diseño de Void Universe.»
