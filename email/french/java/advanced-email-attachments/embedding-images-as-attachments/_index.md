---
date: 2026-12-12
description: Apprenez à intégrer des images dans un email avec Aspose.Email for Java,
  à envoyer des emails HTML avec des images intégrées, et à réduire efficacement la
  taille des pièces jointes d'email.
images:
- /java/advanced-email-attachments/embedding-images-as-attachments/og-image.png
keywords:
- how to embed images
- create email with image
- reduce email attachment size
- optimize image size email
- send html email images
lastmod: 2026-12-12
linktitle: Comment intégrer des images dans un email avec Aspose.Email for Java
og_description: Apprenez à intégrer des images dans un email avec Aspose.Email for
  Java, à envoyer des emails HTML avec des images intégrées, et à maintenir la taille
  des pièces jointes sous 5 Mo pour une livraison fiable.
og_image_alt: 'Developer guide: embed images in HTML email while reducing attachment
  size with Aspose.Email for Java'
og_title: Comment intégrer des images dans un email avec Aspose.Email for Java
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
title: Comment intégrer des images dans un email avec Aspose.Email for Java
url: /fr/java/advanced-email-attachments/embedding-images-as-attachments/
weight: 14
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment intégrer des images dans un email avec Aspose.Email pour Java

Intégrer des images directement dans un email HTML non seulement rend le message plus soigné, mais **réduit également la taille des pièces jointes** car l'image devient partie du corps MIME plutôt qu'un fichier séparé. Dans ce tutoriel, vous apprendrez comment **créer un email avec une image**, intégrer l'image à l'aide d'une référence CID, et appliquer des conseils de bonnes pratiques pour **optimiser l'image pour les emails** afin que la charge finale reste bien en dessous des limites habituelles des boîtes aux lettres.

## Réponses rapides
- **Quelle classe crée le message email ?** `MailMessage` – le conteneur principal pour le sujet, les destinataires et le corps.  
- **Quel objet vous permet d'intégrer une image dans le corps HTML ?** `LinkedResource` – il encapsule le flux d'image et attribue un Content‑ID.  
- **Ai-je besoin d'une licence pour une utilisation en production ?** Oui – une licence commerciale Aspose.Email est requise pour supprimer les limites d'évaluation.  
- **Comment puis‑je réduire la taille de la pièce jointe ?** Optimisez l'image (redimensionnez à ≤600 px, compressez en dessous de 100 KB) avant de l'ajouter.  
- **Puis‑je intégrer plusieurs images ?** Absolument – ajoutez un Content‑ID unique pour chaque image et référencez‑les avec des URI `cid:`.

## Qu'est-ce qu'une image intégrée dans un email HTML ?
Intégrer une image signifie insérer la photo dans la structure MIME de l'email afin que le destinataire la voie en ligne. L'image est référencée par un **Content‑ID (CID)**, que la balise HTML `<img>` charge directement depuis le corps du message, éliminant les pièces jointes séparées et réduisant la taille globale.

## Pourquoi envoyer un email HTML avec image intégrée ?
Intégrer des images dans le HTML vous permet de concevoir des newsletters, annonces produit ou tickets de support plus riches. Les destinataires voient le visuel immédiatement, sans devoir télécharger une pièce jointe, ce qui améliore les taux d'ouverture et l'engagement global. La plupart des clients de messagerie supportent les images CID, et l'intégration évite des étapes de téléchargement supplémentaires, menant à un rendu plus rapide et à une consommation de bande passante moindre.

## Prérequis
- **Aspose.Email for Java** – téléchargez depuis le site officiel : [Aspose.Email Java download](https://releases.aspose.com/email/java/).  
- Accès à un serveur SMTP (Gmail, Outlook ou votre propre relais).  
- Un fichier image (JPEG, PNG ou GIF) que vous souhaitez intégrer.

> **Conseil pro :** *Optimisez la taille de l'image pour l'email* en redimensionnant à une largeur ≤600 px et en compressant à ≤100 KB. Cela réduit le temps de chargement et évite d'atteindre les limites de taille de boîte aux lettres.

## Création d'un message email
`MailMessage` est l'objet de haut niveau d'Aspose.Email qui représente un seul email. Il contient le sujet, l'expéditeur, les destinataires et le corps (texte brut ou HTML).  

La classe `MailMessage` est le modèle central pour construire et envoyer des messages email dans Aspose.Email pour Java.

```java
// Import necessary libraries
import com.aspose.email.*;

// Create a new email message
MailMessage message = new MailMessage();
```

## Ajout d'une image en tant que pièce jointe
`LinkedResource` représente une partie MIME qui peut être intégrée en ligne dans un email.  

La classe `LinkedResource` encapsule un flux (tel qu'un fichier image) et le rend disponible pour un affichage en ligne via un Content‑ID.

```java
// Specify the path to the image file
String imagePath = "path/to/your/image.jpg";

// Attach the image to the email
Attachment attachment = new Attachment(imagePath);
message.getAttachments().add(attachment);
```

## Intégration de l'image jointe dans le HTML
`LinkedResource` est utilisé pour lier un flux d'image à un Content‑ID pour un affichage en ligne.  

Créez un `LinkedResource` qui pointe vers l'image jointe, attribuez un Content‑ID (par ex., `image1`), et référencez cet ID dans le HTML en utilisant le schéma d'URI `cid:`.

```java
// Create a LinkedResource for the attached image
LinkedResource linkedImage = new LinkedResource(attachment.getContentStream(), "image/jpeg");
linkedImage.setContentId("image1");

// Create an HTML body with the embedded image
String htmlBody = "<html><body><h1>Check out this image:</h1><img src='cid:image1'></body></html>";
message.setHtmlBody(htmlBody);
message.getLinkedResources().addItem(linkedImage);
```

> **Pourquoi utiliser `LinkedResource` ?** Cela indique au client que l'image fait partie du corps du message, ce qui est essentiel pour les scénarios **send html email java** nécessitant des graphiques en ligne.

## Envoi de l'email
`SmtpClient` est la classe de transport SMTP d'Aspose.Email qui envoie de façon sécurisée le `MailMessage` composé au serveur de messagerie cible.  

Configurez `SmtpClient` avec l'hôte de votre serveur, le port et les informations d'identification, puis appelez `send` pour expédier le message.

```java
// Initialize the SmtpClient
SmtpClient client = new SmtpClient("smtp.example.com", 587, "your_username", "your_password");

// Send the email
client.send(message);
```

Lorsque le destinataire ouvre l'email, le corps HTML rend l'image en ligne, offrant une expérience visuelle fluide tout en maintenant la charge globale petite.

## Comment intégrer plusieurs images dans un email ?
Ajoutez chaque image comme pièce jointe distincte, créez un `LinkedResource` distinct pour chacune, et attribuez un Content‑ID unique tel que `image2`, `image3`, etc. Référencez‑les dans le HTML avec `src='cid:image2'`. Cette approche s'adapte aux newsletters contenant des dizaines de graphiques sans gonfler la taille du message.

## Conseils pour réduire la taille des pièces jointes d'email
- **Redimensionner** l'image aux dimensions exactes nécessaires (généralement ≤600 px de largeur).  
- **Compresser** à l'aide d'outils comme ImageMagick ou des compresseurs en ligne pour garder le fichier sous 100 KB.  
- **Choisir le bon format** : JPEG pour les photos, PNG pour les graphiques avec transparence.  
- **Supprimer les métadonnées EXIF** si elles ne sont pas nécessaires.  
- **Utiliser le JPEG progressif** pour un rendu progressif plus rapide dans les clients qui le supportent.

## Problèmes courants et dépannage
| Problème | Cause | Solution |
|----------|-------|----------|
| Image non affichée | Content‑ID incorrect ou `LinkedResource` manquant | Vérifiez que `linkedImage.setContentId("image1")` correspond au `src='cid:image1'` dans le HTML. |
| Taille d'email importante | Image non optimisée (haute résolution) | Redimensionnez/comprimez l'image avant de l'attacher ; visez ≤100 KB. |
| Email signalé comme spam | En‑têtes MIME manquants | Assurez‑vous que `SmtpClient` utilise TLS/STARTTLS et définissez une adresse `From` claire. |
| L'image en ligne apparaît comme pièce jointe | Le client ne supporte pas le CID | Fournissez une URL de secours dans la balise `<img>` (`src='cid:image1' alt='Image'`). |

## Questions fréquemment posées

**Q : Comment puis‑je intégrer plusieurs images dans un seul email ?**  
R : Répétez les étapes d’attachement et de `LinkedResource` pour chaque image, en attribuant un Content‑ID unique (par ex., `image2`, `image3`) et en les référencant dans le HTML.

**Q : Puis‑je intégrer des images dans des emails en texte brut ?**  
R : Le format texte brut ne supporte pas les images intégrées. Vous ne pouvez inclure que des URL que les destinataires peuvent cliquer pour voir l'image en ligne.

**Q : Quels formats d'image sont sûrs pour l'intégration dans les emails ?**  
R : JPEG, PNG et GIF sont largement supportés. Utilisez JPEG pour les photographies et PNG pour les graphiques avec transparence.

**Q : Existe‑t‑il un moyen de contrôler les dimensions de l'image dans l'email ?**  
R : Oui — ajoutez les attributs `width`/`height` à la balise `<img>`, par ex., `<img src='cid:image1' width='400' height='300'>`.

**Q : Y a‑t‑il des limites de taille pour les images intégrées ?**  
R : Bien qu'il n'existe pas de limite SMTP stricte, la plupart des fournisseurs de messagerie recommandent de garder la taille totale de l'email sous 5 MB. Optimiser la taille de l'image aide à rester largement en dessous de cette limite.

---

**Dernière mise à jour :** 2026-12-12  
**Testé avec :** Aspose.Email for Java 24.11 (dernière version au moment de la rédaction)  
**Auteur :** Aspose

## Tutoriels associés

- [Gestion de la limite de taille des pièces jointes d'email avec Aspose.Email](/email/java/advanced-email-attachments/managing-large-attachments/)
- [Construire l'envoi d'emails avec pièces jointes Aspose Email Java](/email/java/attachments-handling/build-send-emails-attachments-aspose-email-java/)
- [Comment extraire les pièces jointes des fichiers msg avec Aspose.Email pour Java](/email/java/advanced-email-attachments/extracting-attachments-from-email-messages/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}