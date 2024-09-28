# **BrandoLang Data Uses Reference**

## **Introduction to BrandoLang Data Uses**

The **BrandoLang Data Uses** provide a structured vocabulary that describes how brand elements are applied across different channels, platforms, and mediums. This ensures that brand assets such as **visual identity, verbal identity**, and **application guidelines** are consistently represented and appropriately utilised in all instances.

The Data Uses category is essential for understanding how brand elements should be used, whether by human creators, AI systems, or external partners, ensuring alignment with your brand's overall strategy and identity.

## **Why Use BrandoLang Data Uses?**

- **Consistency**: Ensures brand assets are used correctly across all touchpoints, maintaining a unified brand experience.
- **Guidance**: Provides clear instructions on how brand elements should be applied in different contexts, whether it's for social media, printed materials, or AI-generated content.
- **Scalability**: Adapts to evolving brand requirements, allowing you to define new data uses as your brand grows.

## **How BrandoLang Data Uses Work**

BrandoLang Data Uses are **hierarchical**, meaning you can define them broadly or with more specificity, depending on how detailed your brand applications need to be. For instance, you might specify that your logo should be used differently in **social media posts** compared to **printed brochures**.

### **Core Data Uses Categories**

The BrandoLang Data Uses are divided into several key categories that cover the full range of how brand elements might be applied:

### **1. Strategy Use**
Defines how elements related to brand strategy are utilised across different channels, ensuring the brand’s mission, vision, and values are effectively communicated.

| **Label**                       | **Parent Key**     | **Description**                                        |
|----------------------------------|--------------------|-------------------------------------------------------|
| `strategy_use.mission_statements`| strategy_use       | How the brand’s mission should be communicated in various contexts.|
| `strategy_use.taglines`          | strategy_use       | Where and how to use brand taglines effectively.       |
| `strategy_use.positioning`       | strategy_use       | How to communicate brand positioning in different channels. |

### **2. Visual Identity Use**
Covers how visual brand elements, such as logos, colours, and typography, should be used across different media and platforms.

| **Label**                           | **Parent Key**       | **Description**                                            |
|--------------------------------------|----------------------|-----------------------------------------------------------|
| `visual_use.logo`                    | visual_use           | Guidelines for using the logo across different formats, sizes, and contexts. |
| `visual_use.colours`                 | visual_use           | How to apply the brand's colour palette in various media.  |
| `visual_use.typography`              | visual_use           | Specifications for using brand fonts in headings, body text, and captions. |
| `visual_use.imagery`                 | visual_use           | Rules for incorporating brand imagery in marketing materials, websites, and social media. |

### **3. Verbal Identity Use**
Details how verbal elements, such as tone of voice, vocabulary, and boilerplate copy, should be applied across different types of content.

| **Label**                             | **Parent Key**         | **Description**                                                    |
|---------------------------------------|------------------------|--------------------------------------------------------------------|
| `verbal_use.tone_of_voice`            | verbal_use             | How to maintain the brand's tone of voice in emails, articles, and posts.|
| `verbal_use.boilerplate`              | verbal_use             | Where to use standardised copy such as "About Us" text, product descriptions, etc.|
| `verbal_use.storytelling`             | verbal_use             | Guidelines for incorporating brand storytelling in narratives and case studies.|

### **4. Application Use**
Describes how brand elements should be applied in various **marketing materials, digital platforms, social media**, and **internal communications**.

| **Label**                                   | **Parent Key**        | **Description**                                                    |
|---------------------------------------------|-----------------------|--------------------------------------------------------------------|
| `application_use.social_media`              | application_use       | How to apply brand elements on platforms like LinkedIn, Twitter, and Instagram.|
| `application_use.marketing_materials`       | application_use       | Rules for using brand elements in brochures, posters, and flyers.  |
| `application_use.digital_platforms`         | application_use       | Guidelines for applying brand identity on websites and mobile apps.|
| `application_use.internal_communications`   | application_use       | How to apply brand elements in internal emails, presentations, and memos.|

### **5. AI Generator Use**
Provides rules and guidelines for how AI systems should generate brand-consistent content across different applications.

| **Label**                                    | **Parent Key**       | **Description**                                                    |
|----------------------------------------------|----------------------|--------------------------------------------------------------------|
| `ai_generator_use.content_generation`        | ai_generator_use     | How AI should generate branded text content for social media posts, articles, and advertisements.|
| `ai_generator_use.visual_content`            | ai_generator_use     | Guidelines for AI-generated images, ensuring they follow brand visual identity standards.|
| `ai_generator_use.quality_assurance`         | ai_generator_use     | Processes to ensure AI-generated content meets brand guidelines.   |

## **Hierarchy and Inheritance in Data Uses**

BrandoLang Data Uses are designed to be **hierarchical**, allowing you to define how brand elements should be applied at different levels of specificity. This approach ensures that brand guidelines can be both comprehensive and adaptable.

### **Example: Applying Data Uses to Social Media**

```yaml
application_use:
  social_media:
    linkedin:
      logo_usage: "Always place the logo in the bottom right corner with a clear space of 10px."
      tone_of_voice: "Professional and friendly"
      image_guidelines:
        aspect_ratio: "1200x627"
        colours: "Use only the primary brand colours."
```

In this example, `application_use.social_media.linkedin` specifies exactly how brand elements should be used when creating LinkedIn content.

## **Extending BrandoLang Data Uses**

The BrandoLang Data Uses structure is **extensible**, meaning you can add custom data uses that are specific to your brand’s needs. This flexibility ensures that your brand guidelines can adapt to new channels, technologies, or content formats.

### **Customising Data Uses Example**

```yaml
application_use:
  packaging:
    eco_packaging:
      logo_placement: "Centre the logo with a clear space of 15mm on all sides."
      colour_scheme: "Use only earth tones from the secondary colour palette."
```

This custom example ensures that packaging adheres to specific brand guidelines, maintaining consistency across all branded materials.

## **Best Practices for Using BrandoLang Data Uses**

- **Be Detailed**: Specify how each brand element should be applied in different contexts to ensure consistency.
- **Maintain Clarity**: Use clear and concise descriptions for each data use category to avoid ambiguity.
- **Regularly Update**: As your brand expands, review and update data uses to accommodate new channels and applications.

## **Example of a Complete BrandoLang Data Uses Configuration**

```yaml
visual_use:
  logo:
    primary_logo:
      usage: "Use on all official documents, ensuring a clear space of 10px around the logo."
  colours:
    primary:
      usage: "Apply to all digital and printed materials to maintain consistency."
  typography:
    headings:
      usage: "Use 'Roboto Bold' for all headings in presentations and marketing materials."

application_use:
  social_media:
    instagram:
      image_guidelines:
        aspect_ratio: "1080x1080"
        colours: "Use only primary brand colours."
      caption_tone: "Friendly and engaging, with a touch of humour."
```

## **Final Thoughts**

The BrandoLang Data Uses provide a robust and flexible framework for defining how your brand elements should be applied across different channels and contexts. By using these data uses, you ensure that your brand is consistently represented, whether content is created by human teams, external partners, or AI systems.
