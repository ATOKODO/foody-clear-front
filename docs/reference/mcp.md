# MCP agent setup

An agent can use the Model Context Protocol (MCP) to work with the same Foody Clear data you see in the web app. The client starts a local process over standard input and output. That process sends requests to your running Foody Clear backend.

## Connect your client

1. Start Foody Clear using your usual setup. See [Install locally](../getting-started/installation.md) or [Docker deployment](../deployment/docker.md).
2. With Node.js 22 or later, run these commands in the `foody-clear-back` checkout.

   ```sh
   npm ci
   npm run build
   ```

3. Add a local **stdio** server named `foody-clear` in your MCP client. Set the command to `node` and its argument to the absolute path to the backend's compiled `dist/mcp/main.js`. For clients that use an `mcpServers` JSON configuration, use this entry.

   ```json
   {
     "mcpServers": {
       "foody-clear": {
         "command": "node",
         "args": ["/absolute/path/to/foody-clear-back/dist/mcp/main.js"],
         "env": {
           "FOODY_CLEAR_API_URL": "http://localhost:3000"
         }
       }
     }
   }
   ```

4. Reload the client and ask it to list your Foody Clear inventories using `foody_list_inventories`.

| Environment variable | Purpose |
| --- | --- |
| `FOODY_CLEAR_API_URL` | Defaults to `http://localhost:3000`. Use the frontend origin followed by `/api` for the production proxy, for example `https://foody.home.arpa/api`. |
| `FOODY_CLEAR_MCP_READ_ONLY` | Set to `true` to offer only read tools. It defaults to `false`, which also lets the agent change data. |

Set these variables in the MCP client's server configuration. The client machine needs access to the configured API URL. Use `npm run --silent start:mcp` if you launch from the backend directory with npm. Stdio clients expect protocol messages on stdout and the silent option suppresses npm's startup banner.

The connected API instance determines which data the agent can access. Foody Clear is intended for local self-hosting and has no built-in accounts. Use read-only mode for a client that should only inspect data.

## What an agent can do

| Area | Workflows |
| --- | --- |
| Catalog | Search by name or barcode, read package sizes and nutrition, look up Open Food Facts barcodes, and create or update products, categories, tags and generic products. |
| Inventory and shopping | Check stock by product and inventory, create inventories, add or remove stock, build and check shopping lists, reuse templates, and transfer checked lines to stock. |
| Meal prep | Read dishes and meals with stock availability, save recipes, and generate shopping lists in whole packages. |
| Planning | Create and inspect cycles, slots, day sets and daily templates, add planned items, schedule cycles, and apply a template on a date. |
| Daily tracking | Read day, week or month data, record or correct consumption and external meals, and convert planned items to actual consumption. |
| Statistics | Read spending and nutrition trends and view product price history for a date range. |

## Example requests

- “Find rolled oats in my catalog and tell me how much I have in each inventory.”
- “Create a shopping list named Weekend with two packages of rolled oats and one bottle of milk. Use products from my catalog.”
- “Show my logged and planned meals for December 10, 2026 in Europe/Paris.”
- “Record 80 g of rolled oats from Pantry for breakfast today. Use my local date in Europe/Paris.”

Tool names start with `foody_`. Clients discover the required inputs and tool annotations automatically, including whether a tool changes data. Successful results carry a `data` field. List tools that page their results return `items`, `total` and `nextOffset`. Dates use the local calendar format `YYYY-MM-DD`. Supply the user's IANA time zone, such as `Europe/Paris`, for date-based reads where it matters.

If a call fails, check the tool error for the backend status or validation message. If a write loses its connection, inspect the affected record before retrying.
