# **BrandoLang Syntax**

This page provides a detailed description of the **BrandoLang Syntax**, helping you understand how to read or author brand guidelines effectively. The **Brando Language (BrandoLang)** is designed to be simple and straightforward, allowing brand managers, designers, copywriters, and developers to work seamlessly with brand guidelines.

BrandoLang is initially written in **YAML** format by humans because of its readability and flexibility in handling complex brand structures and elements. We also provide **JSON** equivalents to support machine-readability and integration with various systems.

## **YAML and JSON: The Building Blocks of BrandoLang**

BrandoLang uses **YAML (Yet Another Markup Language - for humans)** and **JSON (JavaScript Object Notation - for machines)** configurations as its fundamental building blocks, making it intuitive and easy to define the core brand elements - **Research, Strategy, Visual Identity, Verbal Identity,** and **Application Guidelines**. These structures ensure that even the most complex brand guidelines can be clearly expressed and consistently applied across your organisation.

---

## **BrandoLang Taxonomy**

The BrandoLang syntax relies on a predefined **taxonomy** that captures the essential aspects of brand guidelines. This taxonomy includes elements like **tone of voice, colour palettes, typography, messaging frameworks**, and other relevant brand components. It ensures that brand elements are described consistently, making it easy for both humans and AI systems to interpret and implement the guidelines.

You can learn more about the **taxonomy structure** and how to extend it in the[BrandoLang Taxonomy](BrandoLang Taxonomy)(BrandoLang Taxonomy).

---

## **Dot Notation and Snake_Case**

BrandoLang uses **dot notation** and **snake_case** for its declarations, ensuring that guidelines are both human-readable and machine-friendly.

- **Dot Separation**: Used to represent hierarchical structures. For example, defining a brand's tone of voice as `verbal_identity.tone_of_voice` or specifying a colour as `visual_identity.colours.primary`.
- **Snake_Case**: Used for compound labels, such as `brand_strategy` or `messaging_framework`.

### **Examples in YAML and JSON**

To describe the primary colour in your brand's palette:

#### **YAML Example for Humans**
```yaml
visual_identity:
  colours:
    primary:
      name: "Eco Green"
      hex_code: "#34A853"
```

#### **JSON Equivalent for Machines****
```json
{
  "visual_identity": {
    "colours": {
      "primary": {
        "name": "Eco Green",
        "hex_code": "#34A853"
      }
    }
  }
}
```

---

## **Key-Value Pairs in BrandoLang**

The **key-value pair** is the foundational structure in BrandoLang documents. Each item in a BrandoLang document belongs to a dictionary, with the **key** always being a string and the **value** being a scalar, array, or another dictionary.

For example, to describe a **typography element** used for headings:

### **YAML Example**
```yaml
visual_identity:
  typography:
    headings:
      font: "Roboto Bold"
      size: "24px"
      line_height: "1.5"
```

### **JSON Equivalent**
```json
{
  "visual_identity": {
    "typography": {
      "headings": {
        "font": "Roboto Bold",
        "size": "24px",
        "line_height": "1.5"
      }
    }
  }
}
```

---

### **Defining Multiple Values**

BrandoLang allows you to define multiple values using lists. This is helpful when a brand element applies to more than one category or attribute.

#### **YAML Example for Humans****
```yaml
visual_identity:
  colours:
    primary:
      - name: "Eco Green"
        hex_code: "#34A853"
      - name: "Earth Brown"
        hex_code: "#8D6E63"
```

#### **JSON Equivalent for Machines****
```json
{
  "visual_identity": {
    "colours": {
      "primary": [
        {
          "name": "Eco Green",
          "hex_code": "#34A853"
        },
        {
          "name": "Earth Brown",
          "hex_code": "#8D6E63"
        }
      ]
    }
  }
}
```

---

## **Character Encoding**

BrandoLang configuration files must always be **UTF-8 encoded**. While the delimiters of the language use ASCII characters, BrandoLang accepts non-ASCII characters in keys, values, and comments. This flexibility ensures that any international characters, such as in brand names or descriptions, are fully supported.

---

## **Validating BrandoLang Syntax**

The BrandoLang syntax is designed to be **clear and logical**, but it’s essential to ensure that your configuration is valid:
- **Dot Notation** helps define hierarchical structures clearly.
- **Snake_Case** keeps compound labels readable and uniform.
- Ensure that all keys match the predefined **BrandoLang taxonomy** to maintain consistency.

---

### **Example of a Complete BrandoLang Configuration**

#### **YAML Example**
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

#### **JSON Equivalent**
```json
{
  "organisation": {
    "brand_strategy": {
      "mission": "Empowering sustainable living.",
      "vision": "To lead in eco-friendly solutions.",
      "values": [
        "Sustainability",
        "Innovation"
      ]
    },
    "visual_identity": {
      "logo": {
        "primary_logo": {
          "file_url": "https://s3.amazonaws.com/brand-assets/logo-primary.png",
          "clear_space": "Maintain 10px clear space"
        }
      },
      "colours": {
        "primary": {
          "name": "Eco Green",
          "hex_code": "#34A853"
        }
      },
      "typography": {
        "headings": {
          "font": "Roboto Bold",
          "size": "24px"
        }
      }
    },
    "verbal_identity": {
      "tone_of_voice": {
        "attributes": ["Friendly", "Knowledgeable"]
      },
      "boilerplate_copy": {
        "about_us": "We believe in creating a sustainable future."
      }
    }
  }
}
```

---

## **Best Practices for Using BrandoLang Syntax**

- **Keep it Consistent**: Use the predefined taxonomy structure to maintain uniformity across all brand elements.
- **Leverage Lists**: Use lists for keys that require multiple values (e.g., multiple colours or tone attributes).
- **Human-Readable**: Ensure that your BrandoLang documents are easily understandable for anyone who might read them.

The BrandoLang syntax is intentionally designed to be **simple, clear**, and **intuitive**. Whether you're defining brand elements for human creators or configuring settings for generative AI, the BrandoLang syntax ensures that your brand guidelines are **accurately captured** and **effectively implemented** across all touchpoints.
