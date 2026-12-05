# Detección y mitigación

Propuestas defensivas del informe original, sección 12.

| Control | Acción recomendada |
|---|---|
| Gestión de parches | Inventariar paquetes glibc y aplicar actualizaciones oficiales de seguridad. |
| Mínimo privilegio | Revisar cuentas locales y permisos SUID, conservando solo los necesarios. |
| Monitoreo | Investigar ejecuciones inusuales o repetidas de programas privilegiados, fallos del cargador y shells inesperadas. |
| Telemetría | Evaluar auditd y herramientas de detección y respuesta en endpoints (EDR). |
| Recuperación | Mantener inventario, respaldos y procedimientos de reconstrucción. |
| Laboratorios | Limitar recursos, montajes y conectividad. |

Los indicadores no constituyen prueba de compromiso por separado. Deben correlacionarse con contexto y actividad legítima. El laboratorio no implementó auditd ni EDR: estas medidas son propuestas, no controles de detección probados.

Referencia de actualización: [Ubuntu USN-6409-1](https://ubuntu.com/security/notices/USN-6409-1).
