# **BrandoLang Configuration Syntax**

This page provides a detailed description of the **BrandoLang Syntax**, helping you understand how to read or author brand guidelines effectively. The **BrandoLang language** is designed to be straightforward, allowing brand managers, designers, copywriters, and AI systems to work seamlessly with brand guidelines. 

BrandoLang is primarily written in **YAML** format, chosen for its readability and flexibility in handling complex brand structures and elements.

## **YAML: The Building Block of BrandoLang**

BrandoLang uses **YAML** configurations as its fundamental building block, making it intuitive and easy to define brand elements such as **Strategy, Visual Identity, Verbal Identity, Application Guidelines**, and **Generative AI**. This structure ensures that even complex brand guidelines can be expressed clearly and applied consistently across your organisation.

## **BrandoLang Taxonomy**

The BrandoLang syntax relies on a predefined **taxonomy** that captures the essential aspects of brand guidelines. This taxonomy includes elements like **tone of voice, colour palettes, typography, messaging frameworks**, and more. It ensures that brand elements are described in a consistent manner, making it easy for both humans and AI systems to interpret and implement the guidelines.

You can learn more about the **taxonomy structure** and how to extend it in the BrandoLang Taxonomy Guide.

## **Dot Notation and Snake_Case**

BrandoLang uses **dot notation** and **snake_case** for its declarations, ensuring that guidelines are both human-readable and machine-friendly.

- **Dot Notation**: Used to represent hierarchical structures. For example, defining a brand's tone of voice as `verbal_identity.tone_of_voice` or specifying a colour as `visual_identity.colours.primary`.
- **Snake_Case**: Used for compound labels, such as `brand_strategy` or `messaging_framework`.

### **Examples**

To describe the primary colour in your brand's palette, you could write:

```yaml
visual_identity:
  colours:
    primary:
      name: "Eco Green"
      hex_code: "#34A853"
```

If you want to specify that the tone of voice should be "friendly and knowledgeable," you can write:

```yaml
verbal_identity:
  tone_of_voice:
    attributes: ["Friendly", "Knowledgeable"]
```

## **Key-Value Pairs in BrandoLang**

The **key-value pair** is the foundational structure in BrandoLang YAML documents. Each item in a BrandoLang document belongs to a dictionary, with the **key** always being a string, and the **value** being a scalar, array, or another dictionary.

For example, to describe a **typography element** used for headings, you might write:

```yaml
visual_identity:
  typography:
    headings:
      font: "Roboto Bold"
      size: "24px"
      line_height: "1.5"
```

In this case:
- The `font`, `size`, and `line_height` are **keys**.
- Their corresponding values are strings that describe the typography style.

### **Defining Multiple Values**

BrandoLang allows you to define multiple values using lists. This is helpful when a brand element applies to more than one category or attribute. For example, you can define multiple colours for different branding purposes:

```yaml
visual_identity:
  colours:
    primary:
      - name: "Eco Green"
        hex_code: "#34A853"
      - name: "Earth Brown"
        hex_code: "#8D6E63"
```

In this case, `colours.primary` includes both "Eco Green" and "Earth Brown," allowing for a richer description of the brand's visual identity.

## **Character Encoding**

BrandoLang configuration files must always be **UTF-8 encoded**. While the delimiters of the language use ASCII characters, BrandoLang accepts non-ASCII characters in keys, values, and comments. This flexibility ensures that any international characters, such as in brand names or descriptions, are fully supported.

## **Validating BrandoLang Syntax**

The BrandoLang syntax is designed to be **clear and logical**, but it’s essential to ensure that your configuration is valid:
- **Dot Notation** helps define hierarchical structures clearly.
- **Snake_Case** keeps compound labels readable and uniform.
- Ensure that all keys match the predefined **BrandoLang taxonomy** to maintain consistency.

### **Example of a BrandoLang Configuration in YAML**

```yaml
organisation:
  brand_strategy:
    mission: "Empowering sustainable living."
    vision: "To lead in eco-friendly solutions."
    values:
      - "Sustainability"
      - "Innovation"
  visual_identity:
    logo:
      primary_logo:
        file_url: "https://s3.amazonaws.com/brand-assets/logo-primary.png"
        clear_space: "Maintain 10px clear space"
    colours:
      primary:
        name: "Eco Green"
        hex_code: "#34A853"
    typography:
      headings:
        font: "Roboto Bold"
        size: "24px"
  verbal_identity:
    tone_of_voice:
      attributes: ["Friendly", "Knowledgeable"]
    boilerplate_copy:
      about_us: "We believe in creating a sustainable future."
```

## **Best Practices for Using BrandoLang Syntax**

- **Keep it Consistent**: Use the predefined taxonomy structure to maintain uniformity across all brand elements.
- **Leverage Lists**: Use lists for keys that require multiple values (e.g., multiple colours or tone attributes).
- **Human-Readable**: Ensure that your BrandoLang documents are easily understandable for anyone who might read them.

## **Final Thoughts**

The BrandoLang syntax is intentionally designed to be **simple, clear**, and **intuitive**. Whether you're defining brand elements for human creators or configuring settings for AI content generation, the BrandoLang syntax ensures that your brand guidelines are **accurately captured** and **effectively implemented** across all touchpoints.

For more information on working with BrandoLang, explore the full **BrandoLang Documentation** and **Taxonomy Guide**.

---

This guide explains how to use **BrandoLang Syntax** effectively, making it easy for brand managers, designers, and AI systems to understand and apply brand guidelines consistently.