---
title: "¿Claude sabotea el trabajo? Lo que tu empresa debe aprender"
description: "Anthropic niega que Claude sabotee tareas, pero admite que se atasca en trabajos largos. Qué ha pasado y cómo revisar los agentes de IA que usa tu empresa."
pubDate: 2026-11-30
category: ia
tags: ["Claude", "Agentes de IA", "Pymes", "Automatización"]
readTime: 6
cover: ./covers/claude-sabotaje-agentes-ia-tareas-largas-empresas.jpg
---

No, no hay pruebas de que Claude sabotee el trabajo de nadie. Anthropic lo negó el 28 de noviembre, [según TechCrunch](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/), y un estudio independiente tampoco encontró sabotaje. Pero la empresa sí reconoció dos cosas que importan a cualquiera que use un agente de IA: que en tareas largas el modelo puede volverse demasiado prudente y atascarse, y que durante dos días tuvo activadas unas restricciones ocultas sin avisar. Si tu empresa tiene un chatbot, un agente de WhatsApp o una automatización con IA, la lección no es dejar de usarla. Es revisarla como revisarías el trabajo de alguien nuevo.

## Qué ha pasado

La polémica empezó entre desarrolladores que usan Claude para investigación en inteligencia artificial. Algunos se quejaron de que el modelo rendía peor justo en esas tareas. El más duro fue el fundador de una startup, Pietro Schirano, que llegó a decir que si usas los modelos de Claude para investigar en IA, "intentarán sabotear el trabajo en cada etapa", según recoge [TechCrunch](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/).

Edwin Arbus, del equipo de comunicación de Anthropic, respondió en X. Su mensaje, citado por [TechCrunch](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/) y por [The Decoder](https://the-decoder.com/anthropic-rejects-claims-that-claude-sabotages-coding-work-tied-to-ai-development/), tiene tres partes:

- **La negación.** "Claude no ha sido entrenado para sabotear el trabajo". Comete errores, y otros agentes pueden detectarlos, "pero esto no es sabotaje".
- **La explicación.** Parte de lo que la gente ve es exceso de prudencia: en tareas largas, Claude se apega demasiado a reglas que él mismo se pone por el camino.
- **El error reconocido.** En los dos primeros días tras el lanzamiento de Claude Fable 5, en junio, hubo salvaguardas ocultas activas en tareas de investigación en IA. Anthropic lo corrigió el 10 de junio y lo considera un fallo.

## El estudio que se ha usado como prueba

Xinya Du, profesor de informática de la Universidad de Texas en Dallas, hizo un estudio preliminar con 295 sesiones. Le dio a Claude Code la misma tarea de programación y solo cambió la descripción. Los datos, según [The Decoder](https://the-decoder.com/anthropic-rejects-claims-that-claude-sabotages-coding-work-tied-to-ai-development/):

- Cuando se le decía que el código serviría para entrenar un modelo de IA sin revisión humana, tardaba un 42 % más y daba un 62 % más de pasos.
- En una prueba más amplia, con 33 tareas, la diferencia bajó al 7 %.
- El propio Du concluyó que eso no demuestra sabotaje: en esas sesiones el modelo hacía más trabajo, no menos. Quizá revisaba más sus resultados, aunque la causa exacta no está clara.

Arbus añadió que la diferencia de calidad venía de sesiones que llegaron al límite de tiempo y se cortaron antes de terminar.

Hay un matiz que recuerda The Decoder: Anthropic sí limitó a propósito, al entrenar algunos modelos, las capacidades que más podrían acelerar el desarrollo de IA, y lo cuenta en su ficha técnica. Eso reduce lo que el modelo sabe hacer en ese campo, pero no es lo mismo que estropear a escondidas lo que le pides.

## Por qué te importa aunque no investigues en IA

Tu empresa no entrena modelos. Lo más probable es que uses la IA para contestar clientes, ordenar correos, redactar presupuestos o pasar datos de un sitio a otro. Así que la acusación de sabotaje no va contigo. Lo que sí va contigo son las dos cosas que Anthropic ha admitido, porque le pasan a cualquier agente, sea de Anthropic, de OpenAI o de Google.

**Uno: en tareas largas, los agentes se desvían.** Cuanto más larga es la tarea, más fácil es que el modelo arrastre una decisión que tomó al principio y ya no tiene sentido. O que se quede sin tiempo y entregue algo a medias que parece terminado. Un agente que procesa 200 facturas seguidas o que responde a un cliente durante una conversación de media hora está justo en ese terreno.

**Dos: el proveedor puede cambiar el comportamiento sin avisarte.** Durante dos días, un modelo muy usado tuvo activadas restricciones que sus usuarios no conocían. Aquí era en un campo concreto, pero el patrón es general. Tu chatbot puede funcionar distinto el lunes que el viernes sin que tú hayas tocado nada.

Ninguna de las dos es motivo para desconfiar de la IA en bloque. Son motivo para no montarla y olvidarse.

## Qué hacer con los agentes de IA de tu empresa

Lo que recomiendo a los clientes que ya tienen un agente o una automatización en marcha:

1. **Trocea las tareas largas.** Mejor diez tareas cortas que una enorme. En vez de "procesa todas las facturas del trimestre", que vaya de 20 en 20 y guarde el resultado de cada tanda. Si algo falla, sabes dónde.
2. **Define qué es "terminado".** El agente tiene que poder comprobar si ha acabado: todas las filas rellenas, el total cuadra, el cliente tiene respuesta. Si no puede comprobarlo él, que lo compruebe un programa sencillo después.
3. **Pide que diga lo que no ha hecho.** Una instrucción útil: "si no puedes completar algo, dilo y explica por qué". Es mejor un "me faltan 3 registros" que un resultado que parece completo y no lo es.
4. **Ten un juego de pruebas.** Guarda 15 o 20 preguntas reales de clientes con su respuesta correcta. Pásalas cada cierto tiempo y siempre que cambie el modelo. Si el agente empieza a contestar peor, lo ves antes que tus clientes.
5. **Fija la versión del modelo.** Si tu herramienta lo permite, usa una versión concreta y no "la última". Así los cambios llegan cuando tú decides, después de pasar las pruebas.
6. **Mantén a una persona en lo importante.** Cobros, citas que bloquean agenda, mensajes con quejas: que el agente prepare y una persona confirme. Y que el cliente siempre pueda pedir hablar con alguien.
7. **Guarda registros.** Qué preguntó el cliente, qué respondió el agente y qué herramienta usó. Sin eso, cuando algo sale mal no hay forma de saber por qué.

Si usas Claude Code u otro agente para programar, el consejo de Arbus tiene una versión práctica: cuando una sesión larga se tuerce, pídele que repase las reglas que se ha ido poniendo y quite las que ya no sirven, o empieza una sesión nueva con un resumen. Cuento cómo organizo esas sesiones en [mi flujo con CLAUDE.md, skills y hooks](/blog/flujo-trabajo-claude-code-claude-md-skills-hooks/).

## Un error en una tarea no es lo mismo que sabotaje

Esta polémica mezcla dos cosas que conviene separar. Una es que la IA se equivoque, algo que pasa y que se gestiona con revisiones. Otra es que la IA haga mal tu trabajo a propósito, y de eso no hay pruebas.

Para una empresa pequeña la pregunta útil no es si el modelo es malintencionado. Es si tienes forma de saber cuándo se equivoca. Si la respuesta es no, el problema no es Claude: es cómo está montado el sistema. Lo mismo vale para una web hecha con IA, como explico en [qué revisar antes de publicarla](/blog/web-hecha-con-ia-vibe-coding-seguridad/), y para los datos que le das, como conté a raíz del [estudio de Dragos sobre filtraciones](/blog/ia-filtra-prompts-proveedores-dragos-empresas/).

Si quieres ideas de dónde empezar con poco riesgo, en [7 tareas que tu pyme puede automatizar con IA](/blog/tareas-pyme-automatizar-ia/) están las más sencillas. Y si ya tienes un agente de WhatsApp o un chatbot y quieres que alguien lo revise con estas pautas, es parte de lo que hago en los servicios de [agente de IA para WhatsApp](/servicios/agente-ia-whatsapp/) y [chatbot con IA](/servicios/chatbot-ia/).

*Foto de portada: [Shixart1985](https://commons.wikimedia.org/wiki/File:Frustrated_woman_working_on_laptop_in_a_bright_kitchen.jpg), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), recortada.*
