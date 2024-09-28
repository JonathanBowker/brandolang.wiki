# **BrandoLang Taxonomy Overview**

## **Introduction to the BrandoLang Taxonomy**

The **BrandoLang Taxonomy** provides a structured and hierarchical vocabulary for defining and managing your brand's guidelines. It’s designed to capture every aspect of your brand's **Strategy, Visual Identity, Verbal Identity, Application**, and **AI Generator Guidelines**, ensuring that every element of your brand is consistently represented across all platforms, whether it's human-generated content, design assets, or AI-driven materials.

By using the BrandoLang Taxonomy, you ensure that your brand's identity is clearly articulated, making it easier for internal teams, partners, and AI systems to maintain consistency and alignment with your brand’s values and messaging.

## **Why Use the BrandoLang Taxonomy?**

The BrandoLang Taxonomy serves as a **universal language** for defining brand guidelines, providing:

- **Consistency**: Establishes a unified structure for how brand elements should be represented and applied.
- **Scalability**: Adapts to the evolving needs of your brand, allowing you to add new elements or categories as needed.
- **Integration**: Enables seamless integration with AI generators, design software, and content management systems.

## **The Core Categories of BrandoLang Taxonomy**

The BrandoLang Taxonomy is organised into five main categories, each covering a critical aspect of your brand guidelines:

### **1. Strategy**

The **Strategy** category defines the fundamental elements of your brand’s identity, including its **mission, vision, values**, and **positioning**. This section ensures that everyone understands what the brand stands for and how it differentiates itself in the market.

| **Field**                     | **Type**          | **Description**                                            |
|-------------------------------|-------------------|----------------------------------------------------------|
| `mission`                     | String            | The brand's overarching purpose.                          |
| `vision`                      | String            | The long-term goals and aspirations.                      |
| `values`                      | Array of Strings  | The core principles that guide the brand.                 |
| `positioning`                 | Object            | The brand's positioning in the market, including the 3Cs (Company, Customers, Competitors). |

### **2. Visual Identity**

The **Visual Identity** category covers all the elements that define how your brand looks and feels. This includes **logos, colours, typography**, and **imagery styles**, ensuring that your brand is represented visually in a consistent and recognisable way.

| **Field**                     | **Type**          | **Description**                                            |
|-------------------------------|-------------------|----------------------------------------------------------|
| `logo`                        | Object            | Details and rules for using the brand's logos.            |
| `colours`                     | Object            | The brand's official colour palette, with hex codes, RGB values, and usage guidelines. |
| `typography`                  | Object            | Specifications for the brand's fonts, sizes, and styles.  |
| `imagery`                     | Object            | Guidelines for photography, illustrations, and other imagery. |

### **3. Verbal Identity**

The **Verbal Identity** category captures how your brand communicates through language. This includes the brand’s **tone of voice, key vocabulary, storytelling guidelines**, and **boilerplate copy**, ensuring that your messaging is consistent across all written and spoken content.

| **Field**                     | **Type**          | **Description**                                            |
|-------------------------------|-------------------|----------------------------------------------------------|
| `tone_of_voice`               | Object            | Defines how the brand's tone should be expressed in communication. |
| `key_vocabulary`              | Object            | Preferred and prohibited terms that align with the brand’s messaging. |
| `boilerplate_copy`            | Object            | Pre-approved text for specific use cases, such as "About Us" sections or product descriptions. |
| `storytelling_guidelines`     | Object            | Principles for narrating the brand’s story.               |

### **4. Application**

The **Application** category outlines how brand elements are used across various channels, such as **social media, marketing materials, digital platforms**, and **internal communications**. This ensures that your brand is consistently represented in every context.

| **Field**                     | **Type**          | **Description**                                            |
|-------------------------------|-------------------|----------------------------------------------------------|
| `social_media`                | Object            | Guidelines for using the brand on social media platforms (e.g., LinkedIn, Instagram, Twitter). |
| `marketing_materials`         | Object            | Rules for applying brand elements in brochures, posters, and digital advertisements. |
| `digital_platforms`           | Object            | Guidelines for applying brand elements on websites, mobile apps, and other digital interfaces. |
| `internal_communications`     | Object            | Templates and styles for internal documents and communications. |

### **5. AI Generator Guidelines**

The **AI Generator Guidelines** category ensures that AI-generated content adheres to the brand’s standards. This includes **prompt templates, quality assurance checks**, and **visual rules** for AI-generated content.

| **Field**                     | **Type**          | **Description**                                            |
|-------------------------------|-------------------|----------------------------------------------------------|
| `prompt_templates`            | Object            | Predefined prompts that guide AI systems in generating branded content. |
| `quality_assurance`           | Object            | Checks to ensure that AI-generated content aligns with brand guidelines. |
| `visual_rules`                | Object            | Guidelines for ensuring that AI-generated visuals meet brand standards (e.g., colour usage, logo placement). |

## **Extending the BrandoLang Taxonomy**

BrandoLang’s taxonomy is **extensible**, allowing you to add new elements, fields, or categories as your brand evolves. This ensures that your brand guidelines remain relevant and comprehensive, even as your brand adapts to new opportunities or markets.

For example, if your brand introduces a new product line, you can extend the taxonomy to include new elements such as `packaging_guidelines` or `event_branding`.

## **Hierarchical Structure of the BrandoLang Taxonomy**

The BrandoLang Taxonomy is designed to be **hierarchical**, meaning that each category and field can be further divided into more specific elements. This structure allows for a clear and detailed representation of brand guidelines.

### **Hierarchy Example: Visual Identity**

```yaml
visual_identity:
  logo:
    primary_logo:
      file_url: "https://s3.amazonaws.com/brand-assets/logo-primary.png"
      clear_space: "Maintain a minimum of 10px clear space around the logo."
  colours:
    primary:
      name: "Eco Green"
      hex_code: "#34A853"
      rgb: "52, 168, 83"
  typography:
    headings:
      font: "Roboto Bold"
      size: "24px"
```

In this example, `visual_identity` is the parent category, and `logo`, `colours`, and `typography` are subcategories. This hierarchical structure makes it easy to manage and navigate brand elements.

## **Data Types in BrandoLang Taxonomy**

The BrandoLang Taxonomy supports several data types to ensure flexibility and clarity in defining brand guidelines:

- **String**: Used for text entries, such as brand values, mission statements, or colour codes.
- **Array**: Used for lists, such as core values, target audiences, or preferred vocabulary.
- **Object**: Represents a group of related elements, such as logo guidelines or storytelling principles.
- **Boolean**: Used for true/false statements, such as whether a particular image style is mandatory.

## **Best Practices for Using the BrandoLang Taxonomy**

- **Start Broad, Then Go Deep**: Begin with the main categories (e.g., Strategy, Visual Identity) and then add more detail as needed.
- **Keep It Consistent**: Ensure that the taxonomy is used consistently across all brand elements, whether defining colours, tone of voice, or application guidelines.
- **Review and Update Regularly**: As your brand evolves, review the taxonomy periodically to ensure it remains up-to-date and relevant.

## **Example of a Complete BrandoLang Taxonomy**

```yaml
organisation:
  brand_strategy:
    mission: "To empower individuals to lead a sustainable lifestyle."
    vision: "To be the global leader in eco-friendly products."
    values:
      - "Sustainability"
      - "Innovation"
    positioning:
      statement: "We offer high-quality, eco-friendly solutions for a sustainable lifestyle."
  visual_identity:
    logo:
      primary_logo:
        file_url: "https://s3.amazonaws.com/brand-assets/logo-primary.png"
        clear_space: "Maintain 10px clear space around the logo."
    colours:
      primary:
        name: "Eco Green"
        hex_code: "#34A853"
        rgb: "52, 168, 83"
    typography:
      headings:
        font: "Roboto Bold"
        size: "24px"
  verbal_identity:
    tone_of_voice:
      attributes: ["Friendly", "Knowledgeable"]
    key_vocabulary:
      preferred_terms: ["Eco-friendly", "Sustainable"]
  application_guidelines:
    social_media:
      linkedin:
        tone: "Professional and engaging"
        image_guidelines:
          aspect_ratio: "1200x627"
  ai_generator:
    prompt_templates:
      instagram_post:
        tone: "Inspirational and friendly"
```

## **Final Thoughts**

The BrandoLang Taxonomy provides a robust, flexible, and structured approach to managing brand guidelines. It enables organisations to define and maintain a consistent brand identity across all touchpoints, whether in human-generated content, design elements, or

 AI-driven outputs.

By using the BrandoLang Taxonomy, you ensure that your brand’s guidelines are always clear, organised, and ready to be implemented, no matter how your brand evolves over time.

---

This guide offers a comprehensive overview of the **BrandoLang Taxonomy**, explaining how it serves as the backbone for structuring and managing brand guidelines in a consistent, scalable, and easily integrated manner.