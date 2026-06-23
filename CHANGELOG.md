# Changelog

Todos los cambios notables en este proyecto serán documentados en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
y este proyecto adhiere a [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-06-22

### Añadido
- `disable_api_termination` — variable opcional (default: `false`) para habilitar EC2 Termination Protection
- `disable_api_stop` — variable opcional (default: `false`) para habilitar EC2 Stop Protection
- Ambos atributos son configurables desde `instances_config` en el tfvars del proyecto consumidor
- Ampliada la lista de instance types permitidos: `t2.large`, `t3.large`, `t3.xlarge`, `t3.2xlarge`, `t3a.*`, `m6i.*`, `c5.2xlarge`, `c6i.*`, `r5.2xlarge`, `r6i.*`

## [1.0.0] - 2025-07-16

### Añadido
- Versión inicial del módulo de EC2
- Soporte para creación de instancias EC2 con configuración personalizable
- Soporte para volúmenes EBS adicionales
- Soporte para IPs elásticas
- Implementación de mejores prácticas de seguridad
- Documentación completa y ejemplos
