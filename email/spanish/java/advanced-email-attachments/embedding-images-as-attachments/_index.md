---
date: 2026-12-12
description: Aprenda cómo incrustar imágenes en correos electrónicos con Aspose.Email
  for Java, enviar correos electrónicos HTML con imágenes incrustadas y reducir eficientemente
  el tamaño de los archivos adjuntos.
images:
- /java/advanced-email-attachments/embedding-images-as-attachments/og-image.png
keywords:
- how to embed images
- create email with image
- reduce email attachment size
- optimize image size email
- send html email images
lastmod: 2026-12-12
linktitle: Cómo incrustar imágenes en correos electrónicos con Aspose.Email for Java
og_description: Aprenda cómo incrustar imágenes en correos electrónicos con Aspose.Email
  for Java, enviar correos electrónicos HTML con imágenes incrustadas y mantener el
  tamaño del adjunto por debajo de 5 MB para una entrega fiable.
og_image_alt: 'Developer guide: embed images in HTML email while reducing attachment
  size with Aspose.Email for Java'
og_title: Cómo incrustar imágenes en correos electrónicos con Aspose.Email for Java
schemas:
- author: Aspose
  dateModified: '2026-12-12'
  description: Learn how to embed images in HTML email using Aspose.Email for Java,
    send HTML email with embedded images, and reduce email attachment size.
  headline: Reduce email attachment size with Aspose.Email for Java
  type: TechArticle
- questions:
  - answer: Repeat the attachment and `LinkedResource` steps for each image, assigning
      a unique Content‑ID (e.g., `image2`, `image3`) and referencing them in the HTML.
    question: How can I embed multiple images in a single email?
  - answer: Plain‑text format does not support embedded images. You can only include
      URLs that recipients can click to view the image online.
    question: Can I embed images in plain‑text emails?
  - answer: JPEG, PNG, and GIF are widely supported. Use JPEG for photographs and
      PNG for graphics with transparency.
    question: What image formats are safe for email embedding?
  - answer: Yes—add `width`/`height` attributes to the `<img>` tag, e.g., `<img src='cid:image1'
      width='400' height='300'>`.
    question: Is there a way to control image dimensions in the email?
  - answer: While there’s no strict SMTP limit, most mail providers recommend keeping
      total email size under 5 MB. Optimizing image size helps stay well within this
      limit.
    question: Are there size limits for embedded images?
  type: FAQPage
second_title: Aspose.Email Java Email Management API
tags:
- email attachment size
- Aspose.Email
- Java email API
- embed images email
- HTML email
title: Cómo incrustar imágenes en correos electrónicos con Aspose.Email for Java
url: /es/java/advanced-email-attachments/embedding-images-as-attachments/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo incrustar imágenes en correos electrónicos con Aspose.Email para Java

Incrustar imágenes directamente en un correo electrónico HTML no solo hace que el mensaje se vea pulido, también **reduce el tamaño del archivo adjunto del correo** porque la imagen pasa a ser parte del cuerpo MIME en lugar de un archivo separado. En este tutorial aprenderá cómo **crear un correo con imagen**, incrustar la imagen usando una referencia CID y aplicar consejos de mejores prácticas para **optimizar la imagen para el correo** de modo que la carga final se mantenga muy por debajo de los límites típicos de los buzones.

## Respuestas rápidas
- **¿Qué clase crea el mensaje de correo?** `MailMessage` – el contenedor principal para el asunto, los destinatarios y el cuerpo.  
- **¿Qué objeto le permite incrustar una imagen en el cuerpo HTML?** `LinkedResource` – envuelve el flujo de la imagen y asigna un Content‑ID.  
- **¿Necesito una licencia para uso en producción?** Sí – se requiere una licencia comercial de Aspose.Email para eliminar los límites de evaluación.  
- **¿Cómo puedo reducir el tamaño del adjunto?** Optimice la imagen (redimensionar a ≤600 px, comprimir por debajo de 100 KB) antes de añadirla.  
- **¿Puedo incrustar varias imágenes?** Absolutamente – añada un Content‑ID único para cada imagen y haga referencia a ellas con URIs `cid:`.

## ¿Qué es incrustar imagen en correo HTML?
Incrustar una imagen significa insertar la foto en la estructura MIME del correo para que el destinatario la vea en línea. La imagen se referencia mediante un **Content‑ID (CID)**, que la etiqueta HTML `<img>` carga directamente desde el cuerpo del mensaje, eliminando archivos adjuntos separados y manteniendo el tamaño total más pequeño.

## ¿Por qué enviar correo HTML con imagen incrustada?
Incrustar imágenes dentro del HTML le permite diseñar boletines, anuncios de productos o tickets de soporte más ricos. Los destinatarios ven el elemento visual al instante, sin necesidad de descargar un adjunto, lo que mejora las tasas de apertura y el compromiso general. La mayoría de los clientes de correo admiten imágenes CID, y la incrustación evita pasos de descarga adicionales, lo que conduce a una renderización más rápida y un menor uso de ancho de banda.

## Requisitos previos
- **Aspose.Email for Java** – descargue del sitio oficial: [Descarga de Aspose.Email Java](https://releases.aspose.com/email/java/).  
- Acceso a un servidor SMTP (Gmail, Outlook o su propio relé).  
- Un archivo de imagen (JPEG, PNG o GIF) que desea incrustar.

> **Consejo profesional:** *Optimice el tamaño de la imagen para el correo* redimensionándola a un ancho ≤600 px y comprimiéndola a ≤100 KB. Esto reduce el tiempo de carga y evita superar los límites de tamaño del buzón.

## Creación de un mensaje de correo
`MailMessage` es el objeto de nivel superior de Aspose.Email que representa un solo correo. Contiene el asunto, el remitente, los destinatarios y el cuerpo (texto plano o HTML).  

La clase `MailMessage` es el modelo central para crear y enviar mensajes de correo en Aspose.Email para Java.

```java
// Import necessary libraries
import com.aspose.email.*;

// Create a new email message
MailMessage message = new MailMessage();
```

## Añadir imagen como adjunto
`LinkedResource` representa una parte MIME que puede incrustarse en línea en un correo.  

La clase `LinkedResource` envuelve un flujo (como un archivo de imagen) y lo hace disponible para su visualización en línea mediante un Content‑ID.

```java
// Specify the path to the image file
String imagePath = "path/to/your/image.jpg";

// Attach the image to the email
Attachment attachment = new Attachment(imagePath);
message.getAttachments().add(attachment);
```

## Incrustar la imagen adjunta en HTML
`LinkedResource` se usa para vincular un flujo de imagen a un Content‑ID para su visualización en línea.  

Cree un `LinkedResource` que apunte a la imagen adjunta, asigne un Content‑ID (p. ej., `image1`) y haga referencia a ese ID en el HTML usando el esquema URI `cid:`.

```java
// Create a LinkedResource for the attached image
LinkedResource linkedImage = new LinkedResource(attachment.getContentStream(), "image/jpeg");
linkedImage.setContentId("image1");

// Create an HTML body with the embedded image
String htmlBody = "<html><body><h1>Check out this image:</h1><img src='cid:image1'></body></html>";
message.setHtmlBody(htmlBody);
message.getLinkedResources().addItem(linkedImage);
```

> **¿Por qué usar `LinkedResource`?** Señala al cliente que la imagen forma parte del cuerpo del mensaje, lo cual es esencial para escenarios de **send html email java** que requieren gráficos en línea.

## Envío del correo
`SmtpClient` es la clase de transporte SMTP de Aspose.Email que envía de forma segura el `MailMessage` compuesto al servidor de correo objetivo.  

Configure `SmtpClient` con el host, puerto y credenciales de su servidor, luego llame a `send` para despachar el mensaje.

```java
// Initialize the SmtpClient
SmtpClient client = new SmtpClient("smtp.example.com", 587, "your_username", "your_password");

// Send the email
client.send(message);
```

Cuando el destinatario abre el correo, el cuerpo HTML muestra la imagen en línea, ofreciendo una experiencia visual fluida mientras mantiene la carga total pequeña.

## ¿Cómo incrustar varias imágenes en el correo?
Añada cada imagen como un adjunto separado, cree un `LinkedResource` distinto para cada una y asigne un Content‑ID único como `image2`, `image3`, etc. Hágales referencia en el HTML con `src='cid:image2'`. Este patrón escala a boletines con decenas de gráficos sin inflar el tamaño del mensaje.

## Consejos para reducir el tamaño del adjunto del correo
- **Redimensionar** la imagen a las dimensiones exactas necesarias (normalmente ancho ≤600 px).  
- **Comprimir** usando herramientas como ImageMagick o compresores en línea para mantener el archivo por debajo de 100 KB.  
- **Elegir el formato adecuado**: JPEG para fotos, PNG para gráficos con transparencia.  
- **Eliminar los metadatos EXIF** si no son necesarios.  
- **Usar JPEG progresivo** para una renderización progresiva más rápida en clientes compatibles.

## Problemas comunes y solución de problemas
| Problema | Causa | Solución |
|----------|-------|----------|
| Imagen no mostrada | Content‑ID incorrecto o falta `LinkedResource` | Verifique que `linkedImage.setContentId("image1")` coincida con el `src='cid:image1'` en HTML. |
| Tamaño grande del correo | Imagen no optimizada (alta resolución) | Redimensione/comprima la imagen antes de adjuntarla; apunte a ≤100 KB. |
| Correo marcado como spam | Faltan encabezados MIME adecuados | Asegúrese de que `SmtpClient` use TLS/STARTTLS y establezca una dirección `From` clara. |
| La imagen en línea aparece como adjunto | El cliente no admite CID | Proporcione una URL alternativa en la etiqueta `<img>` (`src='cid:image1' alt='Image'`). |

## Preguntas frecuentes

**Q: ¿Cómo puedo incrustar varias imágenes en un solo correo?**  
A: Repita los pasos de adjuntar y `LinkedResource` para cada imagen, asignando un Content‑ID único (p. ej., `image2`, `image3`) y haciéndoles referencia en el HTML.

**Q: ¿Puedo incrustar imágenes en correos de texto plano?**  
A: El formato de texto plano no admite imágenes incrustadas. Sólo puede incluir URLs que los destinatarios puedan abrir para ver la imagen en línea.

**Q: ¿Qué formatos de imagen son seguros para incrustar en correos?**  
A: JPEG, PNG y GIF son ampliamente compatibles. Use JPEG para fotografías y PNG para gráficos con transparencia.

**Q: ¿Hay una forma de controlar las dimensiones de la imagen en el correo?**  
A: Sí—añada atributos `width`/`height` a la etiqueta `<img>`, p. ej., `<img src='cid:image1' width='400' height='300'>`.

**Q: ¿Existen límites de tamaño para las imágenes incrustadas?**  
A: Aunque no hay un límite estricto de SMTP, la mayoría de los proveedores de correo recomiendan mantener el tamaño total del correo por debajo de 5 MB. Optimizar el tamaño de la imagen ayuda a mantenerse bien dentro de este límite.

---

**Última actualización:** 2026-12-12  
**Probado con:** Aspose.Email for Java 24.11 (última versión al momento de escribir)  
**Autor:** Aspose

## Tutoriales relacionados

- [Gestión del límite de tamaño de adjuntos de correo con Aspose.Email](/email/java/advanced-email-attachments/managing-large-attachments/)
- [Construir envío de correos con adjuntos Aspose Email Java](/email/java/attachments-handling/build-send-emails-attachments-aspose-email-java/)
- [Cómo extraer adjuntos de archivos msg usando Aspose.Email para Java](/email/java/advanced-email-attachments/extracting-attachments-from-email-messages/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}