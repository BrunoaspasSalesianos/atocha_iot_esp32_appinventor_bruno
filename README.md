# atocha_iot_esp32_appinventor_bruno

Código para la clase de digitalización de 2º de Mantenimiento Electrónico.

---

## Descripción de la idea

Proyecto de IoT (Internet de las Cosas) basado en una placa **ESP32** y una aplicación móvil creada con **MIT App Inventor**, desarrollado como trabajo de la asignatura de digitalización de 2º de Mantenimiento Electrónico.

> _Pendiente de concretar: qué hace exactamente el sistema (qué se mide o se controla)._

## Objetivos

- Programar una placa ESP32 para su uso en un entorno IoT.
- Desarrollar una aplicación móvil con App Inventor que interactúe con el ESP32.
- Documentar el código y el montaje del proyecto en este repositorio.

> _Pendiente de concretar: objetivos específicos del proyecto._

## Funcionamiento previsto

> _Pendiente de definir: flujo de funcionamiento (qué hace el ESP32, qué hace la app y cómo se comunican)._

## Materiales y componentes

| Componente | Cantidad | Notas |
|---|---|---|
| Placa ESP32 | _por confirmar_ | Modelo exacto por definir |
| _Otros componentes_ | _por definir_ | Sensores, actuadores, alimentación, etc. |

## Software y tecnologías

- **ESP32**: microcontrolador del proyecto.
- **MIT App Inventor**: desarrollo de la aplicación móvil.
- **GitHub**: control de versiones y documentación.
- _Entorno de programación del ESP32 y protocolo de comunicación: por definir._

## Estructura de carpetas propuesta

```text
atocha_iot_esp32_appinventor_bruno/
├── README.md              # Documentación principal
├── firmware/              # Código del ESP32
│   └── main/
├── app/                   # Aplicación de App Inventor
│   └── *.aia              # Proyecto exportado de App Inventor
├── hardware/              # Esquemas de conexión y montaje
├── docs/                  # Documentación adicional, memoria, capturas
└── images/                # Imágenes usadas en el README
```

## Ramas de desarrollo

La rama `main` contiene la versión principal del proyecto. Cada área de trabajo se desarrolla en su propia rama y se integra en `main` mediante una fusión (*merge*) una vez validada.

| Rama | Propósito |
|---|---|
| `main` | Versión principal y estable del proyecto |
| `firmware-esp32` | Desarrollo del código del ESP32 |
| `app-inventor` | Desarrollo de la aplicación móvil |
| `hardware` | Esquemas de conexión y montaje |
| `documentacion` | Memoria, capturas y documentación adicional |

## Instalación y uso

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/BrunoaspasSalesianos/atocha_iot_esp32_appinventor_bruno.git
   ```
2. Cargar el código de la carpeta `firmware/` en la placa ESP32.
3. Importar el archivo `.aia` de la carpeta `app/` en MIT App Inventor.

> _Los pasos concretos dependerán del entorno y del montaje final._

## Integrantes

- **Bruno** — [@BrunoaspasSalesianos](https://github.com/BrunoaspasSalesianos)

## Contexto académico

Trabajo de la asignatura de digitalización — 2º de Mantenimiento Electrónico.
