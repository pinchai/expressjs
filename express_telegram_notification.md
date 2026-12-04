# Express.js: Send Telegram Notifications via HTTP

You can send Telegram notifications from Express.js using the Telegram Bot API directly over HTTP. No Telegram-specific Node.js package is required. This guide uses Node.js `fetch()`.

## 1. Create a Telegram bot

1. Open Telegram.
2. Search for [@BotFather](https://t.me/BotFather).
3. Send `/newbot`.
4. Follow the prompts to choose a bot name and username.
5. Copy the bot token provided by BotFather.

Keep the token secret. Anyone who has it can control your bot.

## 2. Get your Telegram Chat ID

1. Open your new bot and press **Start**.
2. Send it a message, such as `Hello`.
3. Open the following URL in a browser, replacing `BOT_TOKEN` with your token:

```text
https://api.telegram.org/botBOT_TOKEN/getUpdates
```

4. Find `message.chat.id` in the JSON response:

```json
{
  "message": {
    "chat": {
      "id": 123456789,
      "type": "private"
    },
    "text": "Hello"
  }
}
```

For a group, add the bot to the group and send a message there. The group chat ID is usually a negative number.

## 3. Create the Express.js project

```bash
mkdir express-telegram
cd express-telegram

npm init -y
npm install express dotenv
```

Project structure:

```text
express-telegram/
├── .env
├── .gitignore
├── server.js
└── services/
    └── telegram.js
```

This example requires a Node.js version that supports the built-in `fetch()` API (Node.js 18 or newer).

## 4. Configure environment variables

Create `.env`:

```env
PORT=3000

TELEGRAM_BOT_TOKEN=YOUR_BOT_TOKEN
TELEGRAM_CHAT_ID=YOUR_CHAT_ID
```

Create `.gitignore`:

```gitignore
node_modules/
.env
```

Do not commit `.env` to source control.

## 5. Create the Telegram service

Create `services/telegram.js`:

```javascript
const BOT_TOKEN = process.env.TELEGRAM_BOT_TOKEN;
const CHAT_ID = process.env.TELEGRAM_CHAT_ID;

const TELEGRAM_API = `https://api.telegram.org/bot${BOT_TOKEN}`;

async function sendTelegram(message) {
    if (!BOT_TOKEN || !CHAT_ID) {
        throw new Error('Telegram environment variables are not configured');
    }

    const response = await fetch(`${TELEGRAM_API}/sendMessage`, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({
            chat_id: CHAT_ID,
            text: message,
            parse_mode: 'HTML'
        })
    });

    const data = await response.json();

    if (!response.ok || !data.ok) {
        throw new Error(data.description || 'Telegram API request failed');
    }

    return data;
}

module.exports = { sendTelegram };
```

## 6. Create the Express.js server

Create `server.js`:

```javascript
require('dotenv').config();

const express = require('express');
const { sendTelegram } = require('./services/telegram');

const app = express();

app.use(express.json());

app.get('/', (req, res) => {
    res.send('Express Telegram Notification API');
});

app.post('/api/telegram/send', async (req, res) => {
    try {
        const { message } = req.body;

        if (typeof message !== 'string' || !message.trim()) {
            return res.status(400).json({
                success: false,
                message: 'A non-empty message is required'
            });
        }

        await sendTelegram(message);

        return res.json({
            success: true,
            message: 'Telegram notification sent successfully'
        });
    } catch (error) {
        console.error('Telegram notification error:', error.message);

        return res.status(502).json({
            success: false,
            message: 'Failed to send Telegram notification'
        });
    }
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Server running at http://localhost:${PORT}`);
});
```

## 7. Run the project

```bash
node server.js
```

Expected output:

```text
Server running at http://localhost:3000
```

## 8. Test the API

Send a `POST` request to:

```text
http://localhost:3000/api/telegram/send
```

Set the request body to JSON:

```json
{
  "message": "Hello from Express.js!"
}
```

You can also test with cURL:

```bash
curl -X POST http://localhost:3000/api/telegram/send \
  -H "Content-Type: application/json" \
  -d '{"message":"Hello from Express.js!"}'
```

The bot should send the message to the configured chat.

## 9. Send a notification when creating a product

You can call the Telegram service from another route after successfully saving a product.

```javascript
app.post('/api/products', async (req, res) => {
    try {
        const { name, price } = req.body;

        // Save the product to your database here.
        // For example:
        // const product = await Product.create({ name, price });

        // Send notification after the database operation succeeds.
        try {
            await sendTelegram(
                `<b>New Product Created</b>\n\n` +
                `Product: ${name}\n` +
                `Price: $${price}\n` +
                `Date: ${new Date().toLocaleString()}`
            );
        } catch (notificationError) {
            // Log notification failure without undoing a successful save.
            console.error('Notification failed:', notificationError.message);
        }

        return res.status(201).json({
            success: true,
            message: 'Product created successfully'
        });
    } catch (error) {
        return res.status(500).json({
            success: false,
            message: 'Failed to create product'
        });
    }
});
```

**Note:** This is an illustrative route. Add your actual database insert and validate `name` and `price` before using it. If interpolating user-provided values into HTML messages, escape HTML special characters or avoid `parse_mode: 'HTML'`.

## 10. Useful Telegram Bot API methods

| Method | Purpose |
|---|---|
| `sendMessage` | Send a text notification |
| `sendPhoto` | Send an image |
| `sendDocument` | Send a document |
| `sendLocation` | Send a GPS location |
| `sendVideo` | Send a video |
| `sendSticker` | Send a sticker |
| `sendContact` | Send a contact |

Official documentation: [Telegram Bot API](https://core.telegram.org/bots/api).

## 11. Recommended application flow

A typical notification flow in an Express.js application is:

```text
Client
  |
  v
Express.js API
  |
  v
Business Logic
(Create product / order / sale)
  |
  v
Database
  |
  v
Telegram Notification Service
  |
  v
Telegram Bot API (HTTPS)
  |
  v
Telegram Admin / Group
```

For production systems, consider sending notifications through a background job queue. This prevents a slow or unavailable Telegram API from delaying the main request.

## 12. Security checklist

- Keep the bot token in environment variables.
- Never expose the bot token in frontend JavaScript or public repositories.
- Add authentication and rate limiting to the notification endpoint.
- Validate and limit message length.
- Escape user-provided content when using Telegram HTML or Markdown formatting.
- Handle Telegram API errors and network timeouts.
- Consider a background queue and retry strategy for production.
