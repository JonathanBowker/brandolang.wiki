# **BrandoLang Data Categories Reference**

## **Introduction to BrandoLang Data Categories**

The **BrandoLang Data Categories** provide a structured vocabulary for defining different aspects of your brand guidelines. Each category represents a fundamental element of your brand's identity, ensuring that guidelines are organised, easy to understand, and applicable across all touchpoints.

The categories help maintain consistency in how brand elements such as **visual identity, verbal identity, application guidelines**, and **AI generator guidelines** are described and implemented. This ensures that both human and AI systems can effectively interpret and apply your brand’s requirements.

## **How Data Categories Work**

BrandoLang Data Categories are **hierarchical** and can be described at different levels of granularity. This means you can define brand elements either in broad terms (e.g., `visual_identity`) or with greater precision using subcategories (e.g., `visual_identity.colours.primary`).

### **Benefits of Using Data Categories**

- **Consistency**: Ensures that all brand elements are described and applied uniformly across the organisation.
- **Clarity**: Provides a clear and structured way to organise brand guidelines, making them easier to understand and implement.
- **Scalability**: The hierarchical structure allows for flexibility, enabling you to add new categories as your brand evolves.

## **BrandoLang Data Categories Overview**

The data categories in BrandoLang cover all aspects of a brand's identity, from the overall strategy to specific visual and verbal elements. Here’s an overview of the core categories:

### **1. Strategy**
Defines the fundamental elements of your brand’s identity, such as its mission, vision, values, and positioning.

| **Label**              | **Parent Key**   | **Description**                                      |
|------------------------|------------------|-----------------------------------------------------|
| strategy.mission       | strategy         | The overarching purpose of the brand.               |
| strategy.vision        | strategy         | The long-term goals and aspirations of the brand.   |
| strategy.values        | strategy         | The core principles that guide the brand's actions. |
| strategy.positioning   | strategy         | How the brand differentiates itself in the market.  |

### **2. Visual Identity**
Encompasses all visual aspects of your brand, including logos, colours, typography, and imagery styles.

| **Label**                    | **Parent Key**       | **Description**                                                  |
|------------------------------|----------------------|------------------------------------------------------------------|
| visual_identity.logo         | visual_identity      | Guidelines for using the brand’s logos.                          |
| visual_identity.colours      | visual_identity      | The official colour palette with hex codes and RGB values.       |
| visual_identity.typography   | visual_identity      | Specifications for fonts, sizes, and styles used in branding.    |
| visual_identity.imagery      | visual_identity      | Guidelines for photography, illustrations, and other imagery.    |

### **3. Verbal Identity**
Defines how the brand communicates through language, including tone of voice, key vocabulary, and boilerplate copy.

| **Label**                          | **Parent Key**         | **Description**                                                  |
|------------------------------------|------------------------|------------------------------------------------------------------|
| verbal_identity.tone_of_voice      | verbal_identity        | Descriptors of the brand's tone of voice and communication style.|
| verbal_identity.key_vocabulary     | verbal_identity        | Preferred and prohibited terms that align with brand messaging.  |
| verbal_identity.boilerplate_copy   | verbal_identity        | Pre-approved copy for use in specific contexts.                  |
| verbal_identity.storytelling       | verbal_identity        | Principles for narrating the brand’s story.                      |

### **4. Application Guidelines**
Outlines how brand elements should be applied across different channels and touchpoints.

| **Label**                          | **Parent Key**          | **Description**                                                  |
|-------------------------------------|-------------------------|------------------------------------------------------------------|
| application.social_media            | application             | Guidelines for using the brand on social media platforms.        |
| application.marketing_materials     | application             | Rules for applying brand elements in brochures, posters, and ads.|
| application.digital_platforms       | application             | Guidelines for websites, apps, and other digital media.          |
| application.internal_communications | application             | Templates and styles for internal communications.                |

### **5. AI Generator Guidelines**
Provides rules and guidelines for AI-generated content, ensuring consistency and adherence to brand standards.

| **Label**                          | **Parent Key**          | **Description**                                                  |
|-------------------------------------|-------------------------|------------------------------------------------------------------|
| ai_generator.prompt_templates       | ai_generator            | Predefined prompts for generating brand-compliant content.       |
| ai_generator.quality_assurance      | ai_generator            | Rules for ensuring AI-generated content aligns with brand guidelines.|
| ai_generator.visual_rules           | ai_generator            | Guidelines for AI-generated imagery, including colour usage and logo placement.|

## **Hierarchy and Inheritance**

BrandoLang’s data categories are **hierarchical**, allowing you to define elements at different levels of specificity. For example, under `visual_identity.colours`, you can have multiple subcategories such as `primary`, `secondary`, and `accent`.

This hierarchy ensures that guidelines can be applied broadly (e.g., across all visual elements) or with greater precision (e.g., to a specific logo or colour).

### **Example: Defining a Colour Palette**

```yaml
visual_identity:
  colours:
    primary:
      - name: "Eco Green"
        hex_code: "#34A853"
        rgb: "52, 168, 83"
      - name: "Earth Brown"
        hex_code: "#8D6E63"
        rgb: "141, 110, 99"
    secondary:
      - name: "Sky Blue"
        hex_code: "#76A9EA"
        rgb: "118, 169, 234"
```

In this example, `visual_identity.colours.primary` and `visual_identity.colours.secondary` provide specific details about your brand’s colour palette.

## **Extending the BrandoLang Data Categories**

The BrandoLang Taxonomy is designed to be **extensible**, meaning you can add custom data categories to fit your brand's unique needs. For example, you might add a new category for `packaging_guidelines` or `event_branding`.

### **Customising Data Categories Example**

```yaml
application:
  event_branding:
    banners:
      logo_placement: "Top-left corner with a 5cm clear space."
      colour_scheme: "Use primary brand colours only."
```

By extending the taxonomy, you ensure that every aspect of your brand is covered and consistently applied.

## **Best Practices for Using BrandoLang Data Categories**

- **Be Consistent**: Always use the predefined taxonomy to maintain consistency across all brand elements.
- **Use Hierarchies**: Take advantage of the hierarchical structure to define brand elements with varying levels of detail.
- **Keep It Up-to-Date**: Regularly review and update your data categories as your brand evolves.

## **Final Thoughts**

The BrandoLang Data Categories provide a powerful and flexible way to organise and manage your brand guidelines. By using this structured taxonomy, you ensure that every aspect of your brand is clearly defined, easily accessible, and consistently applied across all channels and touchpoints.

For more details on how to implement BrandoLang Data Categories, refer to the **BrandoLang Taxonomy Guide** and the **BrandoLang Syntax Guide**.

---

This guide provides a comprehensive overview of the **BrandoLang Data Categories**, helping you understand how to organise and define every aspect of your brand using a structured, consistent, and scalable approach.