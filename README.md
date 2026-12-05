# Looney Tunables | CVE-2023-4911

**Análisis de vulnerabilidades Linux · Docker · Seguridad defensiva**

Proyecto académico grupal — Seguridad Ofensiva Avanzada, UTN Facultad Regional Mendoza, 2026. Grupo 8 (Sniffers).

## Resultados

- Validación experimental de una escalada local de privilegios: UID 1000 a UID 0, exclusivamente dentro de un contenedor propio.
- Verificación de controles de aislamiento: contenedor no privilegiado, sin montajes del anfitrión y sin red externa.
- Conservación de cuatro puntos de control para trazabilidad y recuperación.
- Comparación de paquetes vulnerables y corregidos; propuesta de medidas de detección y mitigación.

## Contexto técnico

Looney Tunables afecta al cargador dinámico de GNU C Library (glibc). Un fallo de memoria en el procesamiento de variables de entorno puede permitir una escalada local de privilegios. El laboratorio utilizó Ubuntu 22.04 y Docker Desktop.

## Evidencias

### Identificación de la versión vulnerable

![Versión vulnerable](evidencias/18-Verificacion-GLIBC-Vulnerable.png)

### Validación del resultado

La identidad inicial correspondía a una cuenta sin privilegios. La evidencia final confirma UID 0 dentro del contenedor.

![Identidad inicial](evidencias/10-Usuario-Sin-Privilegios.png)

![Identidad final](evidencias/40-Explotacion-Exitosa-Root.png)

### Gestión de parches

![Comparación de versiones](evidencias/44-Comparacion-GLIBC-Vulnerable-Corregida.png)

La comparación confirma versiones corregidas, no una prueba negativa de explotación.

## Documentación

- [Informe técnico adaptado](docs/informe-tecnico.md)
- [Detección y mitigación](docs/mitigacion.md)



