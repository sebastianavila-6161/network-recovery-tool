# Network Recovery Tool

[Español](README.md) · [English](README.en.md)

**Reparador Wi-Fi** es una aplicación de escritorio para Windows que automatiza la recuperación del adaptador inalámbrico cuando presenta fallos de funcionamiento o deja de estar disponible para el usuario.

Fue mi primer proyecto de automatización durante mi pasantía en WallPartners, dentro del área de Soporte y Sistemas. A partir de esta experiencia, mi jefe me propuso desarrollar una solución similar para las incidencias de impresión, lo que dio origen a [Print Spooler Manager](https://github.com/sebastianavila-6161/print-spooler-manager).

**Plataforma:** Windows · **Tecnología principal:** C# / .NET 10 · **Estado:** v3.5 desplegada internamente

![Pantalla principal de Reparador Wi-Fi](assets/screenshots/home.webp)

*La interfaz de las capturas conserva la etiqueta v3.4. La versión final desplegada fue la v3.5.*

## Problema

En algunos equipos Windows, el adaptador inalámbrico deja de funcionar correctamente o desaparece de las opciones de conectividad. Una de las intervenciones habituales de soporte consiste en deshabilitar y volver a habilitar el dispositivo, lo que requiere comprobar su estado y disponer de permisos administrativos.

El objetivo del proyecto fue simplificar esa intervención mediante una interfaz accesible para el usuario final, separada de las operaciones administrativas. La herramienta trabaja con el adaptador y el sistema de conectividad existente; no reinstala el controlador ni garantiza el acceso a Internet si el origen del problema es externo.

## Funcionalidades

- Identificación del adaptador Wi-Fi físico y consulta de su estado mediante WMI y las APIs de Windows.
- Reinicio controlado del dispositivo mediante el ciclo de deshabilitación y habilitación, con comprobación de su estado final.
- Detección de condiciones que impiden una reparación segura, como el modo avión, la falta de un adaptador identificable o la existencia de operaciones pendientes.
- Diagnóstico del servicio WLAN, estado de la interfaz, redes disponibles y conectividad.
- Mensajes diferenciados para resultados confirmados, resultados parciales y fallos.
- Registro de eventos de diagnóstico y copia de información técnica para Soporte TI.

## Arquitectura

La solución consta de dos proyectos .NET: una aplicación Windows Forms y un servicio de Windows que coordina las operaciones privilegiadas.

```mermaid
flowchart TD
    U["Usuario"] --> A["Cliente Windows Forms"]
    A <-->|"Named Pipes · IPC"| S["Servicio de Windows"]
    S --> D["Diagnóstico y validación"]
    S --> R["Motor de recuperación"]
    D --> W["WMI y API WLAN"]
    D --> N["Estado de red y conectividad"]
    R --> P["Administración de dispositivos PnP"]
    R --> L["Servicio WLAN"]
    S --> G["Registro de diagnóstico"]
```

| Componente | Responsabilidad |
| --- | --- |
| Cliente | Presenta el estado, solicita la reparación y comunica su resultado al usuario. Verifica la identidad del servicio antes de enviar solicitudes. |
| Servicio | Recibe y valida solicitudes, coordina el diagnóstico y la recuperación, controla la concurrencia y registra los resultados. |
| Módulos de diagnóstico y recuperación | Identifican el adaptador, consultan WLAN y conectividad y ejecutan las operaciones autorizadas sobre el dispositivo. |

### Decisiones técnicas

Antes de intervenir el adaptador, el motor comprueba su identidad y las condiciones del equipo. Si no puede identificar un dispositivo adecuado de forma inequívoca, devuelve un resultado de diagnóstico en lugar de seleccionar uno arbitrariamente.

El servicio incorpora listas de control de acceso (ACL), un conjunto limitado de solicitudes, tiempos de espera y mecanismos de exclusión mutua. El cliente comprueba la identidad del proceso asociado al servicio. Durante la recuperación, se intenta restablecer el adaptador si la operación no concluye normalmente.

El resultado distingue entre la habilitación confirmada del dispositivo y la disponibilidad de conectividad externa. Reiniciar correctamente el adaptador no equivale necesariamente a recuperar el acceso a Internet.

## Tecnologías

| Área | Herramientas |
| --- | --- |
| Aplicación | C#, .NET 10, Windows Forms |
| Servicios e IPC | .NET Worker Service, Windows Services, Named Pipes |
| Integración con Windows | WMI (System.Management), P/Invoke, API WLAN, Configuration Manager (PnP), ServiceController |
| Diagnóstico de red | NetworkInterface, comprobaciones TCP y estado de conectividad |
| Concurrencia y observabilidad | Task, CancellationToken, mecanismos de exclusión mutua, registro estructurado JSON |

## Interfaz y flujo de uso

| Recuperación en curso | Adaptador habilitado |
| --- | --- |
| ![Interfaz mientras se reinicia el Wi-Fi](assets/screenshots/recovery-progress.webp) | ![Resultado de la operación de reinicio del adaptador](assets/screenshots/adapter-restored.webp) |
| El usuario puede seguir el progreso de la operación y recibe una indicación de espera. | La interfaz confirma el estado del adaptador y orienta al usuario a revisar las redes disponibles. |

El flujo evita que el usuario tenga que realizar manualmente la intervención administrativa. Las capturas ilustran la operación de reinicio; el resultado mostrado corresponde a una ejecución concreta, no a un tiempo medio de recuperación ni a una garantía de conectividad.

## Desarrollo y validación

La herramienta evolucionó a través de iteraciones de desarrollo, pruebas funcionales en equipos Windows, revisión del proceso de instalación y desinstalación y retroalimentación de usuarios, hasta el despliegue interno de la versión 3.5.

Los proyectos incluyen rutinas de prueba y validación de la identidad del adaptador, del control de dispositivos, del servicio WLAN y de las operaciones de recuperación. Estas rutinas forman parte del trabajo de comprobación técnica; no representan un informe de cobertura ni un conjunto de pruebas automatizadas publicado.

Durante el desarrollo y las pruebas recibí orientación del jefe de Soporte y Sistemas y utilicé herramientas de inteligencia artificial como apoyo a la programación y la resolución de problemas técnicos.

## Alcance de este repositorio

Este repositorio documenta el proyecto como parte de mi portafolio profesional. La herramienta original es de uso interno; aquí no se distribuyen el código fuente corporativo, los ejecutables, los registros de diagnóstico ni las configuraciones de la empresa.

La versión 3.5 corresponde al despliegue interno, no a una versión pública disponible para descargar.

---

Sebastián Ávila · [Perfil de GitHub](https://github.com/sebastianavila-6161)
