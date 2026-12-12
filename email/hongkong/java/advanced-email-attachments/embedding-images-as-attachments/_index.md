---
date: 2026-12-12
description: 了解如何在 Aspose.Email for Java 中於電郵嵌入圖片，發送包含嵌入圖片的 HTML 電郵，並有效減少電郵附件大小。
images:
- /java/advanced-email-attachments/embedding-images-as-attachments/og-image.png
keywords:
- how to embed images
- create email with image
- reduce email attachment size
- optimize image size email
- send html email images
lastmod: 2026-12-12
linktitle: 如何在 Aspose.Email for Java 中於電郵嵌入圖片
og_description: 了解如何在 Aspose.Email for Java 中於電郵嵌入圖片，發送包含嵌入圖片的 HTML 電郵，並將附件大小控制在 5 MB
  以下，以確保可靠投遞。
og_image_alt: 'Developer guide: embed images in HTML email while reducing attachment
  size with Aspose.Email for Java'
og_title: 如何在 Aspose.Email for Java 中於電郵嵌入圖片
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
title: 如何在 Aspose.Email for Java 中於電郵嵌入圖片
url: /zh-hant/java/advanced-email-attachments/embedding-images-as-attachments/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Aspose.Email for Java 中嵌入圖片於電郵

將圖片直接嵌入 HTML 電郵不僅能讓訊息看起來更精緻，還能 **減少電郵附件大小**，因為圖片會成為 MIME 主體的一部份，而不是獨立檔案。在本教學中，你將學習如何 **建立含圖片的電郵**、使用 CID 參考嵌入圖片，並套用最佳實踐技巧來 **優化電郵圖片**，使最終負載遠低於一般信箱限制。

## 快速答案
- **哪個類別建立電郵訊息？** `MailMessage` – 用於儲存主旨、收件者與內容的核心容器。  
- **哪個物件允許在 HTML 內文中嵌入圖片？** `LinkedResource` – 它封裝圖片串流並指派 Content‑ID。  
- **正式環境是否需要授權？** 是 – 必須購買商業版 Aspose.Email 授權才能移除評估限制。  
- **如何減少附件大小？** 在加入之前先優化圖片（調整大小至 ≤600 px，壓縮至 <100 KB）。  
- **可以嵌入多張圖片嗎？** 當然可以 – 為每張圖片新增唯一的 Content‑ID，並以 `cid:` URI 參考。

## 什麼是嵌入圖片的 HTML 電郵？
嵌入圖片是指將圖片插入電郵的 MIME 結構，使收件者能直接在內文中看到。圖片會以 **Content‑ID (CID)** 方式被引用，HTML 的 `<img>` 標籤會直接從訊息本體載入，省去獨立附件，並降低整體大小。

## 為何要以嵌入圖片的 HTML 電郵發送？
在 HTML 中嵌入圖片可讓你設計更豐富的電子報、產品公告或支援工單。收件者能即時看到視覺內容，無需下載附件，從而提升開啟率與整體互動。大多數電郵客戶端支援 CID 圖片，嵌入方式可避免額外下載步驟，提升渲染速度並降低頻寬使用。

## 前置條件
- **Aspose.Email for Java** – 從官方網站下載：[Aspose.Email Java 下載](https://releases.aspose.com/email/java/)。  
- 具備 SMTP 伺服器存取權（Gmail、Outlook 或自行架設的中繼）。  
- 一個欲嵌入的圖片檔案（JPEG、PNG 或 GIF）。

> **專業提示：** *優化電郵圖片大小*，將寬度調整至 ≤600 px 並壓縮至 ≤100 KB。這可減少載入時間，避免觸及信箱大小限制。

## 建立電郵訊息
`MailMessage` 是 Aspose.Email 的最高層物件，代表單一電郵。它保存主旨、寄件者、收件者與內容（純文字或 HTML）。  

`MailMessage` 類別是於 Aspose.Email for Java 中建構與傳送電郵訊息的核心模型。

```java
// Import necessary libraries
import com.aspose.email.*;

// Create a new email message
MailMessage message = new MailMessage();
```

## 將圖片作為附件加入
`LinkedResource` 代表可在電郵中內嵌的 MIME 部分。  

`LinkedResource` 類別封裝一個串流（例如圖片檔案），並透過 Content‑ID 讓其可於內文中顯示。

```java
// Specify the path to the image file
String imagePath = "path/to/your/image.jpg";

// Attach the image to the email
Attachment attachment = new Attachment(imagePath);
message.getAttachments().add(attachment);
```

## 在 HTML 中嵌入已附加的圖片
`LinkedResource` 用於將圖片串流綁定至 Content‑ID，以供內嵌顯示。  

建立指向已附加圖片的 `LinkedResource`，指定一個 Content‑ID（例如 `image1`），並在 HTML 中以 `cid:` URI 方案引用該 ID。

```java
// Create a LinkedResource for the attached image
LinkedResource linkedImage = new LinkedResource(attachment.getContentStream(), "image/jpeg");
linkedImage.setContentId("image1");

// Create an HTML body with the embedded image
String htmlBody = "<html><body><h1>Check out this image:</h1><img src='cid:image1'></body></html>";
message.setHtmlBody(htmlBody);
message.getLinkedResources().addItem(linkedImage);
```

> **為何使用 `LinkedResource`？** 它向客戶端表明圖片是訊息本體的一部份，對於需要內嵌圖形的 **send html email java** 情境至關重要。

## 傳送電郵
`SmtpClient` 是 Aspose.Email 的 SMTP 傳輸類別，可安全地將組成好的 `MailMessage` 發送至目標郵件伺服器。  

設定 `SmtpClient` 的伺服器主機、埠號與認證資訊，然後呼叫 `send` 來發送訊息。

```java
// Initialize the SmtpClient
SmtpClient client = new SmtpClient("smtp.example.com", 587, "your_username", "your_password");

// Send the email
client.send(message);
```

當收件者開啟電郵時，HTML 內文會內嵌顯示圖片，提供流暢的視覺體驗，同時保持整體負載較小。

## 如何在電郵中嵌入多張圖片？
將每張圖片作為獨立附件加入，為每張建立不同的 `LinkedResource`，並指派唯一的 Content‑ID（如 `image2`、`image3` 等）。在 HTML 中以 `src='cid:image2'` 方式引用。此模式可支援包含數十張圖形的電子報，而不會膨脹訊息大小。

## 減少電郵附件大小的技巧
- **調整尺寸**：將圖片調整至所需的精確尺寸（通常寬度 ≤600 px）。  
- **壓縮**：使用 ImageMagick 或線上壓縮工具，使檔案保持在 100 KB 以下。  
- **選擇適當格式**：照片使用 JPEG，帶透明度的圖形使用 PNG。  
- **移除 EXIF 中繼資料**（若不需要）。  
- **使用漸進式 JPEG**，在支援的客戶端中可加快漸進式渲染。

## 常見問題與故障排除
| 問題 | 原因 | 解決方案 |
|------|------|----------|
| 圖片未顯示 | Content‑ID 錯誤或缺少 `LinkedResource` | 確認 `linkedImage.setContentId("image1")` 與 HTML 中的 `src='cid:image1'` 相符。 |
| 電郵大小過大 | 圖片未優化（高解析度） | 在附加前調整尺寸/壓縮圖片；目標 ≤100 KB。 |
| 電郵被標記為垃圾郵件 | 缺少正確的 MIME 標頭 | 確保 `SmtpClient` 使用 TLS/STARTTLS，並設定清晰的 `From` 地址。 |
| 內嵌圖片顯示為附件 | 客戶端不支援 CID | 在 `<img>` 標籤提供備用 URL（`src='cid:image1' alt='Image'`）。 |

## 常見問答

**Q: 如何在單一電郵中嵌入多張圖片？**  
A: 為每張圖片重複附件與 `LinkedResource` 的步驟，指派唯一的 Content‑ID（例如 `image2`、`image3`），並在 HTML 中引用。

**Q: 能在純文字電郵中嵌入圖片嗎？**  
A: 純文字格式不支援嵌入圖片。只能加入收件者可點擊的 URL 以線上檢視圖片。

**Q: 哪些圖片格式適合用於電郵嵌入？**  
A: JPEG、PNG 與 GIF 均被廣泛支援。照片使用 JPEG，帶透明度的圖形使用 PNG。

**Q: 有方法控制電郵中圖片的尺寸嗎？**  
A: 有——在 `<img>` 標籤加入 `width`/`height` 屬性，例如 `<img src='cid:image1' width='400' height='300'>`。

**Q: 嵌入圖片有大小限制嗎？**  
A: 雖然 SMTP 本身沒有嚴格限制，但大多數郵件服務提供者建議總電郵大小保持在 5 MB 以下。優化圖片大小有助於遠低於此上限。

**最後更新：** 2026-12-12  
**測試環境：** Aspose.Email for Java 24.11（撰寫時的最新版本）  
**作者：** Aspose

## 相關教學

- [使用 Aspose.Email 管理電郵附件大小限制](/email/java/advanced-email-attachments/managing-large-attachments/)
- [建立與傳送電郵附件（Aspose Email Java）](/email/java/attachments-handling/build-send-emails-attachments-aspose-email-java/)
- [如何使用 Aspose.Email for Java 從 msg 檔案提取附件](/email/java/advanced-email-attachments/extracting-attachments-from-email-messages/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}