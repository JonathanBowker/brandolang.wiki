# **BrandoLang Usage Reference**

## **Introduction to BrandoLang Data Uses**
**BrandoLang** provides a structured vocabulary that describes how brand elements are applied across different channels, platforms, and mediums. This ensures that brand assets such as **research, strategy, visual identity, verbal identity**, and **application** guidelines are consistently represented and appropriately utilised in all instances.

The Data Uses category is essential for understanding how brand elements should be used, whether by human creators, AI systems, or external partners, ensuring alignment with your brand's overall strategy and identity.

## **Why Use BrandoLang Data Architecture?**

- **Consistency**: Ensures brand assets are used correctly across all touchpoints, maintaining a unified brand experience.
- **Guidance**: Provides clear instructions on how brand elements should be applied in different contexts, whether it's for social media, printed materials, or AI-generated content.
- **Scalability**: Adapts to evolving brand requirements, allowing you to define new data uses as your brand grows.

## **How BrandoLang Data Uses Work**

BrandoLang Data Uses are **hierarchical**, meaning you can define them broadly or with more specificity, depending on how detailed your brand applications need to be. For instance, you might specify that your logo should be used differently in **social media posts** compared to **printed brochures**.

### **Core BrandoLang Categories**

The BrandoLang Data Uses are divided into five key categories that cover the full range of how brand elements might be applied:

### **1. Research Use**
Defines how elements related to brand strategy are utilised across different channels, ensuring the brand’s mission, vision, and values are effectively communicated.

| **Label**                        | **Parent Key**     | **Description**                                        |
|----------------------------------|--------------------|--------------------------------------------------------|
| `research.customers`             | research           | How insights about customers should be applied in strategy and messaging.|
| `research.competitors`           | research           | How competitor analysis is used to inform brand positioning.          |
| `research.company`               | research           | How company strengths and weaknesses are leveraged to define brand identity. |


### **2. Brand Strategy Use**
Defines how elements related to brand strategy are utilised across different channels, ensuring the brand’s mission, vision, and values are effectively communicated.

| **Label**                            | **Parent Key**     | **Description**                                        |
|--------------------------------------|--------------------|--------------------------------------------------------|
| `brand_strategy.mission_statements`  | brand_strategy     | How the brand’s mission should be communicated in various contexts.|
| `brand_strategy.taglines`            | brand_strategy     | Where and how to use brand taglines effectively.       |
| `brand_strategy.positioning`         | brand_strategy     | How to communicate brand positioning in different channels. |

### **3. Visual Identity Use**
Covers how visual brand elements, such as logos, colours, and typography, should be used across different media and platforms.

| **Label**                            | **Parent Key**       | **Description**                                            |
|--------------------------------------|----------------------|-----------------------------------------------------------|
| `visual_identity.logo`               | visual_identity      | Guidelines for using the logo across different formats, sizes, and contexts. |
| `visual_identity.colours`            | visual_identity      | How to apply the brand's colour palette in various media.  |
| `visual_identity.typography`         | visual_identity      | Specifications for using brand fonts in headings, body text, and captions. |
| `visual_identity.imagery`            | visual_identity      | Rules for incorporating brand imagery in marketing materials, websites, and social media. |
| `visual_identity.photography`        | visual_identity      | Guidelines for photography - subjects, colour tones, composition, lighting, and mood.|

### **4. Verbal Identity Use**
Details how verbal elements, such as tone of voice, vocabulary, and boilerplate copy, should be applied across different types of content.

| **Label**                             | **Parent Key**         | **Description**                                                    |
|---------------------------------------|------------------------|--------------------------------------------------------------------|
| `verbal_identity.tone_of_voice`       | verbal_identity        | How to maintain the brand's tone of voice in emails, articles, and posts.|
| `verbal_identity.boilerplate_copy`    | verbal_identity        | Where to use standardised copy such as "About Us" text, product descriptions, etc.|
| `verbal_identity.storytelling`        | verbal_identity        | Guidelines for incorporating brand storytelling in narratives and case studies.|

### **5. Application Use**
Describes how brand elements should be applied in various **marketing materials, digital platforms, social media**, and **internal communications**.

| **Label**                                   | **Parent Key**        | **Description**                                                    |
|---------------------------------------------|-----------------------|--------------------------------------------------------------------|
| `application.social_media`                  | application            | How to apply brand elements on platforms like LinkedIn, Twitter, and Instagram.|
| `application.marketing_materials`           | application            | Rules for using brand elements in brochures, posters, and flyers.  |
| `application.digital_platforms`             | application            | Guidelines for applying brand identity on websites and mobile apps.|
| `application.internal_communications`       | application            | How to apply brand elements in internal emails, presentations, and memos.|
| `application.generative_ai`                 | application            | Guidelines for applying brand identity when using generative AI.|

---

## **Hierarchy and Inheritance in Data Uses**

BrandoLang's data architecture is designed to be **hierarchical**, allowing you to define how brand elements should be applied at different levels of specificity. This approach ensures that brand guidelines can be both comprehensive and adaptable.

### **Example: Applying BrandoLang Data to Social Media**

#### **YAML Example for Humans**
```yaml
application:
  social_media:
    linkedin:
      logo_usage: "Always place the logo in the bottom right corner with a clear space of 10px."
      tone_of_voice: "Professional and friendly"
      image_guidelines:
        aspect_ratio: "1200x627"
        colours: "Use only the primary brand colours."
```

#### **JSON Equivalent for Machines**
```json
{
  "application": {
    "social_media": {
      "linkedin": {
        "logo_usage": "Always place the logo in the bottom right corner with a clear space of 10px.",
        "tone_of_voice": "Professional and friendly",
        "image_guidelines": {
          "aspect_ratio": "1200x627",
          "colours": "Use only the primary brand colours."
        }
      }
    }
  }
}
```

---

## **Extending BrandoLang Data Use**

The BrandoLang Data Uses structure is **extensible**, meaning you can add custom data uses that are specific to your brand’s needs. This flexibility ensures that your brand guidelines can adapt to new channels, technologies, or content formats.

### **Customising BrandoLang Data Uses Example**

#### **YAML Example for Humans**
```yaml
application:
  packaging:
    eco_packaging:
      logo_placement: "Centre the logo with a clear space of 15mm on all sides."
      colour_scheme: "Use only earth tones from the secondary colour palette."
```

#### **JSON Equivalent for Machines**
```json
{
  "application": {
    "packaging": {
      "eco_packaging": {
        "logo_placement": "Centre the logo with a clear space of 15mm on all sides.",
        "colour_scheme": "Use only earth tones from the secondary colour palette."
      }
    }
  }
}
```

---

## **Best Practices for Using BrandoLang Data**

- **Be Detailed**: Specify how each brand element should be applied in different contexts to ensure consistency.
- **Maintain Clarity**: Use clear and concise descriptions for each data use category to avoid ambiguity.
- **Regularly Update**: As your brand expands, review and update data uses to accommodate new channels and applications.

## **Example of a Complete BrandoLang Data Use Configuration**

### **YAML Example for Humans**
```yaml
visual:
  logo:
    primary_logo:
      usage: "Use on all official documents, ensuring a clear space of 10px around the logo."
  colours:
    primary:
      usage: "Apply to all digital and printed materials to maintain consistency."
  typography:
    headings:
      usage: "Use 'Roboto Bold' for all headings in presentations and marketing materials."

application:
  social_media:
    instagram:
      image_guidelines:
        aspect_ratio: "1080x1080"
        colours: "Use only primary brand colours."
      caption_tone: "Friendly and engaging, with a touch of humour."
```

### **JSON Equivalent for Machines**
```json
{
  "visual": {
    "logo": {
      "primary_logo": {
        "usage": "Use on all official documents, ensuring a clear space of 10px around the logo."
      }
    },
    "colours": {
      "primary": {
        "usage": "Apply to all digital and printed materials to maintain consistency."
      }
    },
    "typography": {
      "headings": {
        "usage": "Use 'Roboto Bold' for all headings in presentations and marketing materials."
      }
    }
  },
  "application": {
    "social_media": {
      "instagram": {
        "image_guidelines": {
          "aspect_ratio": "1080x1080",
          "colours": "Use only primary brand colours."
        },
        "caption_tone": "Friendly and engaging, with a touch of humour."
      }
    }
  }
}
```

---

The inclusion of both **YAML** and **JSON** formats ensures flexibility and accessibility, catering to different systems and preferences. By utilising these formats, BrandoLang offers a comprehensive and adaptable framework for maintaining brand consistency across all channels and applications.