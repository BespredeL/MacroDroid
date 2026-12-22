# 🤖 Telegram AI Secretary

[![Readme EN](https://img.shields.io/badge/README-EN-blue.svg)](./README.md)
[![Readme RU](https://img.shields.io/badge/README-RU-blue.svg)](./README_RU.md)
[![GitHub license](https://img.shields.io/badge/license-MIT-458a7b.svg)](../LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-BespredeL%2FMacroDroid-181717?logo=github&logoColor=white)](https://github.com/BespredeL/MacroDroid)
[![MacroDroid](https://img.shields.io/badge/MacroDroid-Template%20Store-orange.svg)](https://templates.macrodroid.com/user/94)

**AI-powered automatic replies for your personal Telegram chats**

This MacroDroid macro connects a **Telegram Business Bot** to your Telegram account and uses AI to automatically reply to incoming messages in selected private chats.

The macro works like a personal secretary: when a new message arrives, it waits for a configurable amount of time so you can reply yourself. If you do not respond, the AI generates a short, natural reply and sends it through the connected Business Bot.

📲 **[Open in MacroDroid](https://templates.macrodroid.com/view/32229)** ·
📥 **[Download macros](./Telegram_Secretary.macro)** ·
👤 **[All macros by BespredeL](https://templates.macrodroid.com/user/94)**

---

## ✨ Features

- 🤖 AI-generated replies to incoming Telegram Business messages
- 💬 Works with selected private Telegram chats
- ⏱️ Configurable delay before AI response generation
- 🛑 Gives you time to reply manually before AI takes over
- 🔐 Owner authorization via `/start`
- 🌐 Automatic language detection
- ⌨️ Shows Telegram typing status before replying
- 📝 Customizable prompts for multiple languages
- 🧠 AI receives only the current incoming message
- 🚫 Conversation history is not stored
- 🔗 Automatic MacroDroid Webhook registration
- ⚙️ Configurable AI provider, API keys, and model

---

## 🔄 How It Works

The macro follows this flow:

```text
Incoming message
        ↓
MacroDroid Webhook
        ↓
Message / authorization check
        ↓
Wait for aiDelaySeconds
        ↓
Did the owner reply manually?
      ↙       ↘
    YES        NO
     ↓          ↓
   Stop      Generate AI reply
                 ↓
           Show typing status
                 ↓
           Send reply through
           Business Connection
```

The AI receives **only the current incoming message**.

Conversation history, previous messages, and saved context are not included in the AI request.

Telegram Connected Business Bots can be connected to selected private chats and receive messages from those chats through the Business API.

---

## 📋 Requirements

You need:

- An Android device
- [MacroDroid](https://www.macrodroid.com/)
- A Telegram account with Telegram Business features available
- A Telegram bot created through **@BotFather**
- A bot with Business Mode support
- An AI API key supported by the MacroDroid **AI LLM Query** action
- Internet access on the Android device

---

## 🤖 1. Create a Telegram Bot

Open **@BotFather** in Telegram.

Create a new bot using:

```text
/newbot
```

Follow the instructions and save the generated **Bot Token**.

You will need this token to configure the macro.

### Enable Business Mode

The bot must support the required Telegram Business functionality.

Open your bot settings in **@BotFather** and make sure Business Mode is enabled.

---

## 👤 2. Connect the Bot to Your Telegram Account

Connect the bot to your Telegram account through the Telegram Business settings.

When configuring the connection, Telegram allows you to choose which private chats the bot can manage.

You can select:

- Existing chats
- New chats
- Contacts
- Non-contacts
- Individual users

### 💡 Recommendation

For the first test, select **only one specific private chat**.

After everything works correctly, you can expand access to other chats.

### Important

The other person does **not** need to open a separate chat with your bot.

They continue communicating with your normal personal Telegram account.

The connected Business Bot receives access to the selected chat and can process messages through the Business Connection.

---

## 🔑 3. Configure the Telegram Token

Open the macro variables and configure the bot token.

Main variable:

```text
tgApiToken
```

Paste the **Bot Token** received from @BotFather.

The token is used by the macro to communicate with the Telegram Bot API.

---

## 🧠 4. Configure the AI API

Open the **AI LLM Query** action.

Configure your AI API key in:

```text
apiKeys
```

The current macro configuration uses:

```text
Model: mistral-tiny-latest
Temperature: 0.6
Max output tokens: 256
```

You can change the provider, model, and parameters in the **AI LLM Query** action if required.

---

## 📝 5. Configure AI Prompts

The variable:

```text
prompts
```

contains AI instructions for different languages.

The current version includes:

```text
en
ru
de
fr
es
it
pt
nl
pl
uk
tr
zh
ja
ko
ar
hi
th
id
```

Each language has its own `answer` prompt:

```text
prompts[en][answer]
prompts[ru][answer]
prompts[de][answer]
```

and so on.

You can customize the prompts to change:

- Communication style
- AI personality
- Response length
- Formality
- Emoji usage
- Conversation style
- Additional response rules

By default, the prompts instruct the AI to reply only to the current message and not use conversation history.

---

## 🌐 6. Language Detection

The detected language is stored in:

```text
currentLang
```

The corresponding prompt is then selected automatically:

```text
prompts[{lv=currentLang}][answer]
```

This allows the same macro to use different AI instructions depending on the language of the conversation.

---

## ⏱️ 7. Configure the AI Delay

The variable:

```text
aiDelaySeconds
```

controls how many seconds the macro waits before generating an AI reply.

For example:

```text
15
```

means that the macro waits approximately 15 seconds.

Recommended values:

| Value | Behavior |
|---:|---|
| 5–10 sec | Fast automatic replies |
| 15–30 sec | More natural personal-chat behavior |
| 30+ sec | More time for manual replies |

The delay gives you time to answer the person yourself.

---

## 👋 8. Register the Owner

The macro uses an owner authorization mechanism.

To register your Telegram account:

1. Start the macro.
2. Open the bot you created.
3. Send:

```text
/start
```

The macro then registers your Telegram ID as an authorized owner.

This allows the macro to restrict management functions to your account.

---

## 🔗 9. Webhook

The macro uses a **MacroDroid Webhook** to receive Telegram updates.

The required Webhook configuration is registered automatically when the macro is first run.

It is not recommended to manually modify the internal Webhook settings unless you understand how MacroDroid Webhooks work.

---

## 📨 10. First Run and Testing

For the first test, connect the Business Bot to **one private chat**.

Then:

1. Make sure the macro is enabled.
2. Send a message to your Telegram account from the selected chat.
3. Wait for `aiDelaySeconds`.
4. Do not reply manually.
5. The macro should show the typing status.
6. The AI should generate a reply.
7. The reply should be sent through the Telegram Business Connection from your account.

If everything is configured correctly, the other person will see a normal message from your Telegram account.

---

## 🛑 Manual Replies Have Priority

The macro intentionally gives you time to reply manually.

The logic is:

```text
Person sends a message
          ↓
        Wait
          ↓
    Did the owner reply?
       ↙          ↘
     YES           NO
      ↓             ↓
 AI is cancelled   AI replies
```

If you reply manually during the delay, the automatic AI response should not be sent.

This allows the macro to work as an assistant rather than completely taking over your conversations.

---

## 🚫 No Conversation History

The macro intentionally **does not store conversation history**.

The AI receives only:

```text
Current incoming message
```

and the corresponding language-specific prompt.

It does not receive:

- Previous messages
- Chat history
- Previous AI replies
- Saved conversation context
- Long-term interaction history

This keeps the macro simple and minimizes locally stored conversation data.

---

## 🔐 Security

Do not publish or share:

- Telegram Bot Token
- AI API keys
- Authorization data
- Webhook identifiers

If your Bot Token is accidentally exposed, revoke it through **@BotFather** and generate a new one.

---

## ⚠️ Troubleshooting

### The bot does not receive messages

Check that:

- Business Mode is enabled
- The bot is connected to your Telegram account
- The required private chat is selected
- The bot has permission to reply in that chat
- MacroDroid is running
- `tgApiToken` is correct
- The Webhook has been registered

### The AI does not reply

Check that:

- The AI API key is configured correctly
- The selected AI model is available
- The required language exists in `prompts`
- `currentLang` contains a valid language key
- MacroDroid has Internet access

### AI replies too quickly or too slowly

Change:

```text
aiDelaySeconds
```

Increase the value if you want more time to reply manually.

---

## 🧩 Main Variables

| Variable | Purpose |
|---|---|
| `tgApiToken` | Telegram Bot Token |
| `aiApiKey` | AI API key |
| `currentLang` | Detected language of the current message |
| `prompts` | AI prompts for different languages |
| `aiDelaySeconds` | Delay before AI response generation |
| `ownerId` | Authorized owner ID |
| `webhookId` | MacroDroid Webhook identifier |

Other variables are used internally by the macro for message processing and service operations.

---

## 📡 Telegram Business API

The macro uses Telegram's **Connected Business Bots** functionality.

A connected Business Bot can work with selected private Telegram chats and receive messages from those chats through the Business API.

Telegram allows access to:

- Existing chats
- New chats
- Contacts
- Non-contacts
- Individually selected users

This means that the other person does not need to communicate directly with the bot.

The workflow looks like this:

```text
Other person
     ↓
Normal private Telegram chat
     ↓
Telegram Business Connection
     ↓
Business Bot
     ↓
MacroDroid
     ↓
AI
     ↓
MacroDroid
     ↓
Telegram Business Connection
     ↓
Your reply
```

---

## ❤️ Support

Found a bug or have an idea for an improvement?

Open an **Issue** in the repository or submit a **Pull Request**.

If you find the macro useful, consider giving the repository a ⭐ star.

---

## 📄 License

This macro is distributed under the [MIT License](../LICENSE).