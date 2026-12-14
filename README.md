<p align="center">
  <img src="assets/banner.svg" alt="Bogo AI. CRM comercial con IA. El CRM que trabaja contigo, cada día." width="100%">
</p>

<p align="center">
  <a href="https://cortechcol.com/bogo_ai/"><img alt="Estado: En producción" src="https://img.shields.io/badge/Estado-En%20producci%C3%B3n-22d3ee?style=for-the-badge&amp;labelColor=040814"></a>
  <a href="https://cortechcol.com/bogo_ai/demo.php"><img alt="Demo en vivo" src="https://img.shields.io/badge/Demo-en%20vivo-a78bfa?style=for-the-badge&amp;labelColor=040814"></a>
</p>

<p align="center">
  <img alt="PHP" src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&amp;logo=php&amp;logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&amp;logo=javascript&amp;logoColor=111827">
  <img alt="JsSIP" src="https://img.shields.io/badge/JsSIP-22d3ee?style=flat-square&amp;labelColor=040814">
  <img alt="Asterisk" src="https://img.shields.io/badge/Asterisk-a78bfa?style=flat-square&amp;labelColor=040814">
  <img alt="WhatsApp" src="https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&amp;logo=whatsapp&amp;logoColor=white">
  <img alt="IA generativa" src="https://img.shields.io/badge/IA%20generativa-040814?style=flat-square&amp;color=a78bfa&amp;labelColor=040814">
</p>

<p align="center">
  <strong>Código fuente privado · Showcase</strong><br>
  Portafolio público de <a href="https://cortechcol.com">Cortech</a>. El sistema en producción no se publica aquí.
</p>

---

<p align="center">
  <a href="https://cortechcol.com/bogo_ai/demo.php">
    <img src="assets/demo.gif" alt="Demo en vivo de Bogo AI: reportes comerciales con datos ficticios" width="380">
  </a>
</p>

<p align="center">
  <a href="https://cortechcol.com/bogo_ai/demo.php"><strong>Abrir la demo en vivo</strong></a>
  · sin registro · datos ficticios · los cambios quedan desactivados
</p>

## Qué es

**Bogo AI** es el CRM comercial con IA de [Cortech](https://cortechcol.com), la marca de Nicolás Cortés Oviedo. En el portafolio está descrito así: un CRM para negocios, con clientes, ventas y seguimiento en un solo lugar. El sector publicado es comercio y PyMEs. La etiqueta del producto, en la pantalla de ingreso, es:

> El CRM que trabaja contigo, cada día.

La ficha del proyecto lo marca como demo interactiva. Hay un recorrido en video de 1:20 en [cortechcol.com](https://cortechcol.com) (cotizaciones, pedidos y reportes de ventas). La aplicación está en línea: [cortechcol.com/bogo_ai](https://cortechcol.com/bogo_ai/).

## Problema que resuelve

El negocio necesita ver clientes, cotizaciones, pedidos y el seguimiento del día sin repartirlos en varias herramientas. Bogo AI abre en la vista **Hoy**: ventas del mes, cotizaciones abiertas, pedidos pendientes, seguimientos atrasados, clientes por contactar, tareas y la agenda. Desde ahí se crea un cliente, una cotización, un pedido o una tarea.

La configuración del negocio admite los sectores publicados en la demo: comercio, servicios, restaurantes u otro.

## Funcionalidades clave

Lo que muestra la demo pública, agrupado como en el menú del producto:

| Área | Qué hace |
| --- | --- |
| Hoy | El día del equipo: pendientes y accesos rápidos |
| Gestión | Ficha del cliente y el trabajo comercial del día |
| Oportunidades | Embudo por etapa, en kanban o en lista |
| Cotizaciones | Borrador, enviada, aprobada o rechazada, con ítems e IVA |
| Pedidos | Tablero o lista, de nuevo a entregado o cancelado |
| Menú | Categorías y productos (en la demo, operación de restaurante) |
| Proyectos | Avance, fechas y estado |
| Soporte | Tickets con prioridad y estado |
| Tareas y agenda | Pendientes, vencidas y citas |
| Omnicanalidad | Bandeja, agente de IA, audio y plantillas de WhatsApp aprobadas en Meta |
| Telefonía | Llamada SIP: contestar, rechazar y cronómetro, con JsSIP y Asterisk |
| Reportes | Clientes, gestiones, pedidos, ventas, cotizaciones, tareas vencidas, productividad y embudo. Exportación a CSV |
| Configuración | Datos del negocio, usuarios y tema oscuro o claro |

La IA visible en el producto es la del CRM: un agente en la bandeja (se le puede tomar la conversación o devolverla) y un asistente de redacción. Este repositorio no publica el nombre del modelo.

## Cómo funciona

El flujo que se puede comprobar en la demo, sin inventar piezas que la ficha no muestra:

```mermaid
flowchart LR
  subgraph canales [Canales]
    WA[WhatsApp<br/>plantillas Meta]
    VOZ[Telefonía<br/>JsSIP]
    BAN[Bandeja<br/>omnicanal]
  end
  AST[Asterisk]
  CRM[CRM en PHP]
  IA[IA del CRM]
  DATOS[(Datos del negocio)]

  WA --> BAN
  BAN --> CRM
  VOZ --> AST
  AST --> CRM
  CRM --> IA
  IA --> CRM
  CRM --> DATOS
```

WhatsApp entra por la bandeja, con plantillas sincronizadas desde Meta. La telefonía registra el agente en Asterisk vía SIP (JsSIP en el navegador) y la llamada queda en la gestión. El CRM en PHP guarda clientes, oportunidades, cotizaciones, pedidos, tareas y reportes. La IA del producto actúa sobre esa misma operación: atiende en la bandeja y ayuda a redactar.

El detalle, todavía sin código ni rutas de servidor, está en [docs/arquitectura.md](docs/arquitectura.md).

## Stack

Piezas que la demo deja ver en el navegador y en su telefonía:

- **PHP** para el CRM (pantallas, bandeja, cotizaciones, pedidos y reportes)
- **JavaScript** en el cliente
- **JsSIP** para la llamada en el navegador
- **Asterisk** como central SIP
- **WhatsApp**, con plantillas aprobadas en Meta
- **IA generativa** dentro del CRM (agente de bandeja y asistente de redacción)

La demo también dibuja el embudo y los indicadores con gráficas en el navegador. No listo aquí motor de base de datos ni el modelo de IA: no están nombrados en la ficha pública de Bogo AI.

## Demo en vivo

[**https://cortechcol.com/bogo_ai/demo.php**](https://cortechcol.com/bogo_ai/demo.php)

Entra sin registro. El aviso de la propia demo dice que los datos son ficticios y que los cambios están desactivados. El ingreso al producto, con usuario, está en [https://cortechcol.com/bogo_ai/](https://cortechcol.com/bogo_ai/).

## Capturas

<p align="center">
  <a href="https://cortechcol.com/bogo_ai/demo.php">
    <img src="assets/demo.gif" alt="Reportes de Bogo AI en la demo: clientes, gestiones, pedidos, ventas, cotizaciones y tareas" width="380">
  </a>
</p>

<p align="center"><sub>Reportes de la demo pública. Cifras y nombres de esa pantalla son ficticios.</sub></p>

## Autor

**Nicolás Cortés Oviedo** · Cortech

- Sitio: [https://cortechcol.com](https://cortechcol.com)
- LinkedIn: [https://www.linkedin.com/in/nicolas-cortes-oviedo](https://www.linkedin.com/in/nicolas-cortes-oviedo)
- Correo: [nicolasoviedo@cortechcol.com](mailto:nicolasoviedo@cortechcol.com)
- GitHub: [https://github.com/Nicoviedo68](https://github.com/Nicoviedo68)

## Código fuente privado · Showcase

Este repositorio no es el producto. No hay código de la aplicación, ni claves, ni datos de operación. Sirve para mostrar qué es Bogo AI, cómo está armado con lo que se puede ver en público, y dónde probar la demo.

El sistema corre en el servidor de Cortech. Para verlo funcionar, la puerta es la [demo en vivo](https://cortechcol.com/bogo_ai/demo.php).
