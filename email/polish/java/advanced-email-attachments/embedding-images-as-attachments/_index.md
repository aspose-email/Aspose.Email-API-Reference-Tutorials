---
date: 2026-12-12
description: Dowiedz się, jak osadzać obrazy w e‑mailu przy użyciu Aspose.Email for
  Java, wysyłać e‑mail w formacie HTML z osadzonymi obrazami oraz efektywnie zmniejszać
  rozmiar załącznika e‑mail.
images:
- /java/advanced-email-attachments/embedding-images-as-attachments/og-image.png
keywords:
- how to embed images
- create email with image
- reduce email attachment size
- optimize image size email
- send html email images
lastmod: 2026-12-12
linktitle: Jak osadzać obrazy w e‑mailu przy użyciu Aspose.Email for Java
og_description: Dowiedz się, jak osadzać obrazy w e‑mailu przy użyciu Aspose.Email
  for Java, wysyłać e‑mail w formacie HTML z osadzonymi obrazami oraz utrzymywać rozmiar
  załącznika poniżej 5 MB, aby zapewnić niezawodną dostawę.
og_image_alt: 'Developer guide: embed images in HTML email while reducing attachment
  size with Aspose.Email for Java'
og_title: Jak osadzać obrazy w e‑mailu przy użyciu Aspose.Email for Java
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
title: Jak osadzać obrazy w e‑mailu przy użyciu Aspose.Email for Java
url: /pl/java/advanced-email-attachments/embedding-images-as-attachments/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak osadzić obrazy w wiadomości e‑mail przy użyciu Aspose.Email dla Javy

Osadzanie obrazów bezpośrednio w wiadomości e‑mail w formacie HTML nie tylko sprawia, że wiadomość wygląda elegancko, ale także **redukuje rozmiar załącznika e‑mail** ponieważ obraz staje się częścią ciała MIME, a nie oddzielnym plikiem. W tym samouczku dowiesz się, jak **utworzyć e‑mail z obrazem**, osadzić obraz przy użyciu odwołania CID oraz zastosować najlepsze praktyki, aby **zoptymalizować obraz pod e‑mail**, tak aby ostateczna ładowność była znacznie poniżej typowych limitów skrzynki pocztowej.

## Szybkie odpowiedzi
- **Jaka klasa tworzy wiadomość e‑mail?** `MailMessage` – podstawowy kontener dla tematu, odbiorców i treści.  
- **Który obiekt pozwala osadzić obraz w treści HTML?** `LinkedResource` – otacza strumień obrazu i przypisuje Content‑ID.  
- **Czy potrzebna jest licencja do użytku produkcyjnego?** Tak – wymagana jest komercyjna licencja Aspose.Email, aby usunąć ograniczenia wersji próbnej.  
- **Jak mogę zmniejszyć rozmiar załącznika?** Zoptymalizuj obraz (zmień rozmiar do ≤600 px, skompresuj poniżej 100 KB) przed dodaniem.  
- **Czy mogę osadzić kilka obrazów?** Oczywiście – dodaj unikalny Content‑ID dla każdego obrazu i odwołuj się do nich przy użyciu URI `cid:`.

## Co to jest osadzony obraz w wiadomości HTML?
Osadzenie obrazu oznacza wstawienie go do struktury MIME wiadomości e‑mail, tak aby odbiorca widział go w treści. Obraz jest odwoływany za pomocą **Content‑ID (CID)**, które znacznik HTML `<img>` ładuje bezpośrednio z ciała wiadomości, eliminując oddzielne załączniki i zmniejszając ogólny rozmiar.

## Dlaczego wysyłać wiadomość HTML z osadzonym obrazem?
Osadzanie obrazów w HTML pozwala tworzyć bogatsze newslettery, ogłoszenia produktowe lub zgłoszenia wsparcia. Odbiorcy widzą grafikę od razu, bez konieczności pobierania załącznika, co zwiększa wskaźniki otwarć i ogólne zaangażowanie. Większość klientów poczty obsługuje obrazy CID, a osadzanie eliminuje dodatkowe kroki pobierania, co prowadzi do szybszego renderowania i mniejszego zużycia pasma.

## Wymagania wstępne
- **Aspose.Email for Java** – pobierz z oficjalnej strony: [Aspose.Email Java download](https://releases.aspose.com/email/java/).  
- Dostęp do serwera SMTP (Gmail, Outlook lub własny serwer przekaźnikowy).  
- Plik obrazu (JPEG, PNG lub GIF), który chcesz osadzić.

> **Wskazówka:** *Optymalizuj rozmiar obrazu pod e‑mail* zmieniając szerokość na ≤600 px i kompresując do ≤100 KB. To skraca czas ładowania i zapobiega przekroczeniu limitów rozmiaru skrzynki pocztowej.

## Tworzenie wiadomości e‑mail
`MailMessage` jest obiektem najwyższego poziomu w Aspose.Email, który reprezentuje pojedynczą wiadomość e‑mail. Przechowuje temat, nadawcę, odbiorców oraz treść (tekst prosty lub HTML).  
Klasa `MailMessage` jest centralnym modelem do budowania i wysyłania wiadomości e‑mail w Aspose.Email dla Javy.

```java
// Import necessary libraries
import com.aspose.email.*;

// Create a new email message
MailMessage message = new MailMessage();
```

## Dodawanie obrazu jako załącznika
`LinkedResource` reprezentuje część MIME, którą można osadzić w treści e‑mail.  
Klasa `LinkedResource` otacza strumień (np. plik obrazu) i udostępnia go do wyświetlenia inline za pomocą Content‑ID.

```java
// Specify the path to the image file
String imagePath = "path/to/your/image.jpg";

// Attach the image to the email
Attachment attachment = new Attachment(imagePath);
message.getAttachments().add(attachment);
```

## Osadzanie załączonego obrazu w HTML
`LinkedResource` jest używany do powiązania strumienia obrazu z Content‑ID w celu wyświetlenia inline.  
Utwórz `LinkedResource`, który wskazuje na załączony obraz, przypisz Content‑ID (np. `image1`) i odwołaj się do tego ID w HTML przy użyciu schematu URI `cid:`.

```java
// Create a LinkedResource for the attached image
LinkedResource linkedImage = new LinkedResource(attachment.getContentStream(), "image/jpeg");
linkedImage.setContentId("image1");

// Create an HTML body with the embedded image
String htmlBody = "<html><body><h1>Check out this image:</h1><img src='cid:image1'></body></html>";
message.setHtmlBody(htmlBody);
message.getLinkedResources().addItem(linkedImage);
```

> **Dlaczego używać `LinkedResource`?** Sygnał dla klienta, że obraz jest częścią ciała wiadomości, co jest niezbędne w scenariuszach **send html email java**, które wymagają grafik inline.

## Wysyłanie wiadomości e‑mail
`SmtpClient` jest klasą transportową SMTP w Aspose.Email, która bezpiecznie wysyła skonstruowany `MailMessage` do docelowego serwera pocztowego.  
Skonfiguruj `SmtpClient` podając host serwera, port i dane uwierzytelniające, a następnie wywołaj `send`, aby wysłać wiadomość.

```java
// Initialize the SmtpClient
SmtpClient client = new SmtpClient("smtp.example.com", 587, "your_username", "your_password");

// Send the email
client.send(message);
```

Gdy odbiorca otworzy wiadomość, treść HTML wyświetli obraz inline, zapewniając płynne wrażenia wizualne przy jednoczesnym utrzymaniu małej ładowności.

## Jak osadzić wiele obrazów w e‑mailu?
Dodaj każdy obraz jako oddzielny załącznik, utwórz odrębny `LinkedResource` dla każdego i przypisz unikalny Content‑ID, np. `image2`, `image3` itd. Odwołuj się do nich w HTML za pomocą `src='cid:image2'`. Ten schemat skaluje się do newsletterów z dziesiątkami grafik bez zwiększania rozmiaru wiadomości.

## Wskazówki, jak zmniejszyć rozmiar załącznika e‑mail
- **Zmień rozmiar** obrazu do dokładnych wymiarów (zwykle ≤600 px szerokości).  
- **Kompresuj** przy użyciu narzędzi takich jak ImageMagick lub kompresorów online, aby plik miał mniej niż 100 KB.  
- **Wybierz odpowiedni format**: JPEG dla zdjęć, PNG dla grafik z przezroczystością.  
- **Usuń metadane EXIF**, jeśli nie są potrzebne.  
- **Używaj progressive JPEG** dla szybszego renderowania progresywnego w obsługiwanych klientach.

## Typowe problemy i rozwiązywanie
| Problem | Przyczyna | Rozwiązanie |
|-------|-------|----------|
| Obraz nie wyświetla się | Nieprawidłowy Content‑ID lub brak `LinkedResource` | Sprawdź, czy `linkedImage.setContentId("image1")` odpowiada `src='cid:image1'` w HTML. |
| Duży rozmiar e‑maila | Niezoptymalizowany obraz (wysoka rozdzielczość) | Zmień rozmiar/skompresuj obraz przed dołączeniem; celuj w ≤100 KB. |
| Wiadomość oznaczona jako spam | Brak odpowiednich nagłówków MIME | Upewnij się, że `SmtpClient` używa TLS/STARTTLS i ustaw wyraźny adres `From`. |
| Obraz inline pojawia się jako załącznik | Klient nie obsługuje CID | Podaj alternatywny URL w znaczniku `<img>` (`src='cid:image1' alt='Image'`). |

## Najczęściej zadawane pytania

**Q: Jak mogę osadzić wiele obrazów w jednej wiadomości?**  
A: Powtórz kroki dodawania załącznika i `LinkedResource` dla każdego obrazu, przypisując unikalny Content‑ID (np. `image2`, `image3`) i odwołując się do nich w HTML.

**Q: Czy mogę osadzić obrazy w wiadomościach w formacie tekstowym?**  
A: Format tekstowy nie obsługuje osadzonych obrazów. Można jedynie umieścić adresy URL, które odbiorcy mogą kliknąć, aby zobaczyć obraz online.

**Q: Jakie formaty obrazów są bezpieczne do osadzania w e‑mailu?**  
A: JPEG, PNG i GIF są powszechnie obsługiwane. Używaj JPEG dla fotografii i PNG dla grafik z przezroczystością.

**Q: Czy istnieje sposób kontrolowania wymiarów obrazu w e‑mailu?**  
A: Tak — dodaj atrybuty `width`/`height` do znacznika `<img>`, np. `<img src='cid:image1' width='400' height='300'>`.

**Q: Czy istnieją limity rozmiaru dla osadzonych obrazów?**  
A: Choć nie ma ścisłego limitu SMTP, większość dostawców poczty zaleca, aby całkowity rozmiar e‑maila nie przekraczał 5 MB. Optymalizacja rozmiaru obrazu pomaga pozostać w granicach tego limitu.

---

**Ostatnia aktualizacja:** 2026-12-12  
**Testowano z:** Aspose.Email for Java 24.11 (najnowsza w momencie pisania)  
**Autor:** Aspose

## Powiązane samouczki

- [Zarządzanie limitami rozmiaru załączników e‑mail przy użyciu Aspose.Email](/email/java/advanced-email-attachments/managing-large-attachments/)
- [Tworzenie i wysyłanie e‑maili z załącznikami Aspose Email Java](/email/java/attachments-handling/build-send-emails-attachments-aspose-email-java/)
- [Jak wyodrębnić załączniki z plików msg przy użyciu Aspose.Email dla Javy](/email/java/advanced-email-attachments/extracting-attachments-from-email-messages/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}