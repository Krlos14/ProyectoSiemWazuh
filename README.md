# Tears of Hacker

Entorno de monitorización, correlación y detección de amenazas basado en **Wazuh** como SIEM central para laboratorios (Windows, Linux y Kali Linux), con trazabilidad secuencial de *attack paths* e integración desacoplada por *webhook* con **MemPulse** (`https://github.com/rafaelgomqui/mempulse`).

## Contexto académico

- **Centro educativo:** IES La Marisma
- **Curso:** Curso de Especialización en Ciberseguridad
- **Módulo principal:** Hacking Ético (con reutilización base para Incidentes en Ciberseguridad)
- **Profesor:** Carlos Basulto Pardo
- **Autor principal:** Carlos Manuel Iglesias Gallardo
- **Repositorio:** `https://github.com/Krlos14/ProyectoSiemWazuh`

## Equipo y colaboración

- **Carlos Manuel Iglesias Gallardo:** Despliegue, configuración y administración de Wazuh (Manager, Indexer, Dashboard), reglas de correlación y análisis de alertas.
- **Rubén Pozo Moreno:** Modelado y ejecución controlada de *attack paths*.
- **Rafael Gómez Quintero (Compañero 2):** Herramienta relacionada **MemPulse** (triaje local de memoria RAM con WinPmem/AVML + Volatility 3; retorno de IoCs en JSON firmado vía *webhook* en F5).
- **`[COMPAÑERO 3 — PENDIENTE]`:** Entorno web / vulnerabilidades o fuentes complementarias de telemetría (sujeto a validación con el profesor).

## Estructura del repositorio

- `Hacking-Etico/kickoff-dip/`: Documento de Inicio de Proyecto (`Tears_of_Hacker_DIP_HackingEtico_v1.0.pdf`) y recursos visuales (`assets/`).
- `Hacking-Etico/reglas-wazuh/`: Reglas personalizadas (`local_rules.xml`), decodificadores y listas CDB.
- `Hacking-Etico/evidencias/`: Capturas, registros de validación y métricas de detección.
- `Incidentes/`: Documentación y artefactos del módulo de Incidentes en Ciberseguridad.
- `.gitignore`: Exclusiones de temporales, volcados de memoria, VMs y secretos.

## Alcance técnico resumido

- **SIEM central:** Wazuh sobre red de laboratorio aislada (*host-only* / NAT interna).
- **Fuentes:** Agentes Windows y Linux, además de logs complementarios (firewall/IDS, entorno web).
- **Detección:** 5 escenarios críticos + trazabilidad de *attack paths* mapeados a MITRE ATT&CK.
- **Integración MemPulse:** Envío autenticado por *webhook* de alertas de nivel ≥ 10 con deduplicación; sin envío de volcados de RAM por red.
- **Planificación:** 6 fases (F1–F6) con estimación total de **122 horas** en la WBS.

## Normas de trabajo en Git

- Trabajar en ramas temáticas (por ejemplo, `docs/kickoff-dip-v1`) y realizar *commits* pequeños y descriptivos.
- No subir volcados de memoria, capturas sin anonimizar ni credenciales.