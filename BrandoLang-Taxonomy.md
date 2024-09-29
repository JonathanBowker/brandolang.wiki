# Introduction to the BrandoLang Taxonomy

The **BrandoLang Taxonomy** provides a structured and hierarchical vocabulary for defining and managing your brand's guidelines. It’s designed to capture every aspect of your brand's **Research, Strategy, Visual Identity, Verbal Identity, and Application**, ensuring that every element of your brand is consistently represented across all platforms, whether it's human designed or AI generated content.

Using BrandoLang Taxonomy, ensures that your brand's identity is clearly articulated, making it easier for internal teams, partners, and AI systems to maintain consistency and alignment with your brand’s values and messaging.

## **Why Use the BrandoLang Taxonomy?**

The BrandoLang Taxonomy serves as a **universal language** for defining brand guidelines, providing:

- **Consistency**: Establishes a unified structure for how brand elements should be represented and applied.
- **Scalability**: Adapts to the evolving needs of your brand, allowing you to add new elements or categories as needed.
- **Integration**: Enables seamless integration with design workflows, content management systems, generative AI chat systems, and collaboration tools.

## **The Core Categories of BrandoLang Taxonomy**

The BrandoLang Taxonomy is organised into five main categories, each covering a critical aspect of your brand guidelines:

### **1. Brand Strategy**

The **Brand Strategy** category defines the fundamental elements of your brand’s identity, including its **mission, vision, values**, and **positioning**. This section ensures that everyone understands what the brand stands for and how it differentiates itself in the market.

| **Field**                 | **Type**             | **Description**                                                    |
|---------------------------|----------------------|--------------------------------------------------------------------|
| `mission`                 | String               | The brand's overarching purpose, defining why it exists and what it aims to achieve. |
| `vision`                  | String               | The long-term goals and aspirations that the brand strives to accomplish in the future. |
| `values`                  | Array of Strings     | The core principles and beliefs that guide the brand's actions, decisions, and messaging. |
| `positioning`             | Object               | The brand's positioning in the market, including how it differentiates itself from competitors and resonates with customers. |
| `brand_personality`       | Object               | Characteristics that describe the brand as if it were a person, including traits like "friendly," "innovative," or "trustworthy." |
| `brand_promise`           | String               | A concise statement that captures the brand's commitment to its customers and what they can expect. |
| `target_audience`         | Object               | Details about the primary and secondary audiences the brand aims to reach, including demographics, psychographics, and needs. |
| `brand_story`             | String               | The narrative that captures the brand’s history, evolution, and the journey that shaped its identity. |
| `unique_selling_proposition (USP)` | String     | A statement that highlights the brand's unique benefits and why it's different from competitors. |
| `brand_tone_and_voice`    | Object               | An overview of how the brand communicates, including tone descriptors (e.g., "authoritative," "casual") and examples. |
| `brand_architecture`      | Object               | The structure of how the brand’s various products, sub-brands, or services relate to each other (e.g., branded house, house of brands). |
| `competitive_analysis`    | Object               | Insights into competitors, including their strengths, weaknesses, market position, and strategies. |
| `customer_insights`       | Object               | Research and insights about customer preferences, needs, pain points, and behaviours that inform the brand's strategy. |
| `company_analysis`        | Object               | An in-depth analysis of the company's strengths, weaknesses, opportunities, and unique capabilities, ensuring alignment with the brand strategy. |
| `brand_goals_and_objectives` | Object           | Short-term and long-term goals that the brand aims to achieve, including measurable KPIs. |
| `brand_tagline`           | String               | A concise, memorable phrase that encapsulates the essence of the brand's message. |
| `market_analysis`         | Object               | An overview of the brand’s market landscape, including trends, opportunities, and threats. |
| `value_proposition`       | Object               | A clear explanation of the benefits and value the brand offers to its customers. |
| `brand_experience`        | Object               | Guidelines on how the brand should be experienced across different touchpoints, ensuring consistency in how it feels and interacts with its audience. |
| `emotional_benefits`      | Array of Strings     | The emotional advantages or feelings that customers should associate with the brand. |
| `functional_benefits`     | Array of Strings     | The practical and tangible benefits that the brand offers to its customers. |
| `key_messages`            | Array of Strings     | The main points or messages that the brand wants to communicate consistently across all platforms. |

### **Expanded Table for Brand Strategy**

| **Label**                               | **Parent Key**        | **Description**                                                    |
|-----------------------------------------|-----------------------|--------------------------------------------------------------------|
| `brand_strategy.mission`                | brand_strategy        | The brand's overarching purpose, defining why it exists and what it aims to achieve. |
| `brand_strategy.vision`                 | brand_strategy        | The long-term goals and aspirations that the brand strives to accomplish in the future. |
| `brand_strategy.values`                 | brand_strategy        | The core principles and beliefs that guide the brand's actions, decisions, and messaging. |
| `brand_strategy.positioning`            | brand_strategy        | The brand's positioning in the market, including how it differentiates itself from competitors and resonates with customers. |
| `brand_strategy.brand_personality`      | brand_strategy        | Characteristics that describe the brand as if it were a person, such as traits like "friendly," "innovative," or "trustworthy." |
| `brand_strategy.brand_promise`          | brand_strategy        | A concise statement that captures the brand's commitment to its customers and what they can expect. |
| `brand_strategy.target_audience`        | brand_strategy        | Details about the primary and secondary audiences, including demographics, psychographics, and needs. |
| `brand_strategy.brand_story`            | brand_strategy        | The narrative that captures the brand’s history, evolution, and the journey that shaped its identity. |
| `brand_strategy.unique_selling_proposition (USP)` | brand_strategy | A statement that highlights the brand's unique benefits and why it's different from competitors. |
| `brand_strategy.brand_tone_and_voice`   | brand_strategy        | An overview of how the brand communicates, including tone descriptors and examples. |
| `brand_strategy.brand_architecture`     | brand_strategy        | The structure of how the brand’s products, sub-brands, or services relate to each other. |
| `brand_strategy.competitive_analysis`   | brand_strategy        | Insights into competitors, including their strengths, weaknesses, market position, and strategies. |
| `brand_strategy.customer_insights`      | brand_strategy        | Research and insights about customer preferences, needs, pain points, and behaviours. |
| `brand_strategy.company_analysis`       | brand_strategy        | An in-depth analysis of the company's strengths, weaknesses, opportunities, and unique capabilities. |
| `brand_strategy.brand_goals_and_objectives` | brand_strategy     | Short-term and long-term goals that the brand aims to achieve, including measurable KPIs. |
| `brand_strategy.brand_tagline`          | brand_strategy        | A concise, memorable phrase that encapsulates the essence of the brand's message. |
| `brand_strategy.market_analysis`        | brand_strategy        | An overview of the brand’s market landscape, including trends, opportunities, and threats. |
| `brand_strategy.value_proposition`      | brand_strategy        | A clear explanation of the benefits and value the brand offers to its customers. |
| `brand_strategy.brand_experience`       | brand_strategy        | Guidelines on how the brand should be experienced across different touchpoints. |
| `brand_strategy.emotional_benefits`     | brand_strategy        | The emotional advantages or feelings that customers should associate with the brand. |
| `brand_strategy.functional_benefits`    | brand_strategy        | The practical and tangible benefits that the brand offers to its customers. |
| `brand_strategy.key_messages`           | brand_strategy        | The main points or messages that the brand wants to communicate consistently. |

### **2. Visual Identity**

The **Visual Identity** category covers all the elements that define how your brand looks and feels. This includes **logos, colours, typography**, and **imagery styles**, ensuring that your brand is represented visually in a consistent and recognisable way.

| **Label**                               | **Parent Key**        | **Description**                                                    |
|-----------------------------------------|-----------------------|--------------------------------------------------------------------|
| `visual_identity.logo`                  | visual_identity       | Details and rules for using the brand's logos, including primary, secondary, monochrome, and icon versions. |
| `visual_identity.colours`               | visual_identity       | The brand's official colour palette, with hex codes, RGB values, CMYK values, and usage guidelines for digital and print. |
| `visual_identity.typography`            | visual_identity       | Specifications for the brand's fonts, sizes, styles, line heights, and spacing for headings, body text, and captions. |
| `visual_identity.imagery`               | visual_identity       | Guidelines for photography, illustrations, and other imagery styles that represent the brand’s visual identity. |
| `visual_identity.photography`           | visual_identity       | Comprehensive guidelines for how photography should represent the brand, including style, composition, lighting, subjects, and post-processing techniques. |
| `visual_identity.iconography`           | visual_identity       | Rules and specifications for using icons, including sizes, styles, colours, and contexts of use. |
| `visual_identity.patterns_and_textures` | visual_identity       | Approved patterns, textures, and background elements, with details on how to apply them across brand materials. |
| `visual_identity.animations_and_motion` | visual_identity       | Guidelines for using animations and motion graphics, including styles, transition effects, and animation speed. |
| `visual_identity.illustrations`         | visual_identity       | Details about the brand's illustration style, including line weights, colours, and subject matter. |
| `visual_identity.infographics`          | visual_identity       | Rules for creating infographics, including colour schemes, typography, icon usage, and data representation styles. |
| `visual_identity.layout_and_grids`      | visual_identity       | Guidelines for using grids, margins, padding, and spacing to maintain consistent layouts across different materials. |
| `visual_identity.buttons_and_ctas`      | visual_identity       | Specifications for button styles, call-to-action (CTA) elements, hover effects, and interaction states. |
| `visual_identity.charts_and_graphs`     | visual_identity       | Instructions for maintaining consistency in data visualisations, including colour schemes and fonts. |
| `visual_identity.backgrounds`           | visual_identity       | Approved background styles, colours, gradients, and patterns that can be used in brand materials. |
| `visual_identity.video_style`           | visual_identity       | Guidelines for video content, including video resolution, frame rates, and overlay styles for branded video production. |
| `visual_identity.borders_and_lines`     | visual_identity       | Rules for using borders, lines, and dividers, including thickness, colour, and style. |
| `visual_identity.shadow_and_lighting`   | visual_identity       | Guidelines for applying shadows and lighting effects to maintain consistency in visual identity. |
| `visual_identity.image_filters`         | visual_identity       | Specifications for using filters and overlays on imagery to ensure visual consistency. |
| `visual_identity.watermarks`            | visual_identity       | Instructions on how and where to apply watermarks to protect brand assets. |
| `visual_identity.3d_elements`           | visual_identity       | Guidelines for incorporating 3D elements, including style, colours, and how they interact with other visual elements. |
| `visual_identity.brand_environment_designs` | visual_identity   | Standards for representing the brand identity in physical spaces like office designs, event booths, and retail stores. |
| `visual_identity.icon_sets`             | visual_identity       | Details about specific icon sets used by the brand, including styles, sizes, and usage contexts. |

This addition ensures that **photography** is clearly defined and integrated into the broader visual identity guidelines, providing detailed instructions for maintaining a consistent photographic style across all brand touchpoints.

### **3. Verbal Identity**

The **Verbal Identity** category captures how your brand communicates through language. This includes the brand’s **tone of voice, key vocabulary, storytelling guidelines**, and **boilerplate copy**, ensuring that your messaging is consistent across all written and spoken content.

| **Label**                            | **Parent Key**            | **Description**                                                    |
|--------------------------------------|---------------------------|--------------------------------------------------------------------|
| `verbal_identity.tone_of_voice`      | verbal_identity           | Defines how the brand's tone should be expressed in communication across all platforms. |
| `verbal_identity.key_vocabulary`     | verbal_identity           | Preferred and prohibited terms that align with the brand’s messaging. |
| `verbal_identity.boilerplate_copy`   | verbal_identity           | Pre-approved text for specific use cases, such as "About Us" sections or product descriptions. |
| `verbal_identity.storytelling_guidelines` | verbal_identity       | Principles for narrating the brand’s story.                        |
| `verbal_identity.social_media_guidelines` | verbal_identity       | Rules for using brand tone and messaging on various social media platforms. |
| `verbal_identity.email_signature_templates` | verbal_identity    | Guidelines for creating consistent email signatures for employees, including sign-offs and taglines. |
| `verbal_identity.customer_service_scripts` | verbal_identity     | Pre-approved phrases and guidelines for maintaining tone consistency in customer service communication. |
| `verbal_identity.presentation_speech_guidelines` | verbal_identity | Recommendations for maintaining brand tone in spoken presentations and public speaking engagements. |
| `verbal_identity.content_pillars`    | verbal_identity           | Core themes or topics that guide all content creation, ensuring alignment with brand values. |
| `verbal_identity.seo_keywords`       | verbal_identity           | Primary and secondary SEO keywords that should be integrated into brand messaging. |
| `verbal_identity.advertising_copy_guidelines` | verbal_identity  | Instructions for creating ad copy that aligns with the brand's tone and style. |
| `verbal_identity.press_release_templates` | verbal_identity      | Pre-defined templates and guidelines for writing brand-consistent press releases. |
| `verbal_identity.blog_post_tone`     | verbal_identity           | Guidelines for the tone, style, and structure of blog posts.       |
| `verbal_identity.newsletter_tone`    | verbal_identity           | Guidelines for maintaining tone and style in newsletters and email campaigns. |
| `verbal_identity.faq_guidelines`     | verbal_identity           | Instructions for maintaining brand tone in frequently asked questions or support documents. |
| `verbal_identity.video_script_guidelines` | verbal_identity      | Rules for maintaining brand voice in video scripts, voiceovers, or subtitles. |
| `verbal_identity.podcast_transcription_tone` | verbal_identity   | Guidelines for how tone should be reflected in podcast transcriptions or summaries. |
| `verbal_identity.testimonial_format` | verbal_identity           | Standardised phrasing and tone for presenting customer testimonials. |
| `verbal_identity.quotes_and_taglines` | verbal_identity         | Approved quotes, taglines, and short-form messaging that reflect the brand identity. |
| `verbal_identity.internal_communications_tone` | verbal_identity | Guidelines for tone in internal communications such as emails, memos, and newsletters. |
| `verbal_identity.external_communications_tone` | verbal_identity | Rules for maintaining brand tone in external communications like PR statements and investor relations. |

### **4. Application**

The **Application** category outlines how brand elements are used across various channels, such as **social media, marketing materials, digital platforms**, and **internal communications**. This ensures that your brand is consistently represented in every context.

| **Label**                         | **Parent Key**        | **Description**                                                    |
|------------------------------------|-----------------------|--------------------------------------------------------------------|
| `application.marketing_materials`  | application           | Rules for using brand elements in brochures, posters, and advertisements. |
| `application.digital_platforms`    | application           | Guidelines for applying brand identity on websites, apps, and email signatures. |
| `application.internal_communications` | application        | How to apply brand elements in internal emails, presentations, and memos. |
| `application.generative_ai`        | application           | Guidelines for applying brand identity when using generative AI. |
| `application.events_and_sponsorships`| application         | Guidelines for representing the brand at events, trade shows, and sponsorships. |
| `application.product_packaging`    | application           | Rules for applying brand elements on packaging, labels, and unboxing experiences. |
| `application.print_media`          | application           | Guidelines for applying brand elements in magazines, newspapers, and direct mail. |
| `application.video_content`        | application           | Rules for maintaining brand consistency in branded videos, webinars, and tutorials. |
| `application.physical_spaces`      | application           | Guidelines for representing the brand in retail environments and physical spaces. |
| `application.advertising_campaigns`| application           | Standards for using brand elements in digital ads, billboards, and commercials. |
| `application.employee_branding`    | application           | Rules for branded apparel, office stationery, and workplace decor. |
| `application.customer_support`     | application           | Guidelines for representing the brand in customer service interactions and chatbots. |
| `application.branded_merchandise`  | application           | Instructions for branded clothing, accessories, and gifts. |
| `application.podcasting_and_audio` | application           | Guidelines for applying audio branding in podcasts and voiceovers. |
| `application.recruitment_and_employer_branding` | application | Standards for employer branding in job postings, videos, and onboarding. |
| `application.press_releases`       | application           | Guidelines for applying brand elements in press releases and media kits. |
| `application.investor_communications`| application         | Rules for brand representation in investor presentations and reports. |
| `application.training_materials`   | application           | Guidelines for applying brand identity in training and e-learning content. |
| `application.website_and_blog`     | application           | Rules for applying brand elements in website copy, blogs, and landing pages. |


## **Extending the BrandoLang Taxonomy**

BrandoLang’s taxonomy is **extensible**, allowing you to add new elements, fields, or categories as your brand evolves. This ensures that your brand guidelines remain relevant and comprehensive, even as your brand adapts to new opportunities or markets.

For example, if your brand introduces a new product line, you can extend the taxonomy to include new application elements such as `packaging_guidelines` or `event_branding`.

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

The BrandoLang Taxonomy provides a robust, flexible, and structured approach to managing brand guidelines. It enables organisations to define and maintain a consistent brand identity across all touchpoints, whether in human-generated content, design elements, or AI-driven outputs.

By using the BrandoLang Taxonomy, you ensure that your brand’s guidelines are always clear, organised, and ready to be implemented, no matter how your brand evolves over time.