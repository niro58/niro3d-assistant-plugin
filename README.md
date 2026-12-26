# Niro 3D

Niro 3D is a 3D printing shop in Prague that prints your own model and ships it across Europe. This plugin lets you ask for a price in the chat. You need no account.

![Niro 3D](./assets/logo.png)

## What you can ask

- "What plastics and colours can Niro 3D print in?"
- "How much would it cost to print this model in PETG, 3 pieces, delivered to Germany?"
- "And in PLA, 10 cm long?"
- "Price these three files together."
- "Give me a link where I can pick the colours and order."

The model can be your own design, one made with an AI 3D tool, or one you downloaded and are allowed to have printed. No model? Personalise one of our gifts, pick a ready-made model, or ask us to model a simple part on niro3d.cz.

Send an STL, 3MF, OBJ or STEP model of up to 50 MB as a public download link, or attach the file in the chat. Up to 25 files, 50 MB together, can go at once: one price with one delivery, a list of the parts and one link.

- **ChatGPT** passes the file on.
- **Claude** does not pass attached files to a connector. Claude sends the model itself instead: it runs a short script on the file and hands the model over in up to four checked pieces. A model with more than about 10,000 to 25,000 triangles goes as a simplified copy and its price is marked approximate. Several files share at most eight pieces, so they are simplified sooner.
- **Claude Code and Codex** upload one file with one command, several with the script.

If none of that works, Claude measures the model and you get an approximate price range at once. You can always upload the model on niro3d.cz and ask for the price in the chat.

## What it does

The plugin connects to one server, `https://www.niro3d.cz/api/mcp`, and installs nothing on your computer.

| Tool | What it does |
|---|---|
| List print options | Shows the plastics and colours in stock, the largest part, file limits and delivery by country |
| Price a 3D model | Stores a copy of your model on niro3d.cz and gives the print price with delivery. From measurements alone it gives an approximate price and stores nothing |
| Send a piece of the model | Takes over a model from a chat in checked pieces, then prices it like any other |
| Open in the upload editor | Gives a link that opens your model on niro3d.cz with the size, plastic and pieces already set. There you pick a colour for each part and order. Everyone who opens the link gets their own copy; it works for about 30 days |

Printing is in PLA and PETG, with delivery within Europe. The tool does not make models. You order and pay on niro3d.cz, never in the chat.

## Add it without a directory

- **Claude:** Connectors, Add, Add custom connector, then `https://www.niro3d.cz/api/mcp` with no sign-in.
- **Codex:** `codex mcp add niro3d --url https://www.niro3d.cz/api/mcp`

## Your data and help

The [privacy policy](https://www.niro3d.cz/en/terms/privacy) says what we store and for how long. For help, or to have a model deleted, use the [contact page](https://www.niro3d.cz/en/contact) or write to info@niro3d.cz.
