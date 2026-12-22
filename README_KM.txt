SELL STORE — ការដំឡើង

ឯកសារនេះមាន៖ index.html (ទំព័រដើម), premium.html (ទំព័រកញ្ចប់), assets/, config.js, premium.js និង worker.js។

១) កំណត់ config.js
- API_BASE: ដាក់ URL របស់ Cloudflare Worker ក្រោយ deploy។
- KHQR_IMAGE_URL: ដាក់ URL រូប KHQR របស់អ្នក។
- PRICES_USD: ដាក់តម្លៃពិតជាដុល្លារ សម្រាប់ 1/3/6/12 ខែ (ឥឡូវដាក់ 0 ជា placeholder)។

២) ដំឡើង Cloudflare Worker
- បង្កើត Worker ថ្មី ហើយ paste worker.js។
- បង្កើត KV Namespace ហើយ bind ឈ្មោះ ORDERS។
- ដាក់ Secrets: BOT_TOKEN និង ADMIN_CHAT_ID (លេខ chat ID របស់អ្នក)។
- Deploy រួចដាក់ URL Worker ក្នុង config.js។

៣) ភ្ជាប់ Telegram Webhook
បើក URL ខាងក្រោមក្នុង browser ដោយជំនួស BOT_TOKEN និង WORKER_URL៖
https://api.telegram.org/botBOT_TOKEN/setWebhook?url=WORKER_URL/telegram-webhook

៤) ផ្ទៀងផ្ទាត់ Username
គេហទំព័រពិនិត្យតែទម្រង់ Username ប៉ុណ្ណោះ ហើយផ្ដល់តំណ t.me/username ឱ្យអតិថិជនបើកមើលដោយខ្លួនឯង។ វាមិនទាញឈ្មោះ ឬរូប Profile ពិតពី Telegram API ទេ។ Telegram មិនអនុញ្ញាតឱ្យ Bot API ទាញឈ្មោះ/រូប Profile របស់ Username ណាមួយដោយសេរីទេ។

៥) ការបញ្ជាក់ការទូទាត់
Worker ផ្ញើការកម្មង់ទៅ Telegram Admin មានប៊ូតុង “យល់ព្រម” តែមួយ។ សូមពិនិត្យថាបានទទួលប្រាក់ពិតប្រាកដ មុនចុច។ ក្រោយចុច គេហទំព័រអតិថិជននឹងបង្ហាញសញ្ញា ✓ ពណ៌បៃតង។ QR មិនត្រូវបានផ្ទៀងផ្ទាត់ប្រាក់ដោយស្វ័យប្រវត្តិទេ។

ចំណាំ៖ ZIP នេះមិនទាន់ live/deployed ទេ។ ត្រូវបំពេញតម្លៃ, KHQR URL, Worker URL និង Telegram secrets មុនប្រើពិត។
