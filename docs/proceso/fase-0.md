### Informe Fase 0: Análisis y preparación (2026-09-19)
**Estado:** en curso. Sin código generado.

**Actividades realizadas**
1. Lectura del PDF (10 páginas). El texto se extrajo con PyMuPDF a un archivo temporal fuera del proyecto. Las capturas de pantalla confirmaron que el Anexo (pasos 2 a 24) no contiene código y que la página 10 solo trae un diagrama.
2. Inspección de solo lectura del entorno: versiones de software, hardware, disco, GPU y cámara (sección 4).
3. Comprobación con `pip --dry-run` de instaladores binarios para Python 3.13 (sección 5). No se instaló nada.
4. Consulta a `npm view` de versiones vigentes (sección 5). No se instaló nada.
5. Investigación de licencias de modelos, costos de despliegue e instalación de Tailwind v4 (sección 5).
6. Registro de las decisiones P1–P3 y D1–D14 (sección 2).
7. Redacción de este documento.
8. Ampliación de la sección 7 con las dudas 11 a 24, surgidas al planificar todas las fases.

**Archivos en el proyecto:** solo `docs/PROCESO.md`.

**Verificación:** `frontend/` no existe. Ningún paquete se instaló ni en npm ni en pip.

**Hallazgos sobre el PDF**
- Tailwind figura en §4 y §16, pero falta en los comandos de §12.
- §8 define 7 módulos y §9 solo 5 páginas.
- Existen dos estructuras de backend contradictorias.
- El Anexo está vacío.
- La distancia se infiere como 2 × (1 − similitud).
- Faltan consentimiento, usuarios, roles y auditoría en el modelo de datos.

**Dudas abiertas:** ver sección 7.
