# Voice Join & Leave Command (/voice join, /voice leave)

> A /voice join slash command that makes the bot join the voice channel you are in, or one you choose, and /voice leave to make it leave. Includes permission checks, waits until the connection is ready, reconnects automatically if it drops, and self-deafens to save resources.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/voice-join-command)

**Language:** JavaScript  
`Discord` `Discord.js` `Slash Commands` `Voice` `@discordjs/voice` `Join` `Leave` `Bot` `Code`

## 🚀 Setup
1. Install the packages with the {{Install packages command}}
2. Put the code in a `voice.js` file inside the `commands` folder
3. Add `GatewayIntentBits.GuildVoiceStates` to your bot intents
4. Give the bot the Connect and View Channel permissions, then start it with the {{Run command}} and use `/voice join` or `/voice join channel:#channel` and `/voice leave`

```bash
# Install packages command
npm install @discordjs/voice libsodium-wrappers
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ثبّت الحزم عن طريق {{أمر تثبيت الحزم}}
2. ضع الكود في ملف `voice.js` داخل مجلد `commands`
3. أضف `GatewayIntentBits.GuildVoiceStates` إلى الـ intents في كود البوت
4. أعطِ البوت صلاحيتي Connect وView Channel، ثم شغّل المشروع عن طريق {{أمر التشغيل}} واستخدم `/voice join` أو `/voice join channel:#الروم` و`/voice leave`

## 💻 Code

See [`voice.js`](voice.js).

## 📝 بالعربي

**كود أمر إدخال البوت للروم الصوتي وإخراجه (/voice join و /voice leave)**

أمر سلاش /voice join يدخل البوت الروم الصوتي الذي أنت فيه أو روم تحدده، و/voice leave يخرجه. فيه فحص صلاحيات البوت، وانتظار جاهزية الاتصال، وإعادة الاتصال تلقائياً إذا انقطع، مع كتم السماع (selfDeaf) لتخفيف الاستهلاك.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/voice-join-command/releases)
