---
title: "WhatsApp con IA para restaurantes: reservas, pedidos y precio"
description: "Qué puede hacer un agente de IA en el WhatsApp de tu restaurante: reservas, pedidos para recoger y alérgenos. Comisiones de TheFork, costes de Meta y precios."
pubDate: 2026-12-09
category: negocios
tags: ["Restaurantes", "WhatsApp API", "Reservas online", "IA"]
readTime: 7
cover: ./covers/whatsapp-ia-restaurante-reservas-pedidos-precio.jpg
---

Un agente de IA en el WhatsApp de tu restaurante sirve para tres cosas: apuntar reservas a cualquier hora, tomar pedidos para recoger y contestar lo de siempre (horario, carta, terraza, aparcamiento) sin que nadie suelte la bandeja. No sustituye a TheFork ni a Glovo si te traen clientes nuevos, pero sí te ahorra comisiones en los clientes que ya te conocen. Para un restaurante pequeño, lo que cobra Meta y lo que cuesta la IA suele quedarse en decenas de euros al mes.

Te explico qué puede hacer, qué no debe hacer nunca, qué cuesta cada opción y cuándo compensa.

## El problema: el teléfono suena en el peor momento

En un restaurante, las reservas llegan justo cuando no puedes atenderlas: a las dos y media, con la sala llena, o un viernes a las diez de la noche. Si nadie coge el teléfono, ese cliente reserva en otro sitio.

WhatsApp tiene una ventaja sobre el teléfono: el cliente escribe cuando quiere y espera la respuesta. El problema es que, sin automatizar, alguien tiene que contestar igualmente. Y un mensaje que se responde dos horas tarde es una mesa perdida.

## Qué puede hacer un agente de IA en tu WhatsApp

Conectado a la API oficial de WhatsApp Business y a tu agenda de mesas, un agente puede:

- **Apuntar reservas.** Pregunta día, hora y número de personas, mira la disponibilidad real y confirma. Si no hay hueco, propone otra hora.
- **Mandar recordatorios.** Un mensaje el día antes con la opción de confirmar o cancelar. Así liberas la mesa a tiempo si alguien no va a venir.
- **Tomar pedidos para recoger.** Con tu carta y tus precios, apunta el pedido, da una hora de recogida y te lo pasa a cocina o a una pantalla.
- **Responder preguntas frecuentes.** Horario, menú del día, si hay terraza, si se admiten perros, cómo llegar.
- **Pasar la conversación a una persona.** Grupos grandes, celebraciones, quejas o cualquier cosa que no sepa resolver.

Es la misma idea que en otros negocios con citas. Lo conté para barberías en el caso de CitasWassap, el sistema de reservas por WhatsApp que he desarrollado, y los números del agente están en [cuánto cuesta un agente IA para WhatsApp Business](/blog/cuanto-cuesta-agente-ia-whatsapp-business-2026/).

## Lo que no debe hacer nunca: inventarse los alérgenos

Esto es lo más importante del artículo. En España, la información sobre alérgenos de lo que sirves es obligatoria y tiene que estar disponible cuando el cliente la pide, según el [Real Decreto 126/2015](https://www.boe.es/buscar/act.php?id=BOE-A-2015-2293), que aplica el [Reglamento (UE) 1169/2011](https://www.boe.es/buscar/doc.php?id=DOUE-L-2011-82311).

Un modelo de IA que no tiene el dato puede "rellenar" con algo que suena bien. En un horario de apertura es un fallo menor. En un alérgeno es un riesgo para la salud de alguien.

Por eso, en un restaurante, el agente debe cumplir tres reglas:

1. **Solo responde sobre alérgenos con tu ficha de alérgenos**, plato por plato, la misma que tienes en sala.
2. **Si un plato no está en la ficha o el cliente pregunta por trazas**, no responde: pasa la conversación al encargado.
3. **Cuando cambias un plato, cambias la ficha.** Si la carta cambia cada semana, hay que actualizarla también en el agente.

Si te ofrecen un bot que "lo sabe todo de tu carta" sin preguntarte por los alérgenos, desconfía. Y recuerda que el asistente [debe avisar de que es una IA](/blog/ai-act-chatbot-avisar-ia-empresas/).

## Las opciones para las reservas: comisión, cuota o sistema propio

### Plataformas de reservas con marketplace

TheFork es la más conocida. Según su [página de precios de TheFork Manager](https://www.theforkmanager.com/en/restaurant-software-price), las reservas que llegan desde TheFork, Tripadvisor y sus socios se cobran con una tarifa calculada como un porcentaje de la cuenta media por comensal. Las reservas que entran por tu web, Instagram o Facebook con su widget no pagan comisión. El porcentaje concreto no es público: depende de tu contrato, así que pídelo por escrito.

El matiz es el mismo que en las peluquerías: la comisión compensa por los clientes nuevos que te trae la app. Por los que ya te conocían y reservan desde ahí por costumbre, estás pagando por algo que ya tenías.

### Pedidos a domicilio

Glovo y Just Eat funcionan con comisión por pedido. No publican una tarifa única para España. Como referencia, [según Qamarero](https://qamarero.com/blog/comisiones-delivery-cuanto-cobran-realmente-las-plataformas/), una empresa de software para hostelería, las comisiones habituales se mueven entre el 15 % y el 30 % del pedido, según el plan y quién haga el reparto. Mira tus liquidaciones reales: es el dato que vale.

Un agente en tu WhatsApp no reparte comida. Pero si tienes clientela de barrio que recoge en el local, los pedidos para recoger por WhatsApp no pagan comisión.

### Sistema propio en WhatsApp

Pagas un desarrollo, un mantenimiento y los mensajes de Meta. A cambio, no hay comisión por comensal y los datos de tus clientes son tuyos.

| Opción | Cómo pagas | Te trae clientes nuevos | Los datos son tuyos |
|---|---|---|---|
| TheFork y similares | Software + comisión por comensal de su red | Sí | Compartidos con la plataforma |
| Glovo, Just Eat | Comisión por pedido | Sí | Compartidos con la plataforma |
| WhatsApp con IA propio | Desarrollo + mantenimiento + mensajes de Meta | No, eso lo hacen tu ficha de Google y tu SEO | Sí |

Lo normal es combinarlas: la plataforma para llenar huecos con gente nueva y tu WhatsApp para los clientes que repiten.

## Lo que cobra Meta por los mensajes

Meta [cobra por mensaje que envía tu negocio](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing). Los que te escribe el cliente no se pagan. Desde el 1 de octubre de 2026, las respuestas de servicio también se cobran, pero cada número tiene 1.000 mensajes de servicio gratis al mes.

Para números de España, la tarifa vigente desde el 1 de octubre de 2026 es de 0,0166 € por respuesta de servicio o por recordatorio (mensaje de utilidad), sin IVA. Las tarifas se revisan cada trimestre, así que confírmalas antes de presupuestar.

Un ejemplo con mis cuentas: un restaurante con 500 conversaciones al mes, 4 respuestas por conversación y 300 recordatorios de reserva.

- **Respuestas**: 2.000 mensajes. Los 1.000 primeros son gratis; quedan 1.000 × 0,0166 € = **16,60 €**.
- **Recordatorios**: 300 × 0,0166 € = **4,98 €**.
- **IA**: con un modelo pequeño, unos pocos euros al mes. Te lo desgloso en el [artículo de costes del agente](/blog/cuanto-cuesta-agente-ia-whatsapp-business-2026/).

Total variable: unos 25 € al mes, más IVA. Si haces campañas de marketing por WhatsApp, esos mensajes van aparte y son más caros.

## No te olvides de Google

Mucha gente reserva o pide desde la ficha de Google sin pasar por tu web. El Perfil de Empresa permite a los restaurantes [añadir enlaces de reserva, de pedidos y de menú](https://support.google.com/business/answer/6218037?hl=es), hasta diez por tipo, y elegir cuál es el preferido. También puedes [subir la carta con platos y precios](https://support.google.com/business/answer/9455840?hl=es) desde el editor de menú.

Dos cosas que conviene revisar:

1. **A dónde lleva tu botón de reservar.** Si lleva a una plataforma con comisión, puede que estés pagando por clientes que te habían encontrado a ti. Puedes poner como preferido el enlace a tu WhatsApp o a tu web.
2. **Que la carta de Google, la de la web y la del agente sean la misma.** Tres cartas distintas acaban en tres precios distintos.

Si tu web es lenta o no sale en Google, puedes [analizarla gratis](/analizador-web/) en un minuto. Y si quieres ver cómo se trabaja el SEO local, te lo conté con el caso de [Canalplad](/blog/canalplad-seo-tecnico-nextjs/), una empresa de Córdoba que subió un 35 % su tráfico orgánico.

## Cuándo compensa y cuándo no

**Compensa** si recibes muchas reservas por WhatsApp o por teléfono, si pierdes mesas porque no llegas a contestar, si tienes pedidos para recoger o si pagas comisión por clientes que ya repiten.

**No compensa** si llenas con clientela fija que reserva en persona, si recibes pocos mensajes al día o si tu carta cambia cada día y nadie va a mantener la ficha de alérgenos al día. En ese caso, WhatsApp Business normal con respuestas rápidas guardadas te sirve igual.

## Cuánto cuesta conmigo

Estos son mis precios actuales:

| Servicio | Precio | Plazo |
|---|---|---|
| [Agente IA para WhatsApp](/servicios/agente-ia-whatsapp/): reservas, pedidos, recordatorios y paso a una persona | Desde 590 € + 29 €/mes | 2–4 semanas |
| [Web profesional](/servicios/diseno-web-cordoba/) con carta, SEO local, ficha de Google y botón de WhatsApp | Desde 349 €, pago único | 2–3 semanas |
| [Automatizaciones](/servicios/automatizaciones/) sueltas, por ejemplo pasar los pedidos a una hoja o avisar a cocina | Desde 149 € cada una | 1–2 semanas |

Los mensajes de Meta y el uso de la IA van aparte, como en cualquier proveedor. Antes de empezar te doy un presupuesto cerrado y por escrito, y el código y el número quedan a tu nombre.

Si estás comparando con una herramienta de suscripción, te sirven las cuentas de [Zapier, Make o n8n](/blog/n8n-make-zapier-empresa-pequena-2026/) y las de [cambiar suscripciones por una herramienta a medida](/blog/sustituir-saas-por-herramienta-a-medida/).

*Foto de portada: [Artem Beliaikin](https://commons.wikimedia.org/wiki/File:Woman_taking_photo_of_bread_and_wine_on_her_smartphone_in_restaurant._(31299887987).jpg), [CC0](https://creativecommons.org/publicdomain/zero/1.0/), recortada.*
