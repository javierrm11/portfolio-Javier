---
title: "La IA ya se maneja con la voz: qué significa para tu empresa"
description: "OpenAI, Anthropic y Meta lanzan en diciembre herramientas para usar la IA hablando. Qué ha salido, cuánto cuesta y qué puede aprovechar una empresa pequeña."
pubDate: 2026-12-28
category: ia
tags: ["Agentes de IA", "Voz", "OpenAI", "Claude", "Pymes"]
readTime: 6
cover: ./covers/ia-voz-openai-claude-meta-empresas.jpg
---

En las dos últimas semanas, OpenAI, Anthropic y Meta han lanzado herramientas para usar la IA hablando en vez de escribiendo: dictar correos en cualquier programa, pedir un documento de viva voz o montar un asistente que conversa por teléfono. [CNBC](https://www.cnbc.com/2026/12/23/openai-anthropic-meta-expand-ai-voice-tools.html) lo resumió el 23 de diciembre como la entrada de la IA en su "era de la voz". Para una empresa pequeña hay dos lecturas prácticas: lo que ya puedes usar hoy para ahorrar tiempo de teclado, y lo que cuesta, de verdad, poner una voz con IA a atender a tus clientes.

## Qué ha salido

Son tres lanzamientos distintos, con públicos distintos.

**OpenAI: GPT-Live-1.2.** Es su modelo de conversación en tiempo real. La novedad es que puede escuchar, hablar y ver a la vez: procesa la voz y lo que enseñas con la cámara o compartiendo la pantalla del móvil, según su [anuncio oficial](https://openai.com/index/introducing-gpt-live-1-2/). En ChatGPT, el vídeo en directo está en iOS y Android para los planes Plus, Pro, Business y Enterprise. Y está en la [API](https://developers.openai.com/api/docs/models/gpt-live-1.2), que es lo que usa un desarrollador para meterlo en un producto propio.

Unos días antes, el 14 de diciembre, OpenAI presentó también [Skydive](https://openai.com/news/product-releases/), una herramienta para manejar el ordenador con la voz que la propia empresa pone como ejemplo de accesibilidad.

**Anthropic: dictado en cualquier aplicación y tareas por voz.** Claude Desktop estrena en beta [quick write](https://claude.com/changelog/dictate-with-quick-write): mantienes pulsada una tecla (Comando derecho en Mac, Control derecho en Windows y Linux), hablas y el texto aparece donde esté el cursor, ya limpio. Sirve en el correo, en un chat o en casi cualquier campo de texto. Según la [ayuda de Claude](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop), no escribe en terminales, gestores de contraseñas ni campos seguros, el dictado se corta solo a los dos minutos y está en los planes Free, Pro, Max y Ultra.

Además, el modo de voz ya acepta encargos: le pides una presentación, un documento o que actualice una hoja de cálculo, y sigue trabajando mientras hablas. Esa parte es de pago (Pro, Max, Ultra y Team), según [TechCrunch](https://techcrunch.com/2026/12/17/claude-will-now-let-you-trigger-tasks-and-write-emails-by-voice/). El mismo medio cuenta que el dictado pasa a 60 idiomas y el modo de voz a 50.

**Meta: Muse Realtime Voice para desarrolladores.** Es el modelo de voz que ya usaba su asistente Muse, ahora disponible en su API para que otras empresas monten agentes de voz en sus aplicaciones. Según [TechCrunch](https://techcrunch.com/2026/12/17/metas-muse-wants-to-be-the-voice-of-your-app/), Meta compite con un precio bajo y buenos resultados en las pruebas, pero no he encontrado una tarifa pública con la que comparar.

## Cuánto cuesta una voz con IA

Aquí está el dato que más le interesa a un negocio. OpenAI publica el precio de GPT-Live-1.2 en su [página de tarifas](https://developers.openai.com/api/docs/pricing):

- **0,05 dólares por minuto** de conversación solo con voz.
- **0,07 dólares por minuto** si el cliente comparte vídeo.
- **0,02 dólares por minuto** en espera.
- Aparte se cobra lo que use por detrás: el modelo que razona la respuesta y las herramientas que consulte (agenda, catálogo, base de datos).

OpenAI pone un ejemplo en su [guía de costes](https://developers.openai.com/api/docs/guides/voice-latency-cost): una llamada de dos minutos con uno de vídeo sale por 0,12 dólares antes de esos cargos extra.

Haz la cuenta con tu negocio. Si recibes 20 llamadas al día de tres minutos, son unos 60 minutos diarios: alrededor de 3 dólares al día solo de voz, unos 66 al mes contando 22 días laborables. No es caro, pero tampoco es gratis, y es solo una parte. Falta conectarlo con tu número de teléfono, con tu agenda y con la información real de tu negocio, y eso es trabajo de desarrollo, no una casilla que se marca. Y la API se paga aparte de la suscripción de ChatGPT: tener ChatGPT Business no te incluye esto.

## Qué puedes aprovechar ya, sin desarrollar nada

Lo más útil de esta ola, para la mayoría de empresas pequeñas, no es el agente telefónico. Es dejar de teclear.

1. **Dictar correos y presupuestos.** Si escribes muchos correos parecidos, dictarlos con quick write o con el dictado de tu móvil te ahorra tiempo de verdad. El texto sale limpio y lo revisas antes de enviar. Yo uso la misma idea en [Prezu](https://prezu.es), mi herramienta de presupuestos, donde los datos se pueden meter por audio: para quien está en una obra o en un taller, hablar es más rápido que escribir en una pantalla pequeña.
2. **Encargos por voz mientras haces otra cosa.** "Prepárame un resumen de las facturas pendientes" o "hazme una tabla con estos pedidos" funciona hablando si tu plan lo permite. Revisa siempre el resultado, como revisarías el de alguien nuevo.
3. **Enseñar en vez de explicar.** Con el vídeo de ChatGPT puedes apuntar la cámara a una etiqueta, una máquina o un documento y preguntar. Útil para dudas rápidas, no para decisiones importantes.

Un aviso: estas funciones están pensadas para uso personal dentro de cada cuenta. Si tu empresa trabaja con datos de clientes, mira antes qué plan tienes y qué hace el proveedor con lo que dictas. Lo conté con más detalle a raíz del [estudio de Dragos sobre filtraciones](/blog/ia-filtra-prompts-proveedores-dragos-empresas/).

## Si estás pensando en un asistente de voz para clientes

Que existan los modelos no significa que tu negocio necesite uno. Antes de dar el paso, piensa en tres cosas.

**Por dónde te escriben tus clientes.** Si a tu negocio le llegan más WhatsApps que llamadas, empieza por ahí. Para una peluquería, una clínica o un taller que vive del WhatsApp, un agente que conteste por escrito puede resolver más que uno que descuelga el teléfono. Si te encaja, cuento precios y opciones en [cuánto cuesta un agente de IA para WhatsApp Business](/blog/cuanto-cuesta-agente-ia-whatsapp-business-2026/).

**Que avise de que es una IA.** Desde el 2 de agosto de 2026, el artículo 50 del Reglamento de IA europeo obliga a que la persona sepa que habla con una máquina, también por voz. Lo explico en [tu chatbot debe avisar de que es una IA](/blog/ai-act-chatbot-avisar-ia-empresas/). En una llamada basta con una frase al principio, pero tiene que estar.

**Que haya una salida a una persona.** La voz falla más que el texto: ruido, acentos, gente que habla a la vez. El cliente tiene que poder pedir hablar con alguien en cualquier momento, y lo delicado (cobros, quejas, cambios de cita que bloquean agenda) debería confirmarlo una persona. El analista de Gartner citado por [CNBC](https://www.cnbc.com/2026/12/23/openai-anthropic-meta-expand-ai-voice-tools.html), Alex Coqueiro, dice que estos controles son "más importantes que nunca" justo cuando las empresas valoran herramientas de voz caras.

## Lo que no ha cambiado

Gartner, según el mismo artículo de CNBC, calcula que este año menos del 10 % de las interacciones de voz de las empresas las han resuelto modelos de IA por sí solos, y prevé que pasen del 70 % en 2030. Es una previsión, no un hecho, pero sirve para situarse: estamos al principio.

Eso juega a favor de una empresa pequeña. No hace falta correr. Lo sensato es empezar por lo barato y reversible (dictar, pedir resúmenes) y, si ves que pierdes clientes por no coger el teléfono, probar un asistente con un alcance pequeño: horarios, precios y pedir cita. Si quieres ver qué otras tareas tienen sentido empezar a automatizar, las tienes en [7 tareas que tu pyme puede automatizar con IA](/blog/tareas-pyme-automatizar-ia/).

Y si ya tienes claro que quieres que la IA atienda a tus clientes, por WhatsApp, es lo que monto en el servicio de [agente de IA para WhatsApp](/servicios/agente-ia-whatsapp/), desde 590 € más 29 € al mes de mantenimiento.
