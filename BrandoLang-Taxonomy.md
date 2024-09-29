# Introduction to the BrandoLang Taxonomy

The **BrandoLang Taxonomy** provides a structured and hierarchical vocabulary for defining and managing your brand's guidelines. It’s designed to capture every aspect of your brand's **Research, Strategy, Visual Identity, Verbal Identity, and Application**, ensuring that every element of your brand is consistently represented across all platforms, whether it's human designed or AI generated content.

Using BrandoLang Taxonomy, ensures that your brand's identity is clearly articulated, making it easier for internal teams, partners, and AI systems to maintain consistency and alignment with your brand’s values and messaging.

## Why Use the BrandoLang Taxonomy?

The BrandoLang Taxonomy serves as a **universal language** for defining brand guidelines, providing:

- **Consistency**: Establishes a unified structure for how brand elements should be represented and applied.
- **Scalability**: Adapts to the evolving needs of your brand, allowing you to add new elements or categories as needed.
- **Integration**: Enables seamless integration with design workflows, content management systems, generative AI chat systems, and collaboration tools.

# The Core Categories of BrandoLang Taxonomy

The BrandoLang Taxonomy is organised into five main categories, each covering a critical aspect of your brand guidelines:

## 1. Brand Strategy

The **Brand Strategy** category defines the fundamental elements of your brand’s identity, including its **mission, vision, values**, and **positioning**. This section ensures that everyone understands what the brand stands for and how it differentiates itself in the market.

| **Field**                 | **Type**             | **Description**                                                    |
|:--------------------------|:--------------------|:--------------------------------------------------------------------|
| `mission`                 | String               | The brand's overarching purpose, defining why it exists and what it aims to achieve. |
| `vision`                  | String               | The long-term goals and aspirations that the brand strives to accomplish in the future. |
| `values`                  | Array of Strings     | The core principles and beliefs that guide the brand's actions, decisions, and messaging. |
| `positioning`             | Object               | The brand's positioning in the market, including how it differentiates itself from competitors and resonates with customers. |
| `brand_personality`       | Object               | Characteristics that describe the brand as if it were a person, including traits like "friendly," "innovative," or "trustworthy." |
| `brand_promise`           | String               | A concise statement that captures the brand's commitment to its customers and what they can expect. |
| `target_audience`         | Object               | Details about the primary and secondary audiences the brand aims to reach, including demographics, psychographics, and needs. |
| `brand_story`             | String               | The narrative that captures the brand’s history, evolution, and the journey that shaped its identity. |
| `unique_selling_proposition` | String     | A statement that highlights the brand's unique selling proposition (USP) benefits and why it's different from competitors. |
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

### **1A. Extended Table for Brand Strategy**

| **Field**                 | **Type**             | **Description**                                                    |
|:--------------------------|:--------------------|:--------------------------------------------------------------------|
| `brand_strategy.mission`                | brand_strategy        | The brand's overarching purpose, defining why it exists and what it aims to achieve. |
| `brand_strategy.vision`                 | brand_strategy        | The long-term goals and aspirations that the brand strives to accomplish in the future. |
| `brand_strategy.values`                 | brand_strategy        | The core principles and beliefs that guide the brand's actions, decisions, and messaging. |
| `brand_strategy.positioning`            | brand_strategy        | The brand's positioning in the market, including how it differentiates itself from competitors and resonates with customers. |
| `brand_strategy.brand_personality`      | brand_strategy        | Characteristics that describe the brand as if it were a person, such as traits like "friendly," "innovative," or "trustworthy." |
| `brand_strategy.brand_promise`          | brand_strategy        | A concise statement that captures the brand's commitment to its customers and what they can expect. |
| `brand_strategy.target_audience`        | brand_strategy        | Details about the primary and secondary audiences, including demographics, psychographics, and needs. |
| `brand_strategy.brand_story`            | brand_strategy        | The narrative that captures the brand’s history, evolution, and the journey that shaped its identity. |
| `brand_strategy.unique_selling_proposition` | brand_strategy | A statement that highlights the brand's unique selling proposition (USP) benefits and why it's different from competitors. |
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

## **2. Visual Identity**

The **Visual Identity** category covers all the elements that define how your brand looks and feels. This includes **logos, colours, typography**, and **imagery styles**, ensuring that your brand is represented visually in a consistent and recognisable way.


| **Field**                 | **Type**             | **Description**                                                    |
|:--------------------------|:--------------------|:--------------------------------------------------------------------|
| `logo`                      | Object     | Details and rules for using the brand's logos, including primary, secondary, monochrome, and icon versions. |
| `colours`                   | Object     | The brand's official colour palette, with hex codes, RGB values, CMYK values, and usage guidelines for digital and print applications. |
| `typography`                | Object     | Specifications for the brand's fonts, including sizes, styles, line heights, and spacing for headings, body text, and captions. |
| `imagery`                   | Object     | Guidelines for photography, illustrations, and other imagery styles that represent the brand’s visual identity. |
| `photography`               | Object     | Comprehensive guidelines for how photography should represent the brand, including style, composition, lighting, subjects, and post-processing techniques. |
| `iconography`               | Object     | Rules and specifications for using icons, including sizes, styles, colours, and contexts of use. |
| `patterns_and_textures`     | Object     | Approved patterns, textures, and background elements, with details on how to apply them across various brand materials. |
| `animations_and_motion`     | Object     | Guidelines for using animations and motion graphics, including preferred styles, transition effects, and animation speed. |
| `illustrations`             | Object     | Details about the brand's illustration style, including line weights, colours, and subject matter. |
| `infographics`              | Object     | Rules for creating infographics, including colour schemes, typography, icon usage, and data representation styles. |
| `layout_and_grids`          | Object     | Guidelines for using grids, margins, padding, and spacing to maintain consistent layouts across different materials. |
| `buttons_and_ctas`          | Object     | Specifications for button styles, call-to-action (CTA) elements, hover effects, and interaction states. |
| `charts_and_graphs`         | Object     | Instructions for maintaining consistency in data visualisations, including colour schemes, fonts, and line styles. |
| `backgrounds`               | Object     | Approved background styles, colours, gradients, and patterns that can be used in brand materials. |
| `video_style`               | Object     | Guidelines for video content, including video resolution, frame rates, overlay styles, and overall branding in videos. |
| `borders_and_lines`         | Object     | Rules for using borders, lines, and dividers, including thickness, colour, and style. |
| `shadow_and_lighting`       | Object     | Guidelines for applying shadows and lighting effects to maintain a consistent visual identity. |
| `image_filters`             | Object     | Specifications for using filters and overlays on imagery to ensure consistency in visual tone. |
| `watermarks`                | Object     | Instructions on how and where to apply watermarks to protect brand assets without overpowering the imagery. |
| `3d_elements`               | Object     | Guidelines for incorporating 3D elements, including style, colours, and how they interact with other visual elements. |
| `brand_environment_designs` | Object     | Standards for how the brand identity should be represented in physical spaces like office designs, event booths, and retail stores. |
| `icon_sets`                 | Object     | Details about specific icon sets used by the brand, including styles, sizes, and usage contexts. |


### **2A. Extended Table for Visual Identity**

| **Field**                 | **Type**             | **Description**                                                    |
|:--------------------------|:--------------------|:--------------------------------------------------------------------|
| `visual_identity.logo`                       | visual_identity       | Details and rules for using the brand's logos, including primary, secondary, monochrome, and icon versions. |
| `visual_identity.colours`                    | visual_identity       | The brand's official colour palette, with hex codes, RGB values, CMYK values, and usage guidelines for digital and print. |
| `visual_identity.typography`                 | visual_identity       | Specifications for the brand's fonts, sizes, styles, line heights, and spacing for headings, body text, and captions. |
| `visual_identity.imagery`                    | visual_identity       | Guidelines for photography, illustrations, and other imagery styles that represent the brand’s visual identity. |
| `visual_identity.photography`                | visual_identity       | Comprehensive guidelines for how photography should represent the brand, including style, composition, lighting, subjects, and post-processing techniques. |
| `visual_identity.iconography`                | visual_identity       | Rules and specifications for using icons, including sizes, styles, colours, and contexts of use. |
| `visual_identity.patterns_and_textures`      | visual_identity       | Approved patterns, textures, and background elements, with details on how to apply them across brand materials. |
| `visual_identity.animations_and_motion`      | visual_identity       | Guidelines for using animations and motion graphics, including styles, transition effects, and animation speed. |
| `visual_identity.illustrations`              | visual_identity       | Details about the brand's illustration style, including line weights, colours, and subject matter. |
| `visual_identity.infographics`               | visual_identity       | Rules for creating infographics, including colour schemes, typography, icon usage, and data representation styles. |
| `visual_identity.layout_and_grids`           | visual_identity       | Guidelines for using grids, margins, padding, and spacing to maintain consistent layouts across different materials. |
| `visual_identity.buttons_and_ctas`           | visual_identity       | Specifications for button styles, call-to-action (CTA) elements, hover effects, and interaction states. |
| `visual_identity.charts_and_graphs`          | visual_identity       | Instructions for maintaining consistency in data visualisations, including colour schemes and fonts. |
| `visual_identity.backgrounds`                | visual_identity       | Approved background styles, colours, gradients, and patterns that can be used in brand materials. |
| `visual_identity.video_style`                | visual_identity       | Guidelines for video content, including video resolution, frame rates, overlay styles, and overall branding in videos. |
| `visual_identity.borders_and_lines`          | visual_identity       | Rules for using borders, lines, and dividers, including thickness, colour, and style. |
| `visual_identity.shadow_and_lighting`        | visual_identity       | Guidelines for applying shadows and lighting effects to maintain consistency in visual identity. |
| `visual_identity.image_filters`              | visual_identity       | Specifications for using filters and overlays on imagery to ensure visual consistency. |
| `visual_identity.watermarks`                 | visual_identity       | Instructions on how and where to apply watermarks to protect brand assets without overpowering the imagery. |
| `visual_identity.3d_elements`                | visual_identity       | Guidelines for incorporating 3D elements, including style, colours, and how they interact with other visual elements. |
| `visual_identity.brand_environment_designs`  | visual_identity       | Standards for representing the brand identity in physical spaces like office designs, event booths, and retail stores. |
| `visual_identity.icon_sets`                  | visual_identity       | Details about specific icon sets used by the brand, including styles, sizes, and usage contexts. |

This addition ensures that **photography** is clearly defined and integrated into the broader visual identity guidelines, providing detailed instructions for maintaining a consistent photographic style across all brand touchpoints.

## **3. Verbal Identity**

The **Verbal Identity** category captures how your brand communicates through language. This includes the brand’s **tone of voice, key vocabulary, storytelling guidelines**, and **boilerplate copy**, ensuring that your messaging is consistent across all written and spoken content.

| **Field**                 | **Type**             | **Description**                                                    |
|:--------------------------|:--------------------|:--------------------------------------------------------------------|
| `tone_of_voice`               | Object     | Defines how the brand's tone should be expressed, including tone descriptors (e.g., friendly, authoritative) and examples. |
| `key_vocabulary`              | Object     | Preferred and prohibited terms that align with the brand’s messaging, ensuring consistency in language across all content. |
| `boilerplate_copy`            | Object     | Pre-approved text for specific use cases, such as "About Us" sections, product descriptions, and company overviews. |
| `storytelling_guidelines`     | Object     | Principles for narrating the brand’s story, ensuring consistent themes, tone, and message delivery. |
| `social_media_guidelines`     | Object     | Rules for maintaining brand tone and voice across different social media platforms, including hashtags, engagement, and post types. |
| `email_signature_templates`   | Object     | Templates and guidelines for creating consistent email signatures for employees, including sign-offs, taglines, and contact details. |
| `customer_service_scripts`    | Object     | Pre-approved phrases and guidelines to maintain brand tone during customer interactions, ensuring consistency across phone, email, and chat communications. |
| `presentation_speech_guidelines` | Object  | Recommendations for maintaining brand tone and vocabulary in spoken presentations, webinars, and public speaking engagements. |
| `content_pillars`             | Object     | Core themes or topics that guide all content creation, ensuring alignment with the brand's values and messaging strategy. |
| `seo_keywords`                | Object     | A list of primary and secondary SEO keywords that should be integrated into brand messaging to maintain consistency across digital content. |
| `advertising_copy_guidelines` | Object     | Instructions for creating ad copy that aligns with the brand's tone, style, and messaging for different advertising platforms. |
| `press_release_templates`     | Object     | Pre-defined templates and guidelines for writing press releases that accurately reflect the brand's voice and key messages. |
| `blog_post_tone`              | Object     | Specific guidelines for the tone, style, and structure of blog posts to ensure consistency in long-form content. |
| `newsletter_tone`             | Object     | Guidelines for maintaining the brand's tone and style in newsletters and email campaigns. |
| `faq_guidelines`              | Object     | Instructions on how to maintain brand tone and vocabulary in frequently asked questions or support documents. |
| `video_script_guidelines`     | Object     | Rules for maintaining brand voice and messaging in video scripts, voiceovers, or subtitles. |
| `podcast_transcription_tone`  | Object     | Guidelines for how the brand's tone should be reflected in podcast transcriptions or summaries. |
| `testimonial_format`          | Object     | Standardised phrasing and tone for presenting customer testimonials and case studies. |
| `quotes_and_taglines`         | Object     | Approved quotes, taglines, and short-form messaging that encapsulate the brand’s identity. |
| `internal_communications_tone` | Object    | Guidelines for how the brand's tone should be reflected in internal communications such as emails, memos, and employee newsletters. |
| `external_communications_tone` | Object    | Rules for maintaining brand tone in external communications such as PR statements, investor relations, and partnerships. |


### **3A. Extended Table for Verbal Identity**

| **Field**                 | **Type**             | **Description**                                                    |
|:--------------------------|:--------------------|:--------------------------------------------------------------------|
| `verbal_identity.tone_of_voice`            | verbal_identity       | Defines how the brand's tone should be expressed, including descriptors and examples across all communication channels. |
| `verbal_identity.key_vocabulary`           | verbal_identity       | Preferred and prohibited terms that align with the brand’s messaging, ensuring consistency in language across all content. |
| `verbal_identity.boilerplate_copy`         | verbal_identity       | Pre-approved text for specific use cases, such as "About Us" sections, product descriptions, and company overviews. |
| `verbal_identity.storytelling_guidelines`  | verbal_identity       | Principles for narrating the brand’s story, ensuring consistent themes, tone, and message delivery. |
| `verbal_identity.social_media_guidelines`  | verbal_identity       | Rules for maintaining brand tone and voice across different social media platforms, including hashtags, engagement, and post types. |
| `verbal_identity.email_signature_templates`| verbal_identity       | Templates and guidelines for creating consistent email signatures for employees, including sign-offs, taglines, and contact details. |
| `verbal_identity.customer_service_scripts` | verbal_identity       | Pre-approved phrases and guidelines to maintain brand tone during customer interactions. |
| `verbal_identity.presentation_speech_guidelines` | verbal_identity | Recommendations for maintaining brand tone in spoken presentations, webinars, and public speaking engagements. |
| `verbal_identity.content_pillars`          | verbal_identity       | Core themes or topics that guide all content creation, ensuring alignment with the brand's values and messaging strategy. |
| `verbal_identity.seo_keywords`             | verbal_identity       | A list of primary and secondary SEO keywords that should be integrated into brand messaging. |
| `verbal_identity.advertising_copy_guidelines` | verbal_identity    | Instructions for creating ad copy that aligns with the brand's tone, style, and messaging for different advertising platforms. |
| `verbal_identity.press_release_templates`  | verbal_identity       | Pre-defined templates and guidelines for writing press releases that reflect the brand's voice and key messages. |
| `verbal_identity.blog_post_tone`           | verbal_identity       | Specific guidelines for the tone, style, and structure of blog posts. |
| `verbal_identity.newsletter_tone`          | verbal_identity       | Guidelines for maintaining the brand's tone and style in newsletters and email campaigns. |
| `verbal_identity.faq_guidelines`           | verbal_identity       | Instructions on how to maintain brand tone and vocabulary in frequently asked questions or support documents. |
| `verbal_identity.video_script_guidelines`  | verbal_identity       | Rules for maintaining brand voice and messaging in video scripts, voiceovers, or subtitles. |
| `verbal_identity.podcast_transcription_tone` | verbal_identity     | Guidelines for how the brand's tone should be reflected in podcast transcriptions or summaries. |
| `verbal_identity.testimonial_format`       | verbal_identity       | Standardised phrasing and tone for presenting customer testimonials and case studies. |
| `verbal_identity.quotes_and_taglines`      | verbal_identity       | Approved quotes, taglines, and short-form messaging that reflect the brand’s identity. |
| `verbal_identity.internal_communications_tone` | verbal_identity   | Guidelines for how the brand's tone should be reflected in internal communications such as emails, memos, and employee newsletters. |
| `verbal_identity.external_communications_tone` | verbal_identity   | Rules for maintaining brand tone in external communications like PR statements and investor relations. |

## 4. Application

The **Application** category outlines how brand elements are used across various channels, such as **social media, marketing materials, digital platforms**, and **internal communications**. This ensures that your brand is consistently represented in every context.


| **Field**                 | **Type**             | **Description**                                                    |
|:--------------------------|:--------------------|:--------------------------------------------------------------------|
| `social_media`                | Object     | Guidelines for applying brand elements on various social media platforms like LinkedIn, Twitter, Instagram, Facebook, and TikTok. |
| `marketing_materials`         | Object     | Rules for using brand elements in brochures, posters, flyers, and advertisements. |
| `digital_platforms`           | Object     | Guidelines for applying brand identity on websites, mobile apps, email templates, and other digital interfaces. |
| `internal_communications`     | Object     | How to apply brand elements in internal communications such as employee emails, newsletters, presentations, and memos. |
| `presentations_and_slides`    | Object     | Guidelines for using brand elements in PowerPoint, Google Slides, or other presentation software. |
| `packaging_and_labels`        | Object     | Rules for applying brand elements to product packaging, labels, and unboxing experiences. |
| `events_and_sponsorships`     | Object     | Guidelines for representing the brand at events, conferences, trade shows, and sponsorships, including booth design, banners, and promotional materials. |
| `merchandise_and_swag`        | Object     | Instructions for applying brand elements on branded merchandise, clothing, accessories, and giveaway items. |
| `advertising_campaigns`       | Object     | Guidelines for incorporating brand elements in digital ads, print ads, billboards, and radio/TV commercials. |
| `recruitment_materials`       | Object     | Standards for applying the brand identity in job postings, recruitment videos, onboarding kits, and career pages. |
| `training_and_e-learning`     | Object     | Guidelines for using brand elements in training materials, e-learning modules, and educational resources. |
| `press_releases_and_pr`       | Object     | Rules for incorporating brand identity in press releases, media kits, public statements, and interviews. |
| `investor_relations`          | Object     | Guidelines for applying brand elements in investor presentations, annual reports, and shareholder communications. |
| `videos_and_webinars`         | Object     | Specifications for using brand elements in video content, webinars, tutorials, and other multimedia formats. |
| `podcasts_and_audio_content`  | Object     | Guidelines for maintaining brand identity in podcast episodes, intros/outros, and other audio content. |
| `physical_spaces`             | Object     | Standards for representing the brand in physical environments like offices, retail stores, pop-up shops, and branded environments. |
| `packaging_designs`           | Object     | Detailed instructions for using brand elements in product packaging, including boxes, bags, wrapping, and inserts. |
| `customer_support_materials`  | Object     | Guidelines for applying brand identity in customer support scripts, FAQs, help desk articles, and live chat interactions. |
| `web_banners_and_ads`         | Object     | Rules for incorporating brand elements in web banners, display ads, and retargeting ads across different platforms. |
| `branded_documents`           | Object     | Guidelines for creating branded documents such as letterheads, invoices, reports, contracts, and forms. |
| `employee_handbooks_and_guides` | Object   | Standards for applying brand elements in employee handbooks, training manuals, and company guides. |
| `digital_signage`             | Object     | Instructions for using brand elements in digital signage for events, offices, and public spaces. |
| `generative_ai`               | Object     | Guidelines for applying brand identity when using generative AI, including prompt templates, validation rules, and quality assurance processes for content creation. |

### **4A. Extended Table for Application**

| **Field**                 | **Type**             | **Description**                                                    |
|:--------------------------|:--------------------|:--------------------------------------------------------------------|
| `application.social_media`                 | application           | Guidelines for applying brand elements on platforms like LinkedIn, Twitter, Instagram, Facebook, and TikTok. |
| `application.marketing_materials`          | application           | Rules for using brand elements in brochures, posters, flyers, and advertisements. |
| `application.digital_platforms`            | application           | Guidelines for applying brand identity on websites, mobile apps, email templates, and other digital interfaces. |
| `application.internal_communications`      | application           | How to apply brand elements in internal communications such as employee emails, newsletters, presentations, and memos. |
| `application.presentations_and_slides`     | application           | Guidelines for using brand elements in PowerPoint, Google Slides, or other presentation software. |
| `application.packaging_and_labels`         | application           | Rules for applying brand elements to product packaging, labels, and unboxing experiences. |
| `application.events_and_sponsorships`      | application           | Guidelines for representing the brand at events, conferences, trade shows, and sponsorships. |
| `application.merchandise_and_swag`         | application           | Instructions for applying brand elements on branded merchandise, clothing, accessories, and giveaway items. |
| `application.advertising_campaigns`        | application           | Guidelines for incorporating brand elements in digital ads, print ads, billboards, and radio/TV commercials. |
| `application.recruitment_materials`        | application           | Standards for applying the brand identity in job postings, recruitment videos, onboarding kits, and career pages. |
| `application.training_and_e-learning`      | application           | Guidelines for using brand elements in training materials, e-learning modules, and educational resources. |
| `application.press_releases_and_pr`        | application           | Rules for incorporating brand identity in press releases, media kits, public statements, and interviews. |
| `application.investor_relations`           | application           | Guidelines for applying brand elements in investor presentations, annual reports, and shareholder communications. |
| `application.videos_and_webinars`          | application           | Specifications for using brand elements in video content, webinars, tutorials, and other multimedia formats. |
| `application.podcasts_and_audio_content`   | application           | Guidelines for maintaining brand identity in podcast episodes, intros/outros, and other audio content. |
| `application.physical_spaces`              | application           | Standards for representing the brand in physical environments like offices, retail stores, pop-up shops, and branded environments. |
| `application.packaging_designs`            | application           | Detailed instructions for using brand elements in product packaging, including boxes, bags, wrapping, and inserts. |
| `application.customer_support_materials`   | application           | Guidelines for applying brand identity in customer support scripts, FAQs, help desk articles, and live chat interactions. |
| `application.web_banners_and_ads`          | application           | Rules for incorporating brand elements in web banners, display ads, and retargeting ads across different platforms. |
| `application.branded_documents`            | application           | Guidelines for creating branded documents such as letterheads, invoices, reports, contracts, and forms. |
| `application.employee_handbooks_and_guides` | application          | Standards for applying brand elements in employee handbooks, training manuals, and company guides. |
| `application.digital_signage`              | application           | Instructions for using brand elements in digital signage for events, offices, and public spaces. |
| `application.generative_ai`                | application           | Guidelines for applying brand identity when using generative AI, including prompt templates, validation rules, and quality assurance processes. |


## Extending the BrandoLang Taxonomy

BrandoLang’s taxonomy is **extensible**, allowing you to add new elements, fields, or categories as your brand evolves. This ensures that your brand guidelines remain relevant and comprehensive, even as your brand adapts to new opportunities or markets.

For example, if your brand introduces a new product line, you can extend the taxonomy to include new application elements such as `packaging_guidelines` or `event_branding`.

## **Hierarchical Structure of the BrandoLang Taxonomy**

The BrandoLang Taxonomy is designed to be **hierarchical**, meaning that each category and field can be further divided into more specific elements. This structure allows for a clear and detailed representation of brand guidelines.

### **Hierarchy Example: Visual Identity**
#### **YAML Example: Visual Identity**

```yaml
visual_identity:
  logo:
    primary_logo:
      file_url: "https://s3.amazonaws.com/brand-assets/logo-primary.png"
      clear_space: "Maintain a minimum of 10px clear space around the logo."
      color_variants: 
        - "Full Colour"
        - "Black and White"
      size_restrictions: "Minimum width of 100px for digital use."
  colours:
    primary:
      - name: "Eco Green"
        hex_code: "#34A853"
        rgb: "52, 168, 83"
        cmyk: "79, 0, 95, 0"
        usage: "Primary colour for all branding materials."
      - name: "Earth Brown"
        hex_code: "#8D6E63"
        rgb: "141, 110, 99"
        cmyk: "0, 22, 30, 45"
        usage: "Secondary colour for accents."
    secondary:
      - name: "Sky Blue"
        hex_code: "#87CEEB"
        rgb: "135, 206, 235"
        usage: "Use for highlights and backgrounds."
  typography:
    headings:
      font: "Roboto Bold"
      size: "24px"
      line_height: "1.5"
      usage: "Use for all major headings in marketing materials."
    body_text:
      font: "Open Sans Regular"
      size: "16px"
      line_height: "1.6"
      usage: "Use for paragraphs and detailed information."
  photography:
    style: "Natural, candid, and authentic."
    composition: "Follow the rule of thirds with minimal distractions."
    lighting: "Soft, natural light is preferred."
    color_tone: "Warm and inviting, consistent with the brand's primary colours."
    image_filters: "Apply a slight vignette and warm filter to all images."
  iconography:
    style: "Simple, line-based icons with rounded corners."
    colours: 
      - "Eco Green"
      - "Earth Brown"
    size: "Icons should be used at 24px, 48px, and 96px."
  illustrations:
    style: "Hand-drawn, whimsical, and colourful."
    line_weight: "Consistent with a 2px stroke."
    usage: "Use in infographics and social media posts."
  infographics:
    colour_scheme: "Use primary and secondary colours."
    font: "Roboto Bold for titles, Open Sans Regular for body text."
  animations_and_motion:
    speed: "Smooth and moderate speed, between 2-3 seconds."
    transitions: "Fade-in and slide-left transitions."
  video_style:
    resolution: "1080p"
    frame_rate: "24fps"
    overlay_style: "Include the logo watermark in the bottom-right corner."
```

#### **JSON Example: Visual Identity**

```json
{
  "visual_identity": {
    "logo": {
      "primary_logo": {
        "file_url": "https://s3.amazonaws.com/brand-assets/logo-primary.png",
        "clear_space": "Maintain a minimum of 10px clear space around the logo.",
        "color_variants": [
          "Full Colour",
          "Black and White"
        ],
        "size_restrictions": "Minimum width of 100px for digital use."
      }
    },
    "colours": {
      "primary": [
        {
          "name": "Eco Green",
          "hex_code": "#34A853",
          "rgb": "52, 168, 83",
          "cmyk": "79, 0, 95, 0",
          "usage": "Primary colour for all branding materials."
        },
        {
          "name": "Earth Brown",
          "hex_code": "#8D6E63",
          "rgb": "141, 110, 99",
          "cmyk": "0, 22, 30, 45",
          "usage": "Secondary colour for accents."
        }
      ],
      "secondary": [
        {
          "name": "Sky Blue",
          "hex_code": "#87CEEB",
          "rgb": "135, 206, 235",
          "usage": "Use for highlights and backgrounds."
        }
      ]
    },
    "typography": {
      "headings": {
        "font": "Roboto Bold",
        "size": "24px",
        "line_height": "1.5",
        "usage": "Use for all major headings in marketing materials."
      },
      "body_text": {
        "font": "Open Sans Regular",
        "size": "16px",
        "line_height": "1.6",
        "usage": "Use for paragraphs and detailed information."
      }
    },
    "photography": {
      "style": "Natural, candid, and authentic.",
      "composition": "Follow the rule of thirds with minimal distractions.",
      "lighting": "Soft, natural light is preferred.",
      "color_tone": "Warm and inviting, consistent with the brand's primary colours.",
      "image_filters": "Apply a slight vignette and warm filter to all images."
    },
    "iconography": {
      "style": "Simple, line-based icons with rounded corners.",
      "colours": [
        "Eco Green",
        "Earth Brown"
      ],
      "size": "Icons should be used at 24px, 48px, and 96px."
    },
    "illustrations": {
      "style": "Hand-drawn, whimsical, and colourful.",
      "line_weight": "Consistent with a 2px stroke.",
      "usage": "Use in infographics and social media posts."
    },
    "infographics": {
      "colour_scheme": "Use primary and secondary colours.",
      "font": "Roboto Bold for titles, Open Sans Regular for body text."
    },
    "animations_and_motion": {
      "speed": "Smooth and moderate speed, between 2-3 seconds.",
      "transitions": "Fade-in and slide-left transitions."
    },
    "video_style": {
      "resolution": "1080p",
      "frame_rate": "24fps",
      "overlay_style": "Include the logo watermark in the bottom-right corner."
    }
  }
}
```

In this example, `visual_identity` is the parent category, and `logo`, `colours`, `typography`, `photography` etc are subcategories. This hierarchical structure makes it easy to manage and navigate brand elements.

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

### **Example of a Complete BrandoLang Taxonomy**

#### **YAML Example: Best Practices and Complete BrandoLang Taxonomy**

```yaml
brandoLang_taxonomy:
  best_practices:
    - Start_Broad_Then_Go_Deep: "Begin with the main categories (e.g., Strategy, Visual Identity) and then add more detail as needed."
    - Keep_It_Consistent: "Ensure that the taxonomy is used consistently across all brand elements, whether defining colours, tone of voice, or application guidelines."
    - Review_and_Update_Regularly: "As your brand evolves, review the taxonomy periodically to ensure it remains up-to-date and relevant."

  taxonomy_example:
    strategy:
      mission: "To provide eco-friendly products that inspire sustainable living."
      vision: "To lead the market in sustainable solutions and become a global eco-conscious brand."
      values:
        - "Sustainability"
        - "Innovation"
        - "Community"
      positioning:
        3cs:
          company_analysis: "We offer high-quality, sustainable products made from ethically sourced materials."
          competitor_analysis: "Our competitors focus on affordability, but they often compromise on sustainability."
          customer_insights: "Our customers value eco-friendly, durable, and stylish products."

    visual_identity:
      logo:
        primary_logo:
          file_url: "https://s3.amazonaws.com/brand-assets/logo-primary.png"
          clear_space: "Maintain a minimum of 10px clear space around the logo."
      colours:
        primary:
          - name: "Eco Green"
            hex_code: "#34A853"
            usage: "Primary colour for all branding materials."
        secondary:
          - name: "Sky Blue"
            hex_code: "#87CEEB"
            usage: "Use for highlights and backgrounds."
      typography:
        headings:
          font: "Roboto Bold"
          size: "24px"
        body_text:
          font: "Open Sans Regular"
          size: "16px"
      photography:
        style: "Natural, candid, and authentic."
        lighting: "Soft, natural light is preferred."

    verbal_identity:
      tone_of_voice:
        descriptors:
          - "Friendly"
          - "Knowledgeable"
          - "Empathetic"
      key_vocabulary:
        preferred_terms:
          - "Eco-friendly"
          - "Sustainable"
        prohibited_terms:
          - "Cheap"
          - "Disposable"
      boilerplate_copy:
        about_us: "We believe in creating sustainable solutions for a better tomorrow."

    application:
      social_media:
        linkedin:
          logo_usage: "Always place the logo in the bottom-right corner with a clear space of 10px."
          tone_of_voice: "Professional and friendly"
      marketing_materials:
        brochures:
          colour_scheme: "Use primary and secondary colours."
          font: "Roboto for headings, Open Sans for body text."
      generative_ai:
        prompt_templates: "Incorporate the brand's tone and style when generating content."
        quality_assurance: "Ensure content reflects the brand’s tone of voice and visual identity."
```

#### **JSON Example: Best Practices and Complete BrandoLang Taxonomy**

```json
{
  "brandoLang_taxonomy": {
    "best_practices": [
      {
        "Start_Broad_Then_Go_Deep": "Begin with the main categories (e.g., Strategy, Visual Identity) and then add more detail as needed."
      },
      {
        "Keep_It_Consistent": "Ensure that the taxonomy is used consistently across all brand elements, whether defining colours, tone of voice, or application guidelines."
      },
      {
        "Review_and_Update_Regularly": "As your brand evolves, review the taxonomy periodically to ensure it remains up-to-date and relevant."
      }
    ],
    "taxonomy_example": {
      "strategy": {
        "mission": "To provide eco-friendly products that inspire sustainable living.",
        "vision": "To lead the market in sustainable solutions and become a global eco-conscious brand.",
        "values": [
          "Sustainability",
          "Innovation",
          "Community"
        ],
        "positioning": {
          "3cs": {
            "company_analysis": "We offer high-quality, sustainable products made from ethically sourced materials.",
            "competitor_analysis": "Our competitors focus on affordability, but they often compromise on sustainability.",
            "customer_insights": "Our customers value eco-friendly, durable, and stylish products."
          }
        }
      },
      "visual_identity": {
        "logo": {
          "primary_logo": {
            "file_url": "https://s3.amazonaws.com/brand-assets/logo-primary.png",
            "clear_space": "Maintain a minimum of 10px clear space around the logo."
          }
        },
        "colours": {
          "primary": [
            {
              "name": "Eco Green",
              "hex_code": "#34A853",
              "usage": "Primary colour for all branding materials."
            }
          ],
          "secondary": [
            {
              "name": "Sky Blue",
              "hex_code": "#87CEEB",
              "usage": "Use for highlights and backgrounds."
            }
          ]
        },
        "typography": {
          "headings": {
            "font": "Roboto Bold",
            "size": "24px"
          },
          "body_text": {
            "font": "Open Sans Regular",
            "size": "16px"
          }
        },
        "photography": {
          "style": "Natural, candid, and authentic.",
          "lighting": "Soft, natural light is preferred."
        }
      },
      "verbal_identity": {
        "tone_of_voice": {
          "descriptors": [
            "Friendly",
            "Knowledgeable",
            "Empathetic"
          ]
        },
        "key_vocabulary": {
          "preferred_terms": [
            "Eco-friendly",
            "Sustainable"
          ],
          "prohibited_terms": [
            "Cheap",
            "Disposable"
          ]
        },
        "boilerplate_copy": {
          "about_us": "We believe in creating sustainable solutions for a better tomorrow."
        }
      },
      "application": {
        "social_media": {
          "linkedin": {
            "logo_usage": "Always place the logo in the bottom-right corner with a clear space of 10px.",
            "tone_of_voice": "Professional and friendly"
          }
        },
        "marketing_materials": {
          "brochures": {
            "colour_scheme": "Use primary and secondary colours.",
            "font": "Roboto for headings, Open Sans for body text."
          }
        },
        "generative_ai": {
          "prompt_templates": "Incorporate the brand's tone and style when generating content.",
          "quality_assurance": "Ensure content reflects the brand’s tone of voice and visual identity."
        }
      }
    }
  }
}
```

## **Footnote**

The BrandoLang Taxonomy provides a robust, flexible, and structured approach to managing brand guidelines. It enables organisations to define and maintain a consistent brand identity across all touchpoints, whether in human-generated content, design elements, or AI-driven outputs.

By using the BrandoLang Taxonomy, you ensure that your brand’s guidelines are always clear, organised, and ready to be implemented, no matter how your brand evolves over time.