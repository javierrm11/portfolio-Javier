---
title: "Automatizar tu taller mecánico: citas, ITV y presupuestos"
description: "Qué puedes automatizar en un taller mecánico: citas por WhatsApp, avisos de ITV y revisiones, presupuestos y aviso de coche listo. Con normas y precios."
pubDate: 2026-12-23
category: negocios
tags: ["Talleres", "Automatización", "WhatsApp API", "Pymes"]
readTime: 7
cover: ./covers/automatizar-taller-mecanico-citas-itv-presupuestos.jpg
---

En un taller mecánico pequeño, lo que más tiempo se come no es la mecánica: es el teléfono. Pedir cita, preguntar si el coche está listo, aceptar un presupuesto, recordar que toca la ITV. Esas cuatro tareas se pueden automatizar casi enteras con WhatsApp, tu agenda y una hoja de clientes, sin cambiar el programa de gestión que ya usas. Cada automatización suelta cuesta poco y se monta en una o dos semanas.

Te explico qué automatizar, en qué orden, qué normas tienes que respetar y cuánto cuesta.

## El problema: el teléfono suena con las manos llenas de grasa

Un taller de dos o tres personas no tiene recepcionista. Quien coge el teléfono es el mismo que está debajo de un coche. Y cada llamada son tres o cuatro minutos: quitarse los guantes, mirar la agenda, apuntar la matrícula, volver.

La mayoría de esas llamadas se repiten:

- "¿Tienes hueco para un cambio de aceite esta semana?"
- "¿Está ya mi coche?"
- "¿Cuánto me sale lo de los frenos?"
- "¿Me puedes pasar la ITV?"

Ninguna necesita a un mecánico: basta con los datos que ya tienes en la agenda o en tu programa.

## 1. Citas por WhatsApp con tu agenda real

El cliente escribe "quiero cambiar el aceite el jueves" y recibe los huecos libres. Elige uno, se apunta solo en tu agenda y le llega una confirmación con la dirección del taller.

Para eso hace falta la [API oficial de WhatsApp Business](https://developers.facebook.com/documentation/business-messaging/whatsapp/about-the-platform), no la app normal, y una agenda que se pueda conectar (Google Calendar o la de tu programa, si tiene API).

Dos detalles propios de un taller:

- **Cada trabajo dura distinto.** Un cambio de aceite no ocupa lo mismo que una distribución. La agenda debe saber cuánto bloquea cada tipo de trabajo, o acabarás con tres coches a la misma hora.
- **Lo que no esté claro, a una persona.** "Me hace un ruido raro al frenar" no se agenda solo. El sistema toma la matrícula, el teléfono y la descripción y te lo deja para que llames tú.

Si quieres que además responda a preguntas abiertas (horario, si trabajas con una marca, si tienes coche de sustitución), eso ya es un agente con IA. Los números están en [cuánto cuesta un agente IA para WhatsApp Business](/blog/cuanto-cuesta-agente-ia-whatsapp-business-2026/).

## 2. Avisos de ITV y de revisión: clientes que vuelven solos

Es la automatización que más trabajo trae, porque el calendario lo marca la ley. Según el [Real Decreto 920/2017](https://www.boe.es/buscar/act.php?id=BOE-A-2017-12841), un turismo particular está exento de ITV sus primeros 4 años, pasa cada dos años entre los 4 y los 10, y cada año a partir de los 10. La antigüedad se cuenta desde la primera matriculación. Taxis, ambulancias y vehículos de autoescuela tienen plazos distintos.

Con la fecha de matriculación y la de la última ITV de cada coche que pasa por tu taller, el cálculo es automático. Un mes antes, el cliente recibe un mensaje: "A tu coche le toca la ITV en enero. ¿Quieres que te lo revisemos antes?". Lo mismo con las revisiones por kilómetros o por tiempo, si apuntas los kilómetros en cada visita.

Lo importante aquí es el permiso. Meta exige que el cliente haya [aceptado recibir mensajes de tu negocio](https://developers.facebook.com/documentation/business-messaging/whatsapp/getting-opt-in) por WhatsApp, con tu nombre visible, y que cumplas la ley de tu país. La forma más sencilla: una casilla en la hoja de recepción del coche, o un mensaje al entregar el vehículo que el cliente confirma. Sin ese "sí", no mandes avisos.

## 3. Presupuestos que se aceptan desde el móvil

Aquí la norma te marca el camino. El [Real Decreto 1457/1986](https://www.boe.es/buscar/act.php?id=BOE-A-1986-18896), que regula los talleres de reparación, dice en su artículo 14 que el cliente tiene derecho a un presupuesto por escrito, con una validez mínima de doce días hábiles, y que el taller no puede empezar la reparación hasta que el cliente lo acepte firmando o renuncie al presupuesto de forma clara. Y el artículo 15 solo permite cobrar estancia si, tras avisarle, el cliente no decide en tres días hábiles.

Automatizado queda así:

1. Haces el presupuesto en tu programa o en una plantilla, como siempre.
2. Al cliente le llega por WhatsApp un enlace al presupuesto en PDF, con validez y fecha prevista de entrega.
3. Pulsa "Acepto" o "No lo acepto". La respuesta queda guardada con fecha y hora, y a ti te llega un aviso.
4. Si a los dos días no ha contestado, recibe un recordatorio.

La aceptación queda registrada. Si quieres que esa aceptación digital sustituya a la firma en papel, consúltalo antes con tu gestoría o con tu asociación de talleres: la forma de dejar constancia depende de cómo lo montes.

## 4. "Tu coche está listo": el aviso que evita diez llamadas

Cuando marcas el trabajo como terminado en tu agenda o en tu programa, el cliente recibe un mensaje con el importe y el horario de recogida. Si tu programa no permite conectarse, basta con un botón en el móvil o una hoja de cálculo compartida.

Es la más sencilla de todas y la que más llamadas quita.

## Qué cuesta cada mensaje

Meta [cobra por los mensajes que envía tu negocio](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) según su tipo y el país. Los que te escribe el cliente no se pagan, y cada número tiene 1.000 mensajes de servicio gratis al mes. Los avisos de cita, ITV o coche listo van como mensajes de utilidad, que se cobran desde el 1 de octubre de 2026 aunque la conversación esté abierta.

En el artículo de [WhatsApp con IA para restaurantes](/blog/whatsapp-ia-restaurante-reservas-pedidos-precio/) desglosé la tarifa para España y un ejemplo con 500 conversaciones al mes: el gasto variable se quedaba en unas decenas de euros. Para un taller con menos volumen, normalmente menos. Las tarifas se revisan cada trimestre, así que confírmalas antes de presupuestar.

## Por dónde empezar

No lo automatices todo a la vez. Este es el orden que te recomiendo:

| Automatización | Esfuerzo | Lo que te devuelve |
|---|---|---|
| Aviso de coche listo | Bajo | Menos llamadas de "¿está ya?" |
| Avisos de ITV y revisión | Bajo-medio | Clientes que vuelven sin que les llames |
| Presupuestos con aceptación | Medio | Menos coches parados esperando respuesta |
| Citas con agenda real | Medio | Menos teléfono en horas de trabajo |
| Agente con IA | Medio-alto | Respuestas a cualquier hora |

Empieza por las dos primeras: son baratas y se notan en la primera semana. Si eliges herramienta para montarlas tú, te sirve la comparativa de [Zapier, Make o n8n](/blog/n8n-make-zapier-empresa-pequena-2026/).

## Errores que conviene evitar

- **Mandar avisos sin permiso.** Además del problema legal, Meta [limita los envíos](https://developers.facebook.com/documentation/business-messaging/whatsapp/getting-opt-in) de los negocios cuyos mensajes los usuarios bloquean o denuncian.
- **Conectar tu WhatsApp con apps no oficiales.** Usa la API oficial: es la vía que Meta ofrece para automatizar, y tu número es el que conocen tus clientes.
- **Duplicar la agenda.** Si las citas se apuntan en un sitio y tú miras otro, el sistema falla el primer día. Una sola agenda.
- **No apuntar fecha de matriculación ni kilómetros.** Sin esos datos no hay avisos de ITV ni de revisión. Empieza a apuntarlos ya, aunque aún no automatices nada.

## No te olvides de Google

Mucha gente busca "taller cerca de mí" y llama desde la ficha de Google sin entrar en tu web. El Perfil de Empresa permite [añadir enlaces de reserva o cita](https://support.google.com/business/answer/6218037?hl=es) según la categoría del negocio, y marcar uno como preferido. Si pones ahí el enlace a tu WhatsApp o a tu página de citas, esas peticiones entran directamente en el sistema.

Si tu web es lenta o no sale en Google, puedes [analizarla gratis](/analizador-web/) en un minuto. El SEO local funciona igual para un taller que para cualquier negocio de servicios: lo conté con el caso de [Canalplad](/blog/canalplad-seo-tecnico-nextjs/), una empresa de canalones y pladur de Córdoba que subió un 35 % su tráfico orgánico.

## Cuánto cuesta conmigo

Estos son mis precios actuales:

| Servicio | Precio | Plazo |
|---|---|---|
| [Automatizaciones](/servicios/automatizaciones/): aviso de coche listo, avisos de ITV, presupuestos con aceptación | Desde 149 € cada una (+ 15 €/mes de mantenimiento opcional) | 1–2 semanas |
| [Agente IA para WhatsApp](/servicios/agente-ia-whatsapp/): citas con tu agenda, preguntas y paso a una persona | Desde 590 € + 29 €/mes | 2–4 semanas |
| [Web profesional](/servicios/diseno-web-cordoba/) con SEO local, ficha de Google y botón de WhatsApp | Desde 349 €, pago único | 2–3 semanas |

Los mensajes de Meta y, si lo hay, el uso de la IA van aparte. Normalmente conecto las herramientas que ya usas, siempre que permitan integrarse. Antes de empezar te doy un presupuesto cerrado y por escrito, y el número y los datos quedan a tu nombre.
