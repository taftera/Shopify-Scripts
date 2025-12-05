# 🛍️ Shopify Scripts

A collection of useful Liquid snippets and scripts for Shopify theme development.

---

## 📚 Table of Contents

| Script                            | Description                       |
| --------------------------------- | --------------------------------- |
| [Request Params](#request-params) | Parse URL query string parameters |

---

## Scripts

### Request Params

📁 **Location:** [`request-params/request-param.liquid`](./request-params/request-param.liquid)

A Liquid snippet that captures and extracts URL parameters from the current page URL. Useful for tracking campaigns, filtering, or passing data between pages.

#### Usage

```liquid
{% render 'request-param', requested_param: 'utm_source' %}
```

#### Example

For a URL like: `https://yourstore.com/products?utm_source=facebook&ref=newsletter`

```liquid
{% comment %} Get the utm_source value {% endcomment %}
{% render 'request-param', requested_param: 'utm_source' %}
{% comment %} Output: facebook {% endcomment %}

{% comment %} Get the ref value {% endcomment %}
{% render 'request-param', requested_param: 'ref' %}
{% comment %} Output: newsletter {% endcomment %}
```

#### Use Cases

- 📊 Track marketing campaigns (UTM parameters)
- 🔗 Handle referral codes
- 🎯 Dynamic content based on URL parameters
- 🛒 Pre-fill forms or apply filters

---

## 🚀 Installation

1. Copy the desired `.liquid` file to your Shopify theme's `snippets/` folder
2. Use `{% render 'snippet-name' %}` to include it in your templates

---

## 📝 Contributing

Feel free to submit pull requests with new useful scripts!

---

## 📄 License

MIT License - Use freely in your Shopify projects.
