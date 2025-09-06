# Documento de Requisitos del Sistema de Monitoreo

Este documento contiene un análisis exhaustivo de los requerimientos, historias de usuario y arquitectura del nuevo sistema de monitoreo de ABC, extraído del documento original del proyecto.

---

## 1. Requerimientos Funcionales y No Funcionales (RF/RNF)

A continuación, se presenta una tabla con los requerimientos funcionales y no funcionales del sistema.

| Tipo de Requerimiento | ID | Descripción |
| :--- | :--- | :--- |
| **Requerimientos Funcionales** | RF1 | El sistema debe permitir a los usuarios crear y administrar ubicaciones para monitoreo, como casas y oficinas. |
| **Requerimientos Funcionales** | RF2 | Debe ofrecer servicios de monitoreo básicos (apertura de puertas y ventanas), avanzados (temperatura, humedad, CO2, humo) y de cuidado (control de signos vitales). |
| **Requerimientos Funcionales** | RF3 | Los usuarios deben poder definir reglas de monitoreo para sus ubicaciones. |
| **Requerimientos Funcionales** | RF4 | El sistema debe enviar notificaciones y alarmas a celulares y servicios de emergencia (policía, bomberos) según las reglas. |
| **Requerimientos Funcionales** | RF5 | Debe incluir un servicio de botón de pánico físico o en la aplicación móvil. |
| **Requerimientos Funcionales** | RF6 | El acceso al sistema debe ser posible a través de una aplicación web y una aplicación móvil. |
| **Requerimientos Funcionales** | RF7 | El sistema debe generar reportes de monitoreo para rangos de fechas específicos. |
| **Requerimientos Funcionales** | RF8 | Los operadores de la central deben poder visualizar el estado de las localizaciones en un mapa. |
| **Requerimientos Funcionales** | RF9 | El sistema debe soportar el crecimiento de operadores de la central, de 20 a 100 simultáneos. |
| **Requerimientos Funcionales** | RF10 | Todas las actividades de los operadores deben ser registradas para auditoría. |
| **Requerimientos Funcionales** | RF11 | El sistema debe utilizar datos históricos para analítica y predicción de incidentes. |
| **Requerimientos No Funcionales** | RNF1 | Las señales deben procesarse en la central en menos de 2 segundos. |
| **Requerimientos No Funcionales** | RNF2 | Una regla debe estar operativa en menos de 5 segundos. |
| **Requerimientos No Funcionales** | RNF3 | El ingreso de un usuario debe tomar un máximo de 3 segundos. |
| **Requerimientos No Funcionales** | RNF4 | La consulta de ubicaciones, eventos y reglas debe presentarse en un máximo de 2 segundos. |
| **Requerimientos No Funcionales** | RNF5 | La generación de reportes debe tomar un máximo de 3 segundos. |
| **Requerimientos No Funcionales** | RNF6 | La alarma por pérdida de contacto debe visualizare en menos de 1 segundo. |
| **Requerimientos No Funcionales** | RNF7 | La visualización del estado de las localizaciones en un mapa debe tomar 2 segundos. |
| **Requerimientos No Funcionales** | RNF8 | Los modelos analíticos deben procesar y analizar eventos en menos de 4 segundos. |
| **Requerimientos No Funcionales** | RNF9 | La central de monitoreo debe funcionar 7x24x365. |
| **Requerimientos No Funcionales** | RNF10 | La central debe tener una alta disponibilidad del 99,95%. |
| **Requerimientos No Funcionales** | RNF11 | El sistema debe procesar 10,000 señales por minuto normalmente y hasta 50,000 en casos excepcionales. |
| **Requerimientos No Funcionales** | RNF12 | El sistema debe prevenir el procesamiento de señales falsas. |
| **Requerimientos No Funcionales** | RNF13 | Se debe garantizar la confidencialidad de los datos de los usuarios, incluyendo reglas, alarmas y dispositivos. |
| **Requerimientos