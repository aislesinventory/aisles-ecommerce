# aisles-ecommerce

The official CLI and JavaScript client for [Aisles Ecommerce](https://aislesecommerce.com/): online products with full specs and price history. Read-only, no key.

```sh
npx -y aisles-ecommerce search "headphones" --city chicago
npx -y aisles-ecommerce ask "where can I buy headphones in miami"
```

```js
const { createClient } = require('aisles-ecommerce');
const aisles = createClient(); // https://aislesecommerce.com
const r = await aisles.search({ q: 'headphones', city: 'chicago' });
```

API docs: https://aislesecommerce.com/developers · OpenAPI: https://aislesecommerce.com/openapi.json · MCP: https://aislesecommerce.com/mcp
