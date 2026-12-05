# Looney Tunables | CVE-2023-4911

**Análisis de vulnerabilidades en Linux · Docker · Gestión de parches · Seguridad defensiva**

Proyecto académico grupal desarrollado en Seguridad Ofensiva Avanzada, Universidad Tecnológica Nacional (UTN), Facultad Regional Mendoza, 2026. Grupo 8 — Sniffers.

## Resultados principales

- Validación experimental de una escalada local de privilegios, de UID 1000 a UID 0, exclusivamente dentro de un contenedor propio y autorizado.
- Verificación de controles de aislamiento en un laboratorio de tres contenedores Docker.
- Conservación de cuatro puntos de control (*checkpoints*) para la trazabilidad y recuperación del estado del sistema de archivos.
- Comparación de versiones vulnerables y corregidas de glibc y elaboración de recomendaciones de detección, mitigación y gestión de parches.

## Contexto técnico

Looney Tunables (CVE-2023-4911) es una vulnerabilidad de gravedad alta que afecta al cargador dinámico de GNU C Library (glibc). Un fallo de memoria puede permitir una escalada local de privilegios, con potencial impacto sobre la confidencialidad, integridad y disponibilidad de los sistemas afectados.

| Característica | Detalle |
| --- | --- |
| Identificador | CVE-2023-4911 |
| Componente afectado | glibc / ld.so |
| Gravedad | Alta — CVSS 3.1: 7,8 |
| Entorno | Ubuntu 22.04 sobre Docker Desktop |
| Alcance | Contenedor Linux propio y autorizado |

## Tecnologías y herramientas

- **Sistemas operativos:** Linux (Ubuntu 22.04) y Windows como anfitrión.
- **Contenedores:** Docker y Docker Desktop.
- **Componente analizado:** GNU C Library (glibc) y cargador dinámico (ld.so).
- **Competencias aplicadas:** análisis de vulnerabilidades, verificación de controles de aislamiento, gestión de parches, evaluación de riesgos y documentación técnica.

## Arquitectura del laboratorio

El entorno se organizó en tres contenedores con funciones diferenciadas: preparación de dependencias, validación experimental y comparación con paquetes corregidos. Se verificaron controles de aislamiento, ausencia de montajes del anfitrión y de modo privilegiado, así como límites de recursos en el entorno de ensayo.

## Evidencias

### Identificación de la versión vulnerable

![Versión vulnerable](evidencias/18-Verificacion-GLIBC-Vulnerable.png)

### Controles de aislamiento

![Verificación de seguridad del contenedor](evidencias/38-Verificacion-Seguridad-Contenedor.png)

### Validación del resultado

La identidad inicial correspondía a una cuenta sin privilegios. La evidencia final confirma UID 0 dentro del contenedor, sin demostrar compromiso del anfitrión.

![Identidad inicial](evidencias/10-Usuario-Sin-Privilegios.png)

![Identidad final](evidencias/40-Explotacion-Exitosa-Root.png)

### Trazabilidad del laboratorio

![Cuatro puntos de control Docker](evidencias/45-Cuatro-Checkpoints-Docker.png)

### Gestión de parches

![Comparación de versiones](evidencias/44-Comparacion-GLIBC-Vulnerable-Corregida.png)

La comparación documenta versiones corregidas de los paquetes; no se ejecutó una prueba de explotación sobre el entorno parcheado.

## Enfoque defensivo

A partir del análisis se propusieron medidas de gestión de vulnerabilidades: inventario de paquetes, aplicación de actualizaciones oficiales, revisión de permisos privilegiados, investigación de eventos anómalos y evaluación de herramientas de monitoreo como auditd y EDR (detección y respuesta en endpoints).

Estas medidas de monitoreo constituyen recomendaciones, no controles implementados o validados experimentalmente en el laboratorio.

## Documentación

- [Informe técnico completo (PDF)](docs/Informe_Tecnico_Looney_Tunables.pdf): documentación detallada del proyecto académico, análisis de la vulnerabilidad, evidencias y conclusiones.
- [Informe técnico adaptado](docs/informe-tecnico.md): metodología, resultados, impacto y limitaciones.
- [Detección y mitigación](docs/mitigacion.md): recomendaciones defensivas y gestión de vulnerabilidades.

## Referencias oficiales

- [NIST — National Vulnerability Database: CVE-2023-4911](https://nvd.nist.gov/vuln/detail/CVE-2023-4911)
- [Ubuntu Security Notice — USN-6409-1](https://ubuntu.com/security/notices/USN-6409-1)
- [MITRE ATT&CK — T1068: Exploitation for Privilege Escalation](https://attack.mitre.org/techniques/T1068/)



