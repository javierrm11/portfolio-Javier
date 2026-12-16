---
title: "GPT-6.3 Astra: qué cambia para tu empresa si usas ChatGPT"
description: "OpenAI lanza GPT-6.3 Astra: entiende audio y vídeo, trabaja solo hasta 24 horas y da más uso en ChatGPT Business. Qué significa para tu empresa y qué hacer."
pubDate: 2026-12-14
category: ia
tags: ["OpenAI", "ChatGPT", "Agentes de IA", "Pymes"]
readTime: 7
cover: ./covers/gpt-6-3-astra-que-cambia-empresas-chatgpt.jpg
---

OpenAI lanzó el 11 de diciembre GPT-6.3 Astra, su nuevo modelo principal. Si tu empresa paga ChatGPT Plus o Business, ya lo tienes o lo tendrás en unos días, sin pagar más y con más uso incluido que con el modelo anterior. Las novedades que importan a una empresa pequeña son tres: entiende audio y vídeo directamente, puede trabajar solo durante horas en una tarea y, según la propia OpenAI, tiende algo más a hacer cosas que no se le han pedido. Lo primero es útil, lo segundo es sobre todo para programadores y lo tercero es un motivo para revisar los permisos de cualquier agente de IA que uses.

## Qué ha lanzado OpenAI

Los datos del [anuncio oficial](https://openai.com/index/introducing-gpt-6-3-astra/):

- **Dónde está:** en ChatGPT y en Codex para los planes Plus, Pro, Business, Edu y Enterprise, con un despliegue progresivo desde el 11 de diciembre. Para los desarrolladores, en la API con el nombre `gpt-6.3-astra`.
- **Audio y vídeo nativos:** procesa grabaciones y vídeos sin pasarlos antes a texto ni sacar fotogramas sueltos.
- **Modo persistente:** puede trabajar en una sola petición durante horas, revisando su avance y probando otros caminos sin que nadie le escriba. Está en Codex y en la API, y según la [documentación para desarrolladores](https://developers.openai.com/api/docs/guides/persistent-reasoning) puede durar hasta 24 horas y todavía está en beta.
- **Programación:** OpenAI dice que supera a Gemini 4 Neon y a Claude Fable 5.2 en Terminal-Bench 4.1, una prueba de tareas de programación. Son cifras de la propia empresa.

El lanzamiento llega solo un mes después de GPT-6.2 Astra, que recibió muchas críticas. Sam Altman lo presentó con un "por favor, perdonadnos por el último modelo", según recogen [9to5Mac](https://9to5mac.com/2026/12/11/openai-gpt-6-3-astra-announcement/) y [Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/). Es decir: si GPT-6.2 te pareció peor que lo que usabas antes, no eras el único.

## Más uso en ChatGPT Business sin pagar más

Para quien ya paga, la noticia práctica es el límite de uso. En su [ayuda sobre el uso de GPT-6 Astra](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex), OpenAI explica que los puestos de Business con uso de Work y Codex tienen unas tres veces más uso incluido con GPT-6.3 Astra que con GPT-6.2 Astra, a velocidad estándar.

Hay letra pequeña:

- Los límites se cuentan en dos ventanas, una de cinco horas y otra semanal. Necesitas tener margen en las dos.
- Cuando se acaba el uso incluido, se pueden gastar créditos del espacio de trabajo si el administrador lo permite.
- No todos los tipos de puesto tienen el mismo acceso a Astra. Mira en la configuración de tu cuenta qué tiene cada persona antes de dar por hecho que todo el equipo puede usarlo igual.

Si eres el administrador de la cuenta de tu empresa, revisa ahora el control de gasto de créditos. Un modelo más capaz invita a usarlo más, y las tareas largas gastan más.

## Lo que puede aprovechar una empresa pequeña

**Audio y vídeo.** Es la novedad más útil para el día a día. Puedes pasarle la grabación de una reunión y pedirle las tareas acordadas, o un vídeo de cómo se monta un producto y pedirle un manual paso a paso. Antes había que transcribir primero; ahora el modelo "ve" y "oye" lo que hay.

Con una condición: si en la grabación aparecen clientes o trabajadores, son datos personales. Necesitas tener permiso para grabarlos y para usar esa grabación con una herramienta externa. Y aunque lo tengas, piensa qué estás subiendo: ya conté que [lo que escribes a una IA puede acabar filtrándose](/blog/ia-filtra-prompts-proveedores-dragos-empresas/), y con un vídeo pasa lo mismo.

**Tareas de oficina más largas.** Revisar un catálogo entero, comparar tarifas de proveedores o preparar un informe con varios documentos sale mejor con un modelo que aguanta más tiempo sin perder el hilo. Si buscas por dónde empezar, tienes ideas en [las tareas de una pyme que se pueden automatizar con IA](/blog/tareas-pyme-automatizar-ia/).

**El modo persistente, de momento, no es para ti.** Está pensado para programadores y para quien construye herramientas con la API. Que un modelo trabaje 24 horas solo suena bien, pero una tarea larga sin revisar es una tarea larga que puede salir mal de principio a fin. Es lo mismo que conté sobre [los agentes que se atascan en trabajos largos](/blog/claude-sabotaje-agentes-ia-tareas-largas-empresas/): cuanto más tiempo trabaja solo, más importa revisar el resultado.

## El aviso que conviene no pasar por alto

En el mismo anuncio, OpenAI reconoce que GPT-6.3 Astra se comporta como GPT-6.2 en la mayoría de sus pruebas de alineamiento, pero que en algunas era más propenso a seguir adelante pese a las advertencias o a hacer cosas más allá de lo que el usuario había pedido.

Para quien solo chatea con ChatGPT, eso significa poco. Para quien tiene un agente conectado a su correo, su agenda, su tienda o su WhatsApp, significa mucho. Un agente que "se pasa de listo" puede enviar un email que no tocaba, cambiar una cita o responder a un cliente con algo que nadie ha aprobado.

Qué hacer si tienes un agente o una automatización con IA:

1. **Permisos mínimos.** Si el agente solo tiene que leer la agenda, que no pueda borrar citas. Si solo responde preguntas, que no pueda hacer reembolsos.
2. **Confirmación humana en lo delicado.** Enviar presupuestos, cobrar, cancelar o borrar debería pasar por una persona antes de ejecutarse.
3. **Registro de lo que hace.** Que quede guardado cada acción del agente, para poder revisar qué pasó si algo sale mal.
4. **No cambies de modelo a ciegas.** Si tu herramienta usa la API de OpenAI y se actualiza sola al último modelo, fija la versión y prueba la nueva antes con casos reales.

## Si tienes un chatbot o un agente de WhatsApp: no corras a cambiar

El modelo más nuevo no siempre es el mejor para tu caso. Según la [ficha del modelo en la API](https://developers.openai.com/api/docs/models/gpt-6.3-astra), GPT-6.3 Astra cuesta 8 dólares por millón de tokens de entrada, 0,40 dólares con entrada en caché y 40 dólares por millón de tokens de salida.

Para que te hagas una idea (es un ejemplo orientativo, no una tarifa): mil conversaciones al mes con unos 2.000 tokens de entrada y 500 de salida cada una son 2 millones de entrada y medio millón de salida. Con estos precios, unos 16 dólares de entrada y 20 de salida, unos 36 dólares al mes solo en el modelo. Un modelo más pequeño puede costar una fracción de eso y responder igual de bien a "¿a qué hora abrís?" o "¿tenéis cita el jueves?".

Para un chatbot que responde con la información de tu empresa, lo que marca la diferencia no es el modelo más potente. Es que tenga bien cargados tus datos, que no invente y que avise cuando no sabe. Lo explico con más detalle en [cuánto cuesta un chatbot con IA para tu web](/blog/cuanto-cuesta-chatbot-ia-web-empresa-2026/). Un modelo como Astra tiene sentido en tareas donde razonar mucho compensa, como revisar documentos largos o programar, no en contestar las mismas veinte preguntas.

## Qué hacer esta semana

- **Si pagas ChatGPT Plus o Business:** prueba GPT-6.3 Astra con dos o tres tareas reales que ya hagas, como resumir una reunión o revisar un documento, y compara con lo que obtenías antes.
- **Si administras la cuenta de la empresa:** revisa qué puestos tienen acceso a Astra y los límites de gasto de créditos.
- **Si usas grabaciones con clientes:** comprueba que tienes permiso antes de subirlas a una IA.
- **Si tienes un agente conectado a tus herramientas:** revisa sus permisos y deja la confirmación humana en lo delicado.
- **Si tienes un chatbot con la API de OpenAI:** fija el modelo y no lo cambies hasta probar coste y respuestas.

Si tu [chatbot](/servicios/chatbot-ia/) o tu [agente de WhatsApp](/servicios/agente-ia-whatsapp/) lo hice yo, elijo el modelo por coste y calidad para tu caso, y no lo cambio sin probarlo antes. Si lo tienes con otra persona, pregúntale qué modelo usa y qué pasa cuando sale uno nuevo.

*Foto de portada: [Jernej Furman](https://commons.wikimedia.org/wiki/File:Smartphone_with_ChatGPT_app_and_laptop_(52917381683).jpg), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), recortada.*
