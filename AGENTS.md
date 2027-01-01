# PlumA · instrucciones para agentes

## Integración por lotes y GitHub Actions

### Lotes

- Los PR pequeños van a una rama `lote/<nombre>`, no a `main`. Reúne de 3 a 5 cambios relacionados por lote.
- Abre el PR del lote hacia `main` cuando todos los cambios estén dentro. Si se abre antes, cada fusión repite las pruebas.
- Dependencias, instaladores y workflows van en un PR propio hacia `main`.
- Si el lote falla, corrige en la rama del lote y repite solo lo que ha fallado.

### Ejecuciones

- Prueba en local y agrupa los commits antes de subirlos: cada push a un PR abierto lanza las pruebas.

### Espacio

- Los PR no guardan artefactos, salvo la evidencia de un fallo. Retención máxima: 3 días.
- Las versiones se publican en Releases. No añadas al repositorio ZIP, instaladores, modelos ni bases de datos.

### Al crear o cambiar un workflow

- `push` solo en `main` y etiquetas; las ramas se prueban en su PR, también hacia `lote/**`.
- `concurrency` con cancelación, `timeout-minutes` en cada trabajo y `permissions: contents: read`.
- Las tareas pesadas, solo cuando el cambio las afecte.
