# Niro 3D

Niro 3D is a 3D printing shop in Prague that prints your own model and ships it across Europe. This plugin lets you ask for a price in the chat. You need no account.

![Niro 3D](./assets/logo.png)

## What you can ask

- "What plastics and colours can Niro 3D print in?"
- "How much would it cost to print this model in PETG, 3 pieces, delivered to Germany?"
- "And in PLA, 10 cm long?"
- "Make a quote page for it."

Send an STL, 3MF or OBJ model of up to 50 MB as a public download link, or attach the file where your app passes files on. With neither, you get a link to upload the model on niro3d.cz, and the price comes back to the chat.

## What it does

The plugin connects to one server, `https://www.niro3d.cz/api/mcp`, and runs nothing on your computer.

| Tool | What it does |
|---|---|
| List print options | Shows the plastics and colours in stock, the largest part, file limits and delivery by country |
| Price a 3D model | Stores a copy of your model on niro3d.cz and gives the print price with delivery |
| Make a quote link | Makes a page with your model in 3D and its price, valid for 30 days. Anyone with the link can open it |

Printing is in PLA and PETG, with delivery within Europe. Niro 3D does not design models. You order and pay on niro3d.cz, never in the chat.

## Add it without a directory

- **Claude:** Connectors, Add, Add custom connector, then `https://www.niro3d.cz/api/mcp` with no sign-in.
- **Codex:** `codex mcp add niro3d --url https://www.niro3d.cz/api/mcp`

## Your data and help

The [privacy policy](https://www.niro3d.cz/en/terms/privacy) says what we store and for how long. For help, or to have a model deleted, use the [contact page](https://www.niro3d.cz/en/contact) or write to info@niro3d.cz.
