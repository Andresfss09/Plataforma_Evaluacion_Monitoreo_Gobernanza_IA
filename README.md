# TECNIFICATE S.A.S. — Plataforma de Evaluación y Monitoreo de Gobernanza de IA

Aplicación web estática de diagnóstico y monitoreo de madurez en gobernanza de Inteligencia Artificial para **Software y Soluciones Informáticas TECNIFICATE S.A.S.** (Girardot, Cundinamarca · NIT `901.345.782-4`), basada en el instrumento **AI Governance Evaluator** (Universidad Santiago de Cali · catálogo OCDE.AI).

---

## Alcance funcional

- **Arquitectura estática sin backend ni autenticación:** ejecución directa en navegador y despliegue inmediato en Vercel.
- **Instrumento diagnóstico de 30 preguntas:** respuestas editables en vivo (`a: 0 %`, `b: 25 %`, `c: 50 %`, `d: 100 %`), filtro por marco normativo y buscador instantáneo sobre evidencias y metas.
- **Ponderación automática por sector (`Servicios`, `Industrial`, `Comercial`):** comparación entre escenario **Diagnóstico actual** (`27,31 %` ponderado en Servicios · Nivel 2 Básico) y **Meta a 18 meses** (`82,71 %`).
- **Módulos incluidos:**
  1. **Resumen:** scorecard horizontal, cumplimiento por marco de referencia, escala de madurez institucional y marcos normativos aplicados.
  2. **Evaluación:** cuestionario completo con evidencia organizacional y meta objetivo por ítem.
  3. **Inventario de IA:** clasificación de sistemas (`SYS-IA-01` a `SYS-IA-04`) según Anexo A.4.2 de ISO/IEC 42001 y EU AI Act.
  4. **Riesgos e impacto:** exposición inherente vs residual bajo ISO/IEC 23894, ISO/IEC 42005 y NIST AI RMF.
  5. **Hoja de ruta:** 7 iniciativas a 18 meses con presupuesto PETI (`USD 3.300`, beneficio estimado `USD 4.267,69`, B/C `1,29x`).
  6. **Arquitectura:** estructura de referencia en cuatro capas del evaluador.
- **Exportación:** descarga CSV con codificación UTF-8 e impresión PDF con membrete institucional.

---

## Estructura del proyecto

- `index.html`: interfaz, estilos, lógica de cálculo y dataset completo de la evaluación.
- `tecnificate-astronaut.png`: emblema institucional con transparencia para cabecera y favicon.
- `vercel.json`: reescrituras estáticas y cabeceras HTTP de seguridad (`nosniff`, `DENY`, `no-referrer`).

---

## Despliegue en Vercel

1. Importar este repositorio en **Vercel** seleccionando la raíz del proyecto (`/`) y **Framework Preset: Other** (no requiere comando de compilación).
2. `vercel.json` publica `index.html` y `tecnificate-astronaut.png` de forma directa.
