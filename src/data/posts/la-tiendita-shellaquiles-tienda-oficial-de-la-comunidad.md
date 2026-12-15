---
title: "La Tiendita Shellaquiles: Tienda Oficial de la Comunidad Tech"
subtitle: "Tienda estática con backend serverless de pagos: material educativo y merch tech para sostener el ecosistema Shellaquiles, con el 15% de cada compra donado a Python CDMX."
author: "pixelead0 & Shellaquiles.org"
date: "2026-12-15"
category: "PROYECTOS"
tags: ["tienda", "merch-tech", "material-educativo", "python-cdmx", "cloudflare-workers", "mercado-pago", "open-source"]
version: "v1.0.0"
lang: "es"
---

# $ cat proyectos/la_tiendita.txt

> [!NOTE]
> **Definición de Sistema:** **La Tiendita Shellaquiles** es la tienda oficial de `{{ shellaquiles.org }}`: un sitio estático (HTML + CSS + JS vanilla, sin build) con un backend serverless propio para cobrar con Mercado Pago y entregar productos digitales y físicos. Su propósito es sostener el ecosistema abierto y destinar el **15% de cada compra** a la comunidad de Python CDMX.

<div class="post-preview-image">
  <img src="/assets/previews/tiendita.png" alt="La Tiendita Shellaquiles — Tienda Oficial de la Comunidad Tech" class="post-preview-img">
</div>

> [!TIP]
> **Acciones del Proyecto:**  
> <a href="https://tienda.shellaquiles.org" target="_blank" rel="noopener" class="btn btn-main"><i data-lucide="shopping-bag"></i> Visitar la Tiendita ↗</a> &nbsp;
> <a href="/blog/pyquiles-al-pastor-el-curso-de-python-con-sabor-mexicano" class="btn btn-outline">Conocer Pyquiles al Pastor ↗</a> &nbsp;
> <a href="/proyectos.html" class="btn btn-outline">Ver en Proyectos ↗</a>

---

## 01. El Problema: Un Ecosistema Abierto Necesita Sostén

Todo lo que publicamos en `shellaquiles.org` (Cron-Quiles, Frases Chingonas, Hit-Tazos Tech, el blog) es abierto y gratuito. Mantenerlo cuesta tiempo, servidores y trabajo editorial, y las donaciones aisladas no construyen un flujo constante. Al mismo tiempo, quien aprende tecnología quiere material ordenado que pueda repasar sin buscar entre cientos de enlaces, y la comunidad merece objetos que la representen.

Para cerrar ese círculo creamos **La Tiendita Shellaquiles**: comprar algo útil es una forma directa de apoyar lo que ya es libre.

---

## 02. La Solución: Tienda Estática + Worker de Pagos

La tienda se separa en dos piezas simples: un **frontend estático** (HTML, CSS y JavaScript vanilla, sin build ni framework) y un **Worker serverless** que concentra todo lo sensible: cobro, entrega y correos. El navegador nunca decide precios; el servidor los recalcula en cada compra.

```mermaid
graph TD;
    B[Sitio estático tienda.shellaquiles.org] -->|Checkout: nombre + correo| C[Worker serverless pagos.shellaquiles.org];
    C -->|Recalcula precio, cupón y envío| D{Orden en Mercado Pago};
    D -->|Pago acreditado: webhook| E[Correo de confirmación];
    E -->|Digital| F[Enlaces de descarga firmados];
    E -->|Merch| G[Formulario seguro de envío];
```

### Directrices y Capacidades del Sistema

* `// CERO FRICCIÓN` — **Pago primero:** Carrito y pago en una sola página. No se pide dirección ni teléfono antes de pagar.
* `// SERVIDOR DE CONFIANZA` — **Precios en el backend:** El Worker recalcula precios, cupón y envío y crea una sola orden en Mercado Pago.
* `// ENTREGA DIGITAL` — **Enlaces firmados:** Al acreditarse el pago llegan por correo enlaces de descarga válidos por 1 año.
* `// ENVÍO FÍSICO` — **Dirección tras el pago:** Un enlace firmado (30 días) lleva a un formulario de envío, con recordatorio si no se completa.
* `// COMUNIDAD` — **15% para Python CDMX:** Se dona a la comunidad para meetups, talleres y eventos abiertos.

### Los Fierros

| Capa | Tecnología | Para qué |
| :--- | :--- | :--- |
| **Frontend** | HTML + CSS + JS vanilla, sin build | Catálogo, carrito y pago en un sitio estático y rápido |
| **Backend** | Cloudflare Worker | Cobro, webhooks, correos y generación de enlaces firmados |
| **Pagos** | Mercado Pago | Una sola orden por compra, con el precio recalculado en servidor |
| **Archivos** | Almacenamiento de objetos (R2) | Resguardo de los productos digitales, sin exponer su ubicación |
| **Estado** | Almacenamiento clave-valor (KV) | Registro de pedidos y control de recordatorios |
| **Pruebas** | `node --test` | Suite automatizada sobre la lógica de precios, cupones y entrega |

---

## 03. Qué Encuentras en la Tiendita

El catálogo crece con la comunidad, así que aquí no hay una lista que se quede vieja. En general encontrarás dos familias de productos:

| Familia | Qué es | Entrega |
| :--- | :--- | :--- |
| **Material educativo digital** | Recursos visuales y prácticos para aprender y construir con software | Digital inmediata por correo |
| **Merch tech** | Objetos y accesorios para quienes construyen con software | Envío a todo México |

Los productos, precios y disponibilidad vigentes siempre están en la [tienda](https://tienda.shellaquiles.org).

---

## 04. Cómo Comprar

```bash
# Catálogo completo
xdg-open https://tienda.shellaquiles.org

# Enlace directo a un solo producto (modo enfoque, útil en charlas)
https://tienda.shellaquiles.org/comprar/<id-del-producto>
```

1. **Elige y agrega al carrito:** El carrito y el pago son una sola página.
2. **Paga con Mercado Pago:** Solo nombre y correo.
3. **Recibe tu producto:** Digital, por correo en cuanto se confirma el pago. Físico, con un enlace para capturar tu dirección.

---

## 05. Conexión con el Ecosistema Shellaquiles

La tienda no es un proyecto aislado; es el canal que financia y difunde a los demás:

* **[Pyquiles al Pastor](/blog/pyquiles-al-pastor-el-curso-de-python-con-sabor-mexicano):** Parte del material educativo de la tienda nace de este programa.
* **[Cron-Quiles](/blog/cronquiles-el-agregador-de-la-comunidad):** Agrega los meetups de Python CDMX, la comunidad que recibe el 15%.
* **[Manifiesto](/blog/manifiesto):** La tienda aplica el mismo principio: pragmatismo, transparencia y bien común.

---

## 06. Preguntas Frecuentes

> [!IMPORTANT]
> **¿Qué pasa si hay un problema con mi material digital?**  
> Tienes garantía de 7 días, y el acceso a tus descargas dura 1 año. El detalle completo está en las políticas de la tienda.

> [!IMPORTANT]
> **¿Realmente se dona a Python CDMX?**  
> Sí: el 15% de cada compra se destina a la comunidad de Python CDMX para seguir impulsando meetups gratuitos, talleres y eventos abiertos. También sumamos esfuerzos en jornadas como PyDay México.


> [!IMPORTANT]
> **¿Necesito crear una cuenta para comprar?**  
> No. Solo pedimos nombre y correo. La dirección de envío se captura después del pago, y solo si compraste algo físico.

> [!IMPORTANT]
> **¿Es seguro pagar en la tienda?**  
> El pago se realiza en Mercado Pago; la tienda no pide ni guarda datos de tarjeta. Además, el servidor recalcula el precio, el cupón y el envío en cada compra, así que lo que pagas no depende de lo que muestre tu navegador.

> [!IMPORTANT]
> **¿Cómo recibo mis productos digitales?**  
> Por correo, en cuanto se acredita el pago, con enlaces de descarga firmados. Si no los ves, revisa tu carpeta de spam.

> [!IMPORTANT]
> **Compré algo físico, ¿qué sigue?**  
> Te llega un correo con un enlace seguro para capturar tu dirección. Si no lo completas, te enviamos un recordatorio. Al registrar tu dirección recibes la confirmación del envío.

> [!IMPORTANT]
> **¿Hacen envíos a todo México?**  
> Sí. Los detalles de envío vigentes están en las políticas de la tienda.

> [!IMPORTANT]
> **¿Puedo usar un cupón?**  
> Sí, se aplica al pagar. Cuando promovemos algo en una charla o evento, el enlace puede llevar el cupón incluido.

> [!IMPORTANT]
> **¿Puedo apoyar a la comunidad sin comprar?**  
> Claro: comparte los proyectos, súmate al [Telegram](https://t.me/shellaquiles), reporta errores o envía un Pull Request en el [GitHub de la organización](https://github.com/shellaquiles).

---

```text
STATUS: 200 OK // REVISION: v1.0.0 // PAGOS: MERCADO_PAGO // SYS: TIENDA.SHELLAQUILES.ORG
```
