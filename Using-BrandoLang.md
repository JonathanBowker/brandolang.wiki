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

### **1. Brand Strategy Use**
Defines how elements related to brand strategy are utilised across different channels, ensuring the brand’s mission, vision, and values are effectively communicated.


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


### **2. Visual Identity Use**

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

### **3. Verbal Identity Use**
Details how verbal elements, such as tone of voice, vocabulary, and boilerplate copy, should be applied across different types of content.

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

### **4. Application Use**
Describes how brand elements should be applied in various **marketing materials, digital platforms, social media**, and **internal communications**.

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

## **Best Practices for Using BrandoLang Data**

- **Be Detailed**: Specify how each brand element should be applied in different contexts to ensure consistency.
- **Maintain Clarity**: Use clear and concise descriptions for each data use category to avoid ambiguity.
- **Regularly Update**: As your brand expands, review and update data uses to accommodate new channels and applications.

### **Example of a Complete BrandoLang Data Use Configuration**

#### **YAML Example for Humans**
```yaml
visual_identity:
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

#### **JSON Equivalent for Machines**
```json
{
  "visual_identity": {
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

The inclusion of both **YAML** and **JSON** formats ensures flexibility and accessibility, catering to different systems and preferences. By utilising these formats, BrandoLang offers a comprehensive and adaptable framework for maintaining brand consistency across all channels and applications.