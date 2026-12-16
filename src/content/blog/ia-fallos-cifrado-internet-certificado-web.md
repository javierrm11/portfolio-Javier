---
title: "La IA halla fallos en el cifrado de internet: qué hacer en tu web"
description: "Anthropic y OpenAI dicen que sus IA hallaron fallos en el cifrado de internet y Chrome cambia los certificados en 2027. Qué significa para tu web y qué revisar."
pubDate: 2026-12-07
category: ia
tags: ["Ciberseguridad", "Certificado SSL", "Anthropic", "OpenAI", "Pymes"]
readTime: 7
cover: ./covers/ia-fallos-cifrado-internet-certificado-web.jpg
---

Anthropic y OpenAI han confirmado que, probando modelos de IA aún sin publicar, sus investigadores encontraron debilidades en parte del cifrado que protege internet. Dicen que no es una amenaza inmediata y no han dicho qué algoritmos son. Para una empresa pequeña, eso no cambia nada hoy. Lo que sí tiene fecha es otra cosa: desde el 15 de marzo de 2027, Chrome dejará de aceptar los certificados de un grupo grande de autoridades que los emiten. Si tu web cae en ese grupo y nadie lo cambia, tus clientes verán un aviso de error en lugar de tu página. Se comprueba en cinco minutos.

## Qué han dicho Anthropic y OpenAI

El sábado 5 de diciembre las dos empresas publicaron una [declaración conjunta](https://www.anthropic.com/news/joint-statement-cryptography) (también en la [web de OpenAI](https://openai.com/index/joint-statement-recent-advances-cryptography/)). Lo esencial:

- **Lo encontraron por separado**, en los últimos meses, mientras probaban modelos que todavía no han lanzado.
- **El fallo está en las matemáticas**, no en un error de programación reciente. Las debilidades "siempre han existido".
- **No afecta a los nuevos estándares poscuánticos** del NIST, la agencia de normalización de Estados Unidos, que usan otras matemáticas.
- **No es una amenaza inmediata para el público**, según ellas.
- **Lo comunicaron al Gobierno de Estados Unidos**, han restringido el acceso a los hallazgos y no van a publicar los métodos.
- **Refuerzan los controles** para que sus modelos no ayuden a nadie a desarrollar ataques contra el cifrado más usado.

No dicen qué algoritmos están afectados. Medios como [TechCrunch](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/), [BleepingComputer](https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet/) y [CyberScoop](https://cyberscoop.com/anthropic-openai-cryptography-weaknesses-post-quantum-migration/) han recogido la noticia con el mismo matiz: hay fallos, pero no hay detalles.

## Por qué la noticia viene acompañada de prisas

La declaración llega tres días después de dos movimientos que apuntan en la misma dirección.

El 2 de diciembre, la NSA pidió a los responsables de sistemas de seguridad nacional de Estados Unidos que [aceleren "de inmediato" el paso a la criptografía poscuántica](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/). Ese mismo día, Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI y Oracle firmaron una [declaración conjunta](https://openai.com/index/joint-statement-post-quantum-cryptography/) de apoyo a esa recomendación.

Además, según [The Japan Times](https://www.japantimes.co.jp/business/2026/12/07/tech/us-nsa-restrictions-ai-cryptography/), la NSA había pedido a los laboratorios de IA que pausaran esta línea de investigación y estudia poner más límites. La declaración de Anthropic y OpenAI no lo menciona.

El calendario oficial ya existía antes de todo esto. El NIST publicó en octubre su [guía de transición](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf): los algoritmos de clave pública que serían vulnerables ante un ordenador cuántico quedan desaconsejados a partir de 2030 y prohibidos en sus estándares a partir de 2035.

## Lo que sí tiene fecha: Chrome y los certificados P-256

El candado de tu web depende de un certificado. Ese certificado lo firma una autoridad (la CA), y esa autoridad tiene a su vez sus propios certificados intermedios. Es lo que se llama la cadena.

El equipo de Chrome ha anunciado en el [foro oficial de autoridades de certificación](https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o) que bloqueará los certificados cuya cadena incluya una autoridad con clave ECDSA P-256. Los datos del anuncio:

- **Fecha:** 15 de marzo de 2027, a las 00:00 UTC.
- **A quién afecta:** a unos 330 certificados intermedios y 3 raíces, de 8 empresas emisoras. Suman alrededor del 25 % de los certificados en vigor que acepta Chrome.
- **A quién no:** si solo tu certificado (no la autoridad) usa P-256, sigue funcionando.
- **Da igual cuándo caduque:** un certificado de 90 días emitido por una de esas autoridades a partir del 15 de diciembre de 2026 dejará de funcionar en Chrome antes de caducar.
- **La recomendación:** autoridades con P-384 o con RSA de al menos 3.072 bits.

Google no ha explicado por qué abandona P-256, como señala [CyberScoop](https://cyberscoop.com/nist-post-quantum-encryption-standards-deprecation-timeline/), y no hay confirmación de que tenga relación con lo que han encontrado las IA. Pero el efecto práctico es el mismo: hay que revisarlo antes de marzo.

## Qué significa para una empresa pequeña

Hay dos riesgos distintos y conviene no mezclarlos.

**El de mañana es de configuración, no de hackers.** Si tu certificado depende de una autoridad afectada y tu proveedor no lo cambia, a partir del 15 de marzo quien entre desde Chrome verá una pantalla de error. Para una tienda online o una web que recibe reservas, eso son ventas perdidas desde el primer día. No necesitas que nadie te ataque para tener el problema.

**El de pasado mañana es de datos guardados.** El cifrado antiguo no se rompe de un día para otro, pero lo que se intercepta hoy podría descifrarse dentro de unos años. Por eso la recomendación es pasar al cifrado poscuántico. La buena noticia es que esa parte la hacen sobre todo los navegadores y los proveedores. Cloudflare, por ejemplo, [cuenta que](https://blog.cloudflare.com/post-quantum-eo-2026) ya protege con cifrado poscuántico más de dos tercios del tráfico de navegadores que pasa por su red.

Lo que no tiene sentido es entrar en pánico ni cambiar de proveedor por un titular. Tus contraseñas, tu banco o tu correo no han quedado expuestos por esta noticia.

## Qué revisar esta semana

1. **Mira quién emite tu certificado.** En Chrome, pulsa el icono a la izquierda de la dirección de tu web, entra en la información de la conexión y abre el certificado. En la pestaña de detalles verás la jerarquía: tu dominio, el intermedio y la raíz. Revisa la clave pública de los dos de arriba. Si alguno dice "ECDSA" con 256 bits (o "P-256" o "prime256v1"), estás en el grupo afectado.
2. **Si sabes usar la terminal**, `openssl s_client -connect tudominio.es:443 -showcerts </dev/null` muestra la cadena completa. En OpenSSL 3, cada certificado trae una línea `a:PKEY` con el tipo y el tamaño de la clave. El primero es el tuyo; los demás son los que importan.
3. **Escribe a tu hosting o a tu agencia.** Pregunta en una frase: "¿Mi certificado depende de una autoridad con clave P-256? ¿Lo cambiaréis antes del 15 de marzo de 2027?". La mayoría de proveedores lo renovarán solos, pero que te lo confirmen por escrito.
4. **No olvides lo que no es la web.** El correo con dominio propio, la intranet, el acceso remoto a un servidor o una tienda en otro subdominio pueden tener certificados distintos. Haz la misma comprobación con cada uno.
5. **Comprueba lo básico de paso.** Que tu web use HTTPS y que la versión sin HTTPS redirija a la segura. El [analizador web gratuito](/analizador-web/) lo revisa en un minuto, junto con la velocidad y el SEO.
6. **Mantén el servidor al día.** El cifrado poscuántico llega con las actualizaciones del servidor y del panel de hosting. Una web en un alojamiento que nadie toca desde hace años es la que se quedará atrás. Es el mismo consejo que doy para [WordPress y los ciberataques](/blog/wordpress-vulnerabilidades-incibe-empresas/).

Si tienes una web en un alojamiento moderno con renovación automática, lo más probable es que esto se resuelva sin que hagas nada. Pero "lo más probable" no es suficiente cuando el fallo deja la web en blanco: mejor comprobarlo ahora que descubrirlo en marzo por un cliente.

## La IA ya encuentra fallos que las personas no veían

Esta noticia confirma una tendencia que ya conté con [GPT-6 Cyber y los fallos de Firefox](/blog/ia-ciberseguridad-gpt-6-cyber-empresas/): los modelos de IA encuentran problemas de seguridad que llevaban años ahí. Que lo hagan los laboratorios y lo comuniquen antes de publicar nada es lo deseable. Pero esa capacidad también acabará al alcance de otros.

Para una empresa pequeña, la conclusión práctica es aburrida y útil: menos sistemas olvidados, actualizaciones al día y alguien que sepa qué tienes instalado. Si además usas herramientas de IA con datos de clientes, revisa también [lo que puede filtrarse por lo que escribes en ellas](/blog/ia-filtra-prompts-proveedores-dragos-empresas/).

Si tu web la hice yo o quieres que me encargue de ella, el [mantenimiento de la web profesional](/servicios/diseno-web-cordoba/) incluye las actualizaciones y una revisión mensual, por 19 € al mes. Y si no, escribe a quien te la lleve con las preguntas de arriba.

*Foto de portada: [Yuri Samoilov](https://commons.wikimedia.org/wiki/File:Open_lock_on_laptop_(49919519837).jpg), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), recortada.*
