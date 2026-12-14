# Arquitectura de Bogo AI

Este documento describe el flujo que se ve en la demo pública de Bogo AI ([cortechcol.com/bogo_ai/demo.php](https://cortechcol.com/bogo_ai/demo.php)) y en la ficha del proyecto en [cortechcol.com](https://cortechcol.com). No incluye código, credenciales, direcciones de servidor ni nombres de archivos internos.

La demo avisa que los datos son ficticios y que los cambios están desactivados. Las cifras de esa pantalla no son métricas del producto.

## Flujo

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

## Qué entra

**WhatsApp.** La bandeja omnicanal envía plantillas y puede volver a traer las plantillas aprobadas en Meta. También permite audio en la conversación.

**Telefonía.** El navegador usa JsSIP. El registro SIP que muestra la demo es contra Asterisk. Desde la interfaz se contesta o se rechaza la llamada y corre un cronómetro. La llamada se guarda como gestión.

**Bandeja.** Filtros de todas, del agente de IA, mías y cerradas. Una conversación se puede tomar, devolver al agente de IA, transferir, fusionar o cerrar.

## Qué hace el CRM

El menú de la demo separa el trabajo así:

1. **Hoy.** Al entrar, el equipo ve ventas del mes, cotizaciones abiertas, pedidos pendientes, seguimientos atrasados, clientes por contactar, tareas vencidas y la agenda.
2. **Comercial.** Gestión del cliente, oportunidades (prospecto, contactado, diagnóstico, propuesta enviada, negociación, ganada, perdida) y cotizaciones (borrador, enviada, aprobada, rechazada, con ítems e IVA).
3. **Operación.** Pedidos (nuevo, confirmado, en preparación, en camino, entregado, cancelado), menú de categorías y productos, proyectos, tickets de soporte, y tareas con citas.
4. **Análisis.** Reportes de clientes nuevos, gestiones, pedidos, ventas, cotizaciones, tareas vencidas, productividad por usuario, embudo y clientes inactivos. Hay exportación a CSV.
5. **Configuración.** Datos del negocio (comercio, servicios, restaurantes u otro), usuarios y tema oscuro o claro.

La frase de la pantalla de ingreso es la del producto: «El CRM que trabaja contigo, cada día.»

## Dónde actúa la IA

En la demo, la IA es parte del CRM. No es un chat suelto al lado del negocio.

- Un **agente de IA** aparece en la bandeja. El asesor puede tomar la conversación o devolverla.
- Un **asistente de redacción** ayuda a escribir dentro de la operación.

El nombre del modelo no está publicado en la ficha de Bogo AI, así que no se afirma aquí.

## Qué queda fuera de este diagrama

El monitor de servicios de Cortech vigila varias plataformas del portafolio, entre ellas Bogo AI. Ese monitor es otro proyecto. No forma parte del recorrido del cliente dentro del CRM, y por eso no aparece en el diagrama.

Tampoco se dibuja un motor de base de datos con nombre: la demo guarda la operación del negocio, pero la ficha pública no dice cuál es el motor.
