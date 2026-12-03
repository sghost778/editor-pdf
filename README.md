<div align="center">
  <img src="./assets/banner.svg" alt="Convertidor de PDF — tus documentos no salen de tu PC" width="100%" />
</div>

# Convertidor de PDF

**Edita, aplica OCR y convierte PDFs sin subir tus documentos a ningún servidor.**

[![Electron](https://img.shields.io/badge/Electron-33-2B2E3A?style=flat-square&logo=electron&logoColor=9FEAF9)](https://www.electronjs.org/)
[![React](https://img.shields.io/badge/React-18-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tests](https://img.shields.io/badge/tests-Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](./LICENSE)

## Por qué existe

La mayoría de los editores de PDF obligan a subir el documento a un servicio
web. Para contratos, cotizaciones, informes médicos o documentos internos, eso
no siempre es una opción.

**Convertidor de PDF** hace el trabajo en tu equipo:

- El PDF se abre y se procesa en memoria, dentro de la aplicación.
- El OCR corre localmente con Tesseract.js.
- La API interna escucha solo en `127.0.0.1`.
- No hay telemetría ni cuentas de usuario.

## Funciones

| Función | Detalle |
|---|---|
| Cola de conversión | Lista los trabajos, muestra su estado y permite abrir el detalle de cada uno. |
| Extracción de texto | Usa PDF.js para leer el texto embebido de cada página. |
| OCR local | Si una página no tiene texto, Tesseract.js la reconoce en español, inglés y ruso. |
| Editor de dos paneles | Muestra el PDF original junto al texto editable para comparar antes de guardar. |
| Exportación | Guarda como PDF, DOCX, XLSX, PPTX o TXT. |
| Páginas originales | Al exportar, puede incluir las páginas del PDF como imágenes para conservar el diseño. |
| Límite de tamaño | Acepta PDFs de hasta 100 MB. |
| Instalador | Genera un instalador NSIS para Windows x64 con `electron-builder`. |

## Capturas

### Cola de conversión

![Cola de conversión del Editor PDF](./assets/queue.png)

### Editor

![Editor de texto de un PDF](./assets/editor.png)

## Cómo funciona

```mermaid
flowchart LR
    A[PDF de entrada] --> B[PDF.js]
    B -->|texto embebido| D[Editor de texto]
    B -->|página sin texto| C[Tesseract.js OCR]
    C --> D
    D --> E{Formato de salida}
    E --> F[PDF]
    E --> G[DOCX / XLSX / PPTX / TXT]
```

1. El usuario abre un PDF desde el diálogo nativo.
2. PDF.js extrae el texto página por página.
3. Si una página tiene menos de 8 caracteres, se activa el OCR.
4. El texto se edita en el panel derecho.
5. Al guardar, Electron genera el archivo final en `Documentos\Converted`.

## Stack

| Capa | Tecnología |
|---|---|
| Escritorio | Electron 33, IPC con `contextIsolation` y `nodeIntegration: false` |
| Interfaz | React 18, Fluent UI, React Router |
| PDF | PDF.js, `printToPDF` de Electron |
| OCR | Tesseract.js (`spa+eng+rus`, PSM automático, 300 DPI) |
| Documentos | `docx`, `exceljs`, `pptxgenjs` |
| Validación | Zod |
| Pruebas | Vitest, Testing Library, smoke test de exportación |
| Empaquetado | electron-builder (NSIS, x64) |

## Requisitos

- Windows 10 u 11 (x64)
- Node.js 20 o superior
- npm 10 o superior
- Espacio libre para dependencias y para los archivos generados

## Instalación

```powershell
git clone https://github.com/sghost778/editor-pdf.git
cd editor-pdf
npm install
npm run build
npm start
```

Para generar el instalador:

```powershell
npm run dist:win
```

El resultado queda en `release/installer/PDF-Converter-Setup-1.0.0.exe`.

> `npm run dev` levanta solo el renderer de Vite. Para probar la aplicación
> completa, con IPC y diálogos nativos, usa `npm run build` y `npm start`.

## Uso

1. Abre la aplicación.
2. Pulsa **Abrir editor**.
3. Selecciona un PDF.
4. Activa **OCR** si el documento es un escaneo.
5. Revisa y edita el texto extraído.
6. Guarda como **PDF** o como **DOCX / XLSX / PPTX / TXT**.

Los archivos exportados se guardan por defecto en `Documentos\Converted`.

## Estructura

```text
src/
  main/        Electron, IPC y servicios de PDF, OCR y exportación
  renderer/    React, Fluent UI y páginas de la aplicación
  shared/      Esquemas Zod, tipos y formatos de salida
tests/         Pruebas de UI, conversión y smoke test de exportación
```

## Pruebas

```powershell
npm test
npm run test:pdf-export
```

`npm test` ejecuta la suite de Vitest. `npm run test:pdf-export` compila la
aplicación y ejecuta un smoke test de exportación con Electron.

## Privacidad

- Los documentos se procesan localmente.
- La API local solo escucha en `127.0.0.1:3001`.
- No se envían archivos, métricas ni telemetría a terceros.
- La primera vez que se usa el OCR, Tesseract.js descarga los modelos de
  idioma; después el reconocimiento funciona sin conexión.

## Limitaciones conocidas

- El instalador no está firmado con un certificado de código, así que Windows
  puede mostrar el aviso de SmartScreen.
- El OCR depende de la calidad del escaneo; una imagen borrosa produce texto
  imperfecto.
- El editor trabaja sobre el texto y las páginas, no sobre objetos vectoriales
  individuales del PDF.
- El instalador está pensado para Windows x64.

## Roadmap

- [ ] Integración continua y releases automáticos.
- [ ] Selector de idioma de OCR.
- [ ] Edición por página con vista previa del resultado.
- [ ] Pruebas end-to-end del flujo completo con Electron.
- [ ] Firma de código para el instalador.

## Licencia

MIT. Consulta [LICENSE](./LICENSE).
