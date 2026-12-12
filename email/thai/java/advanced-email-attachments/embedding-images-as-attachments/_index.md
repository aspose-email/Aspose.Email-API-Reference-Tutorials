---
date: 2026-12-12
description: เรียนรู้วิธีฝังรูปภาพในอีเมลด้วย Aspose.Email for Java, ส่งอีเมล HTML
  ที่มีรูปภาพฝังอยู่, และลดขนาดไฟล์แนบของอีเมลอย่างมีประสิทธิภาพ
images:
- /java/advanced-email-attachments/embedding-images-as-attachments/og-image.png
keywords:
- how to embed images
- create email with image
- reduce email attachment size
- optimize image size email
- send html email images
lastmod: 2026-12-12
linktitle: วิธีฝังรูปภาพในอีเมลด้วย Aspose.Email for Java
og_description: เรียนรู้วิธีฝังรูปภาพในอีเมลด้วย Aspose.Email for Java, ส่งอีเมล HTML
  ที่มีรูปภาพฝังอยู่, และทำให้ขนาดไฟล์แนบอยู่ต่ำกว่า 5 MB เพื่อการส่งที่เชื่อถือได้
og_image_alt: 'Developer guide: embed images in HTML email while reducing attachment
  size with Aspose.Email for Java'
og_title: วิธีฝังรูปภาพในอีเมลด้วย Aspose.Email for Java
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
title: วิธีฝังรูปภาพในอีเมลด้วย Aspose.Email for Java
url: /th/java/advanced-email-attachments/embedding-images-as-attachments/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีฝังรูปภาพในอีเมลด้วย Aspose.Email สำหรับ Java

การฝังรูปภาพโดยตรงลงในอีเมล HTML ไม่เพียงทำให้ข้อความดูเรียบหรูเท่านั้น แต่ยัง **ลดขนาดไฟล์แนบของอีเมล** เพราะรูปภาพกลายเป็นส่วนหนึ่งของเนื้อหา MIME แทนที่จะเป็นไฟล์แยกต่างหาก ในบทแนะนำนี้คุณจะได้เรียนรู้วิธี **สร้างอีเมลพร้อมรูปภาพ**, ฝังรูปภาพด้วยการอ้างอิง CID, และนำเคล็ดลับการปฏิบัติที่ดีที่สุดไปใช้เพื่อ **ปรับขนาดรูปภาพสำหรับอีเมล** เพื่อให้ปริมาณข้อมูลสุดท้ายอยู่ต่ำกว่าขีดจำกัดกล่องจดหมายทั่วไปอย่างมาก

## คำตอบสั้น
- **คลาสใดสร้างข้อความอีเมล?** `MailMessage` – ตัวคอนเทนเนอร์หลักสำหรับหัวเรื่อง, ผู้รับและเนื้อหา.  
- **อ็อบเจ็กต์ใดทำให้คุณฝังรูปภาพในส่วน HTML ของข้อความ?** `LinkedResource` – มันห่อสตรีมรูปภาพและกำหนด Content‑ID.  
- **ฉันต้องการไลเซนส์สำหรับการใช้งานในผลิตภัณฑ์หรือไม่?** ใช่ – จำเป็นต้องมีไลเซนส์เชิงพาณิชย์ของ Aspose.Email เพื่อยกเลิกข้อจำกัดของรุ่นทดลอง.  
- **ฉันจะลดขนาดไฟล์แนบได้อย่างไร?** ปรับขนาดรูปภาพ (resize ให้ ≤600 px, บีบอัดให้ต่ำกว่า 100 KB) ก่อนเพิ่มเข้าไป.  
- **ฉันสามารถฝังหลายรูปได้หรือไม่?** แน่นอน – เพิ่ม Content‑ID ที่เป็นเอกลักษณ์สำหรับแต่ละรูปและอ้างอิงด้วย URI `cid:`.

## อะไรคือการฝังรูปภาพในอีเมล HTML?
การฝังรูปภาพหมายถึงการแทรกรูปลงในโครงสร้าง MIME ของอีเมลเพื่อให้ผู้รับเห็นรูปแบบอินไลน์ รูปภาพจะถูกอ้างอิงด้วย **Content‑ID (CID)** ซึ่งแท็ก `<img>` ของ HTML โหลดโดยตรงจากส่วนเนื้อหาของข้อความ ทำให้ไม่ต้องมีไฟล์แนบแยกและขนาดโดยรวมจะเล็กลง

## ทำไมต้องส่งอีเมล HTML พร้อมรูปภาพฝัง?
การฝังรูปภาพภายใน HTML ช่วยให้คุณออกแบบจดหมายข่าว, การประกาศสินค้า หรือทิกเก็ตสนับสนุนที่มีความหลากหลายมากขึ้น ผู้รับจะเห็นภาพทันทีโดยไม่ต้องดาวน์โหลดไฟล์แนบ ซึ่งช่วยเพิ่มอัตราการเปิดและการมีส่วนร่วมโดยรวม ลูกค้าอีเมลส่วนใหญ่รองรับรูป CID และการฝังรูปช่วยหลีกเลี่ยงขั้นตอนการดาวน์โหลดเพิ่มเติม ทำให้การแสดงผลเร็วขึ้นและใช้แบนด์วิดท์น้อยลง

## ข้อกำหนดเบื้องต้น
- **Aspose.Email for Java** – ดาวน์โหลดจากเว็บไซต์อย่างเป็นทางการ: [ดาวน์โหลด Aspose.Email Java](https://releases.aspose.com/email/java/).  
- เข้าถึงเซิร์ฟเวอร์ SMTP (Gmail, Outlook หรือรีเลย์ของคุณเอง).  
- ไฟล์รูปภาพ (JPEG, PNG หรือ GIF) ที่ต้องการฝัง.

> **เคล็ดลับระดับมืออาชีพ:** *ปรับขนาดรูปภาพสำหรับอีเมล* โดยลดความกว้างให้ ≤600 px และบีบอัดให้ ≤100 KB. วิธีนี้ช่วยลดเวลาโหลดและหลีกเลี่ยงการเกินขนาดกล่องจดหมาย

## สร้างข้อความอีเมล
`MailMessage` คืออ็อบเจ็กต์ระดับบนของ Aspose.Email ที่แทนข้อความอีเมลเดียว มันเก็บหัวเรื่อง, ผู้ส่ง, ผู้รับ, และเนื้อหา (plain‑text หรือ HTML).  

คลาส `MailMessage` เป็นโมเดลศูนย์กลางสำหรับการสร้างและส่งข้อความอีเมลใน Aspose.Email for Java.

```java
// Import necessary libraries
import com.aspose.email.*;

// Create a new email message
MailMessage message = new MailMessage();
```

## เพิ่มรูปภาพเป็นไฟล์แนบ
`LinkedResource` แทนส่วน MIME ที่สามารถฝังแบบอินไลน์ในอีเมลได้.  

คลาส `LinkedResource` ห่อสตรีม (เช่นไฟล์รูปภาพ) และทำให้สามารถแสดงแบบอินไลน์ผ่าน Content‑ID.

```java
// Specify the path to the image file
String imagePath = "path/to/your/image.jpg";

// Attach the image to the email
Attachment attachment = new Attachment(imagePath);
message.getAttachments().add(attachment);
```

## ฝังรูปภาพที่แนบใน HTML
`LinkedResource` ใช้เพื่อผูกสตรีมรูปภาพกับ Content‑ID เพื่อการแสดงผลแบบอินไลน์.  

สร้าง `LinkedResource` ที่ชี้ไปยังรูปภาพที่แนบ, กำหนด Content‑ID (เช่น `image1`), แล้วอ้างอิง ID นั้นใน HTML ด้วยสคีม `cid:`.

```java
// Create a LinkedResource for the attached image
LinkedResource linkedImage = new LinkedResource(attachment.getContentStream(), "image/jpeg");
linkedImage.setContentId("image1");

// Create an HTML body with the embedded image
String htmlBody = "<html><body><h1>Check out this image:</h1><img src='cid:image1'></body></html>";
message.setHtmlBody(htmlBody);
message.getLinkedResources().addItem(linkedImage);
```

> **ทำไมต้องใช้ `LinkedResource`?** มันบ่งบอกให้ไคลเอนต์ทราบว่ารูปภาพเป็นส่วนหนึ่งของเนื้อหาข้อความ ซึ่งจำเป็นสำหรับสถานการณ์ **send html email java** ที่ต้องการกราฟิกแบบอินไลน์.

## ส่งอีเมล
`SmtpClient` คือคลาสการส่งผ่าน SMTP ของ Aspose.Email ที่ส่ง `MailMessage` ที่สร้างขึ้นไปยังเซิร์ฟเวอร์เมลเป้าหมายอย่างปลอดภัย.  

ตั้งค่า `SmtpClient` ด้วยโฮสต์, พอร์ต, และข้อมูลรับรองของคุณ, แล้วเรียก `send` เพื่อส่งข้อความ.

```java
// Initialize the SmtpClient
SmtpClient client = new SmtpClient("smtp.example.com", 587, "your_username", "your_password");

// Send the email
client.send(message);
```

เมื่อผู้รับเปิดอีเมล, ส่วนเนื้อหา HTML จะเรนเดอร์รูปภาพแบบอินไลน์ ส่งมอบประสบการณ์ภาพที่ต่อเนื่องในขณะที่ปริมาณข้อมูลโดยรวมยังคงเล็ก

## วิธีฝังหลายรูปภาพในอีเมล?
เพิ่มแต่ละรูปเป็นไฟล์แนบแยก, สร้าง `LinkedResource` ที่แตกต่างสำหรับแต่ละรูป, และกำหนด Content‑ID ที่เป็นเอกลักษณ์เช่น `image2`, `image3` เป็นต้น. อ้างอิงพวกมันใน HTML ด้วย `src='cid:image2'`. รูปแบบนี้สามารถขยายเป็นจดหมายข่าวที่มีกราฟิกหลายสิบรูปโดยไม่ทำให้ขนาดข้อความเพิ่มขึ้นอย่างมาก

## เคล็ดลับเพื่อลดขนาดไฟล์แนบของอีเมล
- **ปรับขนาด** รูปภาพให้ตรงกับขนาดที่ต้องการ (โดยทั่วไป ≤600 px ความกว้าง).  
- **บีบอัด** ด้วยเครื่องมือเช่น ImageMagick หรือเครื่องมือบีบอัดออนไลน์เพื่อให้ไฟล์อยู่ต่ำกว่า 100 KB.  
- **เลือกฟอร์แมตที่เหมาะสม**: JPEG สำหรับภาพถ่าย, PNG สำหรับกราฟิกที่ต้องการความโปร่งใส.  
- **ลบข้อมูลเมตา EXIF** หากไม่จำเป็น.  
- **ใช้ Progressive JPEG** เพื่อให้การเรนเดอร์แบบค่อยเป็นค่อยไปเร็วขึ้นในไคลเอนต์ที่รองรับ.

## ปัญหาทั่วไปและการแก้ไขข้อผิดพลาด
| ปัญหา | สาเหตุ | วิธีแก้ |
|-------|-------|----------|
| รูปภาพไม่แสดง | Content‑ID ผิดหรือไม่มี `LinkedResource` | ตรวจสอบว่า `linkedImage.setContentId("image1")` ตรงกับ `src='cid:image1'` ใน HTML. |
| ขนาดอีเมลใหญ่ | รูปภาพไม่ได้ปรับขนาด (ความละเอียดสูง) | ปรับขนาด/บีบอัดรูปภาพก่อนแนบ; ควรให้ ≤100 KB. |
| อีเมลถูกมาร์คเป็นสแปม | ขาดหัว MIME ที่เหมาะสม | ตรวจสอบให้ `SmtpClient` ใช้ TLS/STARTTLS และตั้งค่า `From` ชัดเจน. |
| รูปภาพอินไลน์แสดงเป็นไฟล์แนบ | ไคลเอนต์ไม่รองรับ CID | ให้ URL สำรองในแท็ก `<img>` (`src='cid:image1' alt='Image'`). |

## คำถามที่พบบ่อย

**ถาม: ฉันจะฝังหลายรูปภาพในอีเมลเดียวได้อย่างไร?**  
ตอบ: ทำซ้ำขั้นตอนการแนบและ `LinkedResource` สำหรับแต่ละรูป, กำหนด Content‑ID ที่เป็นเอกลักษณ์ (เช่น `image2`, `image3`) และอ้างอิงใน HTML.

**ถาม: ฉันสามารถฝังรูปภาพในอีเมลแบบ plain‑text ได้หรือไม่?**  
ตอบ: รูปแบบ plain‑text ไม่รองรับการฝังรูปภาพ คุณสามารถใส่ URL ที่ผู้รับคลิกเพื่อดูรูปได้เท่านั้น.

**ถาม: ฟอร์แมตรูปภาพใดปลอดภัยสำหรับการฝังในอีเมล?**  
ตอบ: JPEG, PNG, และ GIF รองรับอย่างกว้างขวาง ใช้ JPEG สำหรับภาพถ่ายและ PNG สำหรับกราฟิกที่ต้องการความโปร่งใส.

**ถาม: มีวิธีควบคุมขนาดรูปภาพในอีเมลหรือไม่?**  
ตอบ: ใช่ — เพิ่มแอตทริบิวต์ `width`/`height` ในแท็ก `<img>` เช่น `<img src='cid:image1' width='400' height='300'>`.

**ถาม: มีขีดจำกัดขนาดสำหรับรูปภาพที่ฝังหรือไม่?**  
ตอบ: แม้ไม่มีขีดจำกัด SMTP ที่เข้มงวด, ผู้ให้บริการเมลส่วนใหญ่แนะนำให้ขนาดอีเมลทั้งหมดอยู่ต่ำกว่า 5 MB. การปรับขนาดรูปภาพช่วยให้คงอยู่ภายในขอบเขตนี้ได้อย่างดี.

---

**อัปเดตล่าสุด:** 2026-12-12  
**ทดสอบกับ:** Aspose.Email for Java 24.11 (รุ่นล่าสุด ณ เวลาที่เขียน)  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [การจัดการขนาดไฟล์แนบของอีเมลด้วย Aspose.Email](/email/java/advanced-email-attachments/managing-large-attachments/)
- [สร้างและส่งอีเมลพร้อมไฟล์แนบด้วย Aspose Email Java](/email/java/attachments-handling/build-send-emails-attachments-aspose-email-java/)
- [วิธีดึงไฟล์แนบจากไฟล์ msg ด้วย Aspose.Email for Java](/email/java/advanced-email-attachments/extracting-attachments-from-email-messages/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}