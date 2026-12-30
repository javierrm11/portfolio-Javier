---
title: "Automatizar un taller mecánico: avisos por WhatsApp y precio"
description: "Qué automatizar en un taller mecánico: presupuestos, aviso de coche listo y recordatorios de ITV por WhatsApp. Lo que cobra Meta, las normas y precios reales."
pubDate: 2026-12-30
category: negocios
tags: ["Talleres", "Automatización", "WhatsApp API", "Pymes"]
readTime: 7
cover: ./covers/automatizar-taller-mecanico-whatsapp-avisos-precio.jpg
---

En un taller mecánico, lo que más tiempo devuelve automatizar son cuatro mensajes que hoy se mandan a mano o por teléfono: el presupuesto para que el cliente lo acepte, el aviso de que el coche está listo, el recordatorio de la revisión o la ITV y el mensaje de seguimiento después de la reparación. Con la API oficial de WhatsApp Business y una conexión a tu programa de gestión o a una hoja de cálculo, cada uno sale solo. Lo que cobra Meta por esos mensajes, en un taller pequeño, se queda en unos pocos euros al mes.

Te explico qué automatizar primero, qué normas tienes que respetar y cuánto cuesta.

## El problema: el teléfono no para y las manos están sucias

En un taller, el teléfono suena para tres cosas: pedir cita, preguntar "¿está ya mi coche?" y aceptar o discutir un presupuesto. Las tres llegan mientras alguien está debajo de un coche.

Cada llamada es poco tiempo, pero corta el trabajo. Y las llamadas que no se cogen son clientes que prueban en otro taller. Automatizar no quita el trato con el cliente: quita las llamadas que solo sirven para dar un dato que ya está en tu sistema.

## 1. Presupuesto por WhatsApp, con aceptación registrada

El cliente deja el coche, diagnosticas y le mandas el presupuesto en PDF por WhatsApp con dos botones: "Acepto" o "Llamadme". Su respuesta queda guardada con fecha y hora en la orden de trabajo.

Esto no es solo comodidad. El [Real Decreto 1457/1986](https://www.boe.es/buscar/act.php?id=BOE-A-1986-18896), que regula los talleres de reparación, dice en su artículo 14 que el cliente tiene derecho a un presupuesto escrito con una validez mínima de doce días hábiles. Solo puedes empezar la reparación cuando lo firma o cuando renuncia a él "de forma fehaciente". Y si durante el trabajo aparece una avería oculta, tienes que comunicárselo en 48 horas como máximo y esperar su conformidad expresa.

Ese último caso encaja muy bien con WhatsApp: el mensaje sale con fecha y hora, y la respuesta del cliente queda guardada en la orden de trabajo.

Un matiz importante: la norma habla de firma. Pulsar un botón en WhatsApp deja constancia, pero no está claro que equivalga a firmar el presupuesto. Se puede añadir un enlace para firmarlo desde el móvil con firma electrónica. Antes de cambiar tu forma de trabajar, pregúntale a tu gestoría o a tu asociación de talleres qué te sirve en tu caso.

## 2. Aviso de "tu coche está listo"

Cuando cierras la orden de trabajo en tu programa (o marcas una casilla en la hoja), el cliente recibe un mensaje: el coche está listo, el importe y el horario de recogida. Si hay un retraso porque falta una pieza, otro mensaje lo avisa sin que tenga que llamar.

Es la automatización más sencilla y la que más llamadas quita. Si tu programa de gestión no tiene API, se puede montar con una hoja de cálculo compartida que el equipo actualiza desde el móvil.

## 3. Recordatorios de ITV y de revisión

Aquí está el dinero que se escapa. Un cliente que hizo el cambio de aceite contigo hace un año no se acuerda de volver. Un mensaje a tiempo le recuerda que le toca.

Los plazos de la ITV son fáciles de calcular con la fecha de matriculación. Según el [Real Decreto 920/2017](https://www.boe.es/buscar/act.php?id=BOE-A-2017-12841) y el resumen de [la web de la Administración](https://administracion.gob.es/pag_Home/Tu-espacio-europeo/derechos-obligaciones/ciudadanos/vehiculos/itv.html), un turismo de uso particular pasa la primera inspección a los cuatro años, después cada dos años y, a partir de los diez, cada año. Furgonetas, vehículos de alquiler o taxis tienen otros plazos, así que la automatización debe tener en cuenta el tipo de vehículo.

Con la fecha de la última revisión y los kilómetros, el sistema calcula cuándo avisar y manda el mensaje unas semanas antes. Si el cliente responde, puede pedir cita en la misma conversación.

## 4. Seguimiento y reseña después de la reparación

Unos días después de entregar el coche, un mensaje pregunta si todo va bien. Si la respuesta es buena, le pides una reseña en Google con el enlace directo. Si no, la conversación pasa a una persona antes de que la queja acabe en Google.

Recuerda que tu reparación tiene garantía: según el artículo 16 del mismo [Real Decreto 1457/1986](https://www.boe.es/buscar/act.php?id=BOE-A-1986-18896), tres meses o 2.000 kilómetros en turismos, salvo que las piezas tengan una garantía mayor. Un mensaje de seguimiento dentro de ese plazo te deja arreglar un fallo pequeño antes de que se convierta en una reclamación.

## 5. Citas sin llamadas

El último paso es que el cliente pida cita escribiendo por WhatsApp a cualquier hora. Un agente de IA entiende lo que pide ("ruido al frenar", "cambio de ruedas", "pasar la ITV"), propone huecos según tu agenda y te deja la cita apuntada. Lo que no sepa resolver, como un diagnóstico, te lo pasa.

Es lo más completo y lo más caro de las cinco, así que yo lo dejaría para cuando las cuatro anteriores funcionen. Los números del agente están en [cuánto cuesta un agente IA para WhatsApp Business](/blog/cuanto-cuesta-agente-ia-whatsapp-business-2026/).

## Las normas: avisos sí, publicidad con permiso

No es lo mismo avisar de que el coche está listo que mandar una oferta de neumáticos.

- **Avisos del servicio** (presupuesto, coche listo, retraso): son parte del trabajo que el cliente te ha encargado.
- **Recordatorios y ofertas**: si tienen fin comercial, entran en el [artículo 21 de la LSSI](https://www.boe.es/buscar/act.php?id=BOE-A-2002-13758). La norma general es que necesitas su consentimiento. Hay una excepción para clientes con los que ya tienes relación, cuando les ofreces servicios propios parecidos a los que contrataron, pero siempre con una forma sencilla y gratuita de darse de baja en cada mensaje.

Además, WhatsApp exige en su [política de mensajería para empresas](https://business.whatsapp.com/policy) que el cliente haya aceptado recibir mensajes tuyos por WhatsApp. Lo práctico es preguntarlo al recoger el coche, con una casilla en la orden de trabajo, y guardar la respuesta. Así cubres las dos cosas a la vez.

Si además usas un agente de IA para hablar con los clientes, tiene que [avisar de que es una IA](/blog/ai-act-chatbot-avisar-ia-empresas/).

## Lo que cobra Meta por los mensajes

Meta [cobra por cada mensaje que envía tu negocio](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) según el país del cliente. Los mensajes que te manda el cliente no se pagan, y cada número tiene 1.000 respuestas de servicio gratis al mes.

Los avisos y recordatorios van como mensajes de utilidad. Para números de España, la tarifa vigente desde el 1 de octubre de 2026 es de 0,0166 € por mensaje de utilidad, sin IVA. Las promociones van como marketing y son bastante más caras. Meta revisa las tarifas cada trimestre, así que confírmalas antes de decidir.

Un ejemplo con mis cuentas, para un taller con 120 coches al mes:

- 120 presupuestos + 120 avisos de coche listo + 120 mensajes de seguimiento = 360 mensajes.
- 100 recordatorios de ITV o revisión.
- Total: 460 mensajes × 0,0166 € = **7,64 € al mes**, más IVA.

## Mis precios

| Servicio | Precio | Plazo |
|---|---|---|
| [Automatizaciones](/servicios/automatizaciones/): presupuesto, aviso de coche listo, recordatorios o seguimiento, conectados a tu programa o a una hoja | Desde 149 € cada una + 15 €/mes de mantenimiento opcional | 1–2 semanas |
| [Agente IA para WhatsApp](/servicios/agente-ia-whatsapp/) que da citas y contesta preguntas | Desde 590 € + 29 €/mes | 2–4 semanas |
| [Web profesional](/servicios/diseno-web-cordoba/) con SEO local, ficha de Google y botón de WhatsApp | Desde 349 €, pago único | 2–3 semanas |

Los mensajes de Meta van aparte, como con cualquier proveedor. Antes de empezar te doy un presupuesto cerrado y por escrito, y el número y las cuentas quedan a tu nombre.

Si prefieres montarlo tú con una herramienta de suscripción, te sirve la comparativa de [Zapier, Make o n8n](/blog/n8n-make-zapier-empresa-pequena-2026/). Y si quieres ver más ideas para otros negocios, están en [7 tareas que tu pyme puede automatizar con IA](/blog/tareas-pyme-automatizar-ia/).

## Por dónde empezar

1. **Aviso de coche listo.** Es lo más barato y quita llamadas desde el primer día.
2. **Presupuesto con aceptación.** Te da orden y una prueba escrita.
3. **Recordatorios de ITV y revisión.** Es la que trae clientes de vuelta.
4. **Seguimiento y reseña.** Mejora tu ficha de Google, que es por donde te encuentran los clientes nuevos.

**No compensa** si atiendes cuatro o cinco coches a la semana y conoces a todos tus clientes por su nombre. Ahí, WhatsApp Business normal con respuestas rápidas guardadas te basta.

Y antes de nada, mira cómo te encuentran. Si tu web es lenta o no sale en Google, puedes [analizarla gratis](/analizador-web/) en un minuto. El SEO local bien hecho funciona: lo conté con [Canalplad](/blog/canalplad-seo-tecnico-nextjs/), una empresa de Córdoba que subió un 35 % su tráfico orgánico.
