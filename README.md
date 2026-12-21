![Andrés Gatica Hernández, Arquitecto de Soluciones en TIER1. IA para empresas](assets/banner.svg)

Ayudo a empresas a pasar de "queremos usar IA" a una solución concreta: levanto el caso de uso con el cliente, diseño la arquitectura y la valido con demos y pruebas de concepto. Mi foco es el **consumo privado de modelos**, on-premise o en la nube.

**[Ver portafolio interactivo](https://pizzaconpalta.github.io/portafolio-ia/)** · **[LinkedIn](https://www.linkedin.com/in/andres-gatica-solutions-architect/)**

## Qué hago

| Área | En qué trabajo | Herramientas |
|---|---|---|
| **Asistentes RAG** | Respuestas basadas en documentos internos | `LangChain` `Open WebUI` `Ollama` |
| **Automatización** | Flujos que conectan LLM con los sistemas de la empresa | `n8n` `Docker` `Python` |
| **Modelos privados** | Inferencia en GPU propia o en la nube, con un punto único de acceso | `vLLM` `NVIDIA Enterprise` `LiteLLM` `Huawei Cloud MaaS` |
| **Voz y call centers** | Investigación en llamadas y análisis de audio | `WhisperX` `API de OpenAI` `Asterisk PBX` `Proxmox` |

## Proyectos

### Plataforma de análisis de audio para call centers

Arquitectura de referencia para convertir las llamadas de un call center en información útil para los equipos, sin escuchar cada grabación y con control sobre quién accede a qué.

![Arquitectura simplificada de la plataforma de análisis de audio para call centers](assets/audio-callcenter.svg)

- **Procesamiento en batch:** las llamadas de Asterisk PBX se procesan por lotes. WhisperX transcribe el audio y un LLM analiza el texto.
- **Local primero, con overflow:** el análisis corre en modelos locales y, si la capacidad no alcanza, el excedente pasa a modelos externos por API.
- **Gobernanza:** los usuarios se organizan en equipos. Los jefes revisan el feedback del sistema, los administradores gestionan usuarios y revisan los logs, y los auditores solo ven el historial de accesos.

*Diseño simplificado, sin datos de clientes.*

### Agente de atención al cliente por WhatsApp

Proyecto de título (2025), en equipo con Vicente Baranda, para **La Vulca Boulder**, un gimnasio de escalada. Los dueños estimaban unos 30 mensajes diarios sobre clases y horarios, y responderlos podía tomarles más de un día.

![Flujo del agente de WhatsApp](assets/agente-whatsapp.svg)

- Responde consultas con la información del gimnasio y mantiene el contexto de la conversación.
- Reserva y cancela clases, y controla los cupos de cada horario.
- **Estado:** prototipo funcional, probado con la API de WhatsApp en un entorno de prueba.

### Portafolio de IA aplicada

Tres simuladores que corren en el navegador: un asistente RAG que cita sus fuentes, un flujo de soporte con n8n y un enrutador de modelos con LiteLLM.

![Arquitectura del backend del portafolio](assets/backend-portafolio.svg)

- Si el modelo principal falla, LiteLLM cambia al de respaldo.
- Incluye tope de gasto y límites de uso por visitante.
- **Estado:** simuladores en línea; backend listo para desplegar. [Ver código](https://github.com/PizzaConPalta/portafolio-ia)

## Certificaciones

| Emisor | Certificación | Fecha |
|---|---|---|
| **NVIDIA** | Generative AI LLMs (Associate) | nov 2026 |
| **Huawei** | HCCDA – Tech Essentials | ago 2026 |
| **NVIDIA** | AI Infrastructure and Operations (Associate) | jul 2026 |
| **Huawei** | Technical Professional – Huawei Cloud | jun 2026 |
| **Hitachi Vantara** | Presales Data Operations | feb 2026 |

## Trayectoria

- **2026 – hoy:** Arquitecto de Soluciones, TIER1
- **2025 – 2026:** Ingeniero en Investigación, TIER1
- **2025:** Práctica profesional, TIER1
- **2021 – 2025:** Ingeniería en Informática, Duoc UC
