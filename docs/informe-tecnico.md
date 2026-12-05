# Informe técnico | CVE-2023-4911

Adaptación para portfolio del informe final del Grupo 8, Seguridad Ofensiva Avanzada, UTN FRM, 2026.

## 1. Objetivo y alcance

Analizar el impacto de Looney Tunables, documentar la validación experimental y contrastar versiones afectadas y corregidas. Todas las pruebas se limitaron a un laboratorio propio y autorizado. No se intentó comprometer el anfitrión Windows.

## 2. Hallazgo

La vulnerabilidad afecta al cargador dinámico de glibc y se relaciona con un desbordamiento de memoria durante el procesamiento de GLIBC_TUNABLES. Su impacto potencial es la escalada local de privilegios. La gravedad consignada en el informe original es alta (CVSS 3.1: 7,8).

## 3. Entorno y controles

El equipo utilizó Docker Desktop sobre Windows y tres contenedores: uno auxiliar para dependencias, uno de ensayo y otro de comparación con paquetes corregidos. Se verificaron ausencia de modo privilegiado y montajes, aislamiento de red y límites de recursos.

![Controles](../evidencias/38-Verificacion-Seguridad-Contenedor.png)

## 4. Resultados y trazabilidad

Se verificó glibc 2.35-0ubuntu3 en el entorno de ensayo. La cuenta inicial tenía UID 1000 y el resultado final fue UID 0. El primer intento no aportó evidencia suficiente y no se contabilizó como éxito. Se conservaron cuatro checkpoints del sistema de archivos; estos no preservan una sesión interactiva en memoria.

![Checkpoints](../evidencias/45-Cuatro-Checkpoints-Docker.png)

## 5. Comparación de versiones

| Paquete | Entorno vulnerable | Entorno corregido |
|---|---|---|
| libc6 | 2.35-0ubuntu3 | 2.35-0ubuntu3.18 |
| libc-bin | 2.35-0ubuntu3 | 2.35-0ubuntu3.15 |

No se ejecutó la prueba de concepto en el entorno corregido. La comparación confirma versiones de paquetes, no una medición experimental de eficacia del parche.

## 6. Impacto y conclusiones

Una escalada local puede comprometer confidencialidad, integridad y disponibilidad de activos, según los permisos y controles existentes. El informe original examinó escenarios hipotéticos de seis sectores, sin cuantificar pérdidas reales. La validación muestra la importancia del parcheo, el mínimo privilegio, la detección y la documentación verificable.

## 7. Limitaciones

El resultado se circunscribe al contenedor; no demuestra escape hacia el anfitrión. No se desplegó EDR ni se recolectaron registros auditd. Las recomendaciones defensivas no son resultados de pruebas de monitoreo.


