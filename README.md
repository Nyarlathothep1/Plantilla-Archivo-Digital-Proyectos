# Plantilla Archivo Digital y Seguimiento de Proyectos

Plantilla base replicable para cualquier proyecto de construcción.

## Características
- Sitio HTML estático consultable por enlace (GitHub Pages)
- Solo el propietario puede subir/editar documentos
- Cualquiera con el enlace puede ver y descargar
- Portada con datos del proyecto + logo
- Tablero de seguimiento (JSON editable)
- Bitácora
- Descarga de resumen en PDF
- Notificaciones automáticas (correo detallado + WhatsApp corto)
- Recordatorios 3 días antes de fechas compromiso (solo lista interna)

## Estructura de carpetas
```
00_Seguimiento/
01_Anteproyecto/
02_Proyecto_Ejecutivo/
03_Dictamenes_y_Oficios/
04_Estudios_Tecnicos/
05_Planos/
06_Factibilidades/
07_Licencias_y_Autorizaciones/
08_Correspondencia/
09_Versiones_y_Respaldos/
10_Recepcion_Parcial/
11_Protocolizacion/
12_Verificacion/
13_Recepcion_Total/
14_Planos_JMAS/
15_Planos_CFE/
16_Cambio_de_Uso_de_Suelo/
```
A partir de 01_ se pueden crear subcarpetas.

## Nomenclatura de archivos
`YYYYMMDD_TipoDocumento_Dependencia_Descripcion_Version.pdf`

## Cómo usar para un nuevo proyecto
1. Crea un nuevo repositorio a partir de esta plantilla (o clona y renombra).
2. Activa GitHub Pages en Settings > Pages > Branch: main / root.
3. Edita `datos_proyecto.json` con los datos de portada.
4. Edita `tablero.json` con el seguimiento.
5. Edita `notificaciones.json` con las listas de correo y WhatsApp.
6. Sube documentos a las carpetas correspondientes.
7. Configura secrets en el repositorio para notificaciones (ver .github/workflows/).

## Archivos principales a editar
- `datos_proyecto.json` → Portada
- `tablero.json` → Tablero de seguimiento
- `bitacora.json` → Bitácora
- `notificaciones.json` → Listas de destinatarios

El sitio lee estos JSON automáticamente.