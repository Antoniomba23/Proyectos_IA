# Proyectos_IA

Este repositorio organiza proyectos de IA en subcarpetas aisladas, cada una con su propia estructura base. Incluye asistentes personalizados, automatizaciones y herramientas de generación de contenido.

## Estructura

```
Proyectos_IA/
├── Asistente_FocusBot/       # Asistente de productividad
├── MiAsistenteIA/            # Asistente personalizado "Nova" con automatizaciones
├── BOT_Asistente/
├── Automatizacion_GoogleSheets/
├── Generador_Contenido/
├── Modulospdf/               # Documentación de módulos
└── README.md
```

Cada proyecto usa nombres claros sin espacios (preferir guiones bajos `_`).

### Plantilla por proyecto

```
<Proyecto>/
├── src/                # Código fuente (Python, JS, etc.)
├── data/               # Archivos o bases de datos pequeñas
├── assets/             # Imágenes, audios u otros recursos
├── docs/               # Documentación o notas del proyecto
├── requirements.txt    # Librerías necesarias (si usas Python)
├── .gitignore          # Archivos a excluir de Git
└── README.md           # Explicación del proyecto
```

## Consejos

- Usa entornos virtuales por proyecto (`venv` o `.venv`).
- Mantén `data/` para muestras pequeñas; evita subir archivos grandes.
- Documenta en `docs/` decisiones, pruebas y pendientes.