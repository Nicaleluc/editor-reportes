# Editor de Reportes

Visor y editor de templates **.rpx** (ActiveReports SectionReport) en un único
archivo HTML. Permite abrir un `.rpx`, previsualizarlo en hoja A4 con valores de
ejemplo, ajustar posición/tamaño/texto de los controles y volver a exportar el XML.

Es 100% local: **no se conecta a ninguna base de datos** ni sube archivos a ningún lado.

## Contenido

- `index.html` — la aplicación completa (HTML + CSS + JS). No requiere build.

## Uso

1. Abrir `index.html` en un navegador basado en Chromium/Edge.
2. Arrastrar un archivo `.rpx` sobre la ventana (o **Archivo → Abrir .rpx**).
3. Editar en el panel de **Propiedades** (posición, tamaño, texto, visibilidad).
4. **Archivo → Guardar / Descargar .rpx** para reexportar el XML.

## Notas

- Unidades: twips (1 pulgada = 1440 twips).
- La previsualización usa valores de ejemplo (`SAMPLES` en `index.html`) para los
  campos dinámicos; no son datos reales.
- No incluye binarios de terceros. Si se necesita el diseñador de ActiveReports
  (distribución comercial), se obtiene aparte y no se versiona.

## Licencia

MIT — ver [`LICENSE`](LICENSE).
