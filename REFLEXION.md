# 📝 Reflexión — Práctica Docker + GHCR

## Extensión elegida: Opción A — Múltiples tags en un solo pipeline

## Preguntas de reflexión

### 1. ¿Qué ventaja tiene disparar el pipeline con un tag en lugar de con cada push?
Disparar el pipeline solo con tags permite controlar exactamente qué versiones se publican como imágenes Docker. Durante el desarrollo normal se hacen muchos commits y pushes de prueba que no necesitan generar una imagen. Al usar tags, el equipo decide conscientemente cuándo algo está "listo para producción", lo que evita publicar imágenes intermedias o inestables. Esto mejora la trazabilidad y reduce el consumo de recursos en el registry.

### 2. ¿Cuál es la diferencia entre usar `latest` y una versión específica como `1.0.0` al desplegar en producción?
- `latest` siempre apunta a la imagen más reciente, lo que puede causar comportamientos inesperados si alguien actualiza la imagen sin avisarlo. Es útil para desarrollo.
- `1.0.0` es inmutable: siempre apunta exactamente a esa versión. Es la práctica recomendada en producción porque garantiza reproducibilidad y facilita el rollback si algo falla.

### 3. El proyecto anterior ya tenía 6 tags creados. ¿Qué significaría haber tenido este workflow desde el principio?
Significaría que cada uno de esos 6 tags hubiera generado automáticamente una imagen Docker publicada en GHCR con sus etiquetas de versión correspondientes. Tendríamos un historial completo de imágenes (`v1.0.0`, `v1.1.0`, etc.) que permitiría hacer rollback a cualquier versión anterior simplemente haciendo `docker pull ghcr.io/usuario/repo:1.0.0`. Esto es exactamente el flujo de trabajo DevOps profesional: código versionado + imágenes versionadas.
