# 🧵 Royal Present Embroidery API Tool

This is a LangChain-compatible tool for accessing Royal Present Embroidery's public API.

You can search embroidery designs by name, category, or hoop size using:

- `/api/gpt/designs/`
- `/api/gpt/categories/`
- `/api/gpt/hoops/`

Example:

```python
tool("search_designs", query="rose")
```

📖 [Full API Documentation](https://royal-present.com/openapi.json)
