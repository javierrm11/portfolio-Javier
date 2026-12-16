---
title: "Integrar pagos en tu web: opciones, comisiones y precio en 2026"
description: "Cómo cobrar en la web de tu negocio: enlace de pago, Stripe, TPV virtual del banco con Bizum o PayPal. Comisiones reales, un ejemplo con números y qué cuesta."
pubDate: 2026-12-02
category: negocios
tags: ["Pagos online", "Stripe", "Bizum", "Precios", "Pymes"]
readTime: 7
cover: ./covers/integrar-pagos-web-negocio-opciones-comisiones-precio.jpg
---

Para cobrar en la web de una empresa pequeña tienes cuatro caminos: un enlace de pago que mandas por WhatsApp o correo, una pasarela como Stripe integrada en tu web, el TPV virtual de tu banco (que además te deja aceptar Bizum) o PayPal. En todos pagas una comisión por cada cobro, que va del 1,5 % + 0,25 € de Stripe con tarjetas europeas estándar al 2,9 % + 0,35 € de PayPal. Lo que de verdad cambia el coste es el volumen y lo que pase después del pago: confirmar la reserva, apuntar el cobro y facturar.

Te cuento cada opción, cuánto se lleva cada una y cuánto cuesta dejarlo bien montado.

## Las cuatro formas de cobrar en tu web

### 1. Un enlace de pago

Es lo más rápido. Creas el cobro en el panel de la pasarela y te da un enlace que puedes mandar por correo, SMS, redes o como código QR, sin tocar tu web. Stripe lo llama [Payment Links](https://docs.stripe.com/payment-links) y lo define como una página de pago alojada por ellos, sin programar y con personalización limitada (tu logo, tus colores y poco más).

Sirve para cobrar señales, bonos o presupuestos aceptados. No sirve si quieres que el cliente elija un hueco, pague y quede reservado solo: el pago no sabe nada de tu agenda.

### 2. Una pasarela integrada (Stripe y similares)

El pago forma parte de tu web: el cliente elige el servicio, paga y tu web recibe un aviso automático de que el cobro ha entrado. Con ese aviso puedes confirmar la cita, mandar el email, apuntar la venta en tu hoja de cálculo o crear la factura. También es la vía para cobrar suscripciones o cuotas mensuales.

Según la [página de tarifas de Stripe](https://stripe.com/es/pricing), en España no hay cuota mensual y la comisión es:

- **1,5 % + 0,25 €** con tarjetas estándar del Espacio Económico Europeo.
- **2,8 % + 0,25 €** con tarjetas premium del EEE.
- **2,5 % + 0,25 €** con tarjetas del Reino Unido y **3,15 % + 0,25 €** con el resto de tarjetas internacionales, más un 2 % si hay cambio de divisa.

### 3. El TPV virtual de tu banco (Redsys) y Bizum

Es la opción "de toda la vida" en España. Lo contratas con tu banco y la mayoría procesan los pagos a través de Redsys. Según su [documentación oficial](https://pagosonline.redsys.es/desarrolladores-inicio/documentacion-operativa/operativa-bizum/), con ese mismo TPV virtual puedes aceptar **Bizum**, pero tienes que pedir a tu banco que te lo active. Si el cliente no tiene Bizum, paga con tarjeta.

Redsys tiene además [módulos de pago](https://pagosonline.redsys.es/desarrolladores-inicio/documentacion-tipos-de-integracion/modulos-pago/) para WooCommerce, PrestaShop y Magento, con Bizum incluido.

La comisión no es pública: la negocias con tu banco. Por eso no te puedo dar una cifra general. Pide la tarifa por escrito, pregunta si hay cuota mensual o de alta y compárala con las de arriba.

Lo bueno: el dinero va directo a tu cuenta y Bizum es muy cómodo para clientes de aquí. Lo menos bueno: el alta suele ser más lenta, la página de pago es menos flexible y conectarlo con otras herramientas lleva más trabajo.

### 4. PayPal

Muchos clientes lo tienen y confían en él. Según la [página de tarifas de PayPal España](https://www.paypal.com/es/business/paypal-business-fees), la tarifa estándar para transacciones comerciales nacionales es **2,90 % + 0,35 €**. Es la más cara de las que tienen precio público, así que suele tener sentido como segunda opción, no como única.

## Comparativa rápida

| | Enlace de pago | Pasarela integrada | TPV del banco | PayPal |
|---|---|---|---|---|
| Comisión | La de la pasarela | 1,5 % + 0,25 € (Stripe, tarjeta EEE estándar) | La que negocies | 2,90 % + 0,35 € |
| Bizum | Según pasarela | Según pasarela | Sí, si tu banco lo activa | No |
| Confirma reservas solo | No | Sí | Sí, con más trabajo | Sí, con más trabajo |
| Suscripciones | Sí, básicas | Sí | Limitado | Sí |
| Puesta en marcha | Minutos | Días o semanas | Semanas | Días |

## Un ejemplo con números

Imagina un taller o una clínica que cobra por la web **100 señales de 40 € al mes**.

- **Stripe, tarjeta EEE estándar:** 40 × 1,5 % = 0,60 € + 0,25 € = 0,85 € por cobro. **85 € al mes.**
- **Stripe, tarjeta EEE premium:** 40 × 2,8 % = 1,12 € + 0,25 € = 1,37 € por cobro. **137 € al mes** si todas fueran premium.
- **PayPal:** 40 × 2,90 % = 1,16 € + 0,35 € = 1,51 € por cobro. **151 € al mes.**
- **TPV del banco:** depende de lo que te ofrezcan. Con la tarifa en la mano, haz la misma cuenta.

En la realidad tendrás una mezcla de tarjetas, así que el coste real queda entre las dos cifras de Stripe. Fíjate en la parte fija: con importes pequeños pesa mucho. Cobrar 5 € con PayPal te cuesta 0,50 €, un 10 %.

## Qué hay que integrar además del botón de pagar

El botón es la parte fácil. Lo que te ahorra tiempo, o te lo hace perder, es lo de alrededor:

1. **Confirmar solo cuando el pago ha entrado.** La web debe esperar el aviso de la pasarela, no fiarse de que el cliente ha vuelto a la página de "gracias". Si no, tendrás reservas sin pagar.
2. **Apuntar cada cobro.** En tu hoja de cálculo, tu programa de facturación o tu CRM, sin teclear nada.
3. **Emails claros.** Confirmación al cliente y aviso a ti, con importe y concepto. Un pago sin confirmación genera llamadas.
4. **Devoluciones.** Decide antes quién devuelve, en qué casos y cómo se refleja en tus cuentas.
5. **Seguridad.** Usa la página de pago de la pasarela o sus formularios incrustados, para que los datos de la tarjeta no pasen por tu servidor. La autenticación reforzada que exige la normativa europea (PSD2) la gestionan ellos: Redsys lo [recuerda en su documentación de Bizum](https://pagosonline.redsys.es/desarrolladores-inicio/documentacion-operativa/operativa-bizum/).
6. **Facturar.** Cobrar online no te quita de emitir factura. Si te preocupa cómo encaja con VeriFactu, lo explico en [VeriFactu a 2028](/blog/verifactu-2028-factura-electronica-empresas/).

Si quieres ver cómo se conecta una web con un servicio externo paso a paso, lo cuento con código en la [guía de integración de APIs](/blog/integrar-api-en-tu-web-guia/).

## Qué opción elegir según tu caso

- **Cobras pocas señales o presupuestos sueltos:** enlace de pago. Lo tienes hoy y no necesitas tocar la web.
- **Quieres que el cliente reserve y pague sin hablar contigo:** pasarela integrada, conectada a tu agenda.
- **Tus clientes son sobre todo de aquí y piden Bizum:** TPV virtual del banco con Bizum activado, sola o junto a la pasarela.
- **Vendes a clientes de fuera o tu público usa mucho PayPal:** añádelo como opción extra.
- **Cobras cuotas mensuales (gimnasio, academia, software):** pasarela con suscripciones. Si además necesitas usuarios y panel, ya es una app.

Muchas veces la mejor respuesta es combinar dos: tarjeta con Stripe y Bizum con el banco, por ejemplo. Al cliente le da igual cuál uses por dentro; lo que quiere es pagar como paga siempre.

## Errores que veo a menudo

- **Elegir por la comisión y olvidar la parte fija.** Con importes bajos, los 0,25 o 0,35 € pesan más que el porcentaje.
- **No mirar el tipo de tarjeta.** Con Stripe, las premium cuestan casi el doble que las estándar y las de fuera del EEE, más del doble. Revisa tus cobros del primer mes.
- **Cobrar y apuntar a mano.** Si cada pago acaba copiado en una hoja de cálculo, el ahorro de tiempo desaparece.
- **Esconder el precio hasta el último paso.** El cliente abandona. Y si un día llegan [los agentes de IA que compran solos](/blog/chatgpt-wallet-agentes-ia-compran-tienda-online/), un pago confuso también los frena a ellos.

## Cuánto cuesta integrarlo

Las comisiones de arriba las cobra la pasarela, no yo. Lo mío es dejarlo funcionando y conectado. Mis precios actuales:

| Caso | Precio | Plazo |
|---|---|---|
| Ya tienes web y quieres cobrar en ella con el cobro anotado solo ([integración de APIs](/servicios/integracion-apis/)) | Desde 149 € | 1–2 semanas |
| Web nueva con pagos ([web profesional](/servicios/diseno-web-cordoba/)) | Desde 349 €, pago único, más la complejidad de la integración | 2–3 semanas |
| App con usuarios, pagos y suscripciones ([apps a medida](/servicios/apps-a-medida/)) | Desde 1.490 € | 4–8 semanas |

El presupuesto es cerrado antes de empezar y las cuentas de la pasarela y del banco quedan a tu nombre: el dinero llega directo a ti. Si tu web actual no permite integrar pagos, te lo digo y vemos si compensa una nueva. Para saber de qué partes, puedes pasarla antes por el [analizador web gratuito](/analizador-web/). Y si estás valorando el coste de una web completa, aquí tienes [cuánto cuesta una página web para una empresa pequeña](/blog/cuanto-cuesta-pagina-web-empresa-pequena-2026/).

*Foto de portada: [Hloom Templates](https://commons.wikimedia.org/wiki/File:Paying_with_a_Credit_Card_(28886645201).jpg), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), recortada.*
