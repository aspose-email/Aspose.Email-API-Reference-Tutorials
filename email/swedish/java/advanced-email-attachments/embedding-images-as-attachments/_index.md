---
date: 2026-12-12
description: Lär dig hur du bäddar in bilder i e‑post med Aspose.Email for Java, skickar
  HTML‑e‑post med inbäddade bilder och minskar e‑postbilagans storlek effektivt.
images:
- /java/advanced-email-attachments/embedding-images-as-attachments/og-image.png
keywords:
- how to embed images
- create email with image
- reduce email attachment size
- optimize image size email
- send html email images
lastmod: 2026-12-12
linktitle: Så bäddar du in bilder i e‑post med Aspose.Email for Java
og_description: Lär dig hur du bäddar in bilder i e‑post med Aspose.Email for Java,
  skickar HTML‑e‑post med inbäddade bilder och håller bilagans storlek under 5 MB
  för pålitlig leverans.
og_image_alt: 'Developer guide: embed images in HTML email while reducing attachment
  size with Aspose.Email for Java'
og_title: Så bäddar du in bilder i e‑post med Aspose.Email for Java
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
title: Så bäddar du in bilder i e‑post med Aspose.Email for Java
url: /sv/java/advanced-email-attachments/embedding-images-as-attachments/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man bäddar in bilder i e‑post med Aspose.Email för Java

Att bädda in bilder direkt i ett HTML‑mail gör inte bara meddelandet snyggt, det **minskar också storleken på e‑postbilagor** eftersom bilden blir en del av MIME‑kroppen snarare än en separat fil. I den här handledningen kommer du att lära dig hur du **skapar e‑post med bild**, bäddar in bilden med en CID‑referens och tillämpar bästa praxis‑tips för att **optimera bild för e‑post** så att den slutliga nyttolasten hålls väl under vanliga brevlådestak.

## Snabba svar
- **Vilken klass skapar e‑postmeddelandet?** `MailMessage` – den centrala behållaren för ämne, mottagare och kropp.  
- **Vilket objekt låter dig bädda in en bild i HTML‑kroppen?** `LinkedResource` – den omsluter bildströmmen och tilldelar ett Content‑ID.  
- **Behöver jag en licens för produktionsanvändning?** Ja – en kommersiell Aspose.Email‑licens krävs för att ta bort utvärderingsbegränsningar.  
- **Hur kan jag minska bilagans storlek?** Optimera bilden (ändra storlek till ≤600 px, komprimera under 100 KB) innan du lägger till den.  
- **Kan jag bädda in flera bilder?** Absolut – lägg till ett unikt Content‑ID för varje bild och referera dem med `cid:`‑URI:er.

## Vad är inbäddad bild‑HTML‑e‑post?
Att bädda in en bild innebär att infoga bilden i e‑postens MIME‑struktur så att mottagaren ser den inline. Bilden refereras med ett **Content‑ID (CID)**, som HTML‑taggen `<img>` laddar direkt från meddelandekroppen, vilket eliminerar separata bilagor och håller den totala storleken mindre.

## Varför skicka HTML‑e‑post med inbäddad bild?
Att bädda in bilder i HTML låter dig skapa rikare nyhetsbrev, produktmeddelanden eller supportärenden. Mottagarna ser bilden omedelbart utan att behöva ladda ner en bilaga, vilket förbättrar öppningsfrekvensen och engagemanget. De flesta e‑postklienter stödjer CID‑bilder, och inbäddning undviker extra nedladdningssteg, vilket ger snabbare rendering och lägre bandbreddsanvändning.

## Förutsättningar
- **Aspose.Email for Java** – ladda ner från den officiella webbplatsen: [Aspose.Email Java nedladdning](https://releases.aspose.com/email/java/).  
- Tillgång till en SMTP‑server (Gmail, Outlook eller din egen relay).  
- En bildfil (JPEG, PNG eller GIF) som du vill bädda in.

> **Proffstips:** *Optimera bildstorleken för e‑post* genom att ändra bredden till ≤600 px och komprimera till ≤100 KB. Detta minskar laddningstiden och undviker att nå brevlådestak.

## Skapa ett e‑postmeddelande
`MailMessage` är Aspose.Email:s objekt på högsta nivå som representerar ett enskilt e‑postmeddelande. Det innehåller ämnet, avsändaren, mottagarna och kroppen (vanlig text eller HTML).  

`MailMessage`‑klassen är den centrala modellen för att bygga och skicka e‑postmeddelanden i Aspose.Email för Java.

```java
// Import necessary libraries
import com.aspose.email.*;

// Create a new email message
MailMessage message = new MailMessage();
```

## Lägga till bild som bilaga
`LinkedResource` representerar en MIME‑del som kan bäddas in inline i ett e‑postmeddelande.  

`LinkedResource`‑klassen omsluter en ström (t.ex. en bildfil) och gör den tillgänglig för inline‑visning via ett Content‑ID.

```java
// Specify the path to the image file
String imagePath = "path/to/your/image.jpg";

// Attach the image to the email
Attachment attachment = new Attachment(imagePath);
message.getAttachments().add(attachment);
```

## Bädda in den bifogade bilden i HTML
`LinkedResource` används för att binda en bildström till ett Content‑ID för inline‑visning.  

Skapa ett `LinkedResource` som pekar på den bifogade bilden, tilldela ett Content‑ID (t.ex. `image1`) och referera till det ID:t i HTML med `cid:`‑URI‑schemat.

```java
// Create a LinkedResource for the attached image
LinkedResource linkedImage = new LinkedResource(attachment.getContentStream(), "image/jpeg");
linkedImage.setContentId("image1");

// Create an HTML body with the embedded image
String htmlBody = "<html><body><h1>Check out this image:</h1><img src='cid:image1'></body></html>";
message.setHtmlBody(htmlBody);
message.getLinkedResources().addItem(linkedImage);
```

> **Varför använda `LinkedResource`?** Det signalerar till klienten att bilden är en del av meddelandekroppen, vilket är avgörande för **send html email java**‑scenarier som kräver inline‑grafik.

## Skicka e‑postmeddelandet
`SmtpClient` är Aspose.Email:s SMTP‑transportklass som säkert skickar det skapade `MailMessage` till mål‑mailservern.  

Konfigurera `SmtpClient` med din servervärd, port och autentiseringsuppgifter, och anropa sedan `send` för att skicka meddelandet.

```java
// Initialize the SmtpClient
SmtpClient client = new SmtpClient("smtp.example.com", 587, "your_username", "your_password");

// Send the email
client.send(message);
```

När mottagaren öppnar e‑posten renderar HTML‑kroppen bilden inline, vilket ger en sömlös visuell upplevelse samtidigt som den totala nyttolasten hålls liten.

## Hur bäddar man in flera bilder i e‑post?
Lägg till varje bild som en separat bilaga, skapa en egen `LinkedResource` för varje och tilldela ett unikt Content‑ID såsom `image2`, `image3` osv. Referera dem i HTML med `src='cid:image2'`. Detta mönster skalar till nyhetsbrev med dussintals grafik utan att öka meddelandestorleken.

## Tips för att minska e‑postbilagans storlek
- **Ändra storlek** på bilden till exakt de dimensioner som behövs (vanligtvis ≤600 px bredd).  
- **Komprimera** med verktyg som ImageMagick eller online‑komprimerare för att hålla filen under 100 KB.  
- **Välj rätt format**: JPEG för foton, PNG för grafik med transparens.  
- **Ta bort EXIF‑metadata** om den inte behövs.  
- **Använd progressiv JPEG** för snabbare progressiv rendering i stödjande klienter.

## Vanliga problem & felsökning
| Problem | Orsak | Lösning |
|-------|-------|----------|
| Bild visas inte | Fel Content‑ID eller saknad `LinkedResource` | Verifiera att `linkedImage.setContentId("image1")` matchar `src='cid:image1'` i HTML. |
| Stor e‑poststorlek | Ooptimerad bild (hög upplösning) | Ändra storlek/komprimera bilden innan den bifogas; sikta på ≤100 KB. |
| E‑post markerad som skräppost | Saknar korrekta MIME‑rubriker | Se till att `SmtpClient` använder TLS/STARTTLS och ange en tydlig `From`‑adress. |
| Inline‑bild visas som bilaga | Klienten stöder inte CID | Tillhandahåll en reserv‑URL i `<img>`‑taggen (`src='cid:image1' alt='Image'`). |

## Vanliga frågor

**Fråga:** Hur kan jag bädda in flera bilder i ett enda e‑postmeddelande?  
**Svar:** Upprepa bilage‑ och `LinkedResource`‑stegen för varje bild, tilldela ett unikt Content‑ID (t.ex. `image2`, `image3`) och referera dem i HTML.

**Fråga:** Kan jag bädda in bilder i e‑postmeddelanden i ren text?  
**Svar:** Ren‑textformat stödjer inte inbäddade bilder. Du kan bara inkludera URL‑er som mottagarna kan klicka på för att se bilden online.

**Fråga:** Vilka bildformat är säkra för e‑postinbäddning?  
**Svar:** JPEG, PNG och GIF stöds brett. Använd JPEG för fotografier och PNG för grafik med transparens.

**Fråga:** Finns det ett sätt att kontrollera bildens dimensioner i e‑posten?  
**Svar:** Ja—lägg till `width`/`height`‑attribut i `<img>`‑taggen, t.ex. `<img src='cid:image1' width='400' height='300'>`.

**Fråga:** Finns det storleksgränser för inbäddade bilder?  
**Svar:** Även om det inte finns någon strikt SMTP‑gräns rekommenderar de flesta e‑postleverantörer att hålla den totala e‑poststorleken under 5 MB. Att optimera bildstorleken hjälper dig att hålla dig väl inom denna gräns.

---

**Senast uppdaterad:** 2026-12-12  
**Testat med:** Aspose.Email for Java 24.11 (senaste vid skrivtillfället)  
**Författare:** Aspose

## Relaterade handledningar

- [Hantera storleksgräns för e‑postbilagor med Aspose.Email](/email/java/advanced-email-attachments/managing-large-attachments/)
- [Bygg och skicka e‑postbilagor med Aspose Email Java](/email/java/attachments-handling/build-send-emails-attachments-aspose-email-java/)
- [Hur man extraherar bilagor från msg‑filer med Aspose.Email för Java](/email/java/advanced-email-attachments/extracting-attachments-from-email-messages/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}