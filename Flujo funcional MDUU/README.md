# Flujo Funcional Administración Proceso Smart Online en SmartGo

Sitio estático para consultar los procesos de:

- Actualización de persona general.
- Actualización de admisiones.
- Actualización de contratos.
- Proceso COFAE.
- Proceso SAC.
- Proceso Comercial.
- Proceso Académico.
- Proceso Facturación y Cartera.
- Proceso Jurídico.

Incluye vista de pasos, diagramas BPMN por responsable y detalle funcional de cada actividad.

## Publicación en GitHub Pages

Este proyecto no necesita servidor, base de datos ni instalación de dependencias. Solo publica archivos estáticos.

1. Crea o abre el repositorio en GitHub.
2. Sube **todo el contenido de esta carpeta**, conservando `index.html` en la raíz.
3. En GitHub abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/(root)`.
6. Guarda y espera a que GitHub muestre la URL pública.

## Estructura

```text
Flujo funcional MDUU/
├── index.html     # Aplicación completa
├── README.md      # Guía del proyecto y de publicación
├── .gitignore     # Archivos locales que no deben subirse
└── .nojekyll      # Publicación estática directa en GitHub Pages
```

## Uso local

Abre `index.html` en cualquier navegador moderno. No requiere configuración adicional.

## Nota de mantenimiento

La información de procesos está incorporada en `index.html`. Al actualizar actividades, reglas, responsables o campos, conserva la codificación UTF-8 del archivo.
