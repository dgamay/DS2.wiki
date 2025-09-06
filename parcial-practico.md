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
| **Requerimientos No Funcionales** | RNF14 | Se debe garantizar la integridad total de los datos de los clientes. |
| **Requerimientos No Funcionales** | RNF15 | Se debe prevenir la suplantación de usuarios y la central de ABC. |
| **Requerimientos No Funcionales** | RNF16 | Las modificaciones por cambios de tecnología, corrección de errores o mejoramiento de algoritmos deben hacerse en menos de 20 horas/hombre. |
| **Requerimientos No Funcionales** | RNF17 | La adición de un nuevo país no debe tomar más de 40 horas/hombre. |

---

## 2. Historias de Usuario

Aquí están las diez historias de usuario clave, cada una con sus criterios de aceptación.

### **HU-1: Gestión de Ubicaciones**
Como cliente de ABC, quiero poder **crear y administrar** mis ubicaciones (casa, oficina, etc.) para monitoreo, de modo que pueda tener un control centralizado sobre mis propiedades.
* **Criterios de Aceptación:**
    * AC1: El sistema debe permitir al usuario agregar una nueva ubicación con un nombre y dirección.
    * AC2: El usuario puede editar los detalles de una ubicación existente.
    * AC3: El usuario puede eliminar una ubicación, lo que desactiva su monitoreo.

### **HU-2: Definición de Reglas de Monitoreo**
Como cliente de ABC, quiero **definir reglas de monitoreo** personalizadas (ej. "si la puerta se abre cuando la casa está vacía") para que el sistema reaccione automáticamente a eventos específicos.
* **Criterios de Aceptación:**
    * AC1: El usuario puede seleccionar un evento de activación (ej. apertura de puerta, detección de humo).
    * AC2: El usuario puede elegir una o más acciones a ejecutar (ej. enviar mensaje, notificar a familiares, enviar alarma a la policía).
    * AC3: La regla debe estar operativa en menos de 5 segundos.

### **HU-3: Recepción de Alarmas y Notificaciones**
Como cliente de ABC, quiero **recibir notificaciones en mi celular** cuando se active una regla de monitoreo, para estar siempre informado de lo que ocurre en mis ubicaciones.
* **Criterios de Aceptación:**
    * AC1: Cuando una regla se activa, el sistema debe enviar un mensaje de alerta al celular especificado en la configuración.
    * AC2: La notificación debe incluir detalles del evento, como la ubicación y el tipo de incidente.

### **HU-4: Visualización del Estado de Monitoreo**
Como cliente de ABC, quiero **consultar el estado de mis ubicaciones** y los eventos ocurridos para tener una vista general de la seguridad de mis propiedades.
* **Criterios de Aceptación:**
    * AC1: Al iniciar sesión, el sistema debe mostrar un resumen de todas las ubicaciones monitoreadas.
    * AC2: La consulta de ubicaciones y eventos de las últimas 24 horas debe presentarse en un máximo de 2 segundos.

### **HU-5: Uso del Botón de Pánico**
Como cliente de ABC, quiero poder **activar un botón de pánico** desde mi aplicación móvil para pedir ayuda inmediata en una emergencia.
* **Criterios de Aceptación:**
    * AC1: La funcionalidad del botón de pánico debe ser fácilmente accesible en la aplicación móvil.
    * AC2: Al presionar el botón, la señal debe ser recibida y procesada en la central de monitoreo con la mayor disponibilidad posible.

### **HU-6: Generación de Reportes**
Como cliente de ABC, quiero poder **generar reportes de monitoreo** entre rangos de fechas específicos para revisar el historial de actividad de mis propiedades.
* **Criterios de Aceptación:**
    * AC1: El usuario puede seleccionar una fecha de inicio y una fecha de finalización para el reporte.
    * AC2: La generación del reporte debe completarse en un máximo de 3 segundos.

### **HU-7: Monitoreo del Estado de la Conexión**
Como operador de la central, quiero ser **alertado de forma inmediata** si una localización de un cliente pierde la comunicación con la central.
* **Criterios de Aceptación:**
    * AC1: El sistema debe detectar la pérdida de contacto y enviar una alarma al operador de la central.
    * AC2: La alarma debe visualizarse en un mapa en menos de 1 segundo.

### **HU-8: Gestión de Usuarios y Seguridad**
Como administrador, quiero **garantizar que los usuarios no sean suplantados** para proteger la privacidad de sus datos.
* **Criterios de Aceptación:**
    * AC1: El inicio de sesión de un usuario debe tomar un máximo de 3 segundos.
    * AC2: El sistema debe utilizar métodos de autenticación seguros para prevenir la suplantación.

### **HU-9: Escalabilidad del Sistema**
Como equipo de desarrollo, queremos que el sistema sea **altamente escalable** para manejar el crecimiento de clientes y la cantidad de señales procesadas.
* **Criterios de Aceptación:**
    * AC1: El sistema debe poder procesar normalmente un total de 10,000 señales por minuto.
    * AC2: El sistema debe ser capaz de procesar hasta 50,000 señales por minuto en casos excepcionales.

### **HU-10: Mantenibilidad y Adaptabilidad**
Como equipo de desarrollo, quiero que el sistema sea **fácil de modificar** para adaptarlo a cambios tecnológicos y a nuevos países.
* **Criterios de Aceptación:**
    * AC1: Un cambio o modificación por tecnología debe tomar menos de 20 horas/hombre.
    * AC2: La adición de un nuevo país (con su moneda y normas) no debe tomar más de 40 horas/hombre.

---

## 3. Restricciones y Objetivos

### Restricciones de Negocio
* **Tiempo de Diseño y Arquitectura:** La arquitectura debe estar completa en **4 meses**.
* **Tiempo de Desarrollo:** El producto debe estar operativo en **12 meses**.
* **Presupuesto y Personal:** Presupuesto para un equipo de **4 personas**.
* **Mercado y Expansión:** Capacidad de expansión a **10 países en 3 años**.

### Objetivos de Negocio
* **Liderazgo en el Mercado:** Convertirse en el líder en monitoreo remoto.
* **Servicios Diferenciadores:** Ofrecer servicios de vanguardia como control de signos vitales y analítica predictiva.
* **Crecimiento de Clientes:** Aumentar la base de clientes de 2,500 a **30,000 en 12 meses**.
* **Expansión Geográfica:** Incursionar en el mercado de América Latina.

### Restricciones de Tecnología
* **Lenguaje de Programación:** El sistema de control de la central debe estar basado en **Python**.
* **Herramienta de Desarrollo:** Se debe utilizar **Visual Studio Code**.
* **Base de Datos:** La base de datos a utilizar debe ser **PostgreSQL**.
* **Tiempos de Respuesta:** Tiempos de respuesta estrictos (e.g., procesamiento de señales en menos de 2 segundos).
* **Escalabilidad del Sistema:** Debe procesar hasta **50,000 señales por minuto**.

---

## 4. Atributos de Calidad

Los atributos de calidad se derivan de los Requerimientos No Funcionales (RNF).

* **Rendimiento:** Rapidez con la que el sistema responde. Requisitos: RNF1, RNF2, RNF3, RNF4, RNF5, RNF6, RNF7, RNF8.
* **Disponibilidad:** Tiempo que el sistema está operativo. Requisitos: RNF9, RNF10, RNF6.
* **Escalabilidad:** Capacidad de manejar el crecimiento de la carga. Requisito: RNF11.
* **Seguridad:** Protección de datos contra accesos no autorizados. Requisitos: RNF13, RNF14, RNF15.
* **Mantenibilidad:** Facilidad para realizar cambios. Requisitos: RNF16, RNF17.
* **Confiabilidad:** Funcionamiento consistente y preciso. Requisitos: RNF12, RNF14.

---

## 5. Requisitos Arquitectónicamente Significativos (RAS)

Los RAS son los requisitos más críticos que influirán directamente en el diseño del sistema.

1.  **Rendimiento y Latencia (Prioridad: Crítica):** El sistema debe procesar señales y notificar en tiempo real (menos de 2 segundos).
2.  **Disponibilidad y Confiabilidad (Prioridad: Crítica):** La central debe funcionar 7x24x365 con 99.95% de disponibilidad.
3.  **Escalabilidad (Prioridad: Alta):** El sistema debe manejar un crecimiento de 10,000 a 50,000 señales por minuto.
4.  **Seguridad (Prioridad: Alta):** Se debe garantizar la confidencialidad, integridad y autenticación de los datos de los clientes.
5.  **Mantenibilidad y Adaptabilidad (Prioridad: Media-Alta):** El sistema debe ser fácil de modificar y expandir para nuevos países en tiempos definidos.

---

## 6. Vistas de Arquitectura

### Vista de Contexto

| Entidad | Descripción | Interacciones |
| :--- | :--- | :--- |
| **Clientes de ABC** | Usuarios que interactúan con el sistema. | Crean ubicaciones, definen reglas, reciben notificaciones, consultan reportes y activan el botón de pánico. |
| **Sensores de Monitoreo** | Dispositivos que capturan información. | Envían datos de eventos en tiempo real. |
| **Operadores de la Central** | Personal de ABC que supervisa las alarmas. | Visualizan el estado de ubicaciones, gestionan alarmas y acceden a la analítica. |
| **Servicios de Emergencia** | Entidades externas como policía, bomberos y primeros auxilios. | Reciben alarmas automáticas. |
| **Sistemas Externos (SMS, Email)** | Servicios de mensajería para notificaciones. | El sistema envía mensajes de texto o correos electrónicos. |

### Vista Funcional

| Subsistema | Componentes Principales | Funcionalidades Clave |
| :--- | :--- | :--- |
| **Interfaz de Usuario (UI)** | Aplicación Web y Aplicación Móvil. | Permite a los clientes gestionar ubicaciones, definir reglas y ver el estado. |
| **Gestión de Eventos y Señales** | Motor de Reglas, Cola de Mensajes. | Recibe señales de sensores, las procesa, almacena y dispara acciones. |
| **Control de la Central y Visualización** | Dashboard de Operadores, Motor de Mapas. | Presenta a los operadores una vista consolidada de las ubicaciones y alarmas. |
| **Analítica y Reportes** | Almacenamiento de Datos, Motor de Modelos Predictivos. | Utiliza datos pasados para predicción y genera reportes para los clientes. |
| **Seguridad** | Módulo de Autenticación/Autorización, Cifrado. | Protege la información y previene la suplantación. |
| **Notificaciones** | Adaptadores para servicios externos (SMS, Email). | Envía alertas a clientes y servicios de emergencia. |