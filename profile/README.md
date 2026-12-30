<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/radilab-technologies/.github/main/profile/assets/radilab-oscuro.svg">
  <img alt="RadiLab" src="https://raw.githubusercontent.com/radilab-technologies/.github/main/profile/assets/radilab-claro.svg" width="380">
</picture>

### Agenda, imágenes, lectura e informe radiológico en un solo sistema

Para centros de imágenes, clínicas y hospitales.

[Sitio web](https://radilab.co) · [Documentación](https://docs.radilab.co) · [Contacto](mailto:ventas@radilab.co)

</div>

---

## Qué es RadiLab

RadiLab es una plataforma web de radiología. Reúne el **RIS** (agenda, pacientes, exámenes e informes) con la conexión al **PACS** (el archivo de imágenes), un visor DICOM propio y el dictado por voz.

El paciente, el examen, las imágenes y el informe son un mismo registro, desde la cita hasta la verificación del documento firmado. Cada institución trabaja en su propio espacio, con una o varias sedes.

**Contenido**

- [El recorrido de un estudio](#el-recorrido-de-un-estudio)
- [Qué hace el producto](#qué-hace-el-producto)
- [Quién lo usa](#quién-lo-usa)
- [Repositorios](#repositorios)
- [Arquitectura](#arquitectura)
- [Tecnologías](#tecnologías)
- [Para el equipo](#para-el-equipo)
- [Glosario](#glosario)

## El recorrido de un estudio

```mermaid
flowchart LR
    A["Cita"] --> B["Llegada<br>y examen"]
    B --> C["Orden al<br>equipo"]
    C --> D["Imágenes<br>en el PACS"]
    D --> E["Lectura<br>en el visor"]
    E --> F["Informe<br>y firma"]
    F --> G["Portal del<br>paciente"]
    F --> H["Verificación<br>pública"]
```

1. **Cita.** Recepción reserva el cupo en la hora de la sede. El sistema envía la confirmación y el recordatorio por correo.
2. **Llegada.** La cita se convierte en el examen del día sin volver a digitar los datos.
3. **Orden al equipo.** El equipo recibe el paciente y el procedimiento por la lista de trabajo DICOM.
4. **Imágenes.** RadiLab detecta los estudios que llegan al PACS y los une con su examen. Los estudios externos también se guardan y se pueden informar.
5. **Lectura.** El médico abre el estudio en el navegador y lo compara con los previos del paciente.
6. **Informe y firma.** Escribe o dicta, y firma. El sistema genera el PDF oficial con código y QR.
7. **Entrega.** El paciente consulta el informe en su portal, y cualquier tercero puede comprobar que es auténtico.

## Qué hace el producto

### Agenda y recepción

- Citas por sede, con uno o varios exámenes, y grupos de procedimientos.
- Reprogramación, cancelación, inasistencias y notas, con su historial.
- Correos de confirmación, cambio, cancelación y recordatorio.
- Agenda imprimible.

### Exámenes y operación

- Pacientes, médicos, tecnólogos, procedimientos con código CUPS, EPS por sede e insumos.
- Prioridad del servicio: los exámenes urgentes y vitales avisan al médico por correo.
- Documentos adjuntos al examen.
- Entes remitentes y servicios solicitantes.

### Imágenes (PACS y DICOM)

- Conexión con el PACS de cada sede y registro de sus equipos.
- Lista de trabajo DICOM (*Modality Worklist*) hacia los equipos.
- Sincronización que retoma donde quedó si se interrumpe la conexión.
- Unión del examen con sus imágenes y corrección de datos, con trazabilidad.
- Descarga del estudio completo.

### Visor DICOM web

- Módulos para resonancia, tomografía, ecografía, radiografía, mamografía, angiografía, PET y medicina nuclear.
- Reconstrucción multiplanar (MPR), MIP, volumen 3D y fusión.
- Comparación con estudios previos, sincronía entre series y cursor 3D.
- Mediciones, imágenes clave y exportación como informe estructurado DICOM (SR).
- Protocolos de presentación, atajos, barra y botones del ratón configurables por médico.
- Avisos cuando falta un corte, la imagen tiene compresión con pérdida o no hay escala para medir.

### Informes, dictado y firma

- Editor dentro del estudio, con plantillas y consulta de informes previos.
- Dictado en tiempo real con órdenes de voz para moverse, corregir, dar formato e insertar plantillas.
- Asignación de un médico principal y de un segundo médico revisor.
- Firma con reautenticación y registro profesional del médico.
- Versiones: un informe firmado no se edita. Se despublica con un motivo y se emite uno nuevo.
- Reporte y seguimiento de hallazgos críticos.

### Entrega y verificación

- **Portal del paciente:** consulta y descarga de los informes con su propia cuenta.
- **Verificación pública:** por QR o por código, sin iniciar sesión. Indica si el informe está vigente, fue reemplazado o fue anulado, y permite comprobar si un PDF coincide con el emitido.

### Administración y control

- Varias instituciones y varias sedes, con los datos separados por institución.
- Perfiles, permisos y menús configurables, y autenticación en dos pasos.
- Auditoría de los cambios y notificaciones en tiempo real.
- Estadísticas de la operación y del médico, y reportes en Excel y PDF.

## Quién lo usa

| Persona | Qué hace en RadiLab |
|---|---|
| **Recepción** | Agenda, registra la llegada y adjunta documentos |
| **Tecnólogo** | Realiza el examen con la orden que ya está en el equipo |
| **Radiólogo** | Lee, compara, dicta, informa y firma |
| **Coordinación** | Reparte los estudios y sigue los pendientes |
| **Administración** | Configura sedes, catálogos, perfiles y permisos, y consulta las cifras |
| **Paciente** | Consulta y descarga sus informes |
| **Quien recibe un informe** | Comprueba que es auténtico, sin crear una cuenta |

## Repositorios

> El código es privado. Los enlaces solo abren para los miembros de la organización.

### Plataforma

| Repositorio | Qué es | Tecnología principal |
|---|---|---|
| [`radilab-platform-services`](https://github.com/radilab-technologies/radilab-platform-services) | El backend: servicios, puerta de enlace, modelo de datos y paquetes compartidos | NestJS, .NET, Python, PostgreSQL |
| [`radilab-platform-ui`](https://github.com/radilab-technologies/radilab-platform-ui) | La aplicación del personal: agenda, exámenes, lectura, informes y administración | React, TypeScript, Vite |
| [`radilab-platform-patients`](https://github.com/radilab-technologies/radilab-platform-patients) | El portal del paciente | React, TypeScript, Vite |
| [`radilab-platform-verify`](https://github.com/radilab-technologies/radilab-platform-verify) | La página pública de verificación de informes | React, TypeScript, Vite |

### Imágenes

| Repositorio | Qué es | Tecnología principal |
|---|---|---|
| [`radilab-viewer`](https://github.com/radilab-technologies/radilab-viewer) | `@radilab/viewer`, el visor DICOM web. Es independiente del backend y se integra como paquete | React, Cornerstone3D |
| [`radilab-workstation`](https://github.com/radilab-technologies/radilab-workstation) | Estación de lectura de escritorio para macOS, con archivo local. **En desarrollo** | C++20, Swift, VTK, DCMTK |

### Diseño, documentación y sitio

| Repositorio | Qué es | Tecnología principal |
|---|---|---|
| [`radilab-core`](https://github.com/radilab-technologies/radilab-core) | El sistema de diseño: `@radilab/core` (componentes) y `@radilab/styles` (estilos) | React, React Aria, Tailwind CSS |
| [`radilab-docs`](https://github.com/radilab-technologies/radilab-docs) | La documentación de los componentes y del visor | Next.js, Fumadocs |
| [`radilab-page`](https://github.com/radilab-technologies/radilab-page) | El sitio web comercial | Astro |

### Cómo dependen entre sí

La flecha va de quien provee a quien usa.

```mermaid
flowchart LR
    CORE["radilab-core"]
    VIEWER["radilab-viewer"]
    SERVICES["radilab-platform-services"]
    UI["radilab-platform-ui"]
    PATIENTS["radilab-platform-patients"]
    VERIFY["radilab-platform-verify"]
    DOCS["radilab-docs"]

    CORE -->|"estilos"| VIEWER
    CORE -->|"componentes"| UI
    CORE -->|"componentes"| PATIENTS
    CORE -->|"componentes"| VERIFY
    CORE -->|"componentes"| DOCS
    VIEWER -->|"visor"| UI
    VIEWER -->|"visor"| DOCS
    SERVICES -->|"API"| UI
    SERVICES -->|"API"| PATIENTS
    SERVICES -->|"API"| VERIFY
```

`radilab-workstation` y `radilab-page` no dependen de los demás repositorios.

## Arquitectura

```mermaid
flowchart TB
    subgraph CLIENTES["Aplicaciones web"]
        direction LR
        UI["Personal"]
        PAC["Pacientes"]
        VER["Verificación"]
    end

    ARGOS["argos<br>puerta de enlace"]

    subgraph SERVICIOS["Servicios"]
        direction LR
        RIA["ria<br>identidad y permisos"]
        PROTEO["proteo<br>agenda, exámenes e informes"]
        KORA["kora<br>imágenes DICOM"]
        CALIO["calio<br>dictado"]
        ECHO["echo<br>tiempo real"]
        IRIS["iris<br>portal del paciente"]
    end

    HALA["hala<br>correos"]
    PACS["PACS y equipos<br>de cada sede"]

    CLIENTES --> ARGOS
    ARGOS --> SERVICIOS
    SERVICIOS -->|"eventos"| HALA
    KORA <-->|"DICOM y DICOMweb"| PACS
```

Los servicios viven en `radilab-platform-services`:

| Servicio | Responsabilidad |
|---|---|
| **argos** | Puerta de entrada: valida la sesión y los permisos, y dirige cada petición |
| **ria** | Identidad: usuarios, sesiones, perfiles, permisos e instituciones |
| **proteo** | Negocio: agenda, pacientes, exámenes, informes, firma, verificación y estadísticas |
| **kora** | Puente con el PACS: equipos, lista de trabajo, sincronización y acceso del visor |
| **calio** | Dictado por voz en tiempo real |
| **echo** | Notificaciones y eventos en vivo |
| **hala** | Correos transaccionales |
| **iris** | Portal del paciente, con autenticación separada de la del personal |

### Principios

- **Las reglas del negocio no dependen de la tecnología.** El dominio no conoce la base de datos ni el framework.
- **Un informe firmado no se modifica.** Las correcciones crean una versión nueva.
- **Las acciones importantes dejan rastro.** Se registra quién las hizo y cuándo.
- **El visor dice lo que no sabe.** Si no puede medir o le faltan imágenes, lo avisa.
- **Los datos de pacientes no van en los repositorios.** Las pruebas usan datos sintéticos o anonimizados.

## Tecnologías

| Área | Usamos |
|---|---|
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS 4, Redux Toolkit, Tiptap |
| **Backend** | NestJS 11, Prisma 7, ASP.NET Core con Ocelot, FastAPI |
| **Datos y mensajería** | PostgreSQL, Redis, RabbitMQ, almacenamiento compatible con S3 |
| **Imagen médica** | DICOM, DICOMweb, Cornerstone3D, VTK, DCMTK |
| **Escritorio** | C++20, SwiftUI, AppKit |
| **Entrega** | Docker, Jenkins, paquetes privados en npm |

## Para el equipo

### Dónde va cada cambio

| Si quieres cambiar… | Ve a |
|---|---|
| Una regla de negocio, un endpoint o la base de datos | `radilab-platform-services` |
| Una pantalla del personal | `radilab-platform-ui` |
| El portal del paciente | `radilab-platform-patients` |
| La verificación de informes | `radilab-platform-verify` |
| Un botón, una tabla o un color de todo el producto | `radilab-core` |
| Una herramienta de lectura en el navegador | `radilab-viewer` |
| La aplicación de escritorio | `radilab-workstation` |
| Una guía o un ejemplo de las librerías | `radilab-docs` |
| El sitio comercial | `radilab-page` |

### Primeros pasos

1. Pide acceso a la organización y a los paquetes privados `@radilab` en npm.
2. Clona el repositorio que necesites y sigue su `README.md`.
3. Copia `.env.example` a `.env` si el repositorio lo trae.
4. Para trabajar en la aplicación completa, empieza por `radilab-platform-services` y sigue con `radilab-platform-ui`.

### Reglas básicas

- Nunca subas llaves, contraseñas, archivos `.env` ni datos de pacientes, tampoco en issues o capturas.
- Ejecuta las pruebas y la compilación del repositorio antes de subir cambios.
- Si cambias `radilab-core` o `radilab-viewer`, publica una versión nueva y actualiza las aplicaciones que la usan.

## Glosario

| Término | Significado |
|---|---|
| **DICOM** | El estándar de las imágenes médicas y de su intercambio |
| **DICOMweb** | La versión web de DICOM, con la que el visor pide las imágenes |
| **PACS** | El sistema que archiva y distribuye las imágenes |
| **RIS** | El sistema que gestiona la operación de radiología |
| **Lista de trabajo** | Los pacientes y estudios programados que consulta cada equipo |
| **Modalidad** | El tipo de equipo o estudio: resonancia, tomografía, ecografía… |
| **MPR** | Reconstrucción de un volumen en otros planos |
| **CUPS** | La codificación de procedimientos en salud de Colombia |
| **EPS** | Entidad promotora de salud en Colombia |

---

<div align="center">

**RadiLab** · Hecho en Colombia

[radilab.co](https://radilab.co) · [ventas@radilab.co](mailto:ventas@radilab.co)

</div>
